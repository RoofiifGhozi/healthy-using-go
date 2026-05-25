# LAPORAN PROYEK APLIKASI WEB
## "Helathy: Sistem Informasi Nutrisi Produk Makanan Menggunakan Google Gemini AI"

---

**Disusun oleh:**
Muhammad Roofiif Ghozi
muhammadroofiifghozi@gmail.com

**Repository:** https://github.com/RoofiifGhozi/healthy-using-go

---

# BAB I — PENDAHULUAN

## 1.1 Latar Belakang

Platform pemesanan makanan daring seperti GrabFood telah menjadi bagian penting dari gaya hidup masyarakat urban Indonesia. Namun demikian, terdapat permasalahan mendasar yang belum terselesaikan: **tidak adanya informasi nilai gizi** pada produk makanan yang dijual oleh pelaku UMKM di platform tersebut.

Konsumen tidak dapat mengetahui kandungan kalori, lemak, gula, atau protein dari makanan yang mereka pesan. Di sisi lain, pelaku UMKM umumnya tidak memiliki pengetahuan, waktu, maupun anggaran untuk melakukan uji laboratorium guna mendapatkan data nilai gizi produk mereka.

Kondisi ini menciptakan kesenjangan informasi antara penjual dan pembeli, yang berdampak pada ketidakmampuan konsumen untuk membuat keputusan konsumsi yang sehat dan terinformasi.

## 1.2 Rumusan Masalah

1. Bagaimana membangun sistem yang dapat menghasilkan informasi nilai gizi produk makanan secara otomatis tanpa memerlukan uji laboratorium?
2. Bagaimana mengintegrasikan teknologi kecerdasan buatan (AI) ke dalam aplikasi web full-stack untuk mengotomasi proses kalkulasi Nutri-Score?
3. Bagaimana merancang antarmuka pengguna yang mudah digunakan oleh pelaku UMKM yang tidak berlatar belakang gizi?

## 1.3 Tujuan

1. Membangun aplikasi web manajemen produk makanan yang dilengkapi sistem penilaian nutrisi otomatis berbasis AI.
2. Mengintegrasikan Google Gemini API sebagai mesin kecerdasan buatan untuk menganalisis dan mengestimasi kandungan gizi produk makanan berdasarkan nama produk.
3. Menyediakan antarmuka yang memungkinkan pelaku UMKM mendaftarkan produk lengkap dengan informasi Nutri-Score tanpa keahlian khusus di bidang gizi.

## 1.4 Batasan Masalah

1. Aplikasi berjalan pada lingkungan lokal (*local environment*) dan belum di-*deploy* ke server publik.
2. Estimasi nilai gizi dihasilkan oleh AI dan bersifat perkiraan, bukan hasil uji laboratorium resmi.
3. Sistem autentikasi yang diimplementasikan bersifat sederhana (berbasis pemilihan peran).
4. Aplikasi tidak menyediakan fitur pemesanan (*ordering*) atau pembayaran.

## 1.5 Manfaat

| Pihak | Manfaat |
|---|---|
| **Merchant (UMKM)** | Mendapatkan data nilai gizi produk secara instan tanpa biaya uji lab |
| **Customer (Pembeli)** | Dapat membuat keputusan konsumsi berdasarkan informasi gizi yang transparan |
| **Platform (Grab)** | Meningkatkan kepercayaan pengguna dengan menyediakan transparansi gizi |

---

# BAB II — TINJAUAN PUSTAKA

## 2.1 Aplikasi Web dan Arsitektur REST API

Aplikasi web adalah program perangkat lunak yang diakses melalui browser menggunakan protokol HTTP/HTTPS. Helathy menggunakan arsitektur **Single Page Application (SPA)** di mana seluruh antarmuka pengguna dirender di sisi klien (*client-side rendering*), dan komunikasi dengan server dilakukan melalui **REST API** (Representational State Transfer).

REST API adalah gaya arsitektur komunikasi yang menggunakan metode HTTP standar (GET, POST, PUT, DELETE) untuk pertukaran data dalam format JSON.

## 2.2 React.js

React.js adalah *library* JavaScript open-source yang dikembangkan oleh Meta (Facebook) untuk membangun antarmuka pengguna berbasis komponen. React menggunakan sintaks JSX (JavaScript XML) yang memungkinkan penulisan markup HTML di dalam kode JavaScript. Konsep utama React meliputi:

- **Component:** Unit terkecil antarmuka yang bersifat independen dan dapat digunakan ulang.
- **State:** Data internal komponen yang dapat berubah dan memicu render ulang.
- **Props:** Data yang diteruskan dari komponen induk ke komponen anak.

## 2.3 Vite

Vite adalah *build tool* modern yang digunakan sebagai server pengembangan dan *bundler* untuk aplikasi frontend. Vite menggunakan teknologi *native ES modules* yang membuatnya jauh lebih cepat dibanding *build tool* konvensional seperti Webpack.

## 2.4 Redux Toolkit

Redux Toolkit adalah implementasi resmi dan modern dari Redux, sebuah *library* manajemen state global untuk aplikasi JavaScript. Redux menyediakan *store* terpusat yang dapat diakses oleh semua komponen, mengatasi masalah *prop drilling* pada aplikasi berskala besar.

## 2.5 Tailwind CSS

Tailwind CSS adalah *utility-first CSS framework* yang memungkinkan pengembangan antarmuka secara cepat menggunakan kelas-kelas utilitas yang dituliskan langsung pada elemen HTML, tanpa perlu membuat file CSS terpisah.

## 2.6 Golang dan Fiber Framework

Go (Golang) adalah bahasa pemrograman yang dikembangkan oleh Google, dirancang untuk efisiensi, konkurensi, dan performa tinggi. Fiber adalah *web framework* untuk Go yang terinspirasi dari Express.js (Node.js), menawarkan performa tinggi dengan konsumsi memori rendah.

## 2.7 GORM

GORM adalah ORM (*Object Relational Mapper*) untuk bahasa Go yang menyederhanakan operasi database dengan memetakan struktur data Go ke tabel dalam database relasional. GORM mendukung migrasi otomatis, *query builder*, dan berbagai fitur manajemen database.

## 2.8 PostgreSQL dan Docker

PostgreSQL adalah sistem manajemen basis data relasional (*RDBMS*) open-source yang mendukung tipe data JSON/JSONB, membuatnya cocok untuk menyimpan data semi-terstruktur seperti informasi nutrisi produk.

Docker adalah platform kontainerisasi yang memungkinkan aplikasi berjalan dalam lingkungan yang terisolasi (*container*), memastikan konsistensi lingkungan antara pengembangan dan produksi.

## 2.9 Google Gemini API

Google Gemini adalah model bahasa besar (*Large Language Model* / LLM) yang dikembangkan oleh Google DeepMind. Gemini API memungkinkan pengembang mengintegrasikan kemampuan pemahaman dan generasi bahasa alami ke dalam aplikasi mereka. Dalam Helathy, Gemini digunakan untuk menganalisis nama produk makanan dan menghasilkan estimasi komposisi bahan serta nilai gizi.

## 2.10 Nutri-Score

Nutri-Score adalah sistem pelabelan nutrisi yang dikembangkan di Eropa untuk memberikan penilaian ringkas terhadap kualitas gizi produk makanan. Nutri-Score dinyatakan dengan huruf A hingga E disertai warna dari hijau (A, terbaik) hingga merah (E, terburuk).

Kalkulasi Nutri-Score mempertimbangkan:
- **Komponen negatif (poin buruk):** Energi, lemak jenuh, gula total, garam
- **Komponen positif (poin baik):** Protein, serat pangan, kandungan buah/sayur/kacang

---

# BAB III — METODOLOGI DAN PERANCANGAN SISTEM

## 3.1 Metode Pengembangan

Proyek ini dikembangkan menggunakan pendekatan **iteratif**, di mana fitur dibangun dan diuji secara bertahap. Tahapan pengembangan meliputi:
1. Analisis kebutuhan
2. Perancangan sistem dan database
3. Implementasi backend
4. Implementasi frontend
5. Integrasi AI
6. Pengujian fungsional

## 3.2 Analisis Kebutuhan

### Kebutuhan Fungsional

| Kode | Kebutuhan | Peran |
|---|---|---|
| F-01 | Sistem dapat membedakan peran pengguna (Merchant/Customer) | Semua |
| F-02 | Merchant dapat membuat produk baru dengan nama, harga, deskripsi, dan foto | Merchant |
| F-03 | Sistem dapat menghasilkan estimasi bahan dan nilai gizi dari nama produk menggunakan AI | Merchant |
| F-04 | Merchant dapat mengedit daftar bahan dan meminta kalkulasi ulang Nutri-Score | Merchant |
| F-05 | Merchant dapat menyimpan produk beserta data gizinya ke database | Merchant |
| F-06 | Customer dapat melihat daftar produk dengan badge Nutri-Score | Customer |
| F-07 | Customer dapat melihat detail nilai gizi tiap produk | Customer |
| F-08 | Pengguna dapat mencari produk berdasarkan nama | Semua |

### Kebutuhan Non-Fungsional

| Kebutuhan | Keterangan |
|---|---|
| **Performa** | Respons API < 20 detik (termasuk waktu pemrosesan AI) |
| **Keamanan** | File konfigurasi sensitif (.env) tidak disertakan dalam repository |
| **Usabilitas** | Antarmuka intuitif tanpa memerlukan pelatihan khusus |
| **Portabilitas** | Database berjalan dalam container Docker untuk kemudahan deployment |

## 3.3 Perancangan Arsitektur Sistem

```mermaid
graph TD
    subgraph "Client Side"
        A["Browser\n(Merchant / Customer)"]
        B["Frontend React.js\nPort: 80"]
    end
    subgraph "Server Side"
        C["Backend Golang Fiber\nPort: 8000"]
        D["GORM ORM"]
        PG["Docker Container"]
    end
    subgraph "External Services"
        E["PostgreSQL\nPort: 65432"]
        F["Google Gemini AI\ngemi-flash-latest"]
    end
    A <-->|HTTP| B
    B <-->|REST API JSON| C
    C <--> D
    D <-->|SQL| E
    PG --- E
    C <-->|HTTPS| F
```

## 3.4 Alur Bisnis (Business Process Diagram)

```mermaid
flowchart TD
    A([Merchant Login]) --> B[Buat Produk Baru]
    B --> C[Input Nama, Harga, Deskripsi, Foto]
    C --> D{{"AI: Generate Bahan + Nutrisi + Nutri-Score"}}
    D --> E{Puas dengan hasil?}
    E -->|Tidak| F[Edit Bahan/Takaran]
    F --> G{{"AI: Hitung Ulang Nutri-Score"}}
    G --> E
    E -->|Ya| H[Submit — Simpan ke Database]
    H --> I([Produk Tampil di Katalog])
    I --> J([Customer Melihat Info Gizi])
```

## 3.5 Sequence Diagram — Proses Generate Nutri-Score

```mermaid
sequenceDiagram
    actor Merchant
    participant FE as Frontend React
    participant BE as Backend Golang
    participant AI as Google Gemini
    participant DB as PostgreSQL

    Merchant->>FE: Input nama produk & klik Next
    FE->>BE: POST /api/upload (gambar)
    BE-->>FE: Return URL gambar
    FE->>BE: POST /api/product/generate/ingredient-nutriscore
    BE->>AI: Prompt: estimasi bahan & gizi dari nama produk
    AI-->>BE: JSON: ingredients + nutrition + score
    BE-->>FE: Tampilkan hasil ke Merchant
    Merchant->>FE: Edit bahan (opsional) → klik Generate
    FE->>BE: POST /api/product/generate/nutriscore
    BE->>AI: Prompt: hitung ulang dari bahan yang diedit
    AI-->>BE: JSON: nutrition + score baru
    BE-->>FE: Tampilkan skor yang diperbarui
    Merchant->>FE: Klik Submit
    FE->>BE: POST /api/product
    BE->>DB: INSERT data produk
    DB-->>BE: Success
    BE-->>FE: Redirect ke List Produk
```

## 3.6 Perancangan Database

```mermaid
erDiagram
    PRODUCTS {
        uuid id PK
        string name
        string type
        int price
        string image
        string description
        int score
        string grade
        jsonb nutrition
        jsonb ingredient
        timestamp created_at
        timestamp updated_at
    }
```

Data `nutrition` dan `ingredient` disimpan dalam format **JSONB** (PostgreSQL Binary JSON), memungkinkan penyimpanan data semi-terstruktur tanpa memerlukan tabel relasi tambahan.

## 3.7 Perancangan Antarmuka Pengguna

Aplikasi terdiri dari 4 halaman utama:

| Halaman | URL | Akses |
|---|---|---|
| Login | `/` | Semua |
| List Produk | `/products` | Semua |
| Form Buat Produk | `/products/create` | Merchant |
| Hasil Nutri-Score AI | `/products/create/nutrition` | Merchant |

## 3.8 Perancangan API Endpoint

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/api/product` | Ambil semua produk |
| GET | `/api/product/:id` | Ambil detail produk |
| POST | `/api/upload` | Upload gambar produk |
| POST | `/api/product/generate/ingredient-nutriscore` | Generate bahan & gizi dari nama |
| POST | `/api/product/generate/nutriscore` | Kalkulasi ulang Nutri-Score |
| POST | `/api/product` | Simpan produk ke database |
| PUT | `/api/product/:id` | Update produk |
| DELETE | `/api/product/:id` | Hapus produk |

---

# BAB IV — IMPLEMENTASI DAN PENGUJIAN

## 4.1 Spesifikasi Lingkungan Pengembangan

| Komponen | Spesifikasi |
|---|---|
| **OS** | Windows 11 |
| **Backend Language** | Go 1.21+ |
| **Backend Framework** | Fiber v2.52.13 |
| **ORM** | GORM v2 |
| **Frontend Framework** | React.js 18 + Vite 5 |
| **CSS Framework** | Tailwind CSS 3 |
| **State Management** | Redux Toolkit 2 |
| **Database** | PostgreSQL 16 (via Docker) |
| **AI Service** | Google Gemini API (gemini-flash-latest) |
| **Containerization** | Docker Desktop |

## 4.2 Struktur Direktori Proyek

```
healthy-using-go/
├── cmd/api/
│   └── main.go                    ← Entry point server
├── config/
│   └── db.go                      ← Koneksi database
├── internal/app/
│   ├── ai/
│   │   ├── gemini.go              ← Client Google Gemini API
│   │   └── schema.go              ← Schema prompt untuk AI
│   ├── helper/
│   │   ├── grade/                 ← Algoritma kalkulasi Nutri-Score
│   │   └── grade_info.go          ← Data detail grade A-E
│   ├── product/
│   │   ├── contract/              ← Interface/kontrak repository
│   │   ├── entity/                ← Struct model data
│   │   ├── handler/               ← HTTP handler (controller)
│   │   ├── repository/            ← Operasi database
│   │   └── service/               ← Business logic
│   └── upload/
│       └── handler.go             ← Handler upload gambar
├── frontend/
│   ├── src/
│   │   ├── components/            ← Komponen React reusable
│   │   ├── pages/                 ← Halaman utama aplikasi
│   │   ├── redux/slices/          ← Redux state management
│   │   └── index.css              ← Global styles & CSS variables
│   ├── package.json
│   └── vite.config.js
├── docker-compose.yml             ← Konfigurasi container PostgreSQL
├── .env.example                   ← Template konfigurasi environment
└── .gitignore
```

## 4.3 Implementasi Backend — Inisialisasi Server

```go
// cmd/api/main.go
func main() {
    // Load environment variables
    godotenv.Load()
    
    // Connect database
    config.ConnectDB()
    
    // Initialize Fiber app
    app := fiber.New()
    app.Use(cors.New())
    
    // Register routes
    api := app.Group("/api")
    productHandler.RegisterRoutes(api)
    uploadHandler.RegisterRoutes(api)
    
    // Start server
    log.Fatal(app.Listen(":8000"))
}
```

## 4.4 Implementasi AI — Generate Nutri-Score

```go
// internal/app/ai/gemini.go
func (g *GeminiClient) sendPrompt(ctx context.Context, prompt string) (string, error) {
    result, err := g.client.Models.GenerateContent(
        ctx,
        "gemini-flash-latest",
        genai.Text(prompt),
        &genai.GenerateContentConfig{
            Temperature: genai.Ptr[float32](0),
        },
    )
    if err != nil {
        return "", fmt.Errorf("gemini generate error: %w", err)
    }
    return result.Text(), nil
}
```

## 4.5 Implementasi Frontend — Redux Action

```javascript
// frontend/src/redux/slices/productSlice.js
export const generateIngredient = (name) => async (dispatch) => {
  try {
    const { data: { data } } = await axios({
      method: 'post',
      url: `http://localhost:8000/api/product/generate/ingredient-nutriscore`,
      data: { name },
      responseType: 'json'
    });
    return dispatch(setIngredient({ data, message: 'success' }));
  } catch (err) {
    return dispatch(setIngredient({ data: {}, message: 'error' }));
  }
};
```

## 4.6 Implementasi Frontend — Loading State

```jsx
// frontend/src/pages/CreateProductNutritionPage.jsx
const regenerateNutrition = async (e) => {
  e.preventDefault();
  setIsRegenerating(true);
  await dispatch(generateNutrition(data.type, ingredients));
  setIsRegenerating(false);
};

// Tombol dengan feedback loading
<button
  className={`outline outline-1 rounded py-2 grow
    ${isRegenerating ? 'opacity-50 cursor-not-allowed' : ''}`}
  onClick={regenerateNutrition}
  disabled={isRegenerating}
>
  {isRegenerating ? "Sedang diproses... ⏳" : "Generate Nutri-Score"}
</button>
```

## 4.7 Konfigurasi Docker

```yaml
# docker-compose.yml
services:
  db:
    image: postgres:16
    container_name: health_grab_db
    environment:
      POSTGRES_USER: helathy
      POSTGRES_PASSWORD: password
      POSTGRES_DB: helathydb
    ports:
      - "65432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
```

## 4.8 Pengujian Fungsional

| No | Skenario Pengujian | Input | Output yang Diharapkan | Status |
|---|---|---|---|---|
| 1 | Login sebagai Merchant | Klik tombol "Merchant" | Diarahkan ke halaman List Produk | ✅ Berhasil |
| 2 | Upload gambar produk | File gambar (.png/.jpg) | URL gambar tersimpan, preview tampil | ✅ Berhasil |
| 3 | Generate bahan dari nama produk | "Nasi Goreng" | Daftar bahan & nilai gizi muncul dalam ~15 detik | ✅ Berhasil |
| 4 | Edit bahan dan generate ulang | Tambah "Minyak 2 sendok" | Nutri-Score berubah sesuai bahan baru | ✅ Berhasil |
| 5 | Simpan produk ke database | Klik Submit | Produk muncul di List Produk | ✅ Berhasil |
| 6 | Cari produk | Ketik nama di search bar | Produk yang cocok ditampilkan | ✅ Berhasil |
| 7 | Lihat detail gizi (Customer) | Klik badge Nutri-Score | Modal detail gizi muncul | ✅ Berhasil |
| 8 | Penanganan error AI | Generate saat quota habis | Muncul pesan "Gagal Memproses Data" + tombol retry | ✅ Berhasil |

## 4.9 Hasil Pengujian API

Pengujian API dilakukan menggunakan script Node.js (`test_api.js`). Berikut contoh respons sukses dari endpoint `/api/product/generate/nutriscore`:

```json
{
  "data": {
    "score": 4,
    "type": "food",
    "grade": "C",
    "grade_detail": {
      "grade": "C",
      "title": "Nutri-Score C",
      "description": "Foods with a nutrition score from 3 to 10.",
      "color": "#FFC800"
    },
    "nutrition": {
      "energy": 423,
      "saturated_fatty": 1.44,
      "sugar": 3.72,
      "salt": 0.25,
      "protein": 1.71,
      "fibres": 0.08,
      "fruit_vegetable_legumes": 0
    },
    "ingredients": [
      { "name": "Nasi Putih", "measurements": "200 gram" },
      { "name": "Telur Ayam", "measurements": "50 gram" }
    ]
  },
  "message": "success"
}
```

---

# BAB V — PENUTUP

## 5.1 Kesimpulan

1. Aplikasi web Helathy berhasil dibangun menggunakan arsitektur *full-stack* dengan React.js sebagai frontend dan Golang (Fiber) sebagai backend, terhubung melalui REST API.

2. Integrasi Google Gemini API berhasil diimplementasikan untuk mengotomasi proses estimasi komposisi bahan dan kalkulasi nilai Nutri-Score produk makanan hanya berdasarkan nama produk, sehingga pelaku UMKM tidak memerlukan keahlian khusus di bidang gizi.

3. Sistem kalkulasi Nutri-Score yang diimplementasikan secara konsisten memberikan hasil yang logis dan sesuai dengan standar penilaian nutrisi internasional — terbukti dari hasil pengujian di mana penambahan bahan berlemak secara signifikan menurunkan grade Nutri-Score.

4. Seluruh fitur yang direncanakan berhasil diimplementasikan dan lulus pengujian fungsional.

## 5.2 Saran

1. **Autentikasi:** Sistem login perlu ditingkatkan dengan menggunakan autentikasi berbasis JWT (JSON Web Token) dan manajemen sesi yang lebih aman.

2. **Deployment:** Aplikasi perlu di-*deploy* ke layanan cloud (seperti AWS, GCP, atau Railway) agar dapat diakses secara publik, tidak hanya pada lingkungan lokal.

3. **Validasi AI:** Perlu ditambahkan mekanisme validasi untuk memastikan output AI sesuai format yang diharapkan sebelum diproses lebih lanjut.

4. **Fitur Lanjutan:** Aplikasi dapat dikembangkan dengan menambahkan fitur filter produk berdasarkan grade Nutri-Score, rekomendasi produk sehat, dan integrasi dengan sistem pemesanan.

5. **Pengujian:** Perlu dilakukan pengujian lebih lanjut menggunakan metode *unit testing* dan *integration testing* yang terstruktur.

---

# DAFTAR PUSTAKA

1. React Documentation. (2024). *React – The Library for Web and Native User Interfaces*. https://react.dev
2. Vite Documentation. (2024). *Vite – Next Generation Frontend Tooling*. https://vitejs.dev
3. Redux Toolkit Documentation. (2024). *Redux Toolkit: The Official, Opinionated, Batteries-Included Toolset for Efficient Redux Development*. https://redux-toolkit.js.org
4. Go Documentation. (2024). *The Go Programming Language*. https://go.dev
5. Fiber Documentation. (2024). *Fiber – Express Inspired Web Framework for Go*. https://gofiber.io
6. GORM Documentation. (2024). *The Fantastic ORM Library for Golang*. https://gorm.io
7. Google AI. (2024). *Gemini API Documentation*. https://ai.google.dev
8. PostgreSQL Global Development Group. (2024). *PostgreSQL Documentation*. https://www.postgresql.org/docs
9. Docker Inc. (2024). *Docker Documentation*. https://docs.docker.com
10. Tailwind CSS. (2024). *Tailwind CSS Documentation*. https://tailwindcss.com
11. Chantal Julia, et al. (2014). *Nutri-Score: European Nutritional Labeling System*. European Journal of Public Health.

---

# LAMPIRAN

## Lampiran A — Cara Menjalankan Aplikasi

### Prasyarat
- Go 1.21+
- Node.js 18+
- Docker Desktop
- Git

### Langkah Instalasi

```bash
# 1. Clone repository
git clone https://github.com/RoofiifGhozi/healthy-using-go.git
cd healthy-using-go

# 2. Buat file .env dari template
copy .env.example .env
# Edit .env: isi DATABASE_URL dan GEMINI_API_KEY

# 3. Jalankan database
docker-compose up -d

# 4. Jalankan backend (Terminal 1)
go run cmd/api/main.go

# 5. Install & jalankan frontend (Terminal 2)
cd frontend
npm install
npm run dev

# 6. Buka browser: http://localhost:80
```

## Lampiran B — Contoh File .env

```env
DATABASE_URL=postgresql://helathy:password@localhost:65432/helathydb
GEMINI_API_KEY=your_gemini_api_key_here
PORT=8000
```

## Lampiran C — Link Repository GitHub

**https://github.com/RoofiifGhozi/healthy-using-go**
