# SendPic Face API - Detaylı Proje Planı

## Proje Özeti

**sendpic-face-api**, yüz algılama (face detection), yüz tanıma (face recognition), yaş/cinsiyet/duygu tahmini yapabilen bir REST API servisidir. Node.js + TypeScript + Express.js altyapısında, `@vladmandic/face-api` (face-api.js'in aktif olarak bakımı yapılan fork'u) kullanılarak geliştirilecektir. MongoDB ile yüz verilerini kalıcı olarak saklayacak, Docker ile konteynerize edilecektir.

---

## Teknoloji Stack'i

| Katman | Teknoloji |
|---|---|
| Runtime | Node.js 20 LTS |
| Dil | TypeScript 5.x |
| Framework | Express.js 4.x |
| Yüz Algılama | @vladmandic/face-api (TensorFlow.js 4.x) |
| TF Backend | @tensorflow/tfjs-node (native C++ binding) |
| Veritabanı | MongoDB 7.x + Mongoose 8.x |
| Dosya Yükleme | Multer |
| Canvas (Node) | canvas (node-canvas) |
| Doğrulama | Joi / Zod |
| Güvenlik | Helmet, CORS, express-rate-limit |
| Loglama | Winston |
| Test | Jest + Supertest |
| API Dokümantasyon | Swagger (swagger-jsdoc + swagger-ui-express) |
| Konteyner | Docker (multi-stage build) |
| Ortam Değişkenleri | dotenv |

---

## Proje Yapısı (Dizin Ağacı)

```
sendpic-face-api/
├── src/
│   ├── config/
│   │   ├── env.ts                  # Ortam değişkenleri yükle ve doğrula
│   │   ├── database.ts             # MongoDB bağlantısı
│   │   └── faceapi.ts              # face-api model yükleme ve başlatma
│   ├── controllers/
│   │   ├── detection.controller.ts # Yüz algılama endpoint handler
│   │   ├── recognition.controller.ts # Yüz tanıma endpoint handler
│   │   └── health.controller.ts    # Health check endpoint
│   ├── middleware/
│   │   ├── upload.middleware.ts     # Multer dosya yükleme config
│   │   ├── error.middleware.ts      # Global hata yakalama
│   │   ├── validate.middleware.ts   # Request doğrulama
│   │   └── rateLimiter.middleware.ts # Rate limiting
│   ├── models/
│   │   └── face.model.ts           # Mongoose Face schema
│   ├── routes/
│   │   ├── index.ts                # Route birleştirici
│   │   ├── detection.routes.ts     # /api/detect rotaları
│   │   ├── recognition.routes.ts   # /api/recognize rotaları
│   │   └── health.routes.ts        # /health rotası
│   ├── services/
│   │   ├── detection.service.ts    # Yüz algılama iş mantığı
│   │   └── recognition.service.ts  # Yüz tanıma iş mantığı
│   ├── types/
│   │   └── index.ts                # Ortak TypeScript tipleri/arayüzleri
│   ├── utils/
│   │   ├── canvas.ts               # Node canvas yardımcı fonksiyonları
│   │   ├── image.ts                # Görüntü işleme yardımcıları
│   │   └── logger.ts               # Winston logger yapılandırması
│   └── app.ts                      # Express uygulaması oluştur ve dışa aktar
│   └── server.ts                   # Sunucuyu başlat (entry point)
├── models/                         # face-api.js önceden eğitilmiş model ağırlık dosyaları
│   ├── ssd_mobilenetv1_model-shard1
│   ├── ssd_mobilenetv1_model-shard2
│   ├── ssd_mobilenetv1_model-weights_manifest.json
│   ├── face_landmark_68_model-shard1
│   ├── face_landmark_68_model-weights_manifest.json
│   ├── face_recognition_model-shard1
│   ├── face_recognition_model-shard2
│   ├── face_recognition_model-weights_manifest.json
│   ├── face_expression_model-shard1
│   ├── face_expression_model-weights_manifest.json
│   ├── age_gender_model-shard1
│   └── age_gender_model-weights_manifest.json
├── tests/
│   ├── unit/
│   │   ├── detection.service.test.ts
│   │   └── recognition.service.test.ts
│   └── integration/
│       ├── detection.test.ts
│       └── recognition.test.ts
├── .env.example
├── .gitignore
├── .dockerignore
├── .eslintrc.json
├── .prettierrc
├── Dockerfile
├── docker-compose.yml
├── package.json
├── tsconfig.json
└── README.md
```

---

## API Endpoint Tasarımı

### 1. Health Check
```
GET /health
Response: { status: "ok", models_loaded: true, uptime: 12345 }
```

### 2. Yüz Algılama (Face Detection)
```
POST /api/detect
Content-Type: multipart/form-data
Body: image (file)
Query: ?withLandmarks=true&withExpressions=true&withAgeGender=true

Response:
{
  "success": true,
  "faces_count": 2,
  "faces": [
    {
      "detection": {
        "box": { "x": 120, "y": 80, "width": 150, "height": 180 },
        "score": 0.97
      },
      "landmarks": { "positions": [...] },         // eğer withLandmarks=true
      "expressions": { "happy": 0.92, ... },       // eğer withExpressions=true
      "age": 28,                                    // eğer withAgeGender=true
      "gender": "male",
      "genderProbability": 0.95
    }
  ]
}
```

### 3. Yüz Kayıt (Face Register - Tanıma için)
```
POST /api/faces/register
Content-Type: multipart/form-data
Body: images[] (birden fazla dosya), label (string)

Response:
{
  "success": true,
  "label": "John",
  "descriptors_count": 3,
  "id": "64f1a2b3..."
}
```

### 4. Yüz Tanıma (Face Recognition)
```
POST /api/faces/recognize
Content-Type: multipart/form-data
Body: image (file)
Query: ?threshold=0.6

Response:
{
  "success": true,
  "faces": [
    {
      "label": "John",
      "distance": 0.35,
      "box": { "x": 120, "y": 80, "width": 150, "height": 180 }
    }
  ]
}
```

### 5. Kayıtlı Yüzleri Listele
```
GET /api/faces
Response:
{
  "success": true,
  "faces": [
    { "id": "64f1a2b3...", "label": "John", "descriptors_count": 3 },
    { "id": "64f1a2b4...", "label": "Jane", "descriptors_count": 2 }
  ]
}
```

### 6. Kayıtlı Yüz Sil
```
DELETE /api/faces/:id
Response: { "success": true, "message": "Face deleted" }
```

### 7. Yüz Karşılaştır (1:1 Doğrulama)
```
POST /api/faces/compare
Content-Type: multipart/form-data
Body: image1 (file), image2 (file)

Response:
{
  "success": true,
  "match": true,
  "distance": 0.32,
  "threshold": 0.6
}
```

---

## Veritabanı Şeması (MongoDB/Mongoose)

```typescript
// Face Model
{
  label: String,              // Kişi adı/etiketi
  descriptors: [[Number]],    // 128-boyutlu yüz tanımlayıcıları (Float32Array[])
  createdAt: Date,
  updatedAt: Date
}
```

---

## Uygulama Adımları (İmplementasyon Sırası)

### Faz 1: Proje Altyapısı
1. **package.json** oluştur (tüm bağımlılıklar)
2. **tsconfig.json** yapılandır
3. **.gitignore** oluştur
4. **.env.example** oluştur
5. **ESLint + Prettier** yapılandır
6. Winston **logger** kur

### Faz 2: Temel Sunucu Kurulumu
7. **src/config/env.ts** - Ortam değişkenlerini yükle
8. **src/config/database.ts** - MongoDB bağlantısı
9. **src/app.ts** - Express uygulamasını oluştur (middleware'ler: helmet, cors, rate-limit, json parser)
10. **src/server.ts** - Sunucuyu başlat (port dinleme, graceful shutdown)
11. **src/routes/health.routes.ts** + **src/controllers/health.controller.ts** - Health check

### Faz 3: Face-API Entegrasyonu
12. **Model dosyalarını indir** (SSD MobileNet, Landmark 68, Recognition, Expression, Age-Gender)
13. **src/config/faceapi.ts** - Model yükleme fonksiyonu (sunucu başlangıcında yüklenir)
14. **src/utils/canvas.ts** - node-canvas ile faceapi ortamını patchle
15. **src/utils/image.ts** - Görüntüyü buffer'dan canvas'a çevirme fonksiyonları

### Faz 4: Yüz Algılama API'si
16. **src/middleware/upload.middleware.ts** - Multer yapılandırması (bellek depolama, dosya boyutu/tip kısıtlamaları)
17. **src/middleware/validate.middleware.ts** - Request doğrulama middleware
18. **src/services/detection.service.ts** - Yüz algılama iş mantığı:
    - Görüntüden yüzleri algıla
    - İsteğe bağlı: landmark, ifade, yaş/cinsiyet
    - Sonuçları formatla
19. **src/controllers/detection.controller.ts** - HTTP request/response işleme
20. **src/routes/detection.routes.ts** - Route tanımları

### Faz 5: Yüz Tanıma API'si
21. **src/models/face.model.ts** - Mongoose şeması
22. **src/services/recognition.service.ts** - Yüz tanıma iş mantığı:
    - Yüz kayıt (descriptor çıkar ve DB'ye kaydet)
    - Yüz tanıma (FaceMatcher ile karşılaştır)
    - Yüz silme
    - Yüz karşılaştırma (1:1)
23. **src/controllers/recognition.controller.ts** - HTTP handler
24. **src/routes/recognition.routes.ts** - Route tanımları
25. **src/routes/index.ts** - Tüm route'ları birleştir

### Faz 6: Hata Yönetimi ve Güvenlik
26. **src/middleware/error.middleware.ts** - Global hata yakalama middleware
27. **src/middleware/rateLimiter.middleware.ts** - Rate limiting yapılandır
28. **src/types/index.ts** - Ortak TypeScript tipleri

### Faz 7: Swagger API Dokümantasyonu
29. Swagger JSDoc anotasyonlarını tüm endpoint'lere ekle
30. Swagger UI middleware'ini app.ts'ye entegre et

### Faz 8: Docker
31. **Dockerfile** (multi-stage build: build aşaması + production aşaması)
32. **docker-compose.yml** (API + MongoDB servisleri)
33. **.dockerignore** oluştur

### Faz 9: Testler
34. Jest yapılandırması
35. Unit testler (servis katmanı)
36. Integration testler (API endpoint'leri)

### Faz 10: README ve Son Dokunuşlar
37. **README.md** (kurulum, kullanım, API referansı, Docker komutları)

---

## Teknik Kararlar ve Gerekçeler

| Karar | Gerekçe |
|---|---|
| @vladmandic/face-api (orijinal yerine) | Orijinal face-api.js artık bakımı yapılmıyor; vladmandic fork'u TF.js 4.x desteği, TypeScript 5.3 uyumu ve aktif bakım sunuyor |
| @tensorflow/tfjs-node | Native C++ binding sayesinde CPU'da bile ~10x hız artışı sağlar |
| TypeScript | Tip güvenliği, daha iyi IDE desteği, bakım kolaylığı |
| MongoDB | Esnek şema, 128-boyutlu descriptor dizilerini doğal olarak depolayabilme |
| Multer memory storage | Disk I/O'dan kaçınarak görüntüyü doğrudan buffer olarak işleme |
| Multi-stage Docker build | Final image boyutunu %50+ küçültme |
| SSD MobileNet V1 (Tiny Face Detector yerine) | Daha yüksek doğruluk (%99.38 LFW), sunucu tarafında performans kabul edilebilir |

---

## Ortam Değişkenleri (.env)

```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/sendpic-face-api
MODELS_PATH=./models
MAX_FILE_SIZE=10485760
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX=100
FACE_MATCH_THRESHOLD=0.6
NODE_ENV=development
LOG_LEVEL=info
```

---

## Tahmini Dosya Sayısı: ~30 dosya
## Toplam Model Ağırlık Dosyası: ~18 MB (quantized)
