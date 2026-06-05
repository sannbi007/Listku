# ListKu ✍️ — Checklist & Kosakata Jepang N5/N4

Aplikasi web progresif (PWA) untuk **checklist harian** dan **hafalan kosakata Bahasa Jepang** level N5 dan N4. Dapat dipasang sebagai aplikasi di HP dan komputer.

## ✨ Fitur Utama

### 📋 Checklist
- Buat beberapa list sekaligus dengan ikon & nama kustom
- Centang item, progress bar otomatis
- Keyboard Jepang terintegrasi (Hiragana, Katakana, Kanji)
- 5 tema warna: Gugur, Sakura, Laut, Hutan, Malam

### 🈶 Kosakata Jepang
- **80 kata N5** + **80 kata N4** bawaan (siap pakai)
- **Flashcard bergambar** — foto dari Unsplash sesuai konteks kata
- **Kuis pilihan ganda** — JP→Indonesia, Indonesia→JP, Gambar→JP
- **Latihan menulis** — kanvas sentuh untuk coret-coret kanji/kana
- **Pelacak hafalan** — tandai Belum / Hampir / Hafal per kata
- Ringkasan statistik hafalan real-time
- Filter per level (N5/N4) atau per kategori

## 🚀 Deploy ke GitHub Pages

### Langkah 1 — Buat Repository
1. Buka [github.com/sannbi007](https://github.com/sannbi007)
2. Klik **New repository**
3. Nama: `listku` (atau nama apa pun)
4. Pilih **Public**, lalu klik **Create repository**

### Langkah 2 — Upload File
Upload 3 file ini ke repository:
- `index.html`
- `manifest.json`
- `README.md`

Bisa via tombol **"Add file → Upload files"** di halaman repository.

### Langkah 3 — Aktifkan GitHub Pages
1. Masuk ke **Settings** repository
2. Klik **Pages** di sidebar kiri
3. Pada **Source**, pilih branch `main`, folder `/ (root)`
4. Klik **Save**
5. Tunggu 1–2 menit, lalu buka URL:
   ```
   https://sannbi007.github.io/listku/
   ```

### Langkah 4 — Pasang sebagai Aplikasi (PWA)
**Android (Chrome):**
Buka URL → ketuk ikon menu (⋮) → **"Add to Home Screen"** → Instal

**iPhone (Safari):**
Buka URL → ketuk ikon Share → **"Add to Home Screen"** → Add

**Komputer (Chrome/Edge):**
Buka URL → klik ikon instal di address bar → Instal

## 📂 Struktur File

```
listku/
├── index.html      ← Aplikasi utama (semua kode ada di sini)
├── manifest.json   ← Konfigurasi PWA
└── README.md       ← Panduan ini
```

## 🗂 Kosakata Bawaan

| Level | Jumlah | Kategori |
|-------|--------|----------|
| N5    | ~65 kata | Kata Benda, Kata Kerja, Kata Sifat, Ungkapan, Warna, Waktu, Alam, Makanan |
| N4    | ~80 kata | Kata Kerja, Kata Benda, Kata Sifat, Kata Keterangan |

## 💡 Tips Penggunaan

1. Mulai dari **Flashcard N5** — tap kartu untuk lihat arti, lalu tandai status hafalan
2. Setelah N5 agak lancar, muat **N4** dan filter per level
3. Gunakan **Kuis** setiap hari untuk mengulang
4. **Latihan Tulis** bantu melatih ingatan otot untuk kanji
5. Semua data tersimpan otomatis di browser (localStorage)

---
Dibuat dengan ❤️ untuk pelajar Bahasa Jepang Indonesia
