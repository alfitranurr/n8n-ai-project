# 🤖 AI Content Research & Publishing Engine

> Sistem otomatisasi konten end-to-end berbasis AI yang berjalan sepenuhnya secara lokal — gratis, privat, dan tidak bergantung pada API berbayar.

[![n8n](https://img.shields.io/badge/n8n-workflow_automation-EA4B71?style=flat-square&logo=n8n)](https://n8n.io)
[![Docker](https://img.shields.io/badge/Docker-containerized-2496ED?style=flat-square&logo=docker)](https://docker.com)
[![Ollama](https://img.shields.io/badge/Ollama-local_LLM-000000?style=flat-square)](https://ollama.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?style=flat-square&logo=postgresql)](https://postgresql.org)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![Self Hosted](https://img.shields.io/badge/self--hosted-100%25-1D9E75?style=flat-square)]()

---

## 📌 Tentang Project

**AI Content Research & Publishing Engine** adalah sistem otomatisasi konten end-to-end yang mengumpulkan artikel teknologi & AI terbaru dari RSS feed, mengevaluasi relevansinya menggunakan model AI lokal (Llama 3.1), menyimpan hasil ke database, lalu secara otomatis men-generate draft artikel lengkap dan mengirimkannya ke Telegram — setiap hari tanpa intervensi manual.

Seluruh stack berjalan di atas Docker di komputer lokal. Tidak ada data yang dikirim ke server pihak ketiga. Tidak ada biaya API bulanan.

---

## 🎯 Latar Belakang

Membuat konten digital yang relevan membutuhkan riset harian yang konsisten. Proses ini memakan waktu dan tenaga — membuka banyak sumber berita, menyaring mana yang relevan, lalu mencatat ide. Pekerjaan repetitif seperti ini ideal untuk diotomasi.

Solusi berbayar seperti Jasper, Surfer SEO, atau ChatGPT Plus membutuhkan langganan bulanan yang tidak selalu terjangkau. Project ini hadir sebagai alternatif: stack open-source yang sepenuhnya self-hosted, dengan kemampuan AI yang setara, tanpa biaya operasional.

---

## ✨ Fitur Utama

- **Riset otomatis harian** — Mengambil artikel terbaru dari RSS feed TechCrunch setiap pagi jam 06.00
- **Penilaian AI lokal** — Llama 3.1 mengevaluasi relevansi tiap artikel dengan skor 1–10 beserta alasan
- **Filter cerdas** — Hanya artikel dengan skor ≥ 6 yang disimpan ke database
- **Database terpusat** — Semua ide konten tersimpan di PostgreSQL dengan status tracking
- **AI Writer otomatis** — Llama 3.1 men-generate draft artikel 400+ kata setiap pagi jam 07.00
- **Notifikasi Telegram** — Draft artikel lengkap terkirim otomatis ke bot Telegram pribadi
- **Status tracking** — Artikel yang sudah diproses ditandai `processed` agar tidak diproses ulang
- **100% self-hosted** — Semua data tersimpan di komputer sendiri, nol ketergantungan cloud
- **Biaya operasional $0** — Tidak ada API key berbayar, tidak ada langganan bulanan

---

## 🏗️ Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────────┐
│                        Windows Host                          │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   Docker Network                     │   │
│  │                                                     │   │
│  │   ┌──────────┐        ┌──────────────┐             │   │
│  │   │          │        │              │             │   │
│  │   │   n8n    │◄──────►│  PostgreSQL  │             │   │
│  │   │  :5678   │        │    :5432     │             │   │
│  │   │          │        │  content_    │             │   │
│  │   └────┬─────┘        │  ideas table │             │   │
│  │        │              └──────────────┘             │   │
│  └────────┼────────────────────────────────────────────┘   │
│           │                                                  │
│           │ host.docker.internal:11434                       │
│           ▼                                                  │
│   ┌───────────────┐                                         │
│   │    Ollama     │  ← Llama 3.1 8B (4.9 GB, lokal)        │
│   │   :11434      │                                         │
│   └───────────────┘                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                          │
                          │ HTTPS (Telegram Bot API)
                          ▼
                  ┌───────────────┐
                  │  AI Research  │
                  │     Bot       │
                  └───────────────┘
```

---

## 🔄 Alur Workflow 1 — Content Research Bot

> Berjalan otomatis setiap hari jam **06.00**

```
┌─────────────────┐
│  Schedule       │
│  Trigger        │  ← Setiap hari jam 06.00
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  HTTP Request   │
│  GET RSS Feed   │  ← TechCrunch (artikel teknologi & AI terbaru)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  XML Node       │
│  XML → JSON     │  ← Parse RSS menjadi data terstruktur
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Split Out      │  ← Pisah tiap artikel menjadi item terpisah
└────────┬────────┘
         │ (~20 items)
         ▼
┌─────────────────┐
│  HTTP Request   │
│  POST Ollama    │  ← Scoring: "SKOR: X | ALASAN: ..."
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Code (JS)      │  ← Parse skor & alasan dari response AI
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Filter         │  ← Hanya loloskan artikel skor ≥ 6
└────────┬────────┘
         │ (~11 items)
         ▼
┌─────────────────┐
│  PostgreSQL     │  ← Simpan ke tabel content_ideas (status: new)
└─────────────────┘
```

---

## 🔄 Alur Workflow 2 — AI Writer Pipeline

> Berjalan otomatis setiap hari jam **07.00**

```
┌─────────────────┐
│  Schedule       │
│  Trigger        │  ← Setiap hari jam 07.00
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  PostgreSQL     │
│  SELECT 1 row   │  ← Ambil artikel skor tertinggi, status = new
└────────┬────────┘
         │ (1 item)
         ▼
┌─────────────────┐
│  HTTP Request   │
│  POST Ollama    │  ← Generate artikel 400+ kata berbahasa Indonesia
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Edit Fields    │  ← Rapikan: field artikel & topik
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  PostgreSQL     │
│  UPDATE status  │  ← Tandai artikel sebagai processed
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Telegram       │  ← Kirim draft artikel ke AI Research Bot
└─────────────────┘
```

---

## 🗄️ Skema Database

```sql
CREATE TABLE content_ideas (
  id         SERIAL PRIMARY KEY,
  judul      TEXT NOT NULL,
  link       TEXT,
  skor       INTEGER,
  alasan     TEXT,
  status     VARCHAR(20) DEFAULT 'new',
  created_at TIMESTAMP DEFAULT NOW()
);
```

**Status lifecycle:** `new` → `processed`

---

## 🛠️ Tech Stack

| Komponen | Teknologi | Versi | Fungsi |
|---|---|---|---|
| Workflow Engine | n8n | 2.23.4 | Orkestrasi semua automation |
| AI / LLM | Ollama + Llama 3.1 | 8B | Scoring & generate konten lokal |
| Database | PostgreSQL | 15 | Simpan ide konten & status tracking |
| Notification | Telegram Bot API | — | Deliver draft artikel ke user |
| Container | Docker + Compose | Latest | Isolasi & manajemen service |
| OS | Windows 10/11 + WSL2 | — | Host environment |

---

## 📋 Prasyarat

| Kebutuhan | Minimum | Direkomendasikan |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| RAM | 8 GB | 16 GB |
| Storage | 25 GB kosong | 40 GB kosong |
| WSL2 | Aktif | Aktif |
| Docker Desktop | Terinstall | Versi terbaru |

---

## 🚀 Instalasi

### 1. Aktifkan WSL2

Buka PowerShell sebagai Administrator:

```powershell
wsl --install
```

Restart Windows setelah selesai.

### 2. Install Docker Desktop

Download dari [docker.com](https://docker.com/products/docker-desktop). Pastikan centang **"Use WSL 2 instead of Hyper-V"** saat instalasi.

### 3. Clone repository

```bash
git clone https://github.com/alfitranurr/n8n-ai-project.git
cd n8n-ai-project
```

### 4. Jalankan Docker Compose

```bash
docker compose up -d
```

### 5. Verifikasi service berjalan

```bash
docker compose ps
```

Semua service harus berstatus `Up`.

### 6. Install Ollama & download model

Download Ollama dari [ollama.com](https://ollama.com), lalu:

```bash
# RAM 16 GB — model utama project ini
ollama pull llama3.1

# RAM 8 GB — alternatif lebih ringan
ollama pull mistral
```

### 7. Buat tabel database

```bash
docker exec -it n8n-ai-project-postgres-1 psql -U n8nuser -d n8ndb
```

```sql
CREATE TABLE content_ideas (
  id SERIAL PRIMARY KEY,
  judul TEXT NOT NULL,
  link TEXT,
  skor INTEGER,
  alasan TEXT,
  status VARCHAR(20) DEFAULT 'new',
  created_at TIMESTAMP DEFAULT NOW()
);
\q
```

### 8. Akses n8n & import workflow

```
http://localhost:5678
```

Buat akun owner, lalu import workflow dari folder `/workflows`.

### 9. Setup Telegram Bot

1. Buka [@BotFather](https://t.me/BotFather) → `/newbot`
2. Simpan **Bot Token**
3. Dapatkan **Chat ID** via `https://api.telegram.org/bot<TOKEN>/getUpdates`
4. Masukkan di node Telegram dalam n8n

---

## ⚙️ Konfigurasi

Sesuaikan nilai berikut di `docker-compose.yml`:

```yaml
POSTGRES_PASSWORD: ganti_dengan_password_aman
N8N_BASIC_AUTH_USER: admin
N8N_BASIC_AUTH_PASSWORD: ganti_dengan_password_aman
```

### RSS Feed Sources

Default:
```
https://techcrunch.com/feed/
```

Alternatif:
```
https://www.theverge.com/rss/index.xml
https://feeds.arstechnica.com/arstechnica/technology-lab
https://www.wired.com/feed/rss
```

---

## 📁 Struktur Project

```
n8n-ai-project/
├── docker-compose.yml      # Konfigurasi semua Docker service
├── README.md               # Dokumentasi project
├── .gitignore              # Exclude data sensitif dari Git
├── n8n_data/               # Data & credentials n8n (auto-generated, git-ignored)
├── postgres_data/          # Data PostgreSQL (auto-generated, git-ignored)
└── workflows/              # Export JSON workflow n8n
    ├── workflow-1-content-research-bot.json
    ├── workflow-2-ai-writer-pipeline.json
    └── workflow-3-human-in-loop-review.json   (coming soon)
```

---

## 🗺️ Roadmap

- [x] **Workflow 1** — Content Research Bot (RSS → AI Scoring → Filter → PostgreSQL)
- [x] **Workflow 2** — AI Writer Pipeline (DB → Llama 3.1 → Draft Artikel → Telegram)
- [ ] **Workflow 3** — Human-in-loop Review (Telegram approval → Auto publish)
- [ ] **Workflow 4** — Analytics & Weekly Report (Statistik → AI insight → Telegram)
- [ ] **WordPress integration** — Auto publish artikel yang diapprove
- [ ] **Multi-source RSS** — Gabungkan 5+ feed dengan deduplication otomatis

---

## 🔧 Perintah Berguna

```bash
# Nyalakan semua service
docker compose up -d

# Matikan semua service
docker compose down

# Lihat log n8n secara real-time
docker compose logs n8n --follow

# Update semua image ke versi terbaru
docker compose pull && docker compose up -d

# Restart service tertentu
docker compose restart n8n

# Cek penggunaan resource
docker stats

# Akses database langsung
docker exec -it n8n-ai-project-postgres-1 psql -U n8nuser -d n8ndb

# Lihat 5 artikel terbaru di database
docker exec -it n8n-ai-project-postgres-1 psql -U n8nuser -d n8ndb -c \
  "SELECT id, judul, skor, status FROM content_ideas ORDER BY skor DESC LIMIT 5;"
```

---

## ❓ Troubleshooting

**n8n tidak bisa connect ke Ollama**
Gunakan `http://host.docker.internal:11434` bukan `http://localhost:11434` di dalam node n8n.

**Container gagal start**
Cek log dengan `docker compose logs` dan pastikan port 5678 dan 5432 tidak dipakai aplikasi lain.

**Model AI lambat merespons**
Normal untuk RAM 8 GB. Gunakan model `mistral` sebagai alternatif yang lebih ringan.

**WSL2 error saat install Docker**
Jalankan `wsl --install` di PowerShell Administrator, lalu restart Windows.

**Duplikat artikel di database**
Jalankan workflow 1 hanya sekali per hari sesuai jadwal. Jika test manual, hapus data lama dulu:
```sql
DELETE FROM content_ideas WHERE created_at::date = CURRENT_DATE;
```

**Telegram error karakter spesial**
Gunakan Parse Mode `Markdown (Legacy)` bukan `MarkdownV2` di node Telegram.

---

## 📄 Lisensi

Project ini dirilis di bawah lisensi [MIT](LICENSE). Bebas digunakan, dimodifikasi, dan didistribusikan untuk keperluan personal maupun komersial.

---

## 👨‍💻 Developer

**Al Fitra Nur Ramadhan**
Builder · Automator · Lifelong Learner

[![GitHub](https://img.shields.io/badge/GitHub-alfitranurr-181717?style=flat-square&logo=github)](https://github.com/alfitranurr)

---

<div align="center">
  <sub>Built with ❤️ using n8n · Ollama · Docker · PostgreSQL · Llama 3.1</sub><br>
  <sub>100% Self-Hosted · 100% Free · 100% Private</sub>
</div>