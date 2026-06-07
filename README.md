# 🤖 AI Content Research & Publishing Engine

> Sistem otomatisasi konten end-to-end berbasis AI yang berjalan sepenuhnya secara lokal — gratis, privat, dan tidak bergantung pada API berbayar.

[![n8n](https://img.shields.io/badge/n8n-workflow_automation-EA4B71?style=flat-square&logo=n8n)](https://n8n.io)
[![Docker](https://img.shields.io/badge/Docker-containerized-2496ED?style=flat-square&logo=docker)](https://docker.com)
[![Ollama](https://img.shields.io/badge/Ollama-local_LLM-000000?style=flat-square)](https://ollama.com)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![Self Hosted](https://img.shields.io/badge/self--hosted-100%25-1D9E75?style=flat-square)]()

---

## 📌 Tentang Project

**AI Content Research & Publishing Engine** adalah sistem otomatisasi yang mengumpulkan artikel terbaru dari sumber-sumber teknologi terpercaya, mengevaluasi relevansinya menggunakan model AI lokal (Llama 3.1), dan mengirimkan ringkasan beserta skor relevansi langsung ke Telegram — setiap hari secara otomatis.

Seluruh stack berjalan di atas Docker di komputer lokal. Tidak ada data yang dikirim ke server pihak ketiga. Tidak ada biaya API bulanan.

---

## 🎯 Latar Belakang

Membuat konten digital yang relevan membutuhkan riset harian yang konsisten. Proses ini memakan waktu dan tenaga — membuka banyak sumber berita, menyaring mana yang relevan, lalu mencatat ide. Pekerjaan repetitif seperti ini ideal untuk diotomasi.

Solusi berbayar seperti Jasper, Surfer SEO, atau ChatGPT Plus membutuhkan langganan bulanan yang tidak selalu terjangkau. Project ini hadir sebagai alternatif: stack open-source yang sepenuhnya self-hosted, dengan kemampuan AI yang setara, tanpa biaya operasional.

---

## ✨ Fitur Utama

- **Riset otomatis harian** — Mengambil artikel terbaru dari RSS feed teknologi setiap pagi
- **Penilaian AI lokal** — Llama 3.1 mengevaluasi relevansi tiap artikel dengan skor 1–10 dan alasan singkat
- **Notifikasi Telegram real-time** — Hasil kuratasi langsung dikirim ke bot Telegram pribadi
- **100% self-hosted** — Semua data tersimpan di komputer sendiri, nol ketergantungan cloud
- **Biaya operasional $0** — Tidak ada API key berbayar, tidak ada langganan bulanan
- **Modular & mudah dikembangkan** — Setiap workflow berdiri sendiri dan bisa dimodifikasi bebas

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
│  │   │          │        │              │             │   │
│  │   └────┬─────┘        └──────────────┘             │   │
│  │        │                                            │   │
│  └────────┼────────────────────────────────────────────┘   │
│           │                                                  │
│           │ host.docker.internal:11434                       │
│           ▼                                                  │
│   ┌───────────────┐                                         │
│   │    Ollama     │  ← Llama 3.1 (4.9 GB, lokal)           │
│   │   :11434      │                                         │
│   └───────────────┘                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                          │
                          │ HTTPS (Telegram API)
                          ▼
                  ┌───────────────┐
                  │   Telegram    │
                  │   Bot API     │
                  └───────────────┘
```

---

## 🔄 Alur Workflow 1 — Content Research Bot

```
┌─────────────────┐
│  Schedule       │
│  Trigger        │  ← Setiap hari jam 06.00
│  (06:00 daily)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  HTTP Request   │
│  GET RSS Feed   │  ← TechCrunch (artikel teknologi & AI terbaru)
│  (XML format)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  XML Node       │
│  XML → JSON     │  ← Parse RSS feed menjadi data terstruktur
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Split Out      │
│  Per artikel    │  ← Pisah tiap artikel menjadi item terpisah
└────────┬────────┘
         │ (N items)
         ▼
┌─────────────────┐
│  HTTP Request   │
│  POST Ollama    │  ← Kirim judul ke Llama 3.1 untuk scoring
│  /api/generate  │     "SKOR: X | ALASAN: ..."
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Telegram       │
│  Send Message   │  ← Kirim notifikasi ke bot pribadi
│  (per artikel)  │
└─────────────────┘
```

---

## 🛠️ Tech Stack

| Komponen | Teknologi | Versi | Fungsi |
|---|---|---|---|
| Workflow Engine | n8n | Latest | Orkestrasi semua automation |
| AI / LLM | Ollama + Llama 3.1 | 8B | Evaluasi & generate konten lokal |
| Database | PostgreSQL | 15 | Simpan workflow data & eksekusi log |
| Notification | Telegram Bot API | — | Deliver hasil riset ke user |
| Container | Docker + Compose | Latest | Isolasi & manajemen service |
| OS | Windows 10/11 (WSL2) | — | Host environment |

---

## 📋 Prasyarat

| Kebutuhan | Minimum | Direkomendasikan |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| RAM | 8 GB | 16 GB |
| Storage | 20 GB kosong | 40 GB kosong |
| WSL2 | Aktif | Aktif |
| Docker Desktop | Terinstall | Versi terbaru |

---

## 🚀 Instalasi

### 1. Clone repository

```bash
git clone https://github.com/alfitranurr/n8n-ai-project.git
cd n8n-ai-project
```

### 2. Jalankan Docker Compose

```bash
docker compose up -d
```

Docker akan mengunduh semua image yang dibutuhkan (~500 MB). Tunggu hingga selesai.

### 3. Verifikasi service berjalan

```bash
docker compose ps
```

Semua service harus berstatus `Up`.

### 4. Install Ollama & download model

Download Ollama dari [ollama.com](https://ollama.com), lalu jalankan:

```bash
# Untuk RAM 8 GB
ollama pull mistral

# Untuk RAM 16 GB (lebih akurat)
ollama pull llama3.1
```

### 5. Akses n8n

```
http://localhost:5678
```

Buat akun owner pada setup pertama, lalu import workflow dari folder `/workflows`.

---

## ⚙️ Konfigurasi

### Environment Variables

Sesuaikan nilai berikut di `docker-compose.yml` sebelum deploy:

```yaml
POSTGRES_PASSWORD: ganti_dengan_password_aman
N8N_BASIC_AUTH_USER: admin
N8N_BASIC_AUTH_PASSWORD: ganti_dengan_password_aman
```

### Telegram Bot

1. Buat bot baru via [@BotFather](https://t.me/BotFather) → `/newbot`
2. Simpan **Bot Token** yang diberikan
3. Dapatkan **Chat ID** via `https://api.telegram.org/bot<TOKEN>/getUpdates`
4. Masukkan kedua nilai tersebut di node Telegram dalam n8n

### RSS Feed Sources

Default feed yang digunakan di Workflow 1:

```
https://techcrunch.com/feed/
```

Feed alternatif yang bisa ditambahkan:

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
├── n8n_data/               # Data & credentials n8n (auto-generated)
├── postgres_data/          # Data PostgreSQL (auto-generated)
└── workflows/              # Export JSON workflow n8n
    ├── workflow-1-content-research-bot.json
    ├── workflow-2-ai-writer-pipeline.json        (coming soon)
    └── workflow-3-human-in-loop-review.json      (coming soon)
```

---

## 🗺️ Roadmap

- [x] **Workflow 1** — Content Research Bot (RSS → AI Scoring → Telegram)
- [ ] **Workflow 2** — AI Writer Pipeline (Brief → Llama 3.1 → Draft artikel)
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
```

---

## ❓ Troubleshooting

**n8n tidak bisa connect ke Ollama**
Gunakan `http://host.docker.internal:11434` bukan `http://localhost:11434` di dalam node n8n.

**Container gagal start**
Cek log dengan `docker compose logs` dan pastikan port 5678 dan 5432 tidak dipakai aplikasi lain.

**Model AI lambat merespons**
Normal untuk RAM 8 GB. Gunakan model `mistral` yang lebih ringan dibanding `llama3.1`.

**WSL2 error saat install Docker**
Jalankan `wsl --install` di PowerShell Administrator, lalu restart Windows.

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
  <sub>Built with ❤️ using n8n · Ollama · Docker · Llama 3.1</sub><br>
  <sub>100% Self-Hosted · 100% Free · 100% Private</sub>
</div>