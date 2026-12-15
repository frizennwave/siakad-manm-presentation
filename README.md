# 🎞️ SIAKAD MA Nur Muhammad – Presentation

Slide presentasi berbasis web untuk proyek **SIAKAD MA Nur Muhammad**, sistem informasi akademik dan presensi berbasis QR Code yang dibangun dengan Laravel. Dibuat dengan HTML, CSS, dan JavaScript murni tanpa framework, sehingga cukup dibuka di browser.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

> Proyek Kelompok 5, mata kuliah **Pemrograman Web Lanjut**, Program Studi S1 Teknik Informatika, Universitas Hasyim Asy’ari (2026/2027).

---

## ✨ Fitur

- 14 slide dengan kanvas tetap 16:9 yang otomatis menyesuaikan ukuran layar
- Navigasi keyboard, tombol di layar, dan geser (swipe) di perangkat sentuh
- Transisi slide berarah (geser kiri/kanan) dan judul dengan garis bawah animasi
- Animasi bertahap dengan gaya berbeda per elemen: poin dari kiri, kartu muncul dengan efek kilap, baris dari kanan, diagram membesar, angka hasil pengujian dihitung naik
- Latar bergerak (cahaya melayang), logo berpendar, dan garis pindai pada kartu QR
- Diagram (use case, activity, ERD) bisa diperbesar dengan klik
- Penanda pembicara pada setiap slide, progress bar, dan nomor slide
- Satu berkas HTML (CSS, JS, dan gambar sudah tertanam), mendukung `prefers-reduced-motion`

## ⌨️ Kontrol

| Tombol | Fungsi |
|---|---|
| `→` `↓` `Spasi` `Enter` `PageDown` | Tampilkan poin berikutnya, atau pindah ke slide berikutnya |
| `←` `↑` `Backspace` `PageUp` | Sembunyikan poin terakhir, atau kembali ke slide sebelumnya |
| `Home` / `End` | Ke slide pertama / terakhir |
| `F` | Mode layar penuh |
| Klik gambar diagram | Perbesar; tombol apa pun menutupnya |
| Tombol ‹ › | Navigasi lewat layar |
| Geser kiri/kanan | Navigasi di perangkat sentuh |

## 📑 Isi Slide

1. **Pembuka** – judul, anggota, dan QR menuju repositori
2. **Latar belakang dan masalah**
3. **Tujuan pengembangan**
4. **Tiga peran pengguna** – Admin/Tata Usaha, Guru/Tendik, Siswa/Wali murid
5. **Analisis kebutuhan dan use case**
6. **Activity diagram**
7. **ERD dan basis data**
8. **Teknologi** – Laravel 13, Filament 5, Livewire 4, MySQL 8.4, Spatie + Shield, Sanctum, Sail + Vite + Tailwind, Pest + Playwright
9. **Pengujian dan QA**
10. **Hasil pengujian** – 13 Pass, 4 Fail dari 17 test case dieksekusi (cakupan 17 dari 71)
11. **Analisis empat test case Fail**
12. **Kesimpulan**
13. **Saran pengembangan**
14. **Penutup**

## 🚀 Menjalankan

Tidak perlu instalasi atau proses build.

```bash
git clone https://github.com/frizennwave/siakad-manm-presentation.git
cd siakad-manm-presentation
```

Buka `index.html` di browser, atau jalankan server lokal:

```bash
python -m http.server 8000
# buka http://localhost:8000
```

> Font **Inter** dan **Poppins** dimuat dari Google Fonts. Tanpa internet, tampilan memakai font bawaan sistem sebagai cadangan.

### Deploy ke GitHub Pages

1. Buka **Settings → Pages**
2. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`
3. Presentasi tersedia di `https://frizennwave.github.io/siakad-manm-presentation/`

## 🛠️ Kustomisasi

- **Menambah slide:** salin satu blok `<section>…</section>` di dalam `<main id="stage">`
- **Animasi bertahap:** beri class `r` pada elemen yang ingin muncul satu per satu
- **Nama pembicara:** atur atribut `data-who` pada `<section>`
- **Penghitung angka:** beri atribut `data-v` (nilai), `data-d` (jumlah desimal), dan `data-s` (akhiran) pada elemen `<strong>`
- **Warna:** ubah nilai warna langsung di bagian `<style>` (aksen utama `#2563eb` dan `#60a5fa`)

## 📁 Struktur

```
siakad-presentation/
├── index.html   # seluruh slide (HTML + CSS + JS)
└── README.md
```

## 🔗 Repositori Terkait

- Aplikasi SIAKAD (Laravel): <https://github.com/frizennwave/siakad-manm>

## 👥 Tim – Kelompok 5

| Nama | NIM |
|---|---|
| Mohamad Rifki Hanifudin | 2495114008 |
| Muhammad Tanzil Zakaria | 2495114037 |

---

<sub>#FTIUNHASY2026 #UNHASY #SIAKAD #Laravel</sub>
