> [!NOTE]
> **Arsip Historis & Proyek Pembelajaran:** Repositori ini dipertahankan sebagai arsip eksperimen pengembangan gim **Catur berbasis Web & logika AI murni** menggunakan **HTML5, CSS3, dan Vanilla JavaScript** tanpa framework atau dependensi eksternal.

# Catur — Browser Chess & Modular AI Edition

Koleksi dua implementasi permainan catur melawan AI yang berjalan langsung di browser menggunakan HTML, CSS, dan Vanilla JavaScript. Proyek ini mengeksplorasi implementasi aturan langkah bidak catur, promosi pion, riwayat langkah, dan algoritma evaluasi papan pada sisi klien.

---

## Fitur Utama

- **Edisi Full Chess (`catur.html`):** Implementasi satu berkas (*single-file*) dengan tema gelap, papan grid 8x8 interaktif, penandaan langkah sah (*move*) dan tangkapan (*capture*), modal promosi pion (`promoModal`), daftar riwayat langkah (`#moves`), dan pilihan tingkat permainan AI.
- **Edisi Modular Glassmorphism (`catur-ai/`):** Pemisahan bersih `index.html`, `style.css` (gaya *glassmorphism* biru-perak dengan *backdrop-filter*), dan `script.js` yang menyorot langkah sah serta langkah terakhir AI.

---

## Tech Stack & Arsitektur Singkat

- **Bahasa & Markup:** HTML5, CSS3 (*CSS Grid / Flexbox / Backdrop-filter*), Vanilla JavaScript (ES5/ES6 DOM Manipulation)
- **Dependensi Eksternal:** Tidak ada (*zero dependencies*, berjalan offline di browser)

```text
Catur/
├── catur.html            # Edisi Full Chess (single-file HTML/CSS/JS + panel riwayat langkah)
├── catur-ai/
│   ├── index.html        # Halaman utama edisi modular Glassmorphism
│   ├── style.css         # Stylesheet tema glassmorphism
│   ├── script.js         # Mesin logika papan & AI langkah catur
│   └── readme.md         # Dokumentasi singkat edisi catur-ai
├── .gitignore
└── LICENSE               # Lisensi BSD 3-Clause
```

---

## Prasyarat & Cara Menjalankan Lokal

1. **Prasyarat:** Web browser modern apa saja (Chrome, Firefox, Edge, Safari).
2. **Menjalankan:**
   ```bash
   git clone https://github.com/zhayyn/Catur.git
   cd Catur
   ```
   Buka langsung berkas `catur.html` atau `catur-ai/index.html` di browser Anda (atau sajikan lewat server statis seperti `npx serve .`).

---

## Screenshots / Demo

| Edisi | Pratinjau |
| :--- | :--- |
| Full Chess (`catur.html`) | *(Tambahkan screenshot di sini)* |
| Chess Engine Glassmorphism (`catur-ai/`) | *(Tambahkan screenshot di sini)* |

---

## Lisensi

Proyek ini menggunakan lisensi [BSD 3-Clause](LICENSE).
