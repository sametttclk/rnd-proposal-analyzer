# `rnd-proposal-analyzer` — Proje Anayasası ve Uygulama Yol Haritası

> **Durum:** Faz 0 (Kodlama Öncesi Spesifikasyon ve Mimari Tasarım)  
> **Depo:** `https://github.com/sametttclk/rnd-proposal-analyzer.git`  
> **İlgili Dokümanlar:** [README.md](./README.md) · [ARCHITECTURE.md](./ARCHITECTURE.md) · [V_MODEL_TEST_PLAN.md](./V_MODEL_TEST_PLAN.md)

---

## 1. Proje Amacı ve Kapsamı

`rnd-proposal-analyzer`, Ar-Ge proje önerilerinin özetlerini ve teknik dokümanlarını girdi olarak alan; Doğal Dil İşleme (NLP) ve hibrit benzerlik skorlaması yoluyla otomatik özetleme, teknoloji alanı sınıflandırması ve geçmiş projelerle mükerrerlik/çakışma analizi gerçekleştiren Dockerize bir **NLP Karar Destek Mikroservisi**dir.

### 1.1. Kapsam İçi (In-Scope)
- **Metin Ön İşleme ve Varlık Çıkarımı (NER):** `spaCy` (`en_core_web_sm` ve çok dilli genişletilebilir boru hattı) ile metin temizleme, tokenizasyon, lemmatizasyon, stop-word filtreleme, adlandırılmış varlık (NER) ve teknik anahtar terim çıkarımı.
- **Otomatik Özetleme ve Teknoloji Alanı Sınıflandırması:** `Hugging Face Transformers` ekosistemi üzerinden `DistilBART` ile yönetici özeti üretimi ve `DistilBERT` (zero-shot / fine-tuned) ile Ar-Ge teknoloji alanı sınıflandırması.
- **Hibrit Çakışma ve Benzerlik Motoru:** `all-MiniLM-L6-v2` yoğun anlamsal vektörleri (384 boyutlu dense embedding) ile `Scikit-learn` `TfidfVectorizer` leksikal vektörlerini birleştiren, `cosine_similarity` tabanlı hibrit skorlama ve deterministik çakışma risk sınıflandırması (`LOW`, `MODERATE`, `HIGH_DUPLICATE`).
- **Veri Kalıcılığı ve Önbellekleme:** PostgreSQL 16 (`pgvector` + `JSONB`) üzerinde geçmiş Ar-Ge proje arşivi, vektör indeksleri ve denetim kayıtları (`similarity_audits`); Redis 7 üzerinde deterministik anahtar tasarımı ile çıkarım ve benzerlik sorgu önbelleklemesi.
- **Standartlaştırılmış API ve Gözlemlenebilirlik:** FastAPI + Pydantic v2 (strict validation), otomatik OpenAPI 3.1 / Swagger UI, RFC 9457 (`application/problem+json`) hata sözleşmesi, yapısal JSON loglama ve sağlık kontrol uç noktaları (`/api/v1/health`, `/api/v1/ready`).
- **Konteynerizasyon ve Otomatik Doğrulama:** Model ağırlıklarının imaj katmanında ön-önbelleklendiği multi-stage Docker yapısı, Docker Compose orkestrasyonu, `pytest` + `pytest-asyncio` + `httpx` + `Testcontainers` test paketi ve GitHub Actions CI hattı.

### 1.2. Kapsam Dışı (Out-of-Scope)
- Kullanıcı kimlik doğrulama/yetkilendirme (OAuth2/OIDC/RBAC) veya çok kiracılı (multi-tenant) yönetim arayüzü (gerekirse API Gateway arkasında konumlandırılır).
- PDF/DOCX dosyalarından optik karakter tanıma (OCR) yapılması (sistem doğrudan UTF-8 düz metin / JSON payload kabul eder).
- Dağıtık GPU kümesi üzerinde büyük dil modeli (LLM) eğitimi veya fine-tuning orkestrasyonu (çıkarım CPU/tekil konteyner bütçesine optimize edilmiştir).
- Ön yüz (React/Next.js) dashboard geliştirilmesi (etkileşim arayüzü Swagger UI / ReDoc ve Postman koleksiyonudur).

---

## 2. Zorunlu Teknoloji Yığını

| Katman | Teknoloji / Kütüphane | Rol ve Standart |
| :--- | :--- | :--- |
| **Dil & Çalışma Zamanı** | Python 3.11+ | Tip güvenliği (`mypy`/`ruff`), asenkron I/O |
| **API & Sunucu** | FastAPI, Pydantic v2 (`strict`), Uvicorn / Gunicorn | OpenAPI 3.1, yüksek eşzamanlı asenkron REST API |
| **Ön İşleme & NER** | `spaCy` (`en_core_web_sm`) | Tokenizasyon, lemmatizasyon, NER, anahtar terim çıkarımı |
| **Transformers & Embedding** | `Hugging Face Transformers` (`DistilBART`, `DistilBERT`, `all-MiniLM-L6-v2`) | Özetleme, teknoloji sınıflandırma, 384-d semantik vektör |
| **Benzerlik Motoru** | `Scikit-learn` (`TfidfVectorizer`, `cosine_similarity`) | Hibrit leksikal + semantik kosinüs benzerlik hesabı |
| **Veritabanı** | PostgreSQL 16 + `pgvector`, SQLAlchemy 2.0 (async), Alembic | Proje arşivi, vektör/JSONB depolama, şema göçleri |
| **Önbellek** | Redis 7 (`redis.asyncio`) | NLP çıkarım ve benzerlik sonucu önbellekleme |
| **Konteyner & Test** | Docker, Docker Compose, `pytest`, `pytest-asyncio`, `httpx`, `Testcontainers` | Tekrarlanabilir dağıtım ve gerçek bağımlılıklarla entegrasyon testi |
| **Hata Standardı** | RFC 9457 (`application/problem+json`) | Makine tarafından okunabilir, tutarlı API hata yanıtları |

---

## 3. Monorepo Dizin Yapısı

Faz 1 itibarıyla tüm uygulama kodu aşağıdaki katmanlı dizin yapısına harfiyen uygun olarak konumlandırılacaktır:

```text
rnd-proposal-analyzer/
├── PROJECT.md                              # Proje anayasası, kurallar ve yol haritası
├── README.md                               # İngilizce portfolyo vitrini ve hızlı başlangıç
├── ARCHITECTURE.md                         # C4 diyagramları, NLP pipeline, DB/Redis ve REST kontratları
├── V_MODEL_TEST_PLAN.md                    # SYS-REQ, RTM, UC ve çalıştırılabilir TC senaryoları
├── pyproject.toml                          # Bağımlılıklar, ruff/mypy/pytest konfigürasyonu
├── Dockerfile                              # Model ön-indirmeli multi-stage üretim imajı
├── docker-compose.yml                      # api + postgres (pgvector) + redis orkestrasyonu
├── .env.example                            # Ortam değişkeni şablonu
├── .github/
│   └── workflows/
│       └── ci.yml                          # Lint, tip kontrolü, unit + Testcontainers CI hattı
├── alembic/
│   ├── env.py                              # Async Alembic yapılandırması
│   └── versions/                           # Versiyonlu SQL şema göç dosyaları
├── data/
│   └── seed_proposals.json                 # Örnek Ar-Ge projeleri başlangıç veri seti
├── docs/
│   └── postman/
│       └── rnd-proposal-analyzer.postman_collection.json
├── src/
│   └── rnd_analyzer/
│       ├── __init__.py
│       ├── main.py                         # FastAPI lifespan, middleware ve router kaydı
│       ├── config.py                       # Pydantic BaseSettings yapılandırması
│       ├── api/                            # Sunum (HTTP/REST) katmanı
│       │   ├── __init__.py
│       │   ├── dependencies.py             # FastAPI Depends bağımlılık enjeksiyonu
│       │   ├── errors.py                   # RFC 9457 (application/problem+json) istisna işleyicileri
│       │   └── v1/
│       │       ├── __init__.py
│       │       ├── router.py               # /api/v1 üst yönlendiricisi
│       │       ├── proposals.py            # /analyze, /similarity-check, /batch-index, /{id}
│       │       ├── health.py               # /health, /ready
│       │       └── schemas.py              # Pydantic v2 strict Request/Response DTO'ları
│       ├── domain/                         # Saf iş kuralları ve alan modelleri (framework-bağımsız)
│       │   ├── __init__.py
│       │   ├── models.py                   # Proposal, AnalysisResult, SimilarityMatch, RiskLevel
│       │   ├── policies.py                 # Hibrit skor formülü ve deterministik risk eşikleri
│       │   └── exceptions.py               # Alan katmanı özel hata hiyerarşisi
│       ├── services/                       # Uygulama servisleri ve NLP boru hattı
│       │   ├── __init__.py
│       │   ├── proposal_service.py         # Analiz, benzerlik ve toplu indeksleme orkestratörü
│       │   └── nlp/
│       │       ├── __init__.py
│       │       ├── registry.py             # Lazy/singleton NLP model yöneticisi
│       │       ├── preprocessor.py         # spaCy temizleme, lemmatizasyon, NER, anahtar terim
│       │       ├── summarizer.py           # Hugging Face DistilBART özetleyici
│       │       ├── classifier.py           # Hugging Face DistilBERT teknoloji sınıflandırıcı
│       │       ├── embedder.py             # all-MiniLM-L6-v2 384-d yoğun vektör çıkarıcı
│       │       └── similarity.py           # Scikit-learn TF-IDF + Semantik hibrit benzerlik motoru
│       └── infrastructure/                 # Dış sistem bağdaştırıcıları (PostgreSQL, Redis)
│           ├── __init__.py
│           ├── db/
│           │   ├── __init__.py
│           │   ├── session.py              # Async SQLAlchemy 2.0 engine ve oturum fabrikası
│           │   ├── orm.py                  # rnd_proposals, proposal_embeddings, similarity_audits
│           │   └── repository.py           # Veri erişim deposu (Repository pattern)
│           └── cache/
│               ├── __init__.py
│               └── redis_client.py         # Redis 7 asenkron önbellek ve corpus version yönetimi
└── tests/
    ├── conftest.py                         # Testcontainers (PostgreSQL 16 + Redis 7) ve httpx fixture'ları
    ├── unit/                               # Saf domain ve NLP birim testleri
    ├── integration/                        # Uçtan uca FastAPI + DB + Redis testleri
    └── benchmark/                          # Gecikme ve önbellek hızlanma karşılaştırma testleri
```

---

## 4. AI Agent Mühendislik Kuralları (10 Altın Kural)

Bu repoda çalışacak tüm geliştiriciler ve otonom AI ajanları aşağıdaki 10 kurala istisnasız uymak zorundadır:

1. **Katı Katmanlı Mimari Ayrımı:** Bağımlılık yönü tek yönlüdür: `api/` -> `services/` -> `domain/` <- `infrastructure/`. `domain/` katmanı asla FastAPI, SQLAlchemy, Redis veya Hugging Face kütüphanelerini doğrudan import edemez.
2. **Model Ağırlıklarının Lazy/Singleton Yüklenmesi:** `spaCy`, `DistilBART`, `DistilBERT` ve `all-MiniLM-L6-v2` modelleri istek başına yüklenemez. Tüm modeller `services/nlp/registry.py` üzerinden thread-safe singleton olarak FastAPI `lifespan` aşamasında veya ilk çağrıda (lazy) belleğe alınır ve CPU-yoğun çıkarımlar `asyncio.to_thread` ile event loop bloke edilmeden yürütülür.
3. **Pydantic v2 Strict Doğrulama:** Tüm API giriş/çıkış şemaları `ConfigDict(extra="forbid", str_strip_whitespace=True)` ile tanımlanır; boş, yalnızca boşluk içeren, asgari karakter eşiğinin altında kalan veya azami uzunluğu aşan metinler katman girişinde reddedilir.
4. **Deterministik Benzerlik Formülü ve Eşik Politikası:** Hibrit benzerlik skoru $S_{\text{hybrid}} = \alpha \cdot S_{\text{semantic}} + (1 - \alpha) \cdot S_{\text{tfidf}}$ olarak hesaplanır (varsayılan $\alpha = 0.70$). Risk sınıflandırması sabittir: `LOW` ($< 0.40$), `MODERATE` ($0.40 \le S \le 0.70$), `HIGH_DUPLICATE` ($> 0.70$). Kod içinde gizli/sihirli eşik sayısı kullanılamaz; tüm eşikler `domain/policies.py` merkezinden yönetilir.
5. **RFC 9457 Hata Sözleşmesi Zorunluluğu:** Tüm `4xx` ve `5xx` HTTP yanıtları `Content-Type: application/problem+json` başlığı ve `type`, `title`, `status`, `detail`, `instance`, `trace_id` alanlarıyla döner. Ham Python stack trace'leri hiçbir ortamda istemciye sızdırılmaz.
6. **Güvenli Önbellek Geçersiz Kılma (Cache Invalidation):** Redis önbellek anahtarları normalize edilmiş içeriğin SHA-256 özeti ve `rnd:v1:corpus:version` sayacı ile üretilir. Redis üzerinde asla `KEYS *` veya `FLUSHALL` çalıştırılamaz; yeni proje eklendiğinde yalnızca sürüm sayacı atomik olarak artırılır (`INCR`).
7. **Veritabanı Şema Yönetimi ve Idempotency:** Tüm PostgreSQL şema değişiklikleri yalnızca Alembic göç dosyalarıyla (`alembic/versions/`) yapılır. Toplu indeksleme (`/api/v1/proposals/batch-index`), `content_hash` üzerinden idempotent davranır; aynı dokümanın tekrar gönderilmesi mükerrer kayıt oluşturmaz.
8. **Test Kapsamı ve Gerçek Bağımlılık Doğrulaması:** `pytest` toplam satır kapsamı **en az %80** olmalıdır (`--cov-fail-under=80`). Veritabanı ve önbellek entegrasyon testleri mock yerine **Testcontainers** (gerçek PostgreSQL 16 + pgvector ve Redis 7 konteynerleri) üzerinde çalıştırılır.
9. **Kod Kalitesi, Tip Güvenliği ve Yapısal Loglama:** Tüm kaynak dosyalar `ruff` (lint + format) ve `mypy --strict` kontrolünden hatasız geçmelidir. `print()` kullanımı yasaktır; her istek korelasyon kimliği (`X-Request-ID` / `trace_id`) ile yapısal JSON formatında loglanır.
10. **Dokümantasyon ve İzlenebilirlik Eşzamanlılığı:** Yeni bir uç nokta, model veya gereksinim değişikliği yapıldığında `ARCHITECTURE.md` ve `V_MODEL_TEST_PLAN.md` (RTM tablosu dahil) aynı Pull Request içinde güncellenir. Çıkış kapısını (Exit Gate) geçmeyen hiçbir faz kapatılmış sayılmaz.

---

## 5. Uygulama Yol Haritası ve Çıkış Kapıları (Faz 0 – Faz 5)

| Faz | Kapsam ve Temel Teslimatlar | Çıkış Kapısı (Exit Gate) |
| :--- | :--- | :--- |
| **Faz 0: Mimari Spesifikasyon & V-Model Dokümantasyonu** | `PROJECT.md`, `README.md`, `ARCHITECTURE.md`, `V_MODEL_TEST_PLAN.md` kök dokümanlarının tutarlı biçimde oluşturulması; Git deposunun başlatılıp GitHub'a aktarılması. | 4 kök Markdown belgesinin çapraz tutarlı olması (API yolları, tablolar, eşikler, SYS-REQ/TC eşleşmeleri), sıfır uygulama kodu yazılmış olması ve ilk commit'in `main` dalına push edilmesi. |
| **Faz 1: Altyapı, Veri Modeli & Seed Data** | `pyproject.toml`, multi-stage `Dockerfile`, `docker-compose.yml` (FastAPI + PostgreSQL 16 `pgvector` + Redis 7), Alembic ilk göçü (`rnd_proposals`, `proposal_embeddings`, `similarity_audits`), `/api/v1/health` & `/api/v1/ready` ve `data/seed_proposals.json` (en az 25 çeşitli Ar-Ge projesi). | `docker compose up -d` komutuyla 3 servisin sağlıklı ayağa kalkması, Alembic göçlerinin hatasız uygulanması, seed verisinin yüklenmesi ve `/api/v1/health` uç noktasının HTTP 200 dönmesi. |
| **Faz 2: spaCy & Hugging Face NLP Pipeline** | `services/nlp/registry.py` (lazy/singleton yükleme), `preprocessor.py` (spaCy temizleme, lemmatizasyon, NER, anahtar terim), `summarizer.py` (DistilBART özetleme), `classifier.py` (DistilBERT teknoloji sınıflandırması) ve `embedder.py` (`all-MiniLM-L6-v2` 384-d vektör). | `TC-05`, `TC-06`, `TC-07` birim ve bileşen testlerinin geçmesi; modellerin bellekte yalnızca bir kez yüklendiğinin ve event loop'u bloke etmediğinin doğrulanması. |
| **Faz 3: Hibrit Cosine Similarity Motoru & Redis Önbellek** | `domain/policies.py`, `services/nlp/similarity.py` (Scikit-learn `TfidfVectorizer` + semantik embedding hibrit kosinüs skorlama), `infrastructure/cache/redis_client.py` (SHA-256 anahtarlama ve `corpus:version` geçersiz kılma) ve `similarity_audits` kaydı. | `TC-01` (>0.85 çakışma), `TC-02` (<0.25 farklı alan), `TC-08` (eşik sınırları), `TC-09` ($\alpha$ duyarlılığı) ve `TC-04` (Redis hızlanma) testlerinin tamamının yeşil geçmesi. |
| **Faz 4: OpenAPI/Swagger REST Uç Noktaları & Hata Yönetimi** | `/api/v1/proposals/analyze`, `/api/v1/proposals/similarity-check`, `/api/v1/proposals/batch-index`, `/api/v1/proposals/{proposal_id}` uç noktaları, RFC 9457 istisna işleyicileri (`api/errors.py`), Swagger UI örnek şemaları ve `docs/postman/` koleksiyonu. | OpenAPI şemasının hatasız üretilmesi, `TC-03` (boş/bozuk metin RFC 9457 reddi), `TC-10` (batch-index + cache invalidation) ve Postman koleksiyonunun tüm senaryolarda başarılı çalışması. |
| **Faz 5: Uçtan Uca Doğrulama, Benchmark & CI Pipeline** | `tests/integration/` (`Testcontainers` PostgreSQL + Redis), `tests/benchmark/` (sıcak/soğuk gecikme ölçümü), kapsam raporu (>= %80) ve `.github/workflows/ci.yml` (`ruff`, `mypy`, `pytest`). | `TC-01..TC-12` tüm test matrisinin CI üzerinde yeşil geçmesi, kapsamın >= %80 olması, soğuk/sıcak gecikme hedeflerinin doğrulanması ve `V_MODEL_TEST_PLAN.md` RTM matrisinin %100 kapanması. |
