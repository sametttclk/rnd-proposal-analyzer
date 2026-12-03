# `rnd-proposal-analyzer` — Sistem Mimarisi ve Teknik Tasarım Dokümanı

> **Sürüm:** 1.0 (Faz 0 — Kodlama Öncesi Mimari Spesifikasyon)  
> **İlgili Dokümanlar:** [PROJECT.md](./PROJECT.md) · [README.md](./README.md) · [V_MODEL_TEST_PLAN.md](./V_MODEL_TEST_PLAN.md)

---

## 1. Mimari Özet ve Tasarım İlkeleri

`rnd-proposal-analyzer`, Ar-Ge proje önerilerini çok aşamalı bir NLP boru hattından geçirerek özetleyen, teknoloji alanına göre sınıflandıran ve geçmiş proje arşiviyle hibrit (semantik + leksikal) çakışma analizine tabi tutan asenkron, durumsuz (stateless) bir Python/FastAPI mikroservisidir.

Temel tasarım ilkeleri:
- **CPU-Verimli Model Yönetimi:** `spaCy`, `DistilBART`, `DistilBERT` ve `all-MiniLM-L6-v2` ağırlıkları Docker imajının derleme aşamasında ön-önbelleklenir; çalışma zamanında thread-safe lazy/singleton kayıt defteri (`ModelRegistry`) üzerinden yüklenir ve `asyncio.to_thread` ile FastAPI event loop'undan izole edilir.
- **Şeffaf Hibrit Skorlama:** Saf yoğun vektör (embedding) yaklaşımının alan-özgü kısaltma/standartları kaçırma riskini ve saf TF-IDF yaklaşımının eşanlamlı (paraphrase) ifadeleri kaçırma riskini dengelemek için ağırlıklı hibrit kosinüs benzerliği kullanılır.
- **Sürüm Tabanlı Önbellek Tutarlılığı:** Yeni geçmiş projeler indekslendiğinde Redis üzerinde ağır desen araması (`KEYS *`) yapılmadan atomik `corpus:version` artışı ile anında tutarlılık sağlanır.
- **Sözleşme Öncelikli (Contract-First) API:** Pydantic v2 `strict` doğrulama, OpenAPI 3.1 dokümantasyonu ve RFC 9457 (`application/problem+json`) hata sözleşmesi tüm uç noktalarda zorunludur.

---

## 2. C4 Model Diyagramları

### 2.1. C1 — Sistem Bağlamı (System Context)

```mermaid
flowchart TB
    Reviewer["Ar-Ge Değerlendirici / Hakem<br/>(İnsan Aktör)"]
    Portal["Kurumsal Proje Başvuru Portalı<br/>(Harici Sistem)"]
    Archive["Geçmiş Ar-Ge Proje Veri Kaynağı<br/>(Toplu JSON İçe Aktarım)"]

    subgraph Boundary["rnd-proposal-analyzer Sistemi"]
        System["rnd-proposal-analyzer<br/>NLP Karar Destek Mikroservisi<br/>(Özetleme, Sınıflandırma, Çakışma Analizi)"]
    end

    Reviewer -->|"Swagger UI / REST üzerinden<br/>öneri analizi ve risk incelemesi"| System
    Portal -->|"HTTPS/JSON ile otomatik<br/>mükerrerlik ve alan kontrolü"| System
    Archive -->|"Toplu proje indeksleme<br/>(POST /api/v1/proposals/batch-index)"| System
```

### 2.2. C2 — Konteyner Mimarisi (Container Diagram)

```mermaid
flowchart TB
    Client["İstemci / Swagger UI / Portal"]

    subgraph Docker["Docker Compose Çalışma Ortamı"]
        API["FastAPI Uygulama Konteyneri<br/>(rnd-analyzer-api :8000)<br/>Python 3.11, Uvicorn/Gunicorn,<br/>spaCy, HF Transformers, Scikit-learn"]
        PG[("PostgreSQL 16 + pgvector<br/>(rnd-analyzer-postgres :5432)<br/>rnd_proposals, proposal_embeddings,<br/>similarity_audits")]
        Redis[("Redis 7<br/>(rnd-analyzer-redis :6379)<br/>NLP Çıkarım Önbelleği &<br/>corpus:version Sayacı")]
    end

    Client -->|"REST / JSON (Port 8000)"| API
    API -->|"asyncpg / SQLAlchemy 2.0<br/>CRUD, pgvector & Audit"| PG
    API -->|"redis.asyncio<br/>SHA-256 Cache & INCR"| Redis
```

### 2.3. C3 — NLP ve API Bileşen Mimarisi (Component Diagram)

```mermaid
flowchart TB
    subgraph API_Layer["api/ — Sunum Katmanı"]
        Router["v1/proposals.py & health.py<br/>(FastAPI Routers)"]
        Schemas["v1/schemas.py<br/>(Pydantic v2 Strict DTOs)"]
        ErrHandler["errors.py<br/>(RFC 9457 Problem Details)"]
    end

    subgraph Service_Layer["services/ — Uygulama & NLP Katmanı"]
        Orchestrator["proposal_service.py<br/>(İş Akışı Orkestratörü)"]
        Registry["nlp/registry.py<br/>(Lazy/Singleton Model Loader)"]
        Preproc["nlp/preprocessor.py<br/>(spaCy Clean, Lemma, NER)"]
        Summarizer["nlp/summarizer.py<br/>(DistilBART Özetleyici)"]
        Classifier["nlp/classifier.py<br/>(DistilBERT Alan Sınıflandırıcı)"]
        Embedder["nlp/embedder.py<br/>(all-MiniLM-L6-v2 384-d)"]
        SimEngine["nlp/similarity.py<br/>(Scikit-learn TF-IDF + Cosine)"]
    end

    subgraph Domain_Layer["domain/ — Saf İş Kuralları"]
        Policies["policies.py<br/>(Hibrit Skor & Risk Eşikleri)"]
        Models["models.py & exceptions.py"]
    end

    subgraph Infra_Layer["infrastructure/ — Kalıcılık & Önbellek"]
        Repo["db/repository.py<br/>(SQLAlchemy 2.0 + pgvector)"]
        Cache["cache/redis_client.py<br/>(Async Redis Client)"]
    end

    Router --> Schemas
    Router --> ErrHandler
    Router --> Orchestrator

    Orchestrator --> Cache
    Orchestrator --> Preproc
    Orchestrator --> Summarizer
    Orchestrator --> Classifier
    Orchestrator --> Embedder
    Orchestrator --> SimEngine
    Orchestrator --> Repo

    Preproc --> Registry
    Summarizer --> Registry
    Classifier --> Registry
    Embedder --> Registry

    SimEngine --> Policies
    Orchestrator --> Models
    Repo --> Models
```

---

## 3. spaCy + Hugging Face Transformers NLP Pipeline Tasarımı

### 3.1. Aşama Bazlı Akış

| Sıra | Bileşen | Model / Araç | Girdi -> Çıktı | Mühendislik Notu |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Ön İşleme & NER** (`preprocessor.py`) | `spaCy` (`en_core_web_sm`; çok dilli genişleme: `xx_ent_wiki_sm`) | Ham başlık + özet -> Normalize metin, lemmatize token listesi (stop-word arındırılmış), NER varlıkları (`ORG`, `PRODUCT`, `TECH`, `GPE`, vb.), isim tamlaması tabanlı anahtar terimler (`noun_chunks`) | HTML/kontrol karakter temizliği yapılır; lemmatize metin TF-IDF motoruna girdi olur. |
| **2** | **Otomatik Özetleme** (`summarizer.py`) | `Hugging Face` `sshleifer/distilbart-cnn-12-6` | Temizlenmiş teknik metin -> 1–3 cümlelik yönetici özeti (`min_length=25`, `max_length=110`, `truncation=True`) | 1024 token sınırını aşan metinler pencereleme (chunking) ile güvenli biçimde kırpılır; çok kısa metinlerde (< 40 kelime) gereksiz halüsinasyonu önlemek için özeti doğrudan kısaltılmış girdi üzerinden üretir. |
| **3** | **Teknoloji Alanı Sınıflandırması** (`classifier.py`) | `Hugging Face` `DistilBERT` (`typeform/distilbert-base-uncased-mnli` zero-shot veya fine-tuned kontrol noktası) | Temizlenmiş başlık + özet -> En yüksek olasılıklı teknoloji alanı + kalibre edilmiş güven skoru (`[0.0, 1.0]`) | Standart 8'li Ar-Ge taksonomisi kullanılır (Bölüm 3.2). |
| **4** | **Anlamsal Vektörleştirme** (`embedder.py`) | `sentence-transformers/all-MiniLM-L6-v2` (Hugging Face) | Temizlenmiş başlık + özet -> 384 boyutlu L2-normalize yoğun vektör ($\vec{v} \in \mathbb{R}^{384}, \|\vec{v}\|_2 = 1$) | Normalize vektörler sayesinde kosinüs benzerliği iç çarpım (dot product) ile eşdeğer ve sayısal olarak kararlıdır. |
| **5** | **Hibrit Benzerlik & Risk** (`similarity.py` + `policies.py`) | `Scikit-learn` (`TfidfVectorizer`, `cosine_similarity`) + `pgvector` ön-aday çekimi | Sorgu vektörü + lemmatize metin + arşiv -> En yakın `top_k` proje, $S_{\text{semantic}}$, $S_{\text{tfidf}}$, $S_{\text{hybrid}}$ ve `risk_level` | Büyük korpuslarda `pgvector` ile ilk $M$ aday (ör. $M=50$) çekilip Scikit-learn hibrit skorlaması ile yeniden sıralanır (re-ranking). |

### 3.2. Standart Ar-Ge Teknoloji Taksonomisi
1. `AI & Machine Learning`
2. `Cybersecurity & Cryptography`
3. `IoT & Embedded Systems`
4. `Biotechnology & HealthTech`
5. `Clean Energy & GreenTech`
6. `Advanced Manufacturing & Robotics`
7. `FinTech & Distributed Systems`
8. `Telecommunications & 5G/6G`

### 3.3. Çalışma Zamanı ve Eşzamanlılık Modeli
- Tüm model nesneleri `services/nlp/registry.py` içinde kilit korumalı (thread-safe) tekil (singleton) referanslarla tutulur.
- FastAPI `lifespan` olayı opsiyonel `PRELOAD_MODELS=true` bayrağıyla modelleri başlatma sırasında ısıtır (warm-up); test ve hafif ortamlarda ilk istekte lazy yükleme desteklenir.
- CPU-yoğun PyTorch/spaCy/Scikit-learn çağrıları `asyncio.to_thread()` ile ayrı iş parçacığı havuzunda yürütülür; böylece `/api/v1/health`, `/api/v1/ready` ve Redis önbellek isabetli istekler bloklanmaz.

---

## 4. Hibrit Benzerlik Skorlama Motoru ve Risk Politikası

### 4.1. Matematiksel Formülasyon

Bir sorgu proje önerisi $q$ ile arşivdeki bir geçmiş Ar-Ge projesi $d$ arasındaki hibrit benzerlik skoru şu şekilde tanımlanır:

$$S_{\text{hybrid}}(q, d) = \alpha \cdot S_{\text{semantic}}(q, d) + (1 - \alpha) \cdot S_{\text{tfidf}}(q, d)$$

Burada:
- $\alpha \in [0.0, 1.0]$: Semantik ağırlık katsayısıdır (**varsayılan:** $\alpha = 0.70$, ortam değişkeni `HYBRID_ALPHA` veya istek parametresiyle geçersiz kılınabilir).
- $S_{\text{semantic}}(q, d) = \max\left(0.0, \min\left(1.0, \frac{\vec{e}_q \cdot \vec{e}_d}{\|\vec{e}_q\|_2 \|\vec{e}_d\|_2}\right)\right)$: `all-MiniLM-L6-v2` 384 boyutlu yoğun vektörleri arasındaki kırpılmış kosinüs benzerliğidir.
- $S_{\text{tfidf}}(q, d) = \max\left(0.0, \min\left(1.0, \text{cosine\_similarity}(\vec{t}_q, \vec{t}_d)\right)\right)$: `Scikit-learn` `TfidfVectorizer(ngram_range=(1, 2), sublinear_tf=True, max_features=10000)` ile spaCy lemmatize tokenları üzerinden üretilen seyrek vektörlerin kosinüs benzerliğidir.
- Tüm skorlar deterministik olarak 4 ondalık basamağa yuvarlanır ve $[0.0, 1.0]$ aralığına sabitlenir.

### 4.2. Çakışma Risk Seviyeleri (`RiskLevel`)

En yüksek hibrit skora sahip eşleşme ($S_{\max} = \max_{d} S_{\text{hybrid}}(q, d)$) baz alınarak deterministik risk seviyesi atanır:

| Risk Seviyesi (`RiskLevel`) | Eşik Aralığı | Karar Destek Yorumu |
| :--- | :---: | :--- |
| **`LOW`** | $S_{\max} < 0.40$ | Özgün öneri; mevcut Ar-Ge arşiviyle anlamlı çakışma tespit edilmedi. |
| **`MODERATE`** | $0.40 \le S_{\max} \le 0.70$ | Kısmi metodolojik veya alan örtüşmesi; uzman hakem karşılaştırması önerilir. |
| **`HIGH_DUPLICATE`** | $S_{\max} > 0.70$ | Yüksek mükerrer başvuru alarmı; birebir veya paraphrase edilmiş proje şüphesi. |

> **Boş Korpus Kuralı:** Veritabanında henüz indekslenmiş proje yoksa `highest_hybrid_score = 0.0`, `risk_level = "LOW"` ve `matches = []` döndürülür; sistem hata fırlatmaz.

---

## 5. Veri Modeli (PostgreSQL 16 + `pgvector`) ve Önbellek Tasarımı (Redis 7)

### 5.1. PostgreSQL ER Diyagramı

```mermaid
erDiagram
    rnd_proposals ||--|| proposal_embeddings : "has_embedding"
    rnd_proposals ||--o{ similarity_audits : "top_match_reference"

    rnd_proposals {
        uuid id PK
        varchar external_code UK "Ornek: RND-2025-014"
        varchar title "max 300 karakter"
        text abstract "Proje ozeti"
        text technical_body "Opsiyonel detay metin"
        varchar language "en | tr | multi"
        varchar predicted_domain "Standart Ar-Ge alani"
        double domain_confidence "0.0 - 1.0"
        text summary "DistilBART ozeti"
        jsonb extracted_entities "spaCy NER listesi"
        jsonb keyphrases "spaCy anahtar terimler"
        char content_hash UK "SHA-256 idempotency anahtari"
        timestamptz created_at
        timestamptz updated_at
    }

    proposal_embeddings {
        uuid id PK
        uuid proposal_id FK "UNIQUE, ON DELETE CASCADE"
        varchar model_name "all-MiniLM-L6-v2"
        smallint embedding_dim "384"
        vector dense_vector "pgvector VECTOR(384)"
        jsonb tfidf_tokens "Lemmatize token listesi"
        timestamptz indexed_at
    }

    similarity_audits {
        uuid id PK
        char query_hash "SHA-256 sorgu ozeti"
        varchar query_title "Sorgulanan baslik"
        uuid top_matched_proposal_id FK "NULLABLE, ON DELETE SET NULL"
        double semantic_score "0.0 - 1.0"
        double tfidf_score "0.0 - 1.0"
        double hybrid_score "0.0 - 1.0"
        double alpha_weight "Varsayilan 0.70"
        varchar risk_level "LOW | MODERATE | HIGH_DUPLICATE"
        boolean cache_hit "Redis isabet bilgisi"
        integer latency_ms "Toplam islem suresi"
        jsonb matches_payload "top_k eslesme detayi"
        timestamptz created_at
    }
```

### 5.2. İndeksleme Stratejisi
- `rnd_proposals`: `external_code` ve `content_hash` üzerinde `UNIQUE B-TREE` indeksleri; `predicted_domain` üzerinde `B-TREE` indeksi; `extracted_entities` ve `keyphrases` üzerinde gerektiğinde `GIN` indeksi.
- `proposal_embeddings`: `dense_vector` sütunu üzerinde `pgvector` HNSW kosinüs indeksi (`USING hnsw (dense_vector vector_cosine_ops)`).
- `similarity_audits`: `created_at DESC` ve `risk_level` üzerinde kompozit `B-TREE` indeksi (denetim ve raporlama sorguları için).

### 5.3. Redis 7 Önbellek Anahtar Tasarımı

| Anahtar Şablonu | Değer Biçimi | TTL | Amaç ve Geçersiz Kılma |
| :--- | :--- | :---: | :--- |
| `rnd:v1:corpus:version` | Tamsayı (string counter, başlangıç `1`) | Yok (Kalıcı) | `/api/v1/proposals/batch-index` yeni kayıt eklediğinde atomik `INCR` ile artırılır. |
| `rnd:v1:analyze:{sha256_payload}` | JSON (NER, özet, alan, 384-d vektör) | `3600s` (1 saat) | Korpustan bağımsız NLP çıkarım sonuçlarını saklar; aynı önerinin tekrar analizinde transformer maliyetini sıfırlar. |
| `rnd:v1:similarity:{corpus_ver}:{alpha}:{top_k}:{sha256_text}` | JSON (`similarity_report`) | `1800s` (30 dk) | Belirli korpus sürümü ve $\alpha$ parametresi için benzerlik sonucunu saklar. Korpus sürümü artınca eski anahtarlar doğal olarak geçersiz kalır ve TTL ile temizlenir. |

---

## 6. OpenAPI 3.1 / Swagger REST Sözleşmeleri

Tüm iş uç noktaları `/api/v1` öneki altında versiyonlanır. Otomatik etkileşimli dokümantasyon `/docs` (Swagger UI), `/redoc` (ReDoc) ve `/openapi.json` yollarından sunulur.

### 6.1. Uç Nokta Kataloğu

| Yöntem | Yol | Açıklama | Başarı Kodu |
| :---: | :--- | :--- | :---: |
| `POST` | `/api/v1/proposals/analyze` | Tam NLP analizi (spaCy NER/anahtar terim + DistilBART özet + DistilBERT alan) ve opsiyonel hibrit çakışma raporu | `200 OK` |
| `POST` | `/api/v1/proposals/similarity-check` | Yalnızca hibrit TF-IDF + Semantik kosinüs çakışma analizi ve risk seviyesi değerlendirmesi | `200 OK` |
| `POST` | `/api/v1/proposals/batch-index` | Geçmiş Ar-Ge projelerinin toplu vektörleştirilip PostgreSQL'e idempotent kaydedilmesi ve Redis korpus sürümünün artırılması | `201 Created` |
| `GET` | `/api/v1/proposals/{proposal_id}` | İndekslenmiş bir projenin kayıtlı NLP meta verilerinin getirilmesi | `200 OK` |
| `GET` | `/api/v1/health` | Liveness kontrolü (uygulama prosesinin ayakta olduğunu doğrular) | `200 OK` |
| `GET` | `/api/v1/ready` | Readiness kontrolü (PostgreSQL, Redis ve NLP `ModelRegistry` durumunu doğrular) | `200 OK` / `503` |

### 6.2. Örnek İstek ve Yanıt Şemaları

#### `POST /api/v1/proposals/analyze`
**İstek (`AnalyzeProposalRequest` — Pydantic v2 Strict):**
```json
{
  "title": "string (5..300 karakter, boş olamaz)",
  "abstract": "string (30..15000 karakter, boş olamaz)",
  "technical_body": "string | null (opsiyonel, max 50000 karakter)",
  "include_similarity": true,
  "top_k": 5,
  "alpha": 0.70
}
```

**Yanıt (`200 OK` — `AnalyzeProposalResponse`):**
```json
{
  "request_id": "uuid",
  "cache_hit": false,
  "processing_time_ms": 385,
  "nlp_analysis": {
    "summary": "string",
    "predicted_domain": "AI & Machine Learning",
    "domain_confidence": 0.91,
    "entities": [{ "text": "ARM", "label": "ORG" }],
    "keyphrases": ["federated learning", "edge gateway"]
  },
  "similarity_report": {
    "alpha_weight": 0.70,
    "highest_hybrid_score": 0.88,
    "risk_level": "HIGH_DUPLICATE",
    "matches": [
      {
        "proposal_id": "uuid",
        "external_code": "RND-2025-014",
        "title": "string",
        "semantic_score": 0.92,
        "tfidf_score": 0.79,
        "hybrid_score": 0.88
      }
    ]
  }
}
```

#### `POST /api/v1/proposals/similarity-check`
**İstek (`SimilarityCheckRequest`):**
```json
{
  "title": "string (5..300 karakter)",
  "abstract": "string (30..15000 karakter)",
  "top_k": 5,
  "alpha": 0.70
}
```
**Yanıt (`200 OK`):** `request_id`, `cache_hit`, `processing_time_ms`, `similarity_report`.

#### `POST /api/v1/proposals/batch-index`
**İstek (`BatchIndexRequest`):**
```json
{
  "proposals": [
    {
      "external_code": "RND-2025-014",
      "title": "string (5..300 karakter)",
      "abstract": "string (30..15000 karakter)",
      "technical_body": "string | null"
    }
  ]
}
```
> Kısıt: Tek istekte `1..100` arası proje kabul edilir.

**Yanıt (`201 Created`):**
```json
{
  "request_id": "uuid",
  "indexed_count": 10,
  "skipped_duplicates": 2,
  "corpus_version": 4,
  "proposal_ids": ["uuid-1", "uuid-2"]
}
```

### 6.3. RFC 9457 (`application/problem+json`) Hata Sözleşmesi

Tüm doğrulama (`422`), geçersiz istek (`400`), bulunamadı (`404`), servis hazır değil (`503`) ve beklenmeyen sunucu (`500`) hataları standart RFC 9457 formatında döndürülür:

```json
{
  "type": "https://rnd-proposal-analyzer.local/problems/validation-error",
  "title": "Request Validation Failed",
  "status": 422,
  "detail": "Input payload failed strict schema validation.",
  "instance": "/api/v1/proposals/analyze",
  "trace_id": "7f3a1c2e-9b44-4d1a-8e6b-12a34f56c789",
  "errors": [
    {
      "field": "abstract",
      "message": "String should have at least 30 characters"
    }
  ]
}
```

| HTTP Kodu | `type` URN / URI Son Eki | Tetiklenme Koşulu |
| :---: | :--- | :--- |
| `400` | `malformed-request` | Bozuk JSON sözdizimi veya desteklenmeyen karakter kodlaması |
| `404` | `proposal-not-found` | İstenen `proposal_id` veritabanında mevcut değil |
| `422` | `validation-error` | Boş metin, kısa özet (< 30 karakter), aralık dışı `alpha` (`[0, 1]`) veya `top_k` (`[1, 50]`), bilinmeyen alan (`extra="forbid"`) |
| `503` | `service-unavailable` | PostgreSQL, Redis veya NLP model kayıt defteri hazır değil |
| `500` | `internal-server-error` | Beklenmeyen sunucu hatası (stack trace gizlenir, `trace_id` ile loglanır) |

---

## 7. Güvenlik, Performans ve Dağıtım Notları

- **Multi-Stage Docker İmajı:** İlk aşamada (`builder`) Python paketleri, `spaCy` (`en_core_web_sm`) ve `Hugging Face` model ağırlıkları (`HF_HOME=/app/.cache/huggingface`) indirilir; üretim aşaması (`runtime`) non-root (`appuser`) kullanıcı ile çalışır ve dış internete erişim gerektirmeden soğuk başlatma yapar.
- **Hedef Gecikme Bütçeleri (CPU Ortamı):**
  - Redis önbellek isabetli istek (`cache_hit = true`): **< 50 ms** (p95).
  - Soğuk benzerlik sorgusu (`/similarity-check`, 100 projelik korpus): **< 600 ms** (p95).
  - Tam soğuk NLP analizi (`/analyze`, DistilBART + DistilBERT + Embedding + Similarity): **< 3.500 ms** (p95, CPU).
- **Kaynak Sınırları:** Tekil konteyner için önerilen bellek limiti `4 GiB` (Transformer ağırlıkları + spaCy + Scikit-learn çalışma belleği dahil).
