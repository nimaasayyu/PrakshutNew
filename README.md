# SUTRIS TERBARU — Plotting Koordinat ke Grid

Aplikasi web satu-file untuk memplot koordinat titik tinggi (X, Y, Z) ke grid, lalu menyambungkannya menjadi **kontur** secara bertahap. Berjalan sepenuhnya di browser, tanpa server dan tanpa instalasi.

**Demo:** https://nimaasayyu.github.io/SUTRIS-TERBARU/

## Fitur

- Input data koordinat (tempel teks atau buka berkas)
- Skala gambar: Auto, 1:200, 1:250, 1:300, 1:500, 1:1000
- 5 tahap kerja: Layout, Grid bantu, Plot titik, Final, Sambung (kontur)
- Tutorial kontur interaktif langkah demi langkah (interval default 0,125 m)
- Undo / Redo dan simpan otomatis di browser
- Ekspor: PDF, PNG (per tahap atau semua), HTML interaktif, CSV, dan proyek JSON

## Cara pakai

**Online:** buka tautan demo di atas.

**Lokal:** unduh repo ini lalu buka `index.html` di browser, atau jalankan server sederhana:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

## Format data

Lihat [docs/FORMAT-DATA.md](docs/FORMAT-DATA.md) dan contoh di [examples/contoh-koordinat.csv](examples/contoh-koordinat.csv).

## Struktur repo

```
.
├── index.html                  # aplikasi utama (satu berkas)
├── examples/                   # contoh data
├── docs/                       # dokumentasi
├── .github/
│   ├── workflows/pages.yml     # deploy otomatis ke GitHub Pages
│   ├── ISSUE_TEMPLATE/         # template laporan bug & permintaan fitur
│   └── PULL_REQUEST_TEMPLATE.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Catatan teknis

- Satu berkas HTML dengan CSS dan JavaScript di dalamnya.
- Dependensi eksternal: [SheetJS](https://sheetjs.com/) (`xlsx 0.18.5`) via cdnjs. Perlu internet saat pertama dibuka, kecuali kamu menyalinnya ke repo.
- Data proyek tersimpan di `localStorage` browser masing-masing. Gunakan **Simpan file → Proyek lengkap (JSON)** untuk cadangan.

## Kontribusi

Lihat [CONTRIBUTING.md](CONTRIBUTING.md).

## Lisensi

[MIT](LICENSE)
