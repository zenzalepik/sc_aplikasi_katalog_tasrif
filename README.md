# 📖 Aplikasi Katalog Tasrif - Fi'il Arab

Aplikasi web sederhana untuk belajar kata kerja (Fi'il) bahasa Arab dengan sistem tasrif.

## ✨ Fitur

- **Dua Tab**: Tab 1 dan Tab 2 dengan kategori kata kerja yang berbeda
- **Pencarian Global**: Fitur pencarian real-time yang mencari dari **SEMUA tab sekaligus** (baik dalam bahasa Indonesia atau Arab)
  - Saat pencarian aktif, tab otomatis disembunyikan
  - Hasil search menampilkan data dari semua file JSON
  - Clear search untuk kembali ke mode tab
- **Tampilan 3 Bentuk Fi'il**:

  - Fi'il Māḍī (Lampau)
  - Fi'il Muḍhāri' (Sekarang/Akan Datang)
  - Fi'il Amr (Perintah)
- **Nomor Urut**: Setiap baris diberi nomor urut otomatis untuk memudahkan referensi

- **Desain Responsif**: Tampilan yang optimal di desktop maupun mobile
- **Animasi Smooth**: Transisi dan animasi yang halus untuk pengalaman pengguna yang lebih baik

## 🚀 Cara Menggunakan

### Metode 1: Dengan Server Lokal (Direkomendasikan)
1. Buka terminal/command prompt di folder project
2. Jalankan: `python -m http.server 8000`
3. Buka browser dan akses: `http://localhost:8000/index.html`

### Metode 2: Buka Langsung
1. **Buka file `index.html`** di browser modern (Chrome, Firefox, Edge)
2. **Navigasi antar tab** dengan mengklik tombol "Tab 1" atau "Tab 2"
3. **Gunakan kotak pencarian** untuk mencari kata kerja dari **semua data** (bukan per tab)
4. **Clear pencarian** untuk kembali ke mode tab


## 📁 Struktur Project

```
sc_aplikasi_katalog_tasrif/
├── index.html              # File utama aplikasi
├── data/
│   ├── data-tab1.json     # Data kategori 1 (10 kata kerja)
│   └── data-tab2.json     # Data kategori 2 (10 kata kerja)
└── README.md              # Dokumentasi
```

## 📝 Format Data JSON

Setiap file JSON berisi array dari objek dengan format:

```json
{
  "arti": "Menulis",
  "fiil_amr": "اُكْتُبْ",
  "fiil_mudhari": "يَكْتُبُ",
  "fiil_madhi": "كَتَبَ"
}
```

## 🎨 Teknologi yang Digunakan

- **HTML5**: Struktur halaman
- **Tailwind CSS**: Styling dan responsivitas
- **JavaScript (Vanilla)**: Logika aplikasi dan interaktivitas
- **Google Fonts**: 
  - Amiri (untuk teks Arab)
  - Inter (untuk teks Latin)

## 📱 Browser Support

Aplikasi ini mendukung semua browser modern:
- ✅ Chrome
- ✅ Firefox
- ✅ Safari
- ✅ Edge

## 🔧 Menambah Data

Untuk menambah data kata kerja:

1. Buka file `data/data-tab1.json` atau `data/data-tab2.json`
2. Tambahkan objek baru dengan format yang sama
3. Simpan file
4. Refresh halaman di browser

Contoh:
```json
{
  "arti": "Berlari",
  "fiil_amr": "اِجْرِ",
  "fiil_mudhari": "يَجْرِي",
  "fiil_madhi": "جَرَى"
}
```

## 📚 Kategori Kata Kerja

### Tab 1
Berisi 10 kata kerja dasar seperti menulis, membaca, minum, makan, dll.

### Tab 2

Berisi 10 kata kerja tambahan seperti mendengar, berbicara, bermain, bekerja, dll.

## 🎯 Pengembangan Selanjutnya

Beberapa ide untuk pengembangan:
- [ ] Tambah lebih banyak kategori
- [ ] Fitur audio untuk pelafalan
- [ ] Quiz interaktif
- [ ] Mode gelap (dark mode)
- [ ] Export data ke PDF
- [ ] Bookmark kata favorit

## 📄 Lisensi

Project ini bebas digunakan untuk keperluan pendidikan.

---

**Selamat Belajar Bahasa Arab! 🌟**
