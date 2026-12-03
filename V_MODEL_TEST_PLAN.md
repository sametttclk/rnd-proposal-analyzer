# `rnd-proposal-analyzer` — V-Model Doğrulama ve Test Planı

> **Sürüm:** 1.0 (Faz 0 — Kodlama Öncesi Doğrulama Spesifikasyonu)  
> **İlgili Dokümanlar:** [PROJECT.md](./PROJECT.md) · [README.md](./README.md) · [ARCHITECTURE.md](./ARCHITECTURE.md)

---

## 1. V-Model Doğrulama Yaklaşımı

Bu doküman, `rnd-proposal-analyzer` servisinin her sistem gereksinimini (`SYS-REQ`), kullanım senaryosunu (`UC`) ve çalıştırılabilir test vakasını (`TC`) **V-Model** yaşam döngüsü boyunca çift yönlü izlenebilirlik (RTM) ile eşleştirir.

```mermaid
flowchart TB
    subgraph Left["Tanımlama ve Tasarım (Sol Kol)"]
        REQ["Sistem Gereksinimleri<br/>(SYS-REQ-01..10)"]
        ARCH["Mimari & NLP Pipeline Tasarımı<br/>(ARCHITECTURE.md)"]
        MOD["Bileşen & Alan Tasarımı<br/>(domain/, services/nlp/, api/)"]
    end

    subgraph Bottom["Uygulama (Faz 1 – Faz 4)"]
        CODE["FastAPI + spaCy + HF + Scikit-learn<br/>+ PostgreSQL/pgvector + Redis"]
    end

    subgraph Right["Doğrulama ve Geçerleme (Sağ Kol)"]
        UNIT["Birim & Bileşen Testleri<br/>(pytest — TC-05..09)"]
        INTEG["Entegrasyon & Sözleşme Testleri<br/>(Testcontainers + httpx — TC-03, TC-04, TC-10..12)"]
        ACCEPT["Sistem & Kabul Doğrulaması<br/>(Çakışma Doğruluğu & Benchmark — TC-01, TC-02, TC-04)"]
    end

    REQ --> ARCH --> MOD --> CODE
    CODE --> UNIT --> INTEG --> ACCEPT
    REQ -. "Kabul Doğrulaması" .- ACCEPT
    ARCH -. "Entegrasyon Doğrulaması" .- INTEG
    MOD -. "Birim Doğrulaması" .- UNIT
```

### Kalite Kapısı Kriterleri
- **Test Çerçevesi:** `pytest`, `pytest-asyncio`, `httpx` (`ASGITransport`), `Testcontainers` (`postgres:16` + `pgvector`, `redis:7`).
- **Minimum Kod Kapsamı:** Toplam satır kapsamı **>= %80** (`pytest --cov=src/rnd_analyzer --cov-fail-under=80`).
- **Sıfır Mock Kuralı (Altyapı Testleri):** PostgreSQL vektör/denetim sorguları ve Redis önbellek testleri mutlaka gerçek Testcontainers örnekleri üzerinde yürütülür.

---

## 2. Sistem Gereksinimleri (`SYS-REQ-01..10`)

| ID | Kategori | Gereksinim Tanımı | Ölçülebilir Kabul Kriteri |
| :--- | :--- | :--- | :--- |
| **SYS-REQ-01** | Fonksiyonel (Ön İşleme & NER) | Sistem, gelen Ar-Ge proje metnini `spaCy` ile temizlemeli, lemmatize etmeli, stop-word'lerden arındırmalı ve adlandırılmış varlıklar (NER) ile teknik anahtar terimleri çıkarmalıdır. | Her geçerli metinde stop-word'lerin temizlenmiş olması, `entities` ve `keyphrases` alanlarının deterministik biçimde döndürülmesi. |
| **SYS-REQ-02** | Fonksiyonel (Özetleme) | Sistem, `Hugging Face DistilBART` modeliyle teknik proje özetinden özlü bir yönetici özeti üretmelidir. | Üretilen `summary` alanının boş olmaması, girdi metninden anlamlı ölçüde kısa olması (`<= 110` token) ve tekrarlı bozukluk içermemesi. |
| **SYS-REQ-03** | Fonksiyonel (Sınıflandırma) | Sistem, `Hugging Face DistilBERT` modeliyle öneriyi 8 sınıflı standart Ar-Ge teknoloji taksonomisine atamalı ve güven skoru döndürmelidir. | `predicted_domain` değerinin tanımlı taksonomiden gelmesi ve `0.0 <= domain_confidence <= 1.0` olması. |
| **SYS-REQ-04** | Fonksiyonel (Hibrit Benzerlik) | Sistem, `all-MiniLM-L6-v2` (384-d) semantik vektörü ile `Scikit-learn` TF-IDF kosinüs benzerliğini $S_{\text{hybrid}} = \alpha \cdot S_{\text{semantic}} + (1 - \alpha) \cdot S_{\text{tfidf}}$ formülüyle birleştirmelidir. | Birebir/paraphrase projede $S_{\text{hybrid}} > 0.85$; tamamen ilgisiz alanda $S_{\text{hybrid}} < 0.25$ elde edilmesi; $\alpha$ değişimine doğru duyarlılık. |
| **SYS-REQ-05** | Fonksiyonel (Risk Sınıflandırması) | Sistem, en yüksek hibrit skora göre deterministik olarak `LOW` ($< 0.40$), `MODERATE` ($0.40\text{–}0.70$) veya `HIGH_DUPLICATE` ($> 0.70$) risk seviyesi atamalıdır. | Sınır değerlerinde (`0.399`, `0.400`, `0.700`, `0.701`) sıfır sapma ile beklenen `RiskLevel` çıktısının üretilmesi. |
| **SYS-REQ-06** | Fonksiyonel (Toplu İndeksleme & Kalıcılık) | Sistem, geçmiş Ar-Ge projelerini `/api/v1/proposals/batch-index` üzerinden PostgreSQL 16 + `pgvector` tablolarına (`rnd_proposals`, `proposal_embeddings`) idempotent biçimde kaydetmelidir. | Aynı `content_hash` ile tekrar gönderilen projenin mükerrer satır oluşturmaması (`skipped_duplicates >= 1`) ve `GET /api/v1/proposals/{id}` ile geri okunabilmesi. |
| **SYS-REQ-07** | Performans (Redis Önbellek) | Sistem, tekrarlayan analiz ve benzerlik sorgularını Redis 7 önbelleğinden servis etmeli ve yeni proje indekslendiğinde `rnd:v1:corpus:version` artışı ile eski benzerlik kayıtlarını geçersiz kılmalıdır. | Aynı isteğin ikinci çağrısında `cache_hit == true`, gecikmenin soğuk çağrıya kıyasla en az **5x daha düşük** (ve `< 50 ms`) olması; batch-index sonrası `cache_hit == false` olması. |
| **SYS-REQ-08** | Güvenilirlik (RFC 9457 & Strict Validation) | Sistem, Pydantic v2 `strict` kurallarına aykırı (boş, çok kısa, bilinmeyen alanlı veya bozuk JSON) tüm istekleri RFC 9457 (`application/problem+json`) formatında reddetmelidir. | HTTP `400`/`422`, `Content-Type: application/problem+json` ve `type`, `title`, `status`, `detail`, `instance`, `trace_id` alanlarının eksiksiz bulunması. |
| **SYS-REQ-09** | Denetlenebilirlik & Model Yönetimi | Sistem, her benzerlik sorgusunu `similarity_audits` tablosuna kaydetmeli ve NLP modellerini `registry.py` üzerinden lazy/singleton olarak yalnızca bir kez yüklemelidir. | Her sorgudan sonra `similarity_audits` tablosunda yeni satır oluşması; ardışık çağrılarda model yükleme sayacının `1` kalması. |
| **SYS-REQ-10** | Gözlemlenebilirlik & Sağlık Kontrolleri | Sistem, OpenAPI/Swagger (`/docs`) arayüzünü, `/api/v1/health` (liveness) ve `/api/v1/ready` (DB + Redis + modeller readiness) uç noktalarını sunmalıdır. | Sağlıklı ortamda `200 OK`; PostgreSQL veya Redis erişilemez olduğunda `/api/v1/ready` uç noktasının RFC 9457 formatında `503 Service Unavailable` dönmesi. |

---

## 3. Gereksinim İzlenebilirlik Matrisi (RTM)

| Gereksinim ID | İlgili Mimari Bileşen (`ARCHITECTURE.md`) | Kullanım Senaryosu (UC) | Test Senaryoları (TC) | Hedef Faz |
| :--- | :--- | :--- | :--- | :---: |
| **SYS-REQ-01** | `services/nlp/preprocessor.py` (`spaCy`) | `UC-01` | `TC-05` | Faz 2 |
| **SYS-REQ-02** | `services/nlp/summarizer.py` (`DistilBART`) | `UC-01` | `TC-06` | Faz 2 |
| **SYS-REQ-03** | `services/nlp/classifier.py` (`DistilBERT`) | `UC-01` | `TC-07` | Faz 2 |
| **SYS-REQ-04** | `services/nlp/embedder.py`, `similarity.py` | `UC-01`, `UC-02` | `TC-01`, `TC-02`, `TC-09` | Faz 3 |
| **SYS-REQ-05** | `domain/policies.py` | `UC-01`, `UC-02` | `TC-01`, `TC-02`, `TC-08` | Faz 3 |
| **SYS-REQ-06** | `api/v1/proposals.py`, `infrastructure/db/` | `UC-03` | `TC-10`, `TC-11` | Faz 1, 4, 5 |
| **SYS-REQ-07** | `infrastructure/cache/redis_client.py` | `UC-01`, `UC-02`, `UC-03` | `TC-04`, `TC-10` | Faz 3, 5 |
| **SYS-REQ-08** | `api/v1/schemas.py`, `api/errors.py` | `UC-01`, `UC-02`, `UC-03` | `TC-03` | Faz 4 |
| **SYS-REQ-09** | `services/nlp/registry.py`, `similarity_audits` | `UC-01`, `UC-02` | `TC-06`, `TC-11` | Faz 2, 5 |
| **SYS-REQ-10** | `api/v1/health.py`, OpenAPI `/docs` | `UC-04` | `TC-12` | Faz 1, 4, 5 |

---

## 4. Kullanım Senaryoları (`UC-01..04`)

### `UC-01`: Yeni Ar-Ge Proje Önerisinin Tam NLP ve Çakışma Analizi
- **Aktör:** Ar-Ge Değerlendirici / Kurumsal Proje Portalı
- **Ön Koşullar:** Servis hazır (`/api/v1/ready == 200`), PostgreSQL'de geçmiş Ar-Ge projeleri indekslenmiş.
- **Ana Akış:**
  1. Aktör, proje başlığı ve özetini `POST /api/v1/proposals/analyze` uç noktasına gönderir.
  2. API katmanı Pydantic v2 `strict` doğrulamayı uygular ve Redis önbelleğini sorgular.
  3. Önbellek ıskalanırsa (`cache_hit: false`) `spaCy` ön işleme/NER, `DistilBART` özetleme, `DistilBERT` teknoloji sınıflandırması ve `all-MiniLM-L6-v2` + `Scikit-learn` TF-IDF hibrit benzerlik hesabı yürütülür.
  4. Sonuç Redis'e yazılır, denetim kaydı `similarity_audits` tablosuna eklenir ve `200 OK` ile istemciye döndürülür.
- **Alternatif / Hata Akışları:**
  - *A1 (Önbellek İsabeti):* Redis'te geçerli anahtar varsa NLP çıkarımı atlanır ve `cache_hit: true` ile yanıt < 50 ms içinde döner.
  - *E1 (Geçersiz Girdi):* Eksik/kısa özet veya bilinmeyen alan varsa RFC 9457 `422 Unprocessable Entity` döndürülür.
- **Son Koşullar:** Değerlendirici yönetici özetini, teknoloji alanını, NER/anahtar terimleri ve çakışma risk seviyesini alır.

### `UC-02`: Hızlı Mükerrerlik ve Benzerlik Taraması
- **Aktör:** Kurumsal Proje Portalı (Başvuru Öncesi Ön Kontrol)
- **Ön Koşullar:** İndekslenmiş geçmiş proje korpusu mevcut.
- **Ana Akış:**
  1. Portal, özetleme maliyeti olmadan yalnızca çakışma skorunu almak için `POST /api/v1/proposals/similarity-check` çağrısı yapar (opsiyonel `alpha` ve `top_k` ile).
  2. Sistem hibrit skoru ve en yakın `top_k` projeyi hesaplar, risk seviyesini (`LOW` / `MODERATE` / `HIGH_DUPLICATE`) belirler ve `similarity_audits` kaydını oluşturur.
- **Son Koşullar:** Başvuru portalı yüksek riskli (`HIGH_DUPLICATE`) başvuruları hakem uyarısı ile işaretler.

### `UC-03`: Geçmiş Ar-Ge Projelerinin Toplu İndekslenmesi
- **Aktör:** Sistem Yöneticisi / Veri Entegrasyon Servisi
- **Ön Koşullar:** PostgreSQL ve Redis erişilebilir.
- **Ana Akış:**
  1. Aktör, 1–100 arası geçmiş proje içeren JSON listesini `POST /api/v1/proposals/batch-index` uç noktasına gönderir.
  2. Sistem her proje için `content_hash` kontrolü yapar; mevcut kayıtları atlar (`skipped_duplicates`), yeni kayıtlar için NLP çıkarımı ve 384-d embedding üretip `rnd_proposals` ve `proposal_embeddings` tablolarına kaydeder.
  3. Yeni kayıt eklendiyse Redis'te `rnd:v1:corpus:version` atomik olarak artırılır (`INCR`).
- **Son Koşullar:** Yeni projeler anında benzerlik aramalarına dahil edilir ve eski benzerlik önbellekleri geçersiz kılınır.

### `UC-04`: Servis Sağlığı ve Hazırlık Denetimi
- **Aktör:** Docker Healthcheck / Kubernetes Probe / DevOps Mühendisi
- **Ana Akış:**
  1. Orkestratör `GET /api/v1/health` (liveness) ve `GET /api/v1/ready` (readiness) çağrılarını yapar.
  2. `/ready` uç noktası PostgreSQL `SELECT 1`, Redis `PING` ve `ModelRegistry` durumunu doğrular.
- **Hata Akışı:** Bağımlılıklardan biri erişilemezse RFC 9457 `503 Service Unavailable` döndürülür.

---

## 5. Çalıştırılabilir Test Senaryoları (`TC-01..12`)

| Test ID | Test Başlığı | Katman & Araç | Ön Koşul / Kurulum | Girdi / Eylem | Beklenen Sonuç ve Doğrulamalar (Assertions) | İlgili REQ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | **Birebir & Paraphrase Proje Çakışma Tespiti (`> 0.85`)** | Sistem / Entegrasyon (`pytest` + `httpx` + `Testcontainers`) | Arşivde `"Edge-Based Federated Predictive Maintenance for CNC Machinery"` projesi indekslenmiş. | (a) Birebir aynı özetle ve (b) eşanlamlı kelimelerle yeniden yazılmış (paraphrase) özetle `POST /api/v1/proposals/similarity-check` (`alpha=0.70`) çağrılır. | HTTP `200 OK`; her iki durumda `highest_hybrid_score > 0.85`, `risk_level == "HIGH_DUPLICATE"`, ilk eşleşmenin `external_code` alanı arşivdeki projeyle aynıdır. | `SYS-REQ-04`, `SYS-REQ-05` |
| **TC-02** | **Tamamen Farklı Alanda Düşük Çakışma Doğrulaması (`< 0.25`)** | Sistem / Entegrasyon (`pytest` + `httpx` + `Testcontainers`) | Arşivde yalnızca CNC/Edge AI ve Siber Güvenlik projeleri indekslenmiş. | Biyoteknoloji / mRNA enzim stabilitesi üzerine tamamen ilgisiz bir proje özetiyle `POST /api/v1/proposals/similarity-check` çağrılır. | HTTP `200 OK`; `highest_hybrid_score < 0.25`, `risk_level == "LOW"`, tüm adayların `hybrid_score < 0.25`. | `SYS-REQ-04`, `SYS-REQ-05` |
| **TC-03** | **Boş, Kısa ve Bozuk Girdi RFC 9457 Reddi** | API Sözleşme (`pytest` + `httpx`) | Uygulama ayakta. | `POST /api/v1/proposals/analyze` uç noktasına sırayla: (a) boş `abstract: "   "`, (b) 10 karakterlik kısa `abstract`, (c) bilinmeyen ek alan `{"foo": "bar"}`, (d) sözdizimi bozuk ham JSON gönderilir. | (a,b,c) için HTTP `422`, (d) için HTTP `400`; tüm yanıtlarda `Content-Type` başlığı `application/problem+json` içerir; `type`, `title`, `status`, `detail`, `instance`, `trace_id` alanları dolu ve ham traceback yoktur. | `SYS-REQ-08` |
| **TC-04** | **Redis Önbellek İsabeti ve Hızlanma Testi** | Entegrasyon / Benchmark (`pytest` + `Testcontainers` Redis) | Redis önbelleği temiz; arşiv indekslenmiş. | Aynı geçerli payload ile `POST /api/v1/proposals/analyze` art arda 2 kez çağrılır ve yanıt süreleri ölçülür (`t1`, `t2`). | 1. çağrıda `cache_hit == false`; 2. çağrıda `cache_hit == true`, yanıt gövdesi (`nlp_analysis` & `similarity_report`) birebir aynı, `t2 < 50 ms` ve `t1 / t2 >= 5.0`. | `SYS-REQ-07` |
| **TC-05** | **spaCy Ön İşleme, Lemmatizasyon, NER ve Anahtar Terim Çıkarımı** | Birim (`pytest`) | `spaCy` `en_core_web_sm` yüklü. | Teknik kısaltmalar, kurum adları (`NVIDIA`, `CERN`) ve stop-word'ler içeren İngilizce proje özeti `Preprocessor.process()` metoduna verilir. | Lemmatize token listesinde stop-word (`the`, `is`, `of`) bulunmaz; `entities` içinde en az 1 `ORG` varlığı çıkarılır; `keyphrases` boş değildir. | `SYS-REQ-01` |
| **TC-06** | **DistilBART Özetleme ve Singleton Model Yükleme Doğrulaması** | Bileşen (`pytest`) | `ModelRegistry` sıfırlanmış. | 180 kelimelik teknik Ar-Ge özeti `Summarizer.summarize()` ile 3 kez işlenir. | Üretilen `summary` boş değildir, kelime sayısı girdiden küçüktür (`<= 110` token) ve `ModelRegistry.load_count("summarizer") == 1` olarak kalır. | `SYS-REQ-02`, `SYS-REQ-09` |
| **TC-07** | **DistilBERT Teknoloji Alanı Sınıflandırması** | Bileşen (`pytest`) | `Classifier` yüklü. | Açıkça kriptografi/sıfır-bilgi ispatı (Zero-Knowledge Proofs) anlatan özet `Classifier.classify()` metoduna verilir. | `predicted_domain == "Cybersecurity & Cryptography"` ve `0.50 <= domain_confidence <= 1.0`. | `SYS-REQ-03` |
| **TC-08** | **Deterministik Risk Eşiği Sınır Değer Testi** | Birim (`pytest` parametrize) | Yok (saf `domain/policies.py`). | `evaluate_risk_level(score)` fonksiyonu `0.000`, `0.3999`, `0.4000`, `0.7000`, `0.7001`, `1.000` değerleriyle çağrılır. | `0.000` & `0.3999 -> LOW`; `0.4000` & `0.7000 -> MODERATE`; `0.7001` & `1.000 -> HIGH_DUPLICATE`; aralık dışı (`-0.1`, `1.1`) değerler `ValueError` fırlatır. | `SYS-REQ-05` |
| **TC-09** | **Hibrit Ağırlık ($\alpha$) Duyarlılık Doğrulaması** | Birim (`pytest`) | Sabit örnek çift: $S_{\text{semantic}} = 0.90$, $S_{\text{tfidf}} = 0.20$. | `compute_hybrid_score(0.90, 0.20, alpha)` fonksiyonu $\alpha \in \{0.0, 0.5, 0.7, 1.0\}$ ile çalıştırılır. | Sırasıyla `0.2000`, `0.5500`, `0.6900`, `0.9000` değerleri deterministik olarak elde edilir. | `SYS-REQ-04` |
| **TC-10** | **Toplu İndeksleme Idempotency ve Redis Önbellek Geçersiz Kılma** | Entegrasyon (`pytest` + `Testcontainers`) | PostgreSQL + Redis canlı; bir benzerlik sorgusu önbelleğe alınmış (`corpus_version = 1`). | (1) Yeni bir proje `POST /api/v1/proposals/batch-index` ile gönderilir. (2) Aynı proje ikinci kez gönderilir. (3) Önceki benzerlik sorgusu tekrarlanır. | (1) `201 Created`, `indexed_count == 1`, `corpus_version == 2`. (2) `indexed_count == 0`, `skipped_duplicates == 1`, `corpus_version == 2`. (3) Benzerlik sorgusu yeni korpus sürümü nedeniyle `cache_hit == false` döner. | `SYS-REQ-06`, `SYS-REQ-07` |
| **TC-11** | **Testcontainers Uçtan Uca Kalıcılık ve Denetim (Audit) Doğrulaması** | Entegrasyon (`pytest` + `Testcontainers` PostgreSQL `pgvector` + Redis) | Boş geçici PostgreSQL 16 + `pgvector` ve Redis 7 konteynerleri Alembic ile migrate edilmiş. | `batch-index` -> `GET /api/v1/proposals/{id}` -> `POST /api/v1/proposals/analyze` akışı çalıştırılır; ardından doğrudan veritabanından `similarity_audits` ve `proposal_embeddings` sorgulanır. | `GET` `200 OK` döner; `proposal_embeddings.dense_vector` boyutu `384`tür; `similarity_audits` tablosunda doğru `query_hash`, `hybrid_score`, `risk_level` ve `top_matched_proposal_id` ile 1 kayıt oluşmuştur. | `SYS-REQ-06`, `SYS-REQ-09` |
| **TC-12** | **Health/Readiness Probları ve Bozulmuş Bağımlılık Yönetimi** | Entegrasyon (`pytest` + `httpx` + `Testcontainers`) | Uygulama sağlıklı PostgreSQL ve Redis'e bağlı. | (a) Sağlıklı durumda `/api/v1/health`, `/api/v1/ready` ve `/openapi.json` çağrılır. (b) Redis bağlantısı kesilerek `/api/v1/ready` tekrar çağrılır. | (a) Tüm uç noktalar `200 OK` döner. (b) `/api/v1/health` `200 OK` kalırken `/api/v1/ready` RFC 9457 formatında `503 Service Unavailable` döner. | `SYS-REQ-10` |

---

## 6. Test Yürütme Komutları (Hedef Faz 5 Standardı)

```bash
# Tüm birim ve entegrasyon testlerini kapsam raporuyla çalıştır (>= %80 zorunlu)
pytest --cov=src/rnd_analyzer --cov-report=term-missing --cov-fail-under=80

# Yalnızca hızlı birim testleri (Docker gerektirmez)
pytest tests/unit -v

# Testcontainers tabanlı uçtan uca entegrasyon testleri
pytest tests/integration -v

# Önbellek hızlanma ve gecikme benchmark testleri
pytest tests/benchmark -v
```
