# 🤖 Employee Onboarding Bot

Bot Telegram berbasis AI untuk membantu karyawan baru PT Integrasi Aviasi Solusi mendapatkan informasi onboarding secara otomatis dan cepat.

---

## 📋 Deskripsi

Employee Onboarding Bot adalah workflow n8n yang menggunakan AI Agent untuk menjawab pertanyaan karyawan baru PT Integrasi Aviasi Solusi secara otomatis melalui Telegram. Bot ini mampu mengenali jenis pertanyaan dan mengarahkannya ke agent yang tepat sesuai kategori.

### Fitur Utama
- Sambutan otomatis untuk karyawan baru
- Klasifikasi pertanyaan secara otomatis ke 4 kategori
- Jawaban spesifik sesuai topik pertanyaan
- Integrasi langsung dengan Telegram

---

## 🏗️ Arsitektur Workflow

```
Telegram Trigger
      ↓
AI Agent Classifier
      ↓
Switch Node (5 branch)
  ├── greeting      → Data Greeting Node  ──────────────┐
  ├── administrative → AI Agent Administrative ──────────┤
  ├── it_support    → AI Agent IT Support   ─────────────┤→ Merge → Send Telegram
  ├── hr_policy     → AI Agent HC Policy   ──────────────┤
  └── general_info  → AI Agent General Info ─────────────┘
```

---

## 🧩 Deskripsi Setiap Node

| Node | Fungsi |
|---|---|
| **Telegram Trigger** | Menerima pesan masuk dari user via Telegram |
| **AI Agent Classifier** | Mendeteksi intent pesan dan memberi sambutan awal |
| **Switch Node** | Routing pesan ke branch yang sesuai berdasarkan intent |
| **Data Greeting** | Meneruskan teks sambutan dari Classifier langsung ke Telegram |
| **AI Agent Administrative** | Menjawab pertanyaan seputar dokumen, absensi, ID card |
| **AI Agent IT Support** | Menjawab pertanyaan seputar laptop, email, akses sistem |
| **AI Agent HC Policy** | Menjawab pertanyaan seputar gaji, cuti, benefit, peraturan |
| **AI Agent General Info** | Menjawab pertanyaan seputar lokasi, jadwal, budaya perusahaan |
| **Merge Node** | Menyatukan output dari semua branch |
| **Send a text message** | Mengirimkan jawaban final ke user via Telegram |

---

## 🚀 Cara Menggunakan

### Prasyarat
- n8n instance (self-hosted atau cloud)
- Telegram Bot Token (dari @BotFather)
- API Key untuk model AI (OpenRouter atau Google Gemini)

### Setup

1. **Import workflow** — Upload file JSON workflow ke n8n
2. **Konfigurasi Telegram**
   - Masukkan Bot Token di node Telegram Trigger
   - Masukkan Bot Token di node Send a text message
3. **Konfigurasi AI Model**
   - Masukkan API Key OpenRouter atau Google Gemini di setiap node model
4. **Aktifkan workflow** — Toggle workflow menjadi Active

### Cara Pakai
1. Buka Telegram, cari bot kamu
2. Kirim pesan `/start` atau sapaan seperti `Halo`
3. Bot akan menyambut dan menanyakan kebutuhan kamu
4. Ketik pertanyaan seputar onboarding
5. Bot akan menjawab sesuai kategori pertanyaan

---

## 🧪 Test Cases

Gunakan 5 pertanyaan berikut untuk menguji setiap branch:

### Branch: Greeting
| # | Pertanyaan | Expected Response |
|---|---|---|
| 1 | `Halo` | Sambutan hangat + pilihan menu |
| 2 | `Hai, saya karyawan baru` | Sambutan hangat + pilihan menu |

### Branch: Administrative
| # | Pertanyaan | Expected Response |
|---|---|---|
| 1 | `Dokumen apa yang harus saya bawa hari pertama?` | Daftar dokumen lengkap |
| 2 | `Bagaimana cara isi form absensi?` | Panduan aplikasi MyHR |
| 3 | `Kapan ID card saya jadi?` | Info 3-5 hari kerja |

### Branch: IT Support
| # | Pertanyaan | Expected Response |
|---|---|---|
| 1 | `Bagaimana cara setup email kantor?` | Panduan login email |
| 2 | `Aplikasi apa saja yang harus diinstall?` | Daftar aplikasi wajib |
| 3 | `Bagaimana jika saya lupa password?` | Kontak IT Support |

### Branch: HC Policy
| # | Pertanyaan | Expected Response |
|---|---|---|
| 1 | `Kapan gaji pertama saya cair?` | Info tanggal 25 + prorata |
| 2 | `Berapa jatah cuti tahunan saya?` | Info 12 hari cuti |
| 3 | `Apa saja benefit karyawan?` | Daftar benefit lengkap |

### Branch: General Info
| # | Pertanyaan | Expected Response |
|---|---|---|
| 1 | `Dimana lokasi kantor?` | Alamat + info MRT |
| 2 | `Jam kerja kantor jam berapa?` | Info jam 08.00–17.00 |
| 3 | `Bagaimana jadwal orientasi minggu pertama?` | Jadwal hari 1–5 |

---

## 📁 Struktur File

```
employee-onboarding-bot/
├── README.md                  ← dokumentasi ini
└── workflow.json              ← export workflow n8n
```

---

## ⚙️ Konfigurasi Switch Node

Switch Node menggunakan expression berikut untuk routing:

```
Value  : {{ $json.output }}
Mode   : Rules
```

| Branch | Kondisi |
|---|---|
| greeting | `{{ ["administrative","it_support","hr_policy","general_info"].every(i => !$json.output.includes(i)) }}` is equal to `true` |
| administrative | Contains `administrative` |
| it_support | Contains `it_support` |
| hr_policy | Contains `hr_policy` |
| general_info | Contains `general_info` |

---

## 🤝 Kontribusi

Untuk menambahkan FAQ baru, cukup edit bagian **BASIS PENGETAHUAN** di system prompt AI Agent yang sesuai.

Untuk menambahkan kategori baru:
1. Tambahkan intent baru di system prompt Classifier
2. Tambahkan rule baru di Switch Node
3. Buat AI Agent baru dengan system prompt kategori tersebut
4. Sambungkan ke Merge Node

---

## 📄 Lisensi

MIT License — bebas digunakan dan dimodifikasi.
