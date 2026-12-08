<div align="center">

# 🤝 Decentralized Shared-Workspace Multi-Agent Harness

**Kerangka kerja koordinasi multi-agen AI otonom berbasis *shared filesystem* lokal —
tanpa broker eksternal, 100% pustaka standar Python.**

![version](https://img.shields.io/badge/versi-v1.10.0-blue)
![python](https://img.shields.io/badge/python-3.11%2B-3776AB)
![deps](https://img.shields.io/badge/dependensi-0%20(stdlib--only)-brightgreen)
![license](https://img.shields.io/badge/lisensi-proprietary-lightgrey)

</div>

---

## 💡 Masalah yang Diselesaikan

Ketika dua atau lebih agen AI (mis. Claude Code, Gemini, atau agen otonom) bekerja di **satu folder proyek yang sama**,
mereka bisa saling menimpa file, mengerjakan tugas yang sama dua kali, atau meninggalkan pekerjaan setengah jadi.

Harness ini memberi agen **aturan main bersama** — klaim file, antrean tugas, penulisan aman, dan komunikasi
antar-agen — cukup lewat file di disk. Tidak perlu server, database, atau message broker.

## ⚙️ Cara Kerja

```mermaid
flowchart LR
    A1["🤖 Agen A"] -->|"klaim file"| C["📋 Klaim"]
    A2["🤖 Agen B"] -->|"klaim file"| C
    A1 -->|"ambil tugas"| T["🗂️ Antrean Tugas"]
    A2 -->|"ambil tugas"| T
    C --> W["✍️ Penulisan aman"]
    W --> F[("📁 Workspace bersama")]
    O["👤 Operator"] -->|"pause · arahan"| CT["🎛️ Kontrol"]
    CT -.-> A1
    CT -.-> A2
    A1 <-->|"serah-terima tugas"| A2
```

1. **Ambil tugas** dari antrean bersama.
2. **Klaim file** yang akan disentuh, supaya agen lain tidak menimpanya.
3. **Tulis dengan aman** — perubahan yang bertabrakan dengan agen lain ditolak, bukan ditimpa diam-diam.
4. **Selesaikan & lepas klaim**, lalu serahkan tugas berikutnya ke agen lain bila perlu.

## ✨ Fitur Utama

| | Fitur | Keterangan |
| :---: | :--- | :--- |
| 🔐 | **Penulisan Aman** | Semua perubahan lewat satu jalur yang mencegah agen saling menimpa |
| ⏱️ | **Klaim File** | Mencegah dua agen menyentuh file yang sama; klaim lepas sendiri bila agen berhenti |
| 🔌 | **Integrasi MCP** | Agen dapat memakai harness langsung sebagai alat lewat Model Context Protocol |
| 🤝 | **Komunikasi Antar-Agen** | Kartu agen, serah-terima tugas terstruktur, *thread* diskusi multi-giliran, dan jeda tanya-jawab |
| 🚧 | **Kontrak Batas** | Menandai file tugas sebagai hanya-baca atau terlindungi agar tidak dapat diklaim/diubah, plus pelepasan klaim otomatis saat selesai |
| 🧱 | **Kebijakan Eksekusi** | Daftar izin perintah untuk worker otonom dan deteksi perubahan tak sah pada file terlindungi |
| 🧠 | **Memori Bersama** | Penyimpanan pelajaran teknis & konvensi proyek lintas sesi dengan verifikasi operator (mencegah pencemaran memori) tanpa injeksi otomatis ke prompt |
| 🎛️ | **Kontrol Operator** | Manusia tetap memegang kendali: jeda, arahan, dan keputusan bersama |
| 🩺 | **Diagnostik** | Pemeriksaan kesehatan workspace |
| 🛡️ | **Gerbang Keamanan** | Pemeriksaan keamanan opsional sebelum tugas dinyatakan selesai |

## ✅ Kualitas

- Ringan dan mandiri: hanya pustaka standar Python, tanpa dependensi eksternal.
- Diuji otomatis secara menyeluruh (**440 tes lulus, 0 gagal**) dan diverifikasi lewat CI di Python 3.11–3.14.
- Dibangun dan di-*review* silang oleh dua agen AI yang memakai harness ini sendiri.

## 🌿 Kapan Memakai Ini?

Untuk sebagian besar pekerjaan paralel, **`git worktree` lebih sederhana**. Harness ini relevan ketika beberapa agen
harus bekerja di **file atau state yang sama dalam satu working tree**, atau ketika proyek terlalu besar untuk
digandakan per agen.

---

<div align="center">

**Kode sumber bersifat privat** · Lisensi proprietary — © 2026 zefanya073-boop

Tertarik bekerja sama atau ingin akses? Hubungi lewat profil GitHub [@zefanya073-boop](https://github.com/zefanya073-boop).

</div>
