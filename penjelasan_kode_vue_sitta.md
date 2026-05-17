# Penjelasan Kode Project Vue.js SITTA UT

Dokumen ini menjelaskan project Vue.js berdasarkan kriteria penilaian tugas: struktur proyek, data binding, directive, conditional rendering, computed/methods, watchers, form dan validasi, serta kreativitas interface.

## 1. Ringkasan Struktur Project

```text
tugas2-vue-ut/
├── index.html              # halaman utama / landing page
├── stok.html               # halaman manajemen stok bahan ajar
├── tracking.html           # halaman tracking Delivery Order
├── css/
│   └── style.css           # seluruh styling aplikasi
└── js/
    ├── dataBahanAjar.js    # dummy data bersama
    ├── stok-app.js         # logika Vue halaman stok
    └── tracking-app.js     # logika Vue halaman tracking
```

## 2. Kesesuaian dengan Kriteria Penilaian

- **1.1 Arsitektur dan Struktur Proyek Vue.js:** Project dipisah menjadi HTML, CSS, dan JavaScript. File data dummy dipisahkan dari logika halaman stok dan tracking, sehingga struktur lebih rapi dan mudah dipahami.
- **1.2 Data Binding, Directive, dan List Rendering:** Digunakan mustache `{{ }}`, `v-text`, `v-html`, `v-bind` shorthand `:`, `v-model`, dan `v-for` untuk menampilkan daftar stok, daftar DO, opsi dropdown, serta data detail.
- **1.3 Conditional:** Digunakan `v-if`, `v-else-if`, `v-else`, dan `v-show` untuk menampilkan status kosong/menipis/aman, modal, pesan error, detail DO, dan elemen berdasarkan kondisi.
- **1.4 Computed dan Methods:** Computed dipakai untuk filter, sort, statistik, total harga, nomor DO otomatis. Methods dipakai untuk aksi tombol, validasi, format harga/tanggal, tambah/edit data, dan toast.
- **1.5 Watchers:** Minimal 2 watcher tersedia. Halaman stok memantau `filterUpbjj`, `stok` secara deep, dan `filterKategori`. Halaman tracking memantau `formDO.paketKode`, `doList` secara deep, dan `formDO.ekspedisi`.
- **1.6 Formulir Input dan Validasi:** Form tambah/edit stok dan form tambah DO menggunakan input, select, date, textarea, validasi wajib isi, format kode/NIM, angka tidak negatif, dan duplikasi kode.
- **1.7 Kreativitas Interface:** Tampilan memakai navbar, hero, card, badge status, modal, toast notification, tabel responsif, filter panel, search, dan warna status agar nyaman digunakan.
- **1.8 Penjelasan Video:** Alur video disarankan dimulai dari struktur folder, halaman utama, fitur stok, fitur tracking, lalu pembuktian directive/computed/watcher/validasi.

## 3. Naskah Singkat untuk Video Penjelasan

> Aplikasi yang saya buat bernama SITTA UT, yaitu Sistem Informasi Tiras dan Transaksi Bahan Ajar. Project ini menggunakan Vue.js dengan struktur file yang dipisah menjadi HTML untuk tampilan, CSS untuk styling, JavaScript data untuk dummy data, dan JavaScript Vue untuk logika aplikasi. Pada halaman stok, saya menerapkan list rendering dengan `v-for`, data binding dengan `v-model` dan mustache, conditional rendering untuk status stok, computed property untuk filter dan statistik, serta watcher untuk memantau perubahan filter dan stok. Pada halaman tracking, saya menerapkan form tambah Delivery Order, validasi input NIM dan data pengiriman, computed untuk nomor DO otomatis serta total harga, dan watcher untuk memantau paket, ekspedisi, dan daftar DO. Interface dibuat dengan navbar, card, modal, badge, search, filter, dan toast agar pengguna mudah memahami status data.

## 4. Penjelasan Baris per Baris


### File: `index.html`

| Baris | Kode | Penjelasan |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Mendeklarasikan dokumen sebagai HTML5 supaya browser merender halaman dengan standar modern. |
| 2 | `<html lang="id">` | Membuka elemen HTML utama dan menetapkan bahasa halaman ke Indonesia. |
| 3 | `<head>` | Membuka bagian head yang berisi metadata, judul, dan link resource halaman. |
| 4 | `  <meta charset="UTF-8" />` | Menentukan encoding UTF-8 agar karakter Indonesia dan simbol tampil benar. |
| 5 | `  <meta name="viewport" content="width=device-width, initial-scale=1.0" />` | Mengatur viewport agar tampilan responsif di layar desktop maupun mobile. |
| 6 | `  <title>SITTA UT — Sistem Informasi Tiras & Transaksi Bahan Ajar</title>` | Menentukan judul tab browser untuk aplikasi SITTA UT. |
| 7 | `  <link rel="stylesheet" href="css/style.css" />` | Menghubungkan halaman HTML dengan file CSS eksternal untuk styling. |
| 8 | `</head>` | Menutup bagian head. |
| 9 | `<body>` | Membuka bagian body, yaitu area konten yang tampil ke pengguna. |
| 10 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 11 | `  <!-- Navbar -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 12 | `  <nav class="navbar">` | Membuka komponen navigasi utama aplikasi. |
| 13 | `    <a href="index.html" class="navbar-brand">` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 14 | `      <div class="logo-icon">📚</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 15 | `      <div class="brand-text">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 16 | `        <span class="brand-name">SITTA</span>` | Menampilkan teks kecil/ikon secara inline. |
| 17 | `        <span class="brand-sub">Universitas Terbuka</span>` | Menampilkan teks kecil/ikon secara inline. |
| 18 | `      </div>` | Menutup elemen div/container. |
| 19 | `    </a>` | Menutup elemen link. |
| 20 | `    <a href="stok.html" class="nav-link">📦 Stok Bahan Ajar</a>` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 21 | `    <a href="tracking.html" class="nav-link">🚚 Tracking DO</a>` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 22 | `  </nav>` | Menutup komponen navigasi utama. |
| 23 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 24 | `  <!-- Hero -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 25 | `  <section class="hero">` | Membuka section sebagai blok konten utama halaman. |
| 26 | `    <div class="hero-logo">📚</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 27 | `    <h1 class="hero-title">SITTA <span>UT</span></h1>` | Menampilkan judul utama halaman. |
| 28 | `    <p class="hero-sub">` | Menampilkan paragraf/deskripsi. |
| 29 | `      Sistem Informasi Tiras & Transaksi Bahan Ajar<br>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 30 | `      Universitas Terbuka — Platform pemesanan dan distribusi bahan ajar mahasiswa UT.` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 31 | `    </p>` | Menutup paragraf. |
| 32 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 33 | `    <div class="menu-grid">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 34 | `      <a href="stok.html" class="menu-card">` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 35 | `        <span class="menu-icon">📦</span>` | Menampilkan teks kecil/ikon secara inline. |
| 36 | `        <div class="menu-title">Stok Bahan Ajar</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 37 | `        <div class="menu-desc">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 38 | `          Kelola inventaris bahan ajar seluruh UT-Daerah. Monitor stok, status ketersediaan, dan tambah data baru.` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 39 | `        </div>` | Menutup elemen div/container. |
| 40 | `        <div class="menu-arrow">→</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 41 | `      </a>` | Menutup elemen link. |
| 42 | `      <a href="tracking.html" class="menu-card">` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 43 | `        <span class="menu-icon">🚚</span>` | Menampilkan teks kecil/ikon secara inline. |
| 44 | `        <div class="menu-title">Tracking DO</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 45 | `        <div class="menu-desc">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 46 | `          Lacak status Delivery Order bahan ajar secara real-time. Tambah DO baru dan monitor perjalanan pengiriman.` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 47 | `        </div>` | Menutup elemen div/container. |
| 48 | `        <div class="menu-arrow">→</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 49 | `      </a>` | Menutup elemen link. |
| 50 | `    </div>` | Menutup elemen div/container. |
| 51 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 52 | `    <div class="hero-footer">STSI4209 Tugas Praktik 2 — Vue.js \| Universitas Terbuka</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 53 | `  </section>` | Menutup section konten. |
| 54 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 55 | `</body>` | Menutup bagian body. |
| 56 | `</html>` | Menutup dokumen HTML. |

### File: `stok.html`

| Baris | Kode | Penjelasan |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Mendeklarasikan dokumen sebagai HTML5 supaya browser merender halaman dengan standar modern. |
| 2 | `<html lang="id">` | Membuka elemen HTML utama dan menetapkan bahasa halaman ke Indonesia. |
| 3 | `<head>` | Membuka bagian head yang berisi metadata, judul, dan link resource halaman. |
| 4 | `  <meta charset="UTF-8" />` | Menentukan encoding UTF-8 agar karakter Indonesia dan simbol tampil benar. |
| 5 | `  <meta name="viewport" content="width=device-width, initial-scale=1.0" />` | Mengatur viewport agar tampilan responsif di layar desktop maupun mobile. |
| 6 | `  <title>Stok Bahan Ajar — SITTA UT</title>` | Menentukan judul tab browser untuk aplikasi SITTA UT. |
| 7 | `  <link rel="stylesheet" href="css/style.css" />` | Menghubungkan halaman HTML dengan file CSS eksternal untuk styling. |
| 8 | `</head>` | Menutup bagian head. |
| 9 | `<body>` | Membuka bagian body, yaitu area konten yang tampil ke pengguna. |
| 10 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 11 | `  <!-- ════════════════════════════════════` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 12 | `       NAVBAR` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 13 | `  ════════════════════════════════════ -->` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 14 | `  <nav class="navbar">` | Membuka komponen navigasi utama aplikasi. |
| 15 | `    <a href="index.html" class="navbar-brand">` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 16 | `      <div class="logo-icon">📚</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 17 | `      <div class="brand-text">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 18 | `        <span class="brand-name">SITTA</span>` | Menampilkan teks kecil/ikon secara inline. |
| 19 | `        <span class="brand-sub">Universitas Terbuka</span>` | Menampilkan teks kecil/ikon secara inline. |
| 20 | `      </div>` | Menutup elemen div/container. |
| 21 | `    </a>` | Menutup elemen link. |
| 22 | `    <a href="stok.html" class="nav-link active">📦 Stok Bahan Ajar</a>` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 23 | `    <a href="tracking.html" class="nav-link">🚚 Tracking DO</a>` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 24 | `  </nav>` | Menutup komponen navigasi utama. |
| 25 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 26 | `  <!-- ════════════════════════════════════` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 27 | `       VUE APP ROOT` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 28 | `  ════════════════════════════════════ -->` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 29 | `  <div id="stok-app" v-cloak>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 30 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 31 | `    <!-- Toast Notifications -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 32 | `    <div class="toast-container">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 33 | `      <div` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 34 | `        v-for="toast in toasts"` | Menggunakan v-for untuk list rendering / perulangan data sesuai kebutuhan tampilan interaktif. |
| 35 | `        :key="toast.id"` | Menggunakan v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 36 | `        class="toast"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 37 | `        :class="'toast-' + toast.type"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 38 | `      >` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 39 | `        <span v-text="toast.message"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 40 | `      </div>` | Menutup elemen div/container. |
| 41 | `    </div>` | Menutup elemen div/container. |
| 42 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 43 | `    <!-- ── PAGE WRAPPER ── -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 44 | `    <div class="page-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 45 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 46 | `      <!-- Page Header -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 47 | `      <div class="page-header flex items-center justify-between">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 48 | `        <div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 49 | `          <div class="page-title">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 50 | `            <span class="title-icon">📦</span>` | Menampilkan teks kecil/ikon secara inline. |
| 51 | `            <span v-text="'Stok Bahan Ajar'"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 52 | `          </div>` | Menutup elemen div/container. |
| 53 | `          <p class="page-subtitle">Manajemen inventaris bahan ajar seluruh UT-Daerah</p>` | Menampilkan paragraf/deskripsi. |
| 54 | `        </div>` | Menutup elemen div/container. |
| 55 | `        <button class="btn btn-primary" @click="bukaModalTambah">` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 56 | `          ＋ Tambah Bahan Ajar` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 57 | `        </button>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 58 | `      </div>` | Menutup elemen div/container. |
| 59 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 60 | `      <!-- ── STATISTIK RINGKASAN ── -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 61 | `      <div class="stats-grid">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 62 | `        <div class="stat-card stat-total">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 63 | `          <div class="stat-label">Total Bahan Ajar</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 64 | `          <div class="stat-value" v-text="statsTotal"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 65 | `          <div class="stat-sub">Semua UT-Daerah</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 66 | `        </div>` | Menutup elemen div/container. |
| 67 | `        <div class="stat-card stat-aman">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 68 | `          <div class="stat-label">✅ Stok Aman</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 69 | `          <div class="stat-value" v-text="statsAman"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 70 | `          <div class="stat-sub">qty ≥ safety stock</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 71 | `        </div>` | Menutup elemen div/container. |
| 72 | `        <div class="stat-card stat-menipis">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 73 | `          <div class="stat-label">⚠️ Stok Menipis</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 74 | `          <div class="stat-value" v-text="statsMenipis"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 75 | `          <div class="stat-sub">qty &lt; safety stock</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 76 | `        </div>` | Menutup elemen div/container. |
| 77 | `        <div class="stat-card stat-kosong">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 78 | `          <div class="stat-label">🔴 Stok Kosong</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 79 | `          <div class="stat-value" v-text="statsKosong"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 80 | `          <div class="stat-sub">Perlu segera reorder!</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 81 | `        </div>` | Menutup elemen div/container. |
| 82 | `      </div>` | Menutup elemen div/container. |
| 83 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 84 | `      <!-- ── FILTER BAR ── -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 85 | `      <div class="filter-bar">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 86 | `        <div class="filter-bar-title">🔍 Filter & Pengurutan</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 87 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 88 | `        <!-- Baris 1: Pencarian & Filter Utama -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 89 | `        <div class="filter-row">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 90 | `          <!-- Search -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 91 | `          <div class="filter-group" style="flex:2; min-width:200px;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 92 | `            <label>Cari Bahan Ajar</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 93 | `            <div class="search-box">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 94 | `              <span class="search-icon">🔍</span>` | Menampilkan teks kecil/ikon secara inline. |
| 95 | `              <input` | Membuat field input yang dapat diisi pengguna. |
| 96 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 97 | `                type="text"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 98 | `                v-model="searchQuery"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 99 | `                placeholder="Kode atau judul mata kuliah..."` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 100 | `              />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 101 | `            </div>` | Menutup elemen div/container. |
| 102 | `          </div>` | Menutup elemen div/container. |
| 103 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 104 | `          <!-- Filter UT-Daerah -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 105 | `          <div class="filter-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 106 | `            <label>UT-Daerah</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 107 | `            <div class="form-select-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 108 | `              <select class="form-select" v-model="filterUpbjj">` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 109 | `                <option value="">Semua Daerah</option>` | Membuat opsi pilihan dalam dropdown. |
| 110 | `                <option v-for="upbjj in upbjjList" :key="upbjj" :value="upbjj" v-text="upbjj"></option>` | Menggunakan v-for untuk list rendering / perulangan data; v-bind shorthand untuk mengikat atribut ke data Vue; v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 111 | `              </select>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 112 | `            </div>` | Menutup elemen div/container. |
| 113 | `          </div>` | Menutup elemen div/container. |
| 114 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 115 | `          <!-- Filter Kategori — Dependent: muncul HANYA jika UT-Daerah dipilih (v-show) -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 116 | `          <div class="filter-group" v-show="showKategoriFilter">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 117 | `            <label>Kategori MK</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 118 | `            <div class="form-select-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 119 | `              <select class="form-select" v-model="filterKategori" :disabled="!filterUpbjj">` | Menggunakan v-model untuk two-way data binding input dengan data Vue; v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 120 | `                <option value="">Semua Kategori</option>` | Membuat opsi pilihan dalam dropdown. |
| 121 | `                <option` | Membuat opsi pilihan dalam dropdown. |
| 122 | `                  v-for="kat in kategoriTersedia"` | Menggunakan v-for untuk list rendering / perulangan data sesuai kebutuhan tampilan interaktif. |
| 123 | `                  :key="kat"` | Menggunakan v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 124 | `                  :value="kat"` | Menggunakan v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 125 | `                  v-text="kat"` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 126 | `                ></option>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 127 | `              </select>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 128 | `            </div>` | Menutup elemen div/container. |
| 129 | `          </div>` | Menutup elemen div/container. |
| 130 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 131 | `          <!-- Sort -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 132 | `          <div class="filter-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 133 | `            <label>Urutkan</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 134 | `            <div class="form-select-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 135 | `              <select class="form-select" v-model="sortBy">` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 136 | `                <option value="">Tanpa Pengurutan</option>` | Membuat opsi pilihan dalam dropdown. |
| 137 | `                <option value="judul">Judul MK</option>` | Membuat opsi pilihan dalam dropdown. |
| 138 | `                <option value="qty">Jumlah Stok</option>` | Membuat opsi pilihan dalam dropdown. |
| 139 | `                <option value="harga">Harga</option>` | Membuat opsi pilihan dalam dropdown. |
| 140 | `              </select>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 141 | `            </div>` | Menutup elemen div/container. |
| 142 | `          </div>` | Menutup elemen div/container. |
| 143 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 144 | `          <!-- Arah Sort -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 145 | `          <div class="filter-group" v-show="sortBy">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 146 | `            <label>Arah</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 147 | `            <div style="display:flex; gap:6px;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 148 | `              <button` | Membuat tombol aksi untuk memicu method Vue. |
| 149 | `                class="btn btn-ghost"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 150 | `                :class="{ 'btn-primary': sortAsc }"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 151 | `                @click="sortAsc = true"` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 152 | `                style="flex:1"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 153 | `              >↑ A–Z</button>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 154 | `              <button` | Membuat tombol aksi untuk memicu method Vue. |
| 155 | `                class="btn btn-ghost"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 156 | `                :class="{ 'btn-primary': !sortAsc }"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 157 | `                @click="sortAsc = false"` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 158 | `                style="flex:1"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 159 | `              >↓ Z–A</button>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 160 | `            </div>` | Menutup elemen div/container. |
| 161 | `          </div>` | Menutup elemen div/container. |
| 162 | `        </div>` | Menutup elemen div/container. |
| 163 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 164 | `        <div class="filter-divider"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 165 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 166 | `        <!-- Baris 2: Filter Reorder & Reset -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 167 | `        <div style="display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:10px;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 168 | `          <div class="filter-check-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 169 | `            <label class="filter-check-label">` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 170 | `              <input type="checkbox" v-model="filterReorder" />` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 171 | `              ⚠️ Tampilkan yang perlu reorder (qty &lt; safety)` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 172 | `            </label>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 173 | `            <label class="filter-check-label">` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 174 | `              <input type="checkbox" v-model="filterKosong" />` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 175 | `              🔴 Hanya stok kosong (qty = 0)` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 176 | `            </label>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 177 | `          </div>` | Menutup elemen div/container. |
| 178 | `          <div style="display:flex; align-items:center; gap:10px;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 179 | `            <span class="text-muted text-sm" v-show="totalHasil !== statsTotal">` | Menampilkan teks kecil/ikon secara inline. |
| 180 | `              Menampilkan <strong v-text="totalHasil"></strong> dari <strong v-text="statsTotal"></strong> bahan ajar` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 181 | `            </span>` | Menutup elemen span. |
| 182 | `            <button class="btn btn-ghost btn-sm" @click="resetFilter">↺ Reset Filter</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 183 | `          </div>` | Menutup elemen div/container. |
| 184 | `        </div>` | Menutup elemen div/container. |
| 185 | `      </div>` | Menutup elemen div/container. |
| 186 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 187 | `      <!-- ── ALERT REORDER ── -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 188 | `      <div class="alert alert-danger" v-if="statsKosong > 0">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 189 | `        🔴 <strong v-text="statsKosong + ' bahan ajar'"></strong> memiliki stok kosong dan memerlukan reorder segera!` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 190 | `      </div>` | Menutup elemen div/container. |
| 191 | `      <div class="alert alert-warning" v-else-if="statsMenipis > 0">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 192 | `        ⚠️ <strong v-text="statsMenipis + ' bahan ajar'"></strong> memiliki stok di bawah safety stock. Segera lakukan reorder.` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 193 | `      </div>` | Menutup elemen div/container. |
| 194 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 195 | `      <!-- ── TABEL STOK BAHAN AJAR ── -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 196 | `      <div class="table-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 197 | `        <table>` | Membuka tabel untuk menampilkan data secara terstruktur. |
| 198 | `          <thead>` | Membuka kepala tabel. |
| 199 | `            <tr>` | Membuka baris tabel. |
| 200 | `              <th class="sortable" @click="setSort('kode')">` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 201 | `                Kode / Judul MK <span class="sort-icon" v-text="getSortIcon('kode')"></span>` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 202 | `              </th>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 203 | `              <th>Kategori</th>` | Membuat header kolom tabel. |
| 204 | `              <th>UT-Daerah</th>` | Membuat header kolom tabel. |
| 205 | `              <th>Lokasi Rak</th>` | Membuat header kolom tabel. |
| 206 | `              <th class="sortable" @click="setSort('qty')">` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 207 | `                Stok <span class="sort-icon" v-text="getSortIcon('qty')"></span>` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 208 | `              </th>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 209 | `              <th>Safety</th>` | Membuat header kolom tabel. |
| 210 | `              <th class="sortable" @click="setSort('harga')">` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 211 | `                Harga <span class="sort-icon" v-text="getSortIcon('harga')"></span>` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 212 | `              </th>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 213 | `              <th>Status</th>` | Membuat header kolom tabel. |
| 214 | `              <th>Catatan</th>` | Membuat header kolom tabel. |
| 215 | `              <th>Aksi</th>` | Membuat header kolom tabel. |
| 216 | `            </tr>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 217 | `          </thead>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 218 | `          <tbody>` | Membuka isi tabel yang biasanya dirender dari data. |
| 219 | `            <!-- v-for: List Rendering atas filteredStok (computed) -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 220 | `            <tr v-for="item in filteredStok" :key="item.kode">` | Menggunakan v-for untuk list rendering / perulangan data; v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 221 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 222 | `              <!-- Kode & Judul — menggunakan mustache dan v-text -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 223 | `              <td>` | Membuat sel data pada tabel. |
| 224 | `                <div class="td-mono" v-text="item.kode"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 225 | `                <div class="td-sub" v-text="item.judul"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 226 | `              </td>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 227 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 228 | `              <!-- Kategori — v-bind:class untuk warna badge dinamis -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 229 | `              <td>` | Membuat sel data pada tabel. |
| 230 | `                <span` | Menampilkan teks kecil/ikon secara inline. |
| 231 | `                  class="badge"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 232 | `                  :class="{` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 233 | `                    'badge-info': item.kategori === 'MK Wajib',` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 234 | `                    'badge-neutral': item.kategori === 'MK Pilihan',` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 235 | `                    'badge-warning': item.kategori === 'Praktikum',` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 236 | `                    'badge-kosong': item.kategori === 'Problem-Based'` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 237 | `                  }"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 238 | `                  v-text="item.kategori"` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 239 | `                ></span>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 240 | `              </td>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 241 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 242 | `              <td v-text="item.upbjj"></td>` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 243 | `              <td>` | Membuat sel data pada tabel. |
| 244 | `                <span style="font-family:var(--font-mono); font-size:12px; color:var(--text-muted);" v-text="item.lokasiRak"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 245 | `              </td>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 246 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 247 | `              <!-- Stok: ditampilkan bold dan berwarna jika perlu perhatian -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 248 | `              <td>` | Membuat sel data pada tabel. |
| 249 | `                <strong` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 250 | `                  :style="{` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 251 | `                    color: item.qty === 0 ? 'var(--danger)' : item.qty < item.safety ? 'var(--warning)' : 'var(--success)'` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 252 | `                  }"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 253 | `                  v-text="item.qty"` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 254 | `                ></strong>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 255 | `              </td>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 256 | `              <td v-text="item.safety"></td>` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 257 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 258 | `              <td v-text="formatHarga(item.harga)"></td>` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 259 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 260 | `              <!-- Status: v-if / v-else-if / v-else untuk tiga kondisi -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 261 | `              <td>` | Membuat sel data pada tabel. |
| 262 | `                <span class="badge" :class="getStatusClass(item)">` | Menampilkan teks kecil/ikon secara inline. |
| 263 | `                  <!-- v-if untuk stok kosong -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 264 | `                  <span v-if="item.qty === 0">🔴 Kosong</span>` | Menampilkan teks kecil/ikon secara inline. |
| 265 | `                  <!-- v-else-if untuk stok menipis -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 266 | `                  <span v-else-if="item.qty < item.safety">⚠️ Menipis</span>` | Menampilkan teks kecil/ikon secara inline. |
| 267 | `                  <!-- v-else untuk stok aman -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 268 | `                  <span v-else>✅ Aman</span>` | Menampilkan teks kecil/ikon secara inline. |
| 269 | `                </span>` | Menutup elemen span. |
| 270 | `              </td>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 271 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 272 | `              <!-- Catatan: v-html untuk render HTML dari data -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 273 | `              <td>` | Membuat sel data pada tabel. |
| 274 | `                <span class="text-sm" v-html="item.catatanHTML"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 275 | `              </td>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 276 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 277 | `              <!-- Aksi -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 278 | `              <td>` | Membuat sel data pada tabel. |
| 279 | `                <button class="btn btn-ghost btn-sm" @click="bukaModalEdit(item)">✏️ Edit</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 280 | `              </td>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 281 | `            </tr>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 282 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 283 | `            <!-- Empty state jika tidak ada hasil filter -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 284 | `            <tr v-if="filteredStok.length === 0">` | Menggunakan v-if untuk conditional rendering sesuai kebutuhan tampilan interaktif. |
| 285 | `              <td colspan="10">` | Membuat sel data pada tabel. |
| 286 | `                <div class="empty-state">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 287 | `                  <div class="empty-icon">📭</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 288 | `                  <div class="empty-text">Tidak ada bahan ajar yang ditemukan</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 289 | `                  <div class="empty-sub">Coba ubah atau reset filter pencarian</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 290 | `                </div>` | Menutup elemen div/container. |
| 291 | `              </td>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 292 | `            </tr>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 293 | `          </tbody>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 294 | `        </table>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 295 | `      </div>` | Menutup elemen div/container. |
| 296 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 297 | `      <!-- Info jumlah hasil -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 298 | `      <div class="mt-2 text-sm text-muted text-right" v-if="filteredStok.length > 0">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 299 | `        Menampilkan {{ filteredStok.length }} dari {{ statsTotal }} bahan ajar` | Menggunakan mustache interpolation untuk menampilkan nilai data/computed/method sesuai kebutuhan tampilan interaktif. |
| 300 | `        <span v-if="sortLabel"> · Diurutkan: {{ sortLabel }}</span>` | Menampilkan teks kecil/ikon secara inline. |
| 301 | `      </div>` | Menutup elemen div/container. |
| 302 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 303 | `    </div><!-- end .page-wrapper -->` | Menutup elemen div/container. |
| 304 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 305 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 306 | `    <!-- ══════════════════════════════════════════` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 307 | `         MODAL TAMBAH BAHAN AJAR BARU` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 308 | `    ══════════════════════════════════════════ -->` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 309 | `    <div class="modal-overlay" v-if="showModalTambah" @click.self="tutupModalTambah">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 310 | `      <div class="modal-box">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 311 | `        <div class="modal-header">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 312 | `          <div class="modal-title">➕ Tambah Bahan Ajar Baru</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 313 | `          <button class="btn btn-ghost btn-icon" @click="tutupModalTambah">✕</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 314 | `        </div>` | Menutup elemen div/container. |
| 315 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 316 | `        <div class="modal-body">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 317 | `          <!-- Alert validasi ringkasan -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 318 | `          <div class="alert alert-danger" v-if="Object.keys(formErrors).length > 0">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 319 | `            ⚠️ Terdapat <strong>{{ Object.keys(formErrors).length }}</strong> field yang perlu diperbaiki.` | Menggunakan mustache interpolation untuk menampilkan nilai data/computed/method sesuai kebutuhan tampilan interaktif. |
| 320 | `          </div>` | Menutup elemen div/container. |
| 321 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 322 | `          <div class="form-grid">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 323 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 324 | `            <!-- Kode MK -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 325 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 326 | `              <label>Kode Mata Kuliah <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 327 | `              <input` | Membuat field input yang dapat diisi pengguna. |
| 328 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 329 | `                :class="{ 'is-invalid': formErrors.kode }"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 330 | `                type="text"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 331 | `                v-model="formBaru.kode"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 332 | `                placeholder="Contoh: EKMA4117"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 333 | `                maxlength="8"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 334 | `                style="text-transform:uppercase"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 335 | `              />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 336 | `              <div class="invalid-feedback" v-if="formErrors.kode">⚠ {{ formErrors.kode }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 337 | `            </div>` | Menutup elemen div/container. |
| 338 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 339 | `            <!-- Judul -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 340 | `            <div class="form-group" style="grid-column: span 1;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 341 | `              <label>Judul Mata Kuliah <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 342 | `              <input` | Membuat field input yang dapat diisi pengguna. |
| 343 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 344 | `                :class="{ 'is-invalid': formErrors.judul }"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 345 | `                type="text"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 346 | `                v-model="formBaru.judul"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 347 | `                placeholder="Nama mata kuliah..."` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 348 | `              />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 349 | `              <div class="invalid-feedback" v-if="formErrors.judul">⚠ {{ formErrors.judul }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 350 | `            </div>` | Menutup elemen div/container. |
| 351 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 352 | `            <!-- Kategori — v-model two-way binding dengan select -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 353 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 354 | `              <label>Kategori <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 355 | `              <div class="form-select-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 356 | `                <select` | Membuat dropdown pilihan untuk pengguna. |
| 357 | `                  class="form-select"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 358 | `                  :class="{ 'is-invalid': formErrors.kategori }"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 359 | `                  v-model="formBaru.kategori"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 360 | `                >` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 361 | `                  <option value="">Pilih kategori...</option>` | Membuat opsi pilihan dalam dropdown. |
| 362 | `                  <option v-for="kat in kategoriList" :key="kat" :value="kat" v-text="kat"></option>` | Menggunakan v-for untuk list rendering / perulangan data; v-bind shorthand untuk mengikat atribut ke data Vue; v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 363 | `                </select>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 364 | `              </div>` | Menutup elemen div/container. |
| 365 | `              <div class="invalid-feedback" v-if="formErrors.kategori">⚠ {{ formErrors.kategori }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 366 | `            </div>` | Menutup elemen div/container. |
| 367 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 368 | `            <!-- UT-Daerah -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 369 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 370 | `              <label>UT-Daerah <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 371 | `              <div class="form-select-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 372 | `                <select` | Membuat dropdown pilihan untuk pengguna. |
| 373 | `                  class="form-select"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 374 | `                  :class="{ 'is-invalid': formErrors.upbjj }"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 375 | `                  v-model="formBaru.upbjj"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 376 | `                >` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 377 | `                  <option value="">Pilih UT-Daerah...</option>` | Membuat opsi pilihan dalam dropdown. |
| 378 | `                  <option v-for="u in upbjjList" :key="u" :value="u" v-text="u"></option>` | Menggunakan v-for untuk list rendering / perulangan data; v-bind shorthand untuk mengikat atribut ke data Vue; v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 379 | `                </select>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 380 | `              </div>` | Menutup elemen div/container. |
| 381 | `              <div class="invalid-feedback" v-if="formErrors.upbjj">⚠ {{ formErrors.upbjj }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 382 | `            </div>` | Menutup elemen div/container. |
| 383 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 384 | `            <!-- Lokasi Rak -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 385 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 386 | `              <label>Lokasi Rak <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 387 | `              <input` | Membuat field input yang dapat diisi pengguna. |
| 388 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 389 | `                :class="{ 'is-invalid': formErrors.lokasiRak }"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 390 | `                type="text"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 391 | `                v-model="formBaru.lokasiRak"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 392 | `                placeholder="Contoh: R1-A5"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 393 | `                style="text-transform:uppercase"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 394 | `              />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 395 | `              <div class="invalid-feedback" v-if="formErrors.lokasiRak">⚠ {{ formErrors.lokasiRak }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 396 | `            </div>` | Menutup elemen div/container. |
| 397 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 398 | `            <!-- Harga -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 399 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 400 | `              <label>Harga (Rp) <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 401 | `              <input` | Membuat field input yang dapat diisi pengguna. |
| 402 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 403 | `                :class="{ 'is-invalid': formErrors.harga }"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 404 | `                type="number"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 405 | `                v-model="formBaru.harga"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 406 | `                placeholder="65000"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 407 | `                min="0"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 408 | `              />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 409 | `              <div class="invalid-feedback" v-if="formErrors.harga">⚠ {{ formErrors.harga }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 410 | `            </div>` | Menutup elemen div/container. |
| 411 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 412 | `            <!-- Jumlah Stok -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 413 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 414 | `              <label>Jumlah Stok <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 415 | `              <input` | Membuat field input yang dapat diisi pengguna. |
| 416 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 417 | `                :class="{ 'is-invalid': formErrors.qty }"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 418 | `                type="number"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 419 | `                v-model="formBaru.qty"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 420 | `                placeholder="0"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 421 | `                min="0"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 422 | `              />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 423 | `              <div class="invalid-feedback" v-if="formErrors.qty">⚠ {{ formErrors.qty }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 424 | `            </div>` | Menutup elemen div/container. |
| 425 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 426 | `            <!-- Safety Stock -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 427 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 428 | `              <label>Safety Stock <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 429 | `              <input` | Membuat field input yang dapat diisi pengguna. |
| 430 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 431 | `                :class="{ 'is-invalid': formErrors.safety }"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 432 | `                type="number"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 433 | `                v-model="formBaru.safety"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 434 | `                placeholder="10"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 435 | `                min="0"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 436 | `              />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 437 | `              <div class="invalid-feedback" v-if="formErrors.safety">⚠ {{ formErrors.safety }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 438 | `            </div>` | Menutup elemen div/container. |
| 439 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 440 | `            <!-- Catatan HTML — v-model pada textarea -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 441 | `            <div class="form-group" style="grid-column: 1 / -1;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 442 | `              <label>Catatan (HTML diperbolehkan)</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 443 | `              <textarea` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 444 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 445 | `                v-model="formBaru.catatanHTML"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 446 | `                rows="2"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 447 | `                placeholder="Contoh: Edisi <em>terbaru</em> 2024"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 448 | `              ></textarea>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 449 | `              <!-- Preview catatan real-time menggunakan v-html -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 450 | `              <div class="mt-1 text-sm text-muted" v-if="formBaru.catatanHTML">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 451 | `                Preview: <span v-html="formBaru.catatanHTML"></span>` | Menggunakan v-html untuk merender string HTML dari data sesuai kebutuhan tampilan interaktif. |
| 452 | `              </div>` | Menutup elemen div/container. |
| 453 | `            </div>` | Menutup elemen div/container. |
| 454 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 455 | `          </div><!-- end .form-grid -->` | Menutup elemen div/container. |
| 456 | `        </div><!-- end .modal-body -->` | Menutup elemen div/container. |
| 457 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 458 | `        <div class="modal-footer">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 459 | `          <button class="btn btn-ghost" @click="tutupModalTambah">Batal</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 460 | `          <button class="btn btn-primary" @click="simpanBahanAjar">💾 Simpan</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 461 | `        </div>` | Menutup elemen div/container. |
| 462 | `      </div>` | Menutup elemen div/container. |
| 463 | `    </div>` | Menutup elemen div/container. |
| 464 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 465 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 466 | `    <!-- ══════════════════════════════════════════` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 467 | `         MODAL EDIT BAHAN AJAR` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 468 | `    ══════════════════════════════════════════ -->` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 469 | `    <div class="modal-overlay" v-if="showModalEdit && formEdit" @click.self="tutupModalEdit">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 470 | `      <div class="modal-box">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 471 | `        <div class="modal-header">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 472 | `          <div class="modal-title">✏️ Edit Bahan Ajar — <span style="color:var(--primary); font-family:var(--font-mono)" v-text="formEdit.kode"></span></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 473 | `          <button class="btn btn-ghost btn-icon" @click="tutupModalEdit">✕</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 474 | `        </div>` | Menutup elemen div/container. |
| 475 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 476 | `        <div class="modal-body">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 477 | `          <div class="form-grid">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 478 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 479 | `            <!-- Judul (tidak bisa ubah kode) -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 480 | `            <div class="form-group" style="grid-column: span 2;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 481 | `              <label>Judul Mata Kuliah</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 482 | `              <input class="form-control" :class="{'is-invalid': editErrors.judul}" type="text" v-model="formEdit.judul" />` | Menggunakan v-model untuk two-way data binding input dengan data Vue; binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 483 | `              <div class="invalid-feedback" v-if="editErrors.judul">⚠ {{ editErrors.judul }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 484 | `            </div>` | Menutup elemen div/container. |
| 485 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 486 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 487 | `              <label>Kategori</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 488 | `              <div class="form-select-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 489 | `                <select class="form-select" v-model="formEdit.kategori">` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 490 | `                  <option v-for="kat in kategoriList" :key="kat" :value="kat" v-text="kat"></option>` | Menggunakan v-for untuk list rendering / perulangan data; v-bind shorthand untuk mengikat atribut ke data Vue; v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 491 | `                </select>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 492 | `              </div>` | Menutup elemen div/container. |
| 493 | `            </div>` | Menutup elemen div/container. |
| 494 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 495 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 496 | `              <label>UT-Daerah</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 497 | `              <div class="form-select-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 498 | `                <select class="form-select" v-model="formEdit.upbjj">` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 499 | `                  <option v-for="u in upbjjList" :key="u" :value="u" v-text="u"></option>` | Menggunakan v-for untuk list rendering / perulangan data; v-bind shorthand untuk mengikat atribut ke data Vue; v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 500 | `                </select>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 501 | `              </div>` | Menutup elemen div/container. |
| 502 | `            </div>` | Menutup elemen div/container. |
| 503 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 504 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 505 | `              <label>Lokasi Rak</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 506 | `              <input class="form-control" type="text" v-model="formEdit.lokasiRak" style="text-transform:uppercase" />` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 507 | `            </div>` | Menutup elemen div/container. |
| 508 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 509 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 510 | `              <label>Harga (Rp)</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 511 | `              <input class="form-control" :class="{'is-invalid': editErrors.harga}" type="number" v-model="formEdit.harga" min="0" />` | Menggunakan v-model untuk two-way data binding input dengan data Vue; binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 512 | `              <div class="invalid-feedback" v-if="editErrors.harga">⚠ {{ editErrors.harga }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 513 | `            </div>` | Menutup elemen div/container. |
| 514 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 515 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 516 | `              <label>Jumlah Stok</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 517 | `              <input class="form-control" :class="{'is-invalid': editErrors.qty}" type="number" v-model="formEdit.qty" min="0" />` | Menggunakan v-model untuk two-way data binding input dengan data Vue; binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 518 | `              <div class="invalid-feedback" v-if="editErrors.qty">⚠ {{ editErrors.qty }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 519 | `            </div>` | Menutup elemen div/container. |
| 520 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 521 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 522 | `              <label>Safety Stock</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 523 | `              <input class="form-control" :class="{'is-invalid': editErrors.safety}" type="number" v-model="formEdit.safety" min="0" />` | Menggunakan v-model untuk two-way data binding input dengan data Vue; binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 524 | `              <div class="invalid-feedback" v-if="editErrors.safety">⚠ {{ editErrors.safety }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 525 | `            </div>` | Menutup elemen div/container. |
| 526 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 527 | `            <div class="form-group" style="grid-column: 1 / -1;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 528 | `              <label>Catatan (HTML)</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 529 | `              <textarea class="form-control" v-model="formEdit.catatanHTML" rows="2"></textarea>` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 530 | `              <div class="mt-1 text-sm text-muted" v-if="formEdit.catatanHTML">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 531 | `                Preview: <span v-html="formEdit.catatanHTML"></span>` | Menggunakan v-html untuk merender string HTML dari data sesuai kebutuhan tampilan interaktif. |
| 532 | `              </div>` | Menutup elemen div/container. |
| 533 | `            </div>` | Menutup elemen div/container. |
| 534 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 535 | `          </div>` | Menutup elemen div/container. |
| 536 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 537 | `          <!-- Preview Status Baru (real-time dengan computed-like computed via v-if) -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 538 | `          <div class="separator"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 539 | `          <div style="display:flex; align-items:center; gap:10px;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 540 | `            <span class="text-sm text-muted">Preview Status:</span>` | Menampilkan teks kecil/ikon secara inline. |
| 541 | `            <span class="badge" :class="{` | Menampilkan teks kecil/ikon secara inline. |
| 542 | `              'badge-kosong': Number(formEdit.qty) === 0,` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 543 | `              'badge-menipis': Number(formEdit.qty) > 0 && Number(formEdit.qty) < Number(formEdit.safety),` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 544 | `              'badge-aman': Number(formEdit.qty) >= Number(formEdit.safety)` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 545 | `            }">` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 546 | `              <span v-if="Number(formEdit.qty) === 0">🔴 Kosong</span>` | Menampilkan teks kecil/ikon secara inline. |
| 547 | `              <span v-else-if="Number(formEdit.qty) < Number(formEdit.safety)">⚠️ Menipis</span>` | Menampilkan teks kecil/ikon secara inline. |
| 548 | `              <span v-else>✅ Aman</span>` | Menampilkan teks kecil/ikon secara inline. |
| 549 | `            </span>` | Menutup elemen span. |
| 550 | `          </div>` | Menutup elemen div/container. |
| 551 | `        </div>` | Menutup elemen div/container. |
| 552 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 553 | `        <div class="modal-footer">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 554 | `          <button class="btn btn-ghost" @click="tutupModalEdit">Batal</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 555 | `          <button class="btn btn-success" @click="simpanEdit">💾 Simpan Perubahan</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 556 | `        </div>` | Menutup elemen div/container. |
| 557 | `      </div>` | Menutup elemen div/container. |
| 558 | `    </div>` | Menutup elemen div/container. |
| 559 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 560 | `  </div><!-- end #stok-app -->` | Menutup elemen div/container. |
| 561 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 562 | `  <!-- Vue 2 CDN -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 563 | `  <script src="https://cdn.jsdelivr.net/npm/vue@2.7.16/dist/vue.js"></script>` | Memuat library Vue.js agar directive, data binding, computed, watcher, dan methods bisa digunakan. |
| 564 | `  <!-- Data Dummy -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 565 | `  <script src="js/dataBahanAjar.js"></script>` | Memuat file JavaScript eksternal yang berisi data atau logika Vue untuk halaman ini. |
| 566 | `  <!-- Logika App -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 567 | `  <script src="js/stok-app.js"></script>` | Memuat file JavaScript eksternal yang berisi data atau logika Vue untuk halaman ini. |
| 568 | `</body>` | Menutup bagian body. |
| 569 | `</html>` | Menutup dokumen HTML. |

### File: `tracking.html`

| Baris | Kode | Penjelasan |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Mendeklarasikan dokumen sebagai HTML5 supaya browser merender halaman dengan standar modern. |
| 2 | `<html lang="id">` | Membuka elemen HTML utama dan menetapkan bahasa halaman ke Indonesia. |
| 3 | `<head>` | Membuka bagian head yang berisi metadata, judul, dan link resource halaman. |
| 4 | `  <meta charset="UTF-8" />` | Menentukan encoding UTF-8 agar karakter Indonesia dan simbol tampil benar. |
| 5 | `  <meta name="viewport" content="width=device-width, initial-scale=1.0" />` | Mengatur viewport agar tampilan responsif di layar desktop maupun mobile. |
| 6 | `  <title>Tracking DO — SITTA UT</title>` | Menentukan judul tab browser untuk aplikasi SITTA UT. |
| 7 | `  <link rel="stylesheet" href="css/style.css" />` | Menghubungkan halaman HTML dengan file CSS eksternal untuk styling. |
| 8 | `</head>` | Menutup bagian head. |
| 9 | `<body>` | Membuka bagian body, yaitu area konten yang tampil ke pengguna. |
| 10 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 11 | `  <!-- NAVBAR -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 12 | `  <nav class="navbar">` | Membuka komponen navigasi utama aplikasi. |
| 13 | `    <a href="index.html" class="navbar-brand">` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 14 | `      <div class="logo-icon">📚</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 15 | `      <div class="brand-text">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 16 | `        <span class="brand-name">SITTA</span>` | Menampilkan teks kecil/ikon secara inline. |
| 17 | `        <span class="brand-sub">Universitas Terbuka</span>` | Menampilkan teks kecil/ikon secara inline. |
| 18 | `      </div>` | Menutup elemen div/container. |
| 19 | `    </a>` | Menutup elemen link. |
| 20 | `    <a href="stok.html" class="nav-link">📦 Stok Bahan Ajar</a>` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 21 | `    <a href="tracking.html" class="nav-link active">🚚 Tracking DO</a>` | Membuat link navigasi atau kartu menu yang dapat diklik pengguna. |
| 22 | `  </nav>` | Menutup komponen navigasi utama. |
| 23 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 24 | `  <!-- VUE APP -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 25 | `  <div id="tracking-app" v-cloak>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 26 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 27 | `    <!-- Toast -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 28 | `    <div class="toast-container">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 29 | `      <div v-for="toast in toasts" :key="toast.id" class="toast" :class="'toast-' + toast.type">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 30 | `        <span v-text="toast.message"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 31 | `      </div>` | Menutup elemen div/container. |
| 32 | `    </div>` | Menutup elemen div/container. |
| 33 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 34 | `    <div class="page-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 35 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 36 | `      <!-- ── PAGE HEADER ── -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 37 | `      <div class="page-header flex items-center justify-between">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 38 | `        <div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 39 | `          <!-- v-if / v-else untuk judul dinamis berdasarkan viewMode -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 40 | `          <div class="page-title" v-if="viewMode === 'list'">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 41 | `            <span class="title-icon">🚚</span>` | Menampilkan teks kecil/ikon secara inline. |
| 42 | `            <span>Tracking Delivery Order</span>` | Menampilkan teks kecil/ikon secara inline. |
| 43 | `          </div>` | Menutup elemen div/container. |
| 44 | `          <div class="page-title" v-else-if="viewMode === 'detail'">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 45 | `            <span class="title-icon">📋</span>` | Menampilkan teks kecil/ikon secara inline. |
| 46 | `            <span>Detail DO — <span style="font-family:var(--font-mono); color:var(--primary)" v-text="selectedDO.noDO"></span></span>` | Menampilkan teks kecil/ikon secara inline. |
| 47 | `          </div>` | Menutup elemen div/container. |
| 48 | `          <p class="page-subtitle" v-if="viewMode === 'list'">Monitor dan lacak pengiriman bahan ajar mahasiswa UT</p>` | Menampilkan paragraf/deskripsi. |
| 49 | `          <p class="page-subtitle" v-else-if="viewMode === 'detail'">` | Menampilkan paragraf/deskripsi. |
| 50 | `            Status: <strong v-text="selectedDO.status"></strong>` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 51 | `          </p>` | Menutup paragraf. |
| 52 | `        </div>` | Menutup elemen div/container. |
| 53 | `        <div style="display:flex; gap:8px;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 54 | `          <!-- Tombol kembali hanya muncul saat di detail view (v-if) -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 55 | `          <button class="btn btn-ghost" v-if="viewMode === 'detail'" @click="kembaliKeList">` | Menggunakan v-if untuk conditional rendering; event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 56 | `            ← Kembali` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 57 | `          </button>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 58 | `          <button class="btn btn-primary" v-if="viewMode === 'list'" @click="bukaModalTambah">` | Menggunakan v-if untuk conditional rendering; event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 59 | `            ＋ Buat DO Baru` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 60 | `          </button>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 61 | `        </div>` | Menutup elemen div/container. |
| 62 | `      </div>` | Menutup elemen div/container. |
| 63 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 64 | `      <!-- ════════════════════` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 65 | `           VIEW: LIST DO` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 66 | `      ════════════════════ -->` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 67 | `      <div v-if="viewMode === 'list'">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 68 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 69 | `        <!-- Statistik -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 70 | `        <div class="stats-grid">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 71 | `          <div class="stat-card stat-total">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 72 | `            <div class="stat-label">Total DO</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 73 | `            <div class="stat-value" v-text="doStats.total"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 74 | `            <div class="stat-sub">Semua status</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 75 | `          </div>` | Menutup elemen div/container. |
| 76 | `          <div class="stat-card" style="border-left: 4px solid var(--primary);">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 77 | `            <div class="stat-label">🚚 Dalam Perjalanan</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 78 | `            <div class="stat-value" style="color:var(--primary)" v-text="doStats.perjalanan"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 79 | `            <div class="stat-sub">Sedang dikirim</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 80 | `          </div>` | Menutup elemen div/container. |
| 81 | `          <div class="stat-card stat-aman">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 82 | `            <div class="stat-label">✅ Terkirim</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 83 | `            <div class="stat-value" v-text="doStats.terkirim"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 84 | `            <div class="stat-sub">Sudah sampai</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 85 | `          </div>` | Menutup elemen div/container. |
| 86 | `          <div class="stat-card stat-menipis">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 87 | `            <div class="stat-label">⏳ Pending</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 88 | `            <div class="stat-value" v-text="doStats.pending"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 89 | `            <div class="stat-sub">Belum diproses</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 90 | `          </div>` | Menutup elemen div/container. |
| 91 | `        </div>` | Menutup elemen div/container. |
| 92 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 93 | `        <!-- Search -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 94 | `        <div class="filter-bar" style="margin-bottom:1.25rem;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 95 | `          <div class="filter-bar-title">🔍 Cari Delivery Order</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 96 | `          <div class="search-box" style="max-width:400px;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 97 | `            <span class="search-icon">🔍</span>` | Menampilkan teks kecil/ikon secara inline. |
| 98 | `            <input` | Membuat field input yang dapat diisi pengguna. |
| 99 | `              class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 100 | `              type="text"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 101 | `              v-model="searchDO"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 102 | `              placeholder="Nomor DO, NIM, atau Nama mahasiswa..."` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 103 | `            />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 104 | `          </div>` | Menutup elemen div/container. |
| 105 | `        </div>` | Menutup elemen div/container. |
| 106 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 107 | `        <!-- Daftar DO -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 108 | `        <div v-if="filteredDO.length > 0">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 109 | `          <div` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 110 | `            v-for="doItem in filteredDO"` | Menggunakan v-for untuk list rendering / perulangan data sesuai kebutuhan tampilan interaktif. |
| 111 | `            :key="doItem.noDO"` | Menggunakan v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 112 | `            class="do-card"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 113 | `          >` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 114 | `            <div class="do-card-header">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 115 | `              <div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 116 | `                <div class="do-number" v-text="doItem.noDO"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 117 | `                <div class="td-sub mt-1" v-text="'Mahasiswa: ' + doItem.nama + ' (' + doItem.nim + ')'"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 118 | `              </div>` | Menutup elemen div/container. |
| 119 | `              <div style="display:flex; align-items:center; gap:8px;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 120 | `                <span class="badge" :class="getStatusClass(doItem.status)">` | Menampilkan teks kecil/ikon secara inline. |
| 121 | `                  <span v-text="getStatusIcon(doItem.status) + ' ' + doItem.status"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 122 | `                </span>` | Menutup elemen span. |
| 123 | `                <button class="btn btn-primary btn-sm" @click="lihatDetail(doItem)">` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 124 | `                  Lihat Detail →` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 125 | `                </button>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 126 | `              </div>` | Menutup elemen div/container. |
| 127 | `            </div>` | Menutup elemen div/container. |
| 128 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 129 | `            <div class="do-info-grid">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 130 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 131 | `                <span class="do-info-label">Paket</span>` | Menampilkan teks kecil/ikon secara inline. |
| 132 | `                <span class="do-info-value" v-text="doItem.paket"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 133 | `              </div>` | Menutup elemen div/container. |
| 134 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 135 | `                <span class="do-info-label">Ekspedisi</span>` | Menampilkan teks kecil/ikon secara inline. |
| 136 | `                <span class="do-info-value" v-text="doItem.ekspedisi"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 137 | `              </div>` | Menutup elemen div/container. |
| 138 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 139 | `                <span class="do-info-label">Tanggal Kirim</span>` | Menampilkan teks kecil/ikon secara inline. |
| 140 | `                <span class="do-info-value" v-text="formatTanggal(doItem.tanggalKirim)"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 141 | `              </div>` | Menutup elemen div/container. |
| 142 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 143 | `                <span class="do-info-label">Total Harga</span>` | Menampilkan teks kecil/ikon secara inline. |
| 144 | `                <span class="do-info-value fw-bold" style="color:var(--primary)" v-text="formatHarga(doItem.total)"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 145 | `              </div>` | Menutup elemen div/container. |
| 146 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 147 | `                <span class="do-info-label">Update Terakhir</span>` | Menampilkan teks kecil/ikon secara inline. |
| 148 | `                <span class="do-info-value text-muted text-sm" v-if="doItem.perjalanan && doItem.perjalanan.length > 0" v-text="doItem.perjalanan[doItem.perjalanan.length - 1].keterangan"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 149 | `              </div>` | Menutup elemen div/container. |
| 150 | `            </div>` | Menutup elemen div/container. |
| 151 | `          </div>` | Menutup elemen div/container. |
| 152 | `        </div>` | Menutup elemen div/container. |
| 153 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 154 | `        <!-- Empty state -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 155 | `        <div class="empty-state" v-else>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 156 | `          <div class="empty-icon">📭</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 157 | `          <div class="empty-text">Tidak ada DO ditemukan</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 158 | `          <div class="empty-sub">Coba ubah kata kunci pencarian atau buat DO baru</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 159 | `        </div>` | Menutup elemen div/container. |
| 160 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 161 | `      </div>` | Menutup elemen div/container. |
| 162 | `      <!-- end viewMode === 'list' -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 163 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 164 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 165 | `      <!-- ════════════════════` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 166 | `           VIEW: DETAIL DO` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 167 | `      ════════════════════ -->` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 168 | `      <div v-else-if="viewMode === 'detail' && selectedDO">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 169 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 170 | `        <!-- Info DO -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 171 | `        <div class="card" style="margin-bottom:1.25rem;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 172 | `          <div class="card-header">📋 Informasi Pengiriman</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 173 | `          <div class="card-body">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 174 | `            <div class="do-info-grid" style="grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 175 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 176 | `                <span class="do-info-label">Nomor DO</span>` | Menampilkan teks kecil/ikon secara inline. |
| 177 | `                <span class="do-info-value td-mono" v-text="selectedDO.noDO"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 178 | `              </div>` | Menutup elemen div/container. |
| 179 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 180 | `                <span class="do-info-label">NIM</span>` | Menampilkan teks kecil/ikon secara inline. |
| 181 | `                <span class="do-info-value" v-text="selectedDO.nim"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 182 | `              </div>` | Menutup elemen div/container. |
| 183 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 184 | `                <span class="do-info-label">Nama Mahasiswa</span>` | Menampilkan teks kecil/ikon secara inline. |
| 185 | `                <span class="do-info-value fw-bold" v-text="selectedDO.nama"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 186 | `              </div>` | Menutup elemen div/container. |
| 187 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 188 | `                <span class="do-info-label">Status</span>` | Menampilkan teks kecil/ikon secara inline. |
| 189 | `                <span class="badge" :class="getStatusClass(selectedDO.status)">` | Menampilkan teks kecil/ikon secara inline. |
| 190 | `                  <span v-text="getStatusIcon(selectedDO.status) + ' ' + selectedDO.status"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 191 | `                </span>` | Menutup elemen span. |
| 192 | `              </div>` | Menutup elemen div/container. |
| 193 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 194 | `                <span class="do-info-label">Ekspedisi</span>` | Menampilkan teks kecil/ikon secara inline. |
| 195 | `                <span class="do-info-value" v-text="selectedDO.ekspedisi"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 196 | `              </div>` | Menutup elemen div/container. |
| 197 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 198 | `                <span class="do-info-label">Tanggal Kirim</span>` | Menampilkan teks kecil/ikon secara inline. |
| 199 | `                <span class="do-info-value" v-text="formatTanggal(selectedDO.tanggalKirim)"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 200 | `              </div>` | Menutup elemen div/container. |
| 201 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 202 | `                <span class="do-info-label">Paket Bahan Ajar</span>` | Menampilkan teks kecil/ikon secara inline. |
| 203 | `                <span class="do-info-value" v-text="selectedDO.paket"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 204 | `              </div>` | Menutup elemen div/container. |
| 205 | `              <div class="do-info-item">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 206 | `                <span class="do-info-label">Total Pembayaran</span>` | Menampilkan teks kecil/ikon secara inline. |
| 207 | `                <span class="do-info-value fw-bold" style="color:var(--primary); font-size:16px;" v-text="formatHarga(selectedDO.total)"></span>` | Menampilkan teks kecil/ikon secara inline. |
| 208 | `              </div>` | Menutup elemen div/container. |
| 209 | `            </div>` | Menutup elemen div/container. |
| 210 | `          </div>` | Menutup elemen div/container. |
| 211 | `        </div>` | Menutup elemen div/container. |
| 212 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 213 | `        <!-- Timeline Perjalanan -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 214 | `        <div class="card">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 215 | `          <div class="card-header">🗺️ Riwayat Perjalanan DO</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 216 | `          <div class="card-body">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 217 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 218 | `            <!-- v-if jika perjalanan ada -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 219 | `            <div v-if="selectedDO.perjalanan && selectedDO.perjalanan.length > 0">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 220 | `              <div class="timeline">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 221 | `                <div` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 222 | `                  class="timeline-item"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 223 | `                  v-for="(step, idx) in selectedDO.perjalanan"` | Menggunakan v-for untuk list rendering / perulangan data sesuai kebutuhan tampilan interaktif. |
| 224 | `                  :key="idx"` | Menggunakan v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 225 | `                >` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 226 | `                  <div class="timeline-line">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 227 | `                    <div class="timeline-dot" :class="{ 'timeline-dot-latest': idx === selectedDO.perjalanan.length - 1 }"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 228 | `                    <div class="timeline-connector"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 229 | `                  </div>` | Menutup elemen div/container. |
| 230 | `                  <div class="timeline-content">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 231 | `                    <div class="timeline-time" v-text="step.waktu"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 232 | `                    <div class="timeline-text" v-text="step.keterangan"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 233 | `                  </div>` | Menutup elemen div/container. |
| 234 | `                </div>` | Menutup elemen div/container. |
| 235 | `              </div>` | Menutup elemen div/container. |
| 236 | `            </div>` | Menutup elemen div/container. |
| 237 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 238 | `            <!-- v-else jika perjalanan kosong -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 239 | `            <div v-else class="empty-state" style="padding:2rem;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 240 | `              <div class="empty-icon">📍</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 241 | `              <div class="empty-text">Belum ada riwayat perjalanan</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 242 | `            </div>` | Menutup elemen div/container. |
| 243 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 244 | `          </div>` | Menutup elemen div/container. |
| 245 | `        </div>` | Menutup elemen div/container. |
| 246 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 247 | `      </div>` | Menutup elemen div/container. |
| 248 | `      <!-- end viewMode === 'detail' -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 249 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 250 | `    </div><!-- end .page-wrapper -->` | Menutup elemen div/container. |
| 251 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 252 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 253 | `    <!-- ══════════════════════════════════════════` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 254 | `         MODAL TAMBAH DO BARU` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 255 | `    ══════════════════════════════════════════ -->` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 256 | `    <div class="modal-overlay" v-if="showModalTambah" @click.self="tutupModalTambah">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 257 | `      <div class="modal-box" style="max-width:700px;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 258 | `        <div class="modal-header">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 259 | `          <div class="modal-title">🚚 Buat Delivery Order Baru</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 260 | `          <button class="btn btn-ghost btn-icon" @click="tutupModalTambah">✕</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 261 | `        </div>` | Menutup elemen div/container. |
| 262 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 263 | `        <div class="modal-body">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 264 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 265 | `          <!-- Nomor DO Auto-generate (read-only) -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 266 | `          <div class="alert alert-info" style="margin-bottom:1rem;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 267 | `            📋 Nomor DO akan digenerate otomatis:` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 268 | `            <strong style="font-family:var(--font-mono); font-size:15px;" v-text="nextNoDO"></strong>` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 269 | `          </div>` | Menutup elemen div/container. |
| 270 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 271 | `          <!-- Validasi summary -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 272 | `          <div class="alert alert-danger" v-if="Object.keys(formErrors).length > 0">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 273 | `            ⚠️ Terdapat <strong>{{ Object.keys(formErrors).length }}</strong> field yang perlu diperbaiki.` | Menggunakan mustache interpolation untuk menampilkan nilai data/computed/method sesuai kebutuhan tampilan interaktif. |
| 274 | `          </div>` | Menutup elemen div/container. |
| 275 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 276 | `          <div class="form-grid">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 277 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 278 | `            <!-- NIM -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 279 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 280 | `              <label>NIM Mahasiswa <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 281 | `              <input` | Membuat field input yang dapat diisi pengguna. |
| 282 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 283 | `                :class="{'is-invalid': formErrors.nim}"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 284 | `                type="text"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 285 | `                v-model="formDO.nim"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 286 | `                placeholder="9 digit NIM"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 287 | `                maxlength="9"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 288 | `              />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 289 | `              <div class="invalid-feedback" v-if="formErrors.nim">⚠ {{ formErrors.nim }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 290 | `            </div>` | Menutup elemen div/container. |
| 291 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 292 | `            <!-- Nama -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 293 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 294 | `              <label>Nama Mahasiswa <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 295 | `              <input` | Membuat field input yang dapat diisi pengguna. |
| 296 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 297 | `                :class="{'is-invalid': formErrors.nama}"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 298 | `                type="text"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 299 | `                v-model="formDO.nama"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 300 | `                placeholder="Nama lengkap..."` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 301 | `              />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 302 | `              <div class="invalid-feedback" v-if="formErrors.nama">⚠ {{ formErrors.nama }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 303 | `            </div>` | Menutup elemen div/container. |
| 304 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 305 | `            <!-- Ekspedisi — v-model dengan select, data dari pengirimanList -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 306 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 307 | `              <label>Jenis Ekspedisi <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 308 | `              <div class="form-select-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 309 | `                <select` | Membuat dropdown pilihan untuk pengguna. |
| 310 | `                  class="form-select"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 311 | `                  :class="{'is-invalid': formErrors.ekspedisi}"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 312 | `                  v-model="formDO.ekspedisi"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 313 | `                >` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 314 | `                  <option value="">Pilih ekspedisi...</option>` | Membuat opsi pilihan dalam dropdown. |
| 315 | `                  <option` | Membuat opsi pilihan dalam dropdown. |
| 316 | `                    v-for="p in pengirimanList"` | Menggunakan v-for untuk list rendering / perulangan data sesuai kebutuhan tampilan interaktif. |
| 317 | `                    :key="p.kode"` | Menggunakan v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 318 | `                    :value="p.nama"` | Menggunakan v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 319 | `                    v-text="p.nama"` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 320 | `                  ></option>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 321 | `                </select>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 322 | `              </div>` | Menutup elemen div/container. |
| 323 | `              <div class="invalid-feedback" v-if="formErrors.ekspedisi">⚠ {{ formErrors.ekspedisi }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 324 | `            </div>` | Menutup elemen div/container. |
| 325 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 326 | `            <!-- Paket Bahan Ajar — v-model dengan select, menampilkan kode + nama -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 327 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 328 | `              <label>Paket Bahan Ajar <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 329 | `              <div class="form-select-wrapper">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 330 | `                <select` | Membuat dropdown pilihan untuk pengguna. |
| 331 | `                  class="form-select"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 332 | `                  :class="{'is-invalid': formErrors.paketKode}"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 333 | `                  v-model="formDO.paketKode"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 334 | `                >` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 335 | `                  <option value="">Pilih paket...</option>` | Membuat opsi pilihan dalam dropdown. |
| 336 | `                  <option` | Membuat opsi pilihan dalam dropdown. |
| 337 | `                    v-for="pk in paket"` | Menggunakan v-for untuk list rendering / perulangan data sesuai kebutuhan tampilan interaktif. |
| 338 | `                    :key="pk.kode"` | Menggunakan v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 339 | `                    :value="pk.kode"` | Menggunakan v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 340 | `                    v-text="pk.kode + ' — ' + pk.nama"` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 341 | `                  ></option>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 342 | `                </select>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 343 | `              </div>` | Menutup elemen div/container. |
| 344 | `              <div class="invalid-feedback" v-if="formErrors.paketKode">⚠ {{ formErrors.paketKode }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 345 | `            </div>` | Menutup elemen div/container. |
| 346 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 347 | `            <!-- Tanggal Kirim -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 348 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 349 | `              <label>Tanggal Kirim <span style="color:red">*</span></label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 350 | `              <div style="display:flex; gap:6px;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 351 | `                <input` | Membuat field input yang dapat diisi pengguna. |
| 352 | `                  class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 353 | `                  :class="{'is-invalid': formErrors.tanggalKirim}"` | Menggunakan binding class dinamis berdasarkan data/method sesuai kebutuhan tampilan interaktif. |
| 354 | `                  type="date"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 355 | `                  v-model="formDO.tanggalKirim"` | Menggunakan v-model untuk two-way data binding input dengan data Vue sesuai kebutuhan tampilan interaktif. |
| 356 | `                  style="flex:1"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 357 | `                />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 358 | `                <button class="btn btn-ghost btn-sm" @click="isiTanggalHariIni" title="Isi tanggal hari ini">📅</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 359 | `              </div>` | Menutup elemen div/container. |
| 360 | `              <div class="invalid-feedback" v-if="formErrors.tanggalKirim">⚠ {{ formErrors.tanggalKirim }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 361 | `            </div>` | Menutup elemen div/container. |
| 362 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 363 | `            <!-- Total Harga (auto-filled, read-only) -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 364 | `            <div class="form-group">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 365 | `              <label>Total Harga</label>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 366 | `              <input` | Membuat field input yang dapat diisi pengguna. |
| 367 | `                class="form-control"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 368 | `                type="text"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 369 | `                :value="formatHarga(totalHarga)"` | Menggunakan v-bind shorthand untuk mengikat atribut ke data Vue sesuai kebutuhan tampilan interaktif. |
| 370 | `                readonly` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 371 | `                style="background:#f8fafc; color:var(--primary); font-weight:700;"` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 372 | `              />` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 373 | `            </div>` | Menutup elemen div/container. |
| 374 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 375 | `          </div>` | Menutup elemen div/container. |
| 376 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 377 | `          <!-- Detail Isi Paket — v-show muncul setelah paket dipilih -->` | Komentar HTML sebagai penanda bagian halaman agar kode mudah dipahami. |
| 378 | `          <div v-show="selectedPaketDetail">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 379 | `            <div class="separator"></div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 380 | `            <div class="paket-detail" v-if="selectedPaketDetail">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 381 | `              <div class="paket-isi-title">📦 Isi Paket: {{ selectedPaketDetail.nama }}</div>` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 382 | `              <ul>` | Menyusun struktur tampilan halaman dan mendukung layout/interface aplikasi. |
| 383 | `                <li v-for="kodeMK in selectedPaketDetail.isi" :key="kodeMK" v-text="kodeMK"></li>` | Menggunakan v-for untuk list rendering / perulangan data; v-bind shorthand untuk mengikat atribut ke data Vue; v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 384 | `              </ul>` | Menutup elemen HTML yang sebelumnya dibuka. |
| 385 | `              <div style="margin-top:6px; font-size:13px; font-weight:700;">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 386 | `                Harga: <span v-text="formatHarga(selectedPaketDetail.harga)"></span>` | Menggunakan v-text untuk menampilkan teks dari data Vue sesuai kebutuhan tampilan interaktif. |
| 387 | `              </div>` | Menutup elemen div/container. |
| 388 | `            </div>` | Menutup elemen div/container. |
| 389 | `          </div>` | Menutup elemen div/container. |
| 390 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 391 | `        </div><!-- end .modal-body -->` | Menutup elemen div/container. |
| 392 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 393 | `        <div class="modal-footer">` | Membuka elemen div sebagai container/layout untuk mengelompokkan konten. |
| 394 | `          <button class="btn btn-ghost" @click="tutupModalTambah">Batal</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 395 | `          <button class="btn btn-primary" @click="simpanDO">🚚 Buat DO</button>` | Menggunakan event click yang memanggil method Vue sesuai kebutuhan tampilan interaktif. |
| 396 | `        </div>` | Menutup elemen div/container. |
| 397 | `      </div>` | Menutup elemen div/container. |
| 398 | `    </div>` | Menutup elemen div/container. |
| 399 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 400 | `  </div><!-- end #tracking-app -->` | Menutup elemen div/container. |
| 401 | `` | Baris kosong untuk memberi jarak dan membuat struktur kode lebih mudah dibaca. |
| 402 | `  <script src="https://cdn.jsdelivr.net/npm/vue@2.7.16/dist/vue.js"></script>` | Memuat library Vue.js agar directive, data binding, computed, watcher, dan methods bisa digunakan. |
| 403 | `  <script src="js/dataBahanAjar.js"></script>` | Memuat file JavaScript eksternal yang berisi data atau logika Vue untuk halaman ini. |
| 404 | `  <script src="js/tracking-app.js"></script>` | Memuat file JavaScript eksternal yang berisi data atau logika Vue untuk halaman ini. |
| 405 | `</body>` | Menutup bagian body. |
| 406 | `</html>` | Menutup dokumen HTML. |

### File: `js/dataBahanAjar.js`

| Baris | Kode | Penjelasan |
|---:|---|---|
| 1 | `// =============================================` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 2 | `// dataBahanAjar.js — Dummy Data SITTA UT` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 3 | `// Digunakan bersama oleh stok-app.js dan tracking-app.js` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 4 | `// =============================================` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 5 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 6 | `var upbjjList = ["Jakarta", "Surabaya", "Makassar", "Padang", "Denpasar"];` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 7 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 8 | `var kategoriList = ["MK Wajib", "MK Pilihan", "Praktikum", "Problem-Based"];` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 9 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 10 | `var pengirimanList = [` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 11 | `  { kode: "REG", nama: "JNE Reguler (3-5 hari)" },` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 12 | `  { kode: "EXP", nama: "JNE Ekspres (1-2 hari)" }` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 13 | `];` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 14 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 15 | `var paketList = [` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 16 | `  { kode: "PAKET-UT-001", nama: "PAKET IPS Dasar", isi: ["EKMA4116", "EKMA4115"], harga: 120000 },` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 17 | `  { kode: "PAKET-UT-002", nama: "PAKET IPA Dasar", isi: ["BIOL4201", "FISIP4001"], harga: 140000 }` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 18 | `];` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 19 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 20 | `var stokList = [` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 21 | `  {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 22 | `    kode: "EKMA4116",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 23 | `    judul: "Pengantar Manajemen",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 24 | `    kategori: "MK Wajib",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 25 | `    upbjj: "Jakarta",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 26 | `    lokasiRak: "R1-A3",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 27 | `    harga: 65000,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 28 | `    qty: 28,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 29 | `    safety: 20,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 30 | `    catatanHTML: "<em>Edisi 2024, cetak ulang</em>"` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 31 | `  },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 32 | `  {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 33 | `    kode: "EKMA4115",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 34 | `    judul: "Pengantar Akuntansi",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 35 | `    kategori: "MK Wajib",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 36 | `    upbjj: "Jakarta",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 37 | `    lokasiRak: "R1-A4",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 38 | `    harga: 60000,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 39 | `    qty: 7,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 40 | `    safety: 15,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 41 | `    catatanHTML: "<strong>Cover baru</strong>"` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 42 | `  },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 43 | `  {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 44 | `    kode: "BIOL4201",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 45 | `    judul: "Biologi Umum (Praktikum)",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 46 | `    kategori: "Praktikum",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 47 | `    upbjj: "Surabaya",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 48 | `    lokasiRak: "R3-B2",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 49 | `    harga: 80000,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 50 | `    qty: 12,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 51 | `    safety: 10,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 52 | `    catatanHTML: "Butuh <u>pendingin</u> untuk kit basah"` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 53 | `  },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 54 | `  {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 55 | `    kode: "FISIP4001",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 56 | `    judul: "Dasar-Dasar Sosiologi",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 57 | `    kategori: "MK Pilihan",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 58 | `    upbjj: "Makassar",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 59 | `    lokasiRak: "R2-C1",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 60 | `    harga: 55000,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 61 | `    qty: 2,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 62 | `    safety: 8,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 63 | `    catatanHTML: "Stok <i>menipis</i>, prioritaskan reorder"` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 64 | `  }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 65 | `];` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 66 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 67 | `var trackingData = {` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 68 | `  "DO2025-0001": {` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 69 | `    nim: "123456789",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 70 | `    nama: "Rina Wulandari",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 71 | `    status: "Dalam Perjalanan",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 72 | `    ekspedisi: "JNE Reguler (3-5 hari)",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 73 | `    tanggalKirim: "2025-08-25",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 74 | `    paket: "PAKET-UT-001",` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 75 | `    total: 120000,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 76 | `    perjalanan: [` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 77 | `      { waktu: "2025-08-25 10:12:20", keterangan: "Penerimaan di Loket: TANGSEL" },` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 78 | `      { waktu: "2025-08-25 14:07:56", keterangan: "Tiba di Hub: JAKSEL" },` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 79 | `      { waktu: "2025-08-26 08:44:01", keterangan: "Diteruskan ke Kantor Tujuan" }` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 80 | `    ]` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 81 | `  }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 82 | `};` | Menutup blok object/fungsi yang sedang didefinisikan. |

### File: `js/stok-app.js`

| Baris | Kode | Penjelasan |
|---:|---|---|
| 1 | `// =============================================` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 2 | `// stok-app.js — Logika Vue untuk Halaman Stok Bahan Ajar` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 3 | `// STSI4209 Tugas Praktik 2` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 4 | `// =============================================` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 5 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 6 | `var stokApp = new Vue({` | Membuat instance Vue sebagai pusat logika reaktif pada halaman. |
| 7 | `  el: '#stok-app',` | Menentukan elemen HTML target yang dikontrol oleh Vue. |
| 8 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 9 | `  // ─── DATA ────────────────────────────────────` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 10 | `  data: {` | Membuka object data, yaitu state utama yang bersifat reaktif. |
| 11 | `    // Data bahan ajar dari dataBahanAjar.js (digunakan langsung tanpa perubahan)` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 12 | `    upbjjList: upbjjList,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 13 | `    kategoriList: kategoriList,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 14 | `    stok: JSON.parse(JSON.stringify(stokList)), // deep copy agar original tidak berubah` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 15 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 16 | `    // ── Filter & Sort State ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 17 | `    filterUpbjj: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 18 | `    filterKategori: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 19 | `    filterReorder: false,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 20 | `    filterKosong: false,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 21 | `    sortBy: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 22 | `    sortAsc: true,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 23 | `    searchQuery: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 24 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 25 | `    // ── Kategori muncul hanya jika upbjj dipilih (dependent options) ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 26 | `    showKategoriFilter: false,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 27 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 28 | `    // ── Modal Tambah Bahan Ajar ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 29 | `    showModalTambah: false,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 30 | `    formBaru: {` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 31 | `      kode: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 32 | `      judul: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 33 | `      kategori: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 34 | `      upbjj: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 35 | `      lokasiRak: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 36 | `      harga: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 37 | `      qty: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 38 | `      safety: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 39 | `      catatanHTML: ''` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 40 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 41 | `    formErrors: {},` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 42 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 43 | `    // ── Modal Edit ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 44 | `    showModalEdit: false,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 45 | `    formEdit: null,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 46 | `    editIndex: null,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 47 | `    editErrors: {},` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 48 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 49 | `    // ── Toast Notifikasi ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 50 | `    toasts: []` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 51 | `  },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 52 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 53 | `  // ─── COMPUTED ─────────────────────────────────` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 54 | `  // Semua filter & sort dijalankan di computed property agar tidak recompute manual` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 55 | `  computed: {` | Membuka bagian computed property untuk nilai turunan otomatis dari data. |
| 56 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 57 | `    // Daftar kategori yang tersedia di UPBJJ yang dipilih` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 58 | `    kategoriTersedia() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 59 | `      if (!this.filterUpbjj) return this.kategoriList;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 60 | `      var available = this.stok` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 61 | `        .filter(function(s) { return s.upbjj === this.filterUpbjj; }, this)` | Menyaring data array berdasarkan kondisi tertentu. |
| 62 | `        .map(function(s) { return s.kategori; });` | Mengubah setiap item array menjadi bentuk data lain. |
| 63 | `      return [...new Set(available)];` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 64 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 65 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 66 | `    // Stok setelah semua filter & sort diterapkan — CACHED oleh Vue (tidak recompute jika data tidak berubah)` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 67 | `    filteredStok() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 68 | `      var result = this.stok.slice();` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 69 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 70 | `      // Filter pencarian judul/kode` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 71 | `      if (this.searchQuery.trim()) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 72 | `        var q = this.searchQuery.toLowerCase();` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 73 | `        result = result.filter(function(s) {` | Menyaring data array berdasarkan kondisi tertentu. |
| 74 | `          return s.judul.toLowerCase().includes(q) \|\| s.kode.toLowerCase().includes(q);` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 75 | `        });` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 76 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 77 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 78 | `      // Filter UT-Daerah` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 79 | `      if (this.filterUpbjj) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 80 | `        result = result.filter(function(s) { return s.upbjj === this.filterUpbjj; }, this);` | Menyaring data array berdasarkan kondisi tertentu. |
| 81 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 82 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 83 | `      // Filter Kategori (dependent — muncul setelah upbjj dipilih)` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 84 | `      if (this.filterUpbjj && this.filterKategori) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 85 | `        result = result.filter(function(s) { return s.kategori === this.filterKategori; }, this);` | Menyaring data array berdasarkan kondisi tertentu. |
| 86 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 87 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 88 | `      // Filter reorder: qty < safety` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 89 | `      if (this.filterReorder) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 90 | `        result = result.filter(function(s) { return s.qty < s.safety; });` | Menyaring data array berdasarkan kondisi tertentu. |
| 91 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 92 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 93 | `      // Filter kosong: qty = 0` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 94 | `      if (this.filterKosong) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 95 | `        result = result.filter(function(s) { return s.qty === 0; });` | Menyaring data array berdasarkan kondisi tertentu. |
| 96 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 97 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 98 | `      // Sort` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 99 | `      if (this.sortBy) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 100 | `        var key = this.sortBy;` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 101 | `        var asc = this.sortAsc;` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 102 | `        result.sort(function(a, b) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 103 | `          var va = a[key], vb = b[key];` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 104 | `          if (typeof va === 'string') va = va.toLowerCase();` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 105 | `          if (typeof vb === 'string') vb = vb.toLowerCase();` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 106 | `          if (va < vb) return asc ? -1 : 1;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 107 | `          if (va > vb) return asc ? 1 : -1;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 108 | `          return 0;` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 109 | `        });` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 110 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 111 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 112 | `      return result;` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 113 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 114 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 115 | `    // Statistik ringkasan stok` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 116 | `    statsAman()    { return this.stok.filter(function(s) { return s.qty >= s.safety; }).length; },` | Menyaring data array berdasarkan kondisi tertentu. |
| 117 | `    statsMenipis() { return this.stok.filter(function(s) { return s.qty > 0 && s.qty < s.safety; }).length; },` | Menyaring data array berdasarkan kondisi tertentu. |
| 118 | `    statsKosong()  { return this.stok.filter(function(s) { return s.qty === 0; }).length; },` | Menyaring data array berdasarkan kondisi tertentu. |
| 119 | `    statsTotal()   { return this.stok.length; },` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 120 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 121 | `    // Total jumlah hasil filter` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 122 | `    totalHasil()   { return this.filteredStok.length; },` | Menyaring data array berdasarkan kondisi tertentu. |
| 123 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 124 | `    // Label sort yang aktif` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 125 | `    sortLabel() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 126 | `      var map = { judul: 'Judul', qty: 'Stok', harga: 'Harga' };` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 127 | `      if (!this.sortBy) return '';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 128 | `      return (this.sortAsc ? '↑ ' : '↓ ') + (map[this.sortBy] \|\| this.sortBy);` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 129 | `    }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 130 | `  },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 131 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 132 | `  // ─── WATCHERS ─────────────────────────────────` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 133 | `  // WATCHER 1: Pantau perubahan filterUpbjj → tampilkan/sembunyikan filter kategori & reset kategori` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 134 | `  watch: {` | Membuka bagian watcher untuk memantau perubahan data tertentu. |
| 135 | `    filterUpbjj(newVal) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 136 | `      this.showKategoriFilter = newVal !== '';` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 137 | `      this.filterKategori = ''; // reset kategori saat upbjj berubah` | Menyaring data array berdasarkan kondisi tertentu. |
| 138 | `      if (newVal) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 139 | `        this.addToast('Filter UT-Daerah: ' + newVal, 'info');` | Memanggil/menyediakan helper notifikasi toast untuk feedback pengguna. |
| 140 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 141 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 142 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 143 | `    // WATCHER 2: Pantau stok kosong — berikan peringatan otomatis jika ada stok = 0` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 144 | `    stok: {` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 145 | `      deep: true,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 146 | `      handler(newStok) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 147 | `        var kosong = newStok.filter(function(s) { return s.qty === 0; });` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 148 | `        if (kosong.length > 0) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 149 | `          var judul = kosong.map(function(s) { return s.kode; }).join(', ');` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 150 | `          console.warn('[SITTA] Stok kosong terdeteksi:', judul);` | Menampilkan peringatan debugging ke console browser. |
| 151 | `        }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 152 | `        // Pantau stok menipis (qty < safety) dan tampilkan alert di konsol` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 153 | `        var menipis = newStok.filter(function(s) { return s.qty > 0 && s.qty < s.safety; });` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 154 | `        if (menipis.length > 0) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 155 | `          menipis.forEach(function(s) {` | Melakukan iterasi pada array/object untuk memproses setiap item. |
| 156 | `            console.warn('[SITTA] Stok menipis:', s.kode, '\| Qty:', s.qty, '\| Safety:', s.safety);` | Menampilkan peringatan debugging ke console browser. |
| 157 | `          });` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 158 | `        }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 159 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 160 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 161 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 162 | `    // WATCHER 3: Pantau perubahan filterKategori untuk toast notifikasi` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 163 | `    filterKategori(newVal) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 164 | `      if (newVal) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 165 | `        this.addToast('Filter Kategori: ' + newVal, 'info');` | Memanggil/menyediakan helper notifikasi toast untuk feedback pengguna. |
| 166 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 167 | `    }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 168 | `  },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 169 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 170 | `  // ─── METHODS ─────────────────────────────────` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 171 | `  methods: {` | Membuka bagian methods yang berisi fungsi aksi aplikasi. |
| 172 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 173 | `    // ── Status & Tampilan ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 174 | `    getStatusClass(s) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 175 | `      if (s.qty === 0)         return 'badge-kosong';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 176 | `      if (s.qty < s.safety)    return 'badge-menipis';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 177 | `      return 'badge-aman';` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 178 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 179 | `    getStatusIcon(s) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 180 | `      if (s.qty === 0)         return '🔴';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 181 | `      if (s.qty < s.safety)    return '⚠️';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 182 | `      return '✅';` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 183 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 184 | `    getStatusText(s) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 185 | `      if (s.qty === 0)         return 'Kosong';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 186 | `      if (s.qty < s.safety)    return 'Menipis';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 187 | `      return 'Aman';` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 188 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 189 | `    formatHarga(val) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 190 | `      return 'Rp ' + Number(val).toLocaleString('id-ID');` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 191 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 192 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 193 | `    // ── Sort ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 194 | `    setSort(key) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 195 | `      if (this.sortBy === key) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 196 | `        this.sortAsc = !this.sortAsc; // toggle arah` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 197 | `      } else {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 198 | `        this.sortBy = key;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 199 | `        this.sortAsc = true;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 200 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 201 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 202 | `    getSortIcon(key) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 203 | `      if (this.sortBy !== key) return '↕';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 204 | `      return this.sortAsc ? '↑' : '↓';` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 205 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 206 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 207 | `    // ── Reset Filter ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 208 | `    resetFilter() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 209 | `      this.filterUpbjj = '';` | Menyaring data array berdasarkan kondisi tertentu. |
| 210 | `      this.filterKategori = '';` | Menyaring data array berdasarkan kondisi tertentu. |
| 211 | `      this.filterReorder = false;` | Menyaring data array berdasarkan kondisi tertentu. |
| 212 | `      this.filterKosong = false;` | Menyaring data array berdasarkan kondisi tertentu. |
| 213 | `      this.sortBy = '';` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 214 | `      this.sortAsc = true;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 215 | `      this.searchQuery = '';` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 216 | `      this.showKategoriFilter = false;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 217 | `      this.addToast('Filter berhasil direset', 'success');` | Memanggil/menyediakan helper notifikasi toast untuk feedback pengguna. |
| 218 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 219 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 220 | `    // ── Modal Tambah ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 221 | `    bukaModalTambah() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 222 | `      this.formBaru = { kode: '', judul: '', kategori: '', upbjj: '', lokasiRak: '', harga: '', qty: '', safety: '', catatanHTML: '' };` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 223 | `      this.formErrors = {};` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 224 | `      this.showModalTambah = true;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 225 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 226 | `    tutupModalTambah() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 227 | `      this.showModalTambah = false;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 228 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 229 | `    validasiForm(form) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 230 | `      var errors = {};` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 231 | `      if (!form.kode.trim())     errors.kode = 'Kode MK wajib diisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 232 | `      else if (!/^[A-Z]{4}\d{4}$/.test(form.kode.trim())) errors.kode = 'Format kode: 4 huruf + 4 angka (contoh: EKMA4116)';` | Percabangan lanjutan jika kondisi pertama tidak terpenuhi. |
| 233 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 234 | `      if (!form.judul.trim())    errors.judul = 'Judul MK wajib diisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 235 | `      if (!form.kategori)        errors.kategori = 'Kategori wajib dipilih';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 236 | `      if (!form.upbjj)           errors.upbjj = 'UT-Daerah wajib dipilih';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 237 | `      if (!form.lokasiRak.trim()) errors.lokasiRak = 'Lokasi rak wajib diisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 238 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 239 | `      if (form.harga === '' \|\| form.harga === null) errors.harga = 'Harga wajib diisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 240 | `      else if (Number(form.harga) < 0) errors.harga = 'Harga tidak boleh negatif';` | Percabangan lanjutan jika kondisi pertama tidak terpenuhi. |
| 241 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 242 | `      if (form.qty === '' \|\| form.qty === null) errors.qty = 'Jumlah stok wajib diisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 243 | `      else if (Number(form.qty) < 0) errors.qty = 'Stok tidak boleh negatif';` | Percabangan lanjutan jika kondisi pertama tidak terpenuhi. |
| 244 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 245 | `      if (form.safety === '' \|\| form.safety === null) errors.safety = 'Safety stock wajib diisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 246 | `      else if (Number(form.safety) < 0) errors.safety = 'Safety stock tidak boleh negatif';` | Percabangan lanjutan jika kondisi pertama tidak terpenuhi. |
| 247 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 248 | `      // Cek duplikasi kode` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 249 | `      if (!errors.kode) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 250 | `        var duplikat = this.stok.find(function(s) { return s.kode === form.kode.trim(); });` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 251 | `        if (duplikat) errors.kode = 'Kode MK sudah terdaftar';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 252 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 253 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 254 | `      return errors;` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 255 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 256 | `    simpanBahanAjar() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 257 | `      this.formErrors = this.validasiForm(this.formBaru);` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 258 | `      if (Object.keys(this.formErrors).length > 0) return;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 259 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 260 | `      this.stok.push({` | Menambahkan item baru ke array reaktif Vue. |
| 261 | `        kode: this.formBaru.kode.trim().toUpperCase(),` | Membersihkan spasi di awal/akhir input agar validasi lebih akurat. |
| 262 | `        judul: this.formBaru.judul.trim(),` | Membersihkan spasi di awal/akhir input agar validasi lebih akurat. |
| 263 | `        kategori: this.formBaru.kategori,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 264 | `        upbjj: this.formBaru.upbjj,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 265 | `        lokasiRak: this.formBaru.lokasiRak.trim().toUpperCase(),` | Membersihkan spasi di awal/akhir input agar validasi lebih akurat. |
| 266 | `        harga: Number(this.formBaru.harga),` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 267 | `        qty: Number(this.formBaru.qty),` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 268 | `        safety: Number(this.formBaru.safety),` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 269 | `        catatanHTML: this.formBaru.catatanHTML` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 270 | `      });` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 271 | `      this.showModalTambah = false;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 272 | `      this.addToast('✅ Bahan ajar ' + this.formBaru.kode + ' berhasil ditambahkan!', 'success');` | Memanggil/menyediakan helper notifikasi toast untuk feedback pengguna. |
| 273 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 274 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 275 | `    // ── Modal Edit ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 276 | `    bukaModalEdit(item, index) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 277 | `      // Cari index di stok asli berdasarkan kode` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 278 | `      var realIndex = this.stok.findIndex(function(s) { return s.kode === item.kode; });` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 279 | `      this.editIndex = realIndex;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 280 | `      this.formEdit = Object.assign({}, item); // shallow copy` | Membuat salinan object atau menggabungkan properti object. |
| 281 | `      this.editErrors = {};` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 282 | `      this.showModalEdit = true;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 283 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 284 | `    tutupModalEdit() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 285 | `      this.showModalEdit = false;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 286 | `      this.formEdit = null;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 287 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 288 | `    simpanEdit() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 289 | `      var editErrors = {};` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 290 | `      if (!this.formEdit.judul.trim()) editErrors.judul = 'Judul wajib diisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 291 | `      if (this.formEdit.harga === '' \|\| Number(this.formEdit.harga) < 0) editErrors.harga = 'Harga tidak valid';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 292 | `      if (this.formEdit.qty === ''   \|\| Number(this.formEdit.qty) < 0)   editErrors.qty = 'Stok tidak valid';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 293 | `      if (this.formEdit.safety === ''\|\| Number(this.formEdit.safety) < 0) editErrors.safety = 'Safety tidak valid';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 294 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 295 | `      this.editErrors = editErrors;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 296 | `      if (Object.keys(editErrors).length > 0) return;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 297 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 298 | `      // Update data — Vue.set agar reaktif` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 299 | `      Vue.set(this.stok, this.editIndex, {` | Memperbarui item array secara reaktif agar perubahan terbaca oleh Vue 2. |
| 300 | `        kode:        this.formEdit.kode,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 301 | `        judul:       this.formEdit.judul.trim(),` | Membersihkan spasi di awal/akhir input agar validasi lebih akurat. |
| 302 | `        kategori:    this.formEdit.kategori,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 303 | `        upbjj:       this.formEdit.upbjj,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 304 | `        lokasiRak:   this.formEdit.lokasiRak.trim().toUpperCase(),` | Membersihkan spasi di awal/akhir input agar validasi lebih akurat. |
| 305 | `        harga:       Number(this.formEdit.harga),` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 306 | `        qty:         Number(this.formEdit.qty),` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 307 | `        safety:      Number(this.formEdit.safety),` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 308 | `        catatanHTML: this.formEdit.catatanHTML` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 309 | `      });` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 310 | `      this.showModalEdit = false;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 311 | `      this.addToast('✏️ Data ' + this.formEdit.kode + ' berhasil diperbarui!', 'success');` | Memanggil/menyediakan helper notifikasi toast untuk feedback pengguna. |
| 312 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 313 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 314 | `    // ── Toast Helper ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 315 | `    addToast(message, type) {` | Memanggil/menyediakan helper notifikasi toast untuk feedback pengguna. |
| 316 | `      var id = Date.now();` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 317 | `      this.toasts.push({ id: id, message: message, type: type \|\| 'info' });` | Menambahkan item baru ke array reaktif Vue. |
| 318 | `      var self = this;` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 319 | `      setTimeout(function() {` | Menjalankan fungsi setelah jeda waktu tertentu, dipakai untuk auto-hide toast. |
| 320 | `        self.removeToast(id);` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 321 | `      }, 3000);` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 322 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 323 | `    removeToast(id) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 324 | `      this.toasts = this.toasts.filter(function(t) { return t.id !== id; });` | Menyaring data array berdasarkan kondisi tertentu. |
| 325 | `    }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 326 | `  }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 327 | `});` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |

### File: `js/tracking-app.js`

| Baris | Kode | Penjelasan |
|---:|---|---|
| 1 | `// =============================================` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 2 | `// tracking-app.js — Logika Vue untuk Halaman Tracking DO` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 3 | `// STSI4209 Tugas Praktik 2` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 4 | `// =============================================` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 5 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 6 | `var trackingApp = new Vue({` | Membuat instance Vue sebagai pusat logika reaktif pada halaman. |
| 7 | `  el: '#tracking-app',` | Menentukan elemen HTML target yang dikontrol oleh Vue. |
| 8 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 9 | `  // ─── DATA ─────────────────────────────────────` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 10 | `  data: {` | Membuka object data, yaitu state utama yang bersifat reaktif. |
| 11 | `    // Data dari dataBahanAjar.js` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 12 | `    paket: paketList,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 13 | `    pengirimanList: pengirimanList,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 14 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 15 | `    // Daftar DO — diinisialisasi dari dummy data trackingData` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 16 | `    doList: (function() {` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 17 | `      var list = [];` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 18 | `      Object.keys(trackingData).forEach(function(noDO) {` | Melakukan iterasi pada array/object untuk memproses setiap item. |
| 19 | `        var item = Object.assign({ noDO: noDO }, trackingData[noDO]);` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 20 | `        list.push(item);` | Menambahkan item baru ke array reaktif Vue. |
| 21 | `      });` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 22 | `      return list;` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 23 | `    })(),` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 24 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 25 | `    // State view` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 26 | `    viewMode: 'list', // 'list' \| 'detail' \| 'tambah'` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 27 | `    selectedDO: null,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 28 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 29 | `    // ── Form Tambah DO ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 30 | `    showModalTambah: false,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 31 | `    formDO: {` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 32 | `      nim: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 33 | `      nama: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 34 | `      ekspedisi: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 35 | `      paketKode: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 36 | `      tanggalKirim: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 37 | `      catatanTambahan: ''` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 38 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 39 | `    formErrors: {},` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 40 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 41 | `    // Auto-fill tanggal hari ini` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 42 | `    today: new Date().toISOString().split('T')[0],` | Menggunakan object Date untuk mengambil/memformat tanggal. |
| 43 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 44 | `    // Toast` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 45 | `    toasts: [],` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 46 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 47 | `    // Search DO` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 48 | `    searchDO: ''` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 49 | `  },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 50 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 51 | `  // ─── COMPUTED ─────────────────────────────────` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 52 | `  computed: {` | Membuka bagian computed property untuk nilai turunan otomatis dari data. |
| 53 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 54 | `    // Generate nomor DO berikutnya secara otomatis` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 55 | `    nextNoDO() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 56 | `      var year = new Date().getFullYear();` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 57 | `      var prefix = 'DO' + year + '-';` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 58 | `      // Cari sequence number tertinggi` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 59 | `      var maxSeq = 0;` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 60 | `      this.doList.forEach(function(d) {` | Melakukan iterasi pada array/object untuk memproses setiap item. |
| 61 | `        if (d.noDO && d.noDO.startsWith(prefix)) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 62 | `          var seq = parseInt(d.noDO.replace(prefix, ''), 10);` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 63 | `          if (!isNaN(seq) && seq > maxSeq) maxSeq = seq;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 64 | `        }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 65 | `      });` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 66 | `      var nextSeq = String(maxSeq + 1).padStart(4, '0');` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 67 | `      return prefix + nextSeq;` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 68 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 69 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 70 | `    // Detail paket yang dipilih di form` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 71 | `    selectedPaketDetail() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 72 | `      if (!this.formDO.paketKode) return null;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 73 | `      return this.paket.find(function(p) { return p.kode === this.formDO.paketKode; }, this) \|\| null;` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 74 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 75 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 76 | `    // Total harga otomatis dari paket yang dipilih` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 77 | `    totalHarga() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 78 | `      if (!this.selectedPaketDetail) return 0;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 79 | `      return this.selectedPaketDetail.harga;` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 80 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 81 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 82 | `    // DO yang difilter berdasarkan pencarian` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 83 | `    filteredDO() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 84 | `      if (!this.searchDO.trim()) return this.doList;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 85 | `      var q = this.searchDO.toLowerCase();` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 86 | `      return this.doList.filter(function(d) {` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 87 | `        return d.noDO.toLowerCase().includes(q)` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 88 | `          \|\| (d.nim && d.nim.toLowerCase().includes(q))` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 89 | `          \|\| (d.nama && d.nama.toLowerCase().includes(q));` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 90 | `      });` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 91 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 92 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 93 | `    // Jumlah DO per status` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 94 | `    doStats() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 95 | `      var stats = { total: this.doList.length, perjalanan: 0, terkirim: 0, pending: 0 };` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 96 | `      this.doList.forEach(function(d) {` | Melakukan iterasi pada array/object untuk memproses setiap item. |
| 97 | `        if (d.status === 'Terkirim') stats.terkirim++;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 98 | `        else if (d.status === 'Dalam Perjalanan') stats.perjalanan++;` | Percabangan lanjutan jika kondisi pertama tidak terpenuhi. |
| 99 | `        else stats.pending++;` | Cabang alternatif saat kondisi sebelumnya tidak terpenuhi. |
| 100 | `      });` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 101 | `      return stats;` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 102 | `    }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 103 | `  },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 104 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 105 | `  // ─── WATCHERS ─────────────────────────────────` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 106 | `  watch: {` | Membuka bagian watcher untuk memantau perubahan data tertentu. |
| 107 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 108 | `    // WATCHER 1: Pantau perubahan paket yang dipilih di form → log ke konsol dan notifikasi` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 109 | `    'formDO.paketKode'(newKode) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 110 | `      if (newKode) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 111 | `        var paket = this.paket.find(function(p) { return p.kode === newKode; });` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 112 | `        if (paket) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 113 | `          console.log('[SITTA DO] Paket dipilih:', paket.nama, '\| Harga:', paket.harga);` | Menampilkan informasi debugging ke console browser. |
| 114 | `          // Tidak perlu set apapun — totalHarga sudah computed` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 115 | `        }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 116 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 117 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 118 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 119 | `    // WATCHER 2: Pantau doList — jika ada DO baru ditambahkan, tampilkan summary di konsol` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 120 | `    doList: {` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 121 | `      deep: true,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 122 | `      handler(newList) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 123 | `        console.log('[SITTA DO] Total DO aktif:', newList.length);` | Menampilkan informasi debugging ke console browser. |
| 124 | `        var perjalanan = newList.filter(function(d) { return d.status === 'Dalam Perjalanan'; });` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 125 | `        if (perjalanan.length > 0) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 126 | `          console.log('[SITTA DO] DO dalam perjalanan:', perjalanan.map(function(d) { return d.noDO; }).join(', '));` | Mengubah setiap item array menjadi bentuk data lain. |
| 127 | `        }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 128 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 129 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 130 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 131 | `    // WATCHER 3: Pantau formDO.ekspedisi untuk log pilihan pengiriman` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 132 | `    'formDO.ekspedisi'(newVal) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 133 | `      if (newVal) {` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 134 | `        console.log('[SITTA DO] Ekspedisi dipilih:', newVal);` | Menampilkan informasi debugging ke console browser. |
| 135 | `      }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 136 | `    }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 137 | `  },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 138 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 139 | `  // ─── METHODS ─────────────────────────────────` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 140 | `  methods: {` | Membuka bagian methods yang berisi fungsi aksi aplikasi. |
| 141 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 142 | `    // ── Navigasi View ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 143 | `    lihatDetail(doItem) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 144 | `      this.selectedDO = doItem;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 145 | `      this.viewMode = 'detail';` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 146 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 147 | `    kembaliKeList() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 148 | `      this.viewMode = 'list';` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 149 | `      this.selectedDO = null;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 150 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 151 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 152 | `    // ── Format ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 153 | `    formatHarga(val) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 154 | `      return 'Rp ' + Number(val).toLocaleString('id-ID');` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 155 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 156 | `    formatTanggal(tgl) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 157 | `      if (!tgl) return '-';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 158 | `      var d = new Date(tgl);` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 159 | `      return d.toLocaleDateString('id-ID', { day: '2-digit', month: 'long', year: 'numeric' });` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 160 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 161 | `    getStatusClass(status) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 162 | `      if (status === 'Terkirim')         return 'badge-aman';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 163 | `      if (status === 'Dalam Perjalanan') return 'badge-info';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 164 | `      return 'badge-neutral';` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 165 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 166 | `    getStatusIcon(status) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 167 | `      if (status === 'Terkirim')         return '✅';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 168 | `      if (status === 'Dalam Perjalanan') return '🚚';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 169 | `      return '⏳';` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 170 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 171 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 172 | `    // ── Modal Tambah DO ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 173 | `    bukaModalTambah() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 174 | `      this.formDO = {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 175 | `        nim: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 176 | `        nama: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 177 | `        ekspedisi: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 178 | `        paketKode: '',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 179 | `        tanggalKirim: this.today,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 180 | `        catatanTambahan: ''` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 181 | `      };` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 182 | `      this.formErrors = {};` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 183 | `      this.showModalTambah = true;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 184 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 185 | `    tutupModalTambah() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 186 | `      this.showModalTambah = false;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 187 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 188 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 189 | `    // ── Validasi Form DO ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 190 | `    validasiFormDO() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 191 | `      var errors = {};` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 192 | `      if (!this.formDO.nim.trim())    errors.nim = 'NIM wajib diisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 193 | `      else if (!/^\d{9}$/.test(this.formDO.nim.trim())) errors.nim = 'NIM harus 9 digit angka';` | Percabangan lanjutan jika kondisi pertama tidak terpenuhi. |
| 194 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 195 | `      if (!this.formDO.nama.trim())   errors.nama = 'Nama wajib diisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 196 | `      if (!this.formDO.ekspedisi)     errors.ekspedisi = 'Pilih jenis ekspedisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 197 | `      if (!this.formDO.paketKode)     errors.paketKode = 'Pilih paket bahan ajar';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 198 | `      if (!this.formDO.tanggalKirim)  errors.tanggalKirim = 'Tanggal kirim wajib diisi';` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 199 | `      return errors;` | Mengembalikan hasil dari fungsi/computed agar bisa dipakai oleh Vue atau tampilan. |
| 200 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 201 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 202 | `    // ── Simpan DO Baru ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 203 | `    simpanDO() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 204 | `      this.formErrors = this.validasiFormDO();` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 205 | `      if (Object.keys(this.formErrors).length > 0) return;` | Percabangan untuk menjalankan logika hanya saat kondisi tertentu terpenuhi. |
| 206 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 207 | `      var noDO = this.nextNoDO;` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 208 | `      var paketDipilih = this.selectedPaketDetail;` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 209 | `      var tanggalKirim = this.formDO.tanggalKirim;` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 210 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 211 | `      var doBaru = {` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 212 | `        noDO: noDO,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 213 | `        nim: this.formDO.nim.trim(),` | Membersihkan spasi di awal/akhir input agar validasi lebih akurat. |
| 214 | `        nama: this.formDO.nama.trim(),` | Membersihkan spasi di awal/akhir input agar validasi lebih akurat. |
| 215 | `        status: 'Dalam Perjalanan',` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 216 | `        ekspedisi: this.formDO.ekspedisi,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 217 | `        tanggalKirim: tanggalKirim,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 218 | `        paket: this.formDO.paketKode,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 219 | `        total: this.totalHarga,` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 220 | `        perjalanan: [` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 221 | `          {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 222 | `            waktu: new Date().toISOString().replace('T', ' ').substring(0, 19),` | Menggunakan object Date untuk mengambil/memformat tanggal. |
| 223 | `            keterangan: 'DO dibuat — menunggu proses pengiriman'` | Mendefinisikan properti object atau pasangan key-value dalam konfigurasi/data Vue. |
| 224 | `          }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 225 | `        ]` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 226 | `      };` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 227 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 228 | `      this.doList.push(doBaru);` | Menambahkan item baru ke array reaktif Vue. |
| 229 | `      this.showModalTambah = false;` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 230 | `      this.addToast('✅ DO ' + noDO + ' berhasil dibuat!', 'success');` | Memanggil/menyediakan helper notifikasi toast untuk feedback pengguna. |
| 231 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 232 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 233 | `    // ── Toast ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 234 | `    addToast(message, type) {` | Memanggil/menyediakan helper notifikasi toast untuk feedback pengguna. |
| 235 | `      var id = Date.now();` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 236 | `      this.toasts.push({ id: id, message: message, type: type \|\| 'info' });` | Menambahkan item baru ke array reaktif Vue. |
| 237 | `      var self = this;` | Mendeklarasikan variabel lokal/global untuk menyimpan nilai yang digunakan dalam proses aplikasi. |
| 238 | `      setTimeout(function() {` | Menjalankan fungsi setelah jeda waktu tertentu, dipakai untuk auto-hide toast. |
| 239 | `        self.removeToast(id);` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 240 | `      }, 3500);` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 241 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 242 | `    removeToast(id) {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 243 | `      this.toasts = this.toasts.filter(function(t) { return t.id !== id; });` | Menyaring data array berdasarkan kondisi tertentu. |
| 244 | `    },` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 245 | `` | Baris kosong untuk memisahkan blok kode agar lebih mudah dibaca. |
| 246 | `    // ── Isi tanggal hari ini ──` | Komentar JavaScript yang menjelaskan fungsi bagian kode. |
| 247 | `    isiTanggalHariIni() {` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |
| 248 | `      this.formDO.tanggalKirim = new Date().toISOString().split('T')[0];` | Menggunakan object Date untuk mengambil/memformat tanggal. |
| 249 | `    }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 250 | `  }` | Menutup blok object/fungsi yang sedang didefinisikan. |
| 251 | `});` | Menjalankan logika JavaScript untuk data, validasi, interaksi pengguna, atau reaktivitas Vue. |

### File: `css/style.css`

| Baris | Kode | Penjelasan |
|---:|---|---|
| 1 | `/* =============================================` | Komentar CSS sebagai penanda bagian style. |
| 2 | `   style.css — SITTA UT \| Sistem Informasi Tiras & Transaksi Bahan Ajar` | Bagian aturan CSS yang mendukung tampilan visual aplikasi. |
| 3 | `   ============================================= */` | Bagian aturan CSS yang mendukung tampilan visual aplikasi. |
| 4 | `` | Baris kosong untuk memisahkan blok style. |
| 5 | `@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap');` | Mengimpor font dari Google Fonts untuk mempercantik tampilan aplikasi. |
| 6 | `` | Baris kosong untuk memisahkan blok style. |
| 7 | `/* ---------- CSS Variables ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 8 | `:root {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 9 | `  --primary:       #1a4f8a;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 10 | `  --primary-light: #2563b0;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 11 | `  --primary-dark:  #0f3060;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 12 | `  --accent:        #f59e0b;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 13 | `  --accent-light:  #fcd34d;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 14 | `  --success:       #16a34a;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 15 | `  --success-bg:    #dcfce7;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 16 | `  --warning:       #d97706;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 17 | `  --warning-bg:    #fef3c7;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 18 | `  --danger:        #dc2626;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 19 | `  --danger-bg:     #fee2e2;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 20 | `  --bg:            #f0f4f8;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 21 | `  --bg-card:       #ffffff;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 22 | `  --border:        #dde3ea;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 23 | `  --text:          #1e293b;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 24 | `  --text-muted:    #64748b;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 25 | `  --text-light:    #94a3b8;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 26 | `  --nav-height:    64px;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 27 | `  --radius:        10px;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 28 | `  --radius-lg:     16px;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 29 | `  --shadow:        0 2px 8px rgba(0,0,0,0.08);` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 30 | `  --shadow-md:     0 4px 16px rgba(0,0,0,0.12);` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 31 | `  --shadow-lg:     0 8px 32px rgba(0,0,0,0.15);` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 32 | `  --font:          'Plus Jakarta Sans', sans-serif;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 33 | `  --font-mono:     'JetBrains Mono', monospace;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 34 | `  --transition:    0.2s ease;` | Mendefinisikan CSS variable agar warna, radius, font, dan shadow konsisten di seluruh aplikasi. |
| 35 | `}` | Menutup blok selector CSS. |
| 36 | `` | Baris kosong untuk memisahkan blok style. |
| 37 | `/* ---------- Reset & Base ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 38 | `*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 39 | `html { scroll-behavior: smooth; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 40 | `body {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 41 | `  font-family: var(--font);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 42 | `  background: var(--bg);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 43 | `  color: var(--text);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 44 | `  font-size: 14px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 45 | `  line-height: 1.6;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 46 | `  min-height: 100vh;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 47 | `}` | Menutup blok selector CSS. |
| 48 | `` | Baris kosong untuk memisahkan blok style. |
| 49 | `/* ---------- Navbar ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 50 | `.navbar {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 51 | `  position: sticky;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 52 | `  top: 0;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 53 | `  z-index: 100;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 54 | `  background: var(--primary-dark);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 55 | `  height: var(--nav-height);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 56 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 57 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 58 | `  padding: 0 2rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 59 | `  gap: 2rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 60 | `  box-shadow: 0 2px 16px rgba(15,48,96,0.4);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 61 | `}` | Menutup blok selector CSS. |
| 62 | `.navbar-brand {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 63 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 64 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 65 | `  gap: 10px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 66 | `  text-decoration: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 67 | `  margin-right: auto;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 68 | `}` | Menutup blok selector CSS. |
| 69 | `.navbar-brand .logo-icon {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 70 | `  width: 36px; height: 36px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 71 | `  background: var(--accent);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 72 | `  border-radius: 8px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 73 | `  display: flex; align-items: center; justify-content: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 74 | `  font-size: 18px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 75 | `}` | Menutup blok selector CSS. |
| 76 | `.navbar-brand .brand-text {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 77 | `  display: flex; flex-direction: column; line-height: 1.2;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 78 | `}` | Menutup blok selector CSS. |
| 79 | `.navbar-brand .brand-name {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 80 | `  font-size: 15px; font-weight: 800; color: #fff; letter-spacing: 0.5px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 81 | `}` | Menutup blok selector CSS. |
| 82 | `.navbar-brand .brand-sub {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 83 | `  font-size: 10px; font-weight: 400; color: rgba(255,255,255,0.55); letter-spacing: 1px; text-transform: uppercase;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 84 | `}` | Menutup blok selector CSS. |
| 85 | `.nav-link {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 86 | `  text-decoration: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 87 | `  color: rgba(255,255,255,0.7);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 88 | `  font-weight: 500;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 89 | `  font-size: 13px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 90 | `  padding: 6px 14px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 91 | `  border-radius: 6px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 92 | `  transition: all var(--transition);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 93 | `  border: 1px solid transparent;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 94 | `}` | Menutup blok selector CSS. |
| 95 | `.nav-link:hover, .nav-link.active {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 96 | `  color: #fff;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 97 | `  background: rgba(255,255,255,0.12);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 98 | `  border-color: rgba(255,255,255,0.2);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 99 | `}` | Menutup blok selector CSS. |
| 100 | `` | Baris kosong untuk memisahkan blok style. |
| 101 | `/* ---------- Page Layout ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 102 | `.page-wrapper {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 103 | `  max-width: 1300px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 104 | `  margin: 0 auto;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 105 | `  padding: 2rem 1.5rem 4rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 106 | `}` | Menutup blok selector CSS. |
| 107 | `.page-header {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 108 | `  margin-bottom: 1.75rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 109 | `}` | Menutup blok selector CSS. |
| 110 | `.page-title {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 111 | `  font-size: 22px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 112 | `  font-weight: 800;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 113 | `  color: var(--primary-dark);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 114 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 115 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 116 | `  gap: 10px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 117 | `}` | Menutup blok selector CSS. |
| 118 | `.page-title .title-icon {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 119 | `  font-size: 24px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 120 | `}` | Menutup blok selector CSS. |
| 121 | `.page-subtitle {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 122 | `  font-size: 13px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 123 | `  color: var(--text-muted);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 124 | `  margin-top: 4px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 125 | `  margin-left: 34px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 126 | `}` | Menutup blok selector CSS. |
| 127 | `` | Baris kosong untuk memisahkan blok style. |
| 128 | `/* ---------- Card ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 129 | `.card {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 130 | `  background: var(--bg-card);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 131 | `  border-radius: var(--radius-lg);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 132 | `  border: 1px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 133 | `  box-shadow: var(--shadow);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 134 | `}` | Menutup blok selector CSS. |
| 135 | `.card-header {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 136 | `  padding: 1rem 1.25rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 137 | `  border-bottom: 1px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 138 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 139 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 140 | `  gap: 8px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 141 | `  font-weight: 700;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 142 | `  font-size: 13px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 143 | `  color: var(--primary);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 144 | `  text-transform: uppercase;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 145 | `  letter-spacing: 0.5px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 146 | `}` | Menutup blok selector CSS. |
| 147 | `.card-body { padding: 1.25rem; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 148 | `` | Baris kosong untuk memisahkan blok style. |
| 149 | `/* ---------- Filter Bar ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 150 | `.filter-bar {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 151 | `  background: var(--bg-card);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 152 | `  border-radius: var(--radius-lg);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 153 | `  border: 1px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 154 | `  padding: 1.25rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 155 | `  margin-bottom: 1.25rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 156 | `  box-shadow: var(--shadow);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 157 | `}` | Menutup blok selector CSS. |
| 158 | `.filter-bar-title {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 159 | `  font-size: 12px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 160 | `  font-weight: 700;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 161 | `  text-transform: uppercase;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 162 | `  letter-spacing: 1px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 163 | `  color: var(--text-muted);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 164 | `  margin-bottom: 1rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 165 | `}` | Menutup blok selector CSS. |
| 166 | `.filter-row {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 167 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 168 | `  flex-wrap: wrap;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 169 | `  gap: 10px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 170 | `  align-items: flex-end;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 171 | `}` | Menutup blok selector CSS. |
| 172 | `.filter-group {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 173 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 174 | `  flex-direction: column;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 175 | `  gap: 4px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 176 | `  min-width: 150px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 177 | `  flex: 1;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 178 | `}` | Menutup blok selector CSS. |
| 179 | `.filter-group label {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 180 | `  font-size: 11px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 181 | `  font-weight: 600;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 182 | `  color: var(--text-muted);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 183 | `  text-transform: uppercase;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 184 | `  letter-spacing: 0.5px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 185 | `}` | Menutup blok selector CSS. |
| 186 | `.filter-divider {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 187 | `  width: 100%;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 188 | `  height: 1px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 189 | `  background: var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 190 | `  margin: 10px 0;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 191 | `}` | Menutup blok selector CSS. |
| 192 | `.filter-check-group {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 193 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 194 | `  flex-wrap: wrap;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 195 | `  gap: 10px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 196 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 197 | `}` | Menutup blok selector CSS. |
| 198 | `.filter-check-label {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 199 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 200 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 201 | `  gap: 6px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 202 | `  cursor: pointer;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 203 | `  font-size: 13px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 204 | `  color: var(--text);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 205 | `  font-weight: 500;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 206 | `  padding: 6px 10px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 207 | `  border-radius: 6px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 208 | `  border: 1px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 209 | `  transition: all var(--transition);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 210 | `  user-select: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 211 | `}` | Menutup blok selector CSS. |
| 212 | `.filter-check-label:hover { border-color: var(--primary-light); background: #eff6ff; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 213 | `.filter-check-label input { accent-color: var(--primary); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 214 | `` | Baris kosong untuk memisahkan blok style. |
| 215 | `/* ---------- Form Controls ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 216 | `.form-control, .form-select {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 217 | `  width: 100%;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 218 | `  padding: 8px 12px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 219 | `  border: 1.5px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 220 | `  border-radius: var(--radius);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 221 | `  font-family: var(--font);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 222 | `  font-size: 13px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 223 | `  color: var(--text);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 224 | `  background: #fff;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 225 | `  outline: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 226 | `  transition: border-color var(--transition), box-shadow var(--transition);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 227 | `  appearance: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 228 | `  -webkit-appearance: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 229 | `}` | Menutup blok selector CSS. |
| 230 | `.form-select-wrapper {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 231 | `  position: relative;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 232 | `}` | Menutup blok selector CSS. |
| 233 | `.form-select-wrapper::after {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 234 | `  content: '▾';` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 235 | `  position: absolute;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 236 | `  right: 10px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 237 | `  top: 50%;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 238 | `  transform: translateY(-50%);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 239 | `  pointer-events: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 240 | `  color: var(--text-muted);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 241 | `  font-size: 12px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 242 | `}` | Menutup blok selector CSS. |
| 243 | `.form-control:focus, .form-select:focus {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 244 | `  border-color: var(--primary-light);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 245 | `  box-shadow: 0 0 0 3px rgba(37,99,176,0.12);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 246 | `}` | Menutup blok selector CSS. |
| 247 | `.form-control.is-invalid { border-color: var(--danger); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 248 | `.invalid-feedback {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 249 | `  color: var(--danger);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 250 | `  font-size: 11px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 251 | `  margin-top: 3px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 252 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 253 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 254 | `  gap: 4px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 255 | `}` | Menutup blok selector CSS. |
| 256 | `.form-group {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 257 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 258 | `  flex-direction: column;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 259 | `  gap: 5px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 260 | `}` | Menutup blok selector CSS. |
| 261 | `.form-group label {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 262 | `  font-size: 12px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 263 | `  font-weight: 600;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 264 | `  color: var(--text);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 265 | `}` | Menutup blok selector CSS. |
| 266 | `.form-grid {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 267 | `  display: grid;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 268 | `  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 269 | `  gap: 12px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 270 | `}` | Menutup blok selector CSS. |
| 271 | `` | Baris kosong untuk memisahkan blok style. |
| 272 | `/* ---------- Buttons ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 273 | `.btn {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 274 | `  display: inline-flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 275 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 276 | `  gap: 6px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 277 | `  padding: 8px 16px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 278 | `  border: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 279 | `  border-radius: var(--radius);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 280 | `  font-family: var(--font);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 281 | `  font-size: 13px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 282 | `  font-weight: 600;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 283 | `  cursor: pointer;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 284 | `  transition: all var(--transition);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 285 | `  text-decoration: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 286 | `  white-space: nowrap;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 287 | `}` | Menutup blok selector CSS. |
| 288 | `.btn:active { transform: scale(0.97); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 289 | `.btn-primary   { background: var(--primary); color: #fff; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 290 | `.btn-primary:hover { background: var(--primary-light); box-shadow: 0 4px 12px rgba(26,79,138,0.35); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 291 | `.btn-accent    { background: var(--accent); color: #1e293b; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 292 | `.btn-accent:hover { background: var(--accent-light); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 293 | `.btn-success   { background: var(--success); color: #fff; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 294 | `.btn-success:hover { background: #15803d; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 295 | `.btn-danger    { background: var(--danger); color: #fff; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 296 | `.btn-danger:hover  { background: #b91c1c; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 297 | `.btn-ghost     { background: transparent; color: var(--text-muted); border: 1.5px solid var(--border); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 298 | `.btn-ghost:hover   { background: var(--bg); color: var(--text); border-color: var(--primary-light); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 299 | `.btn-sm { padding: 5px 10px; font-size: 12px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 300 | `.btn-icon { width: 32px; height: 32px; padding: 0; justify-content: center; border-radius: 8px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 301 | `` | Baris kosong untuk memisahkan blok style. |
| 302 | `/* ---------- Table ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 303 | `.table-wrapper {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 304 | `  overflow-x: auto;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 305 | `  border-radius: var(--radius-lg);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 306 | `  border: 1px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 307 | `  box-shadow: var(--shadow);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 308 | `}` | Menutup blok selector CSS. |
| 309 | `table {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 310 | `  width: 100%;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 311 | `  border-collapse: collapse;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 312 | `  background: var(--bg-card);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 313 | `  font-size: 13px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 314 | `}` | Menutup blok selector CSS. |
| 315 | `thead th {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 316 | `  background: var(--primary-dark);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 317 | `  color: #fff;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 318 | `  padding: 11px 14px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 319 | `  text-align: left;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 320 | `  font-weight: 600;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 321 | `  font-size: 12px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 322 | `  text-transform: uppercase;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 323 | `  letter-spacing: 0.5px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 324 | `  white-space: nowrap;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 325 | `  position: sticky;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 326 | `  top: 0;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 327 | `}` | Menutup blok selector CSS. |
| 328 | `thead th.sortable { cursor: pointer; user-select: none; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 329 | `thead th.sortable:hover { background: var(--primary-light); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 330 | `thead th .sort-icon { font-size: 10px; margin-left: 4px; opacity: 0.6; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 331 | `tbody tr {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 332 | `  border-bottom: 1px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 333 | `  transition: background var(--transition);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 334 | `}` | Menutup blok selector CSS. |
| 335 | `tbody tr:hover { background: #f8fafc; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 336 | `tbody tr:last-child { border-bottom: none; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 337 | `tbody td { padding: 10px 14px; vertical-align: middle; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 338 | `.td-mono { font-family: var(--font-mono); font-size: 12px; color: var(--primary); font-weight: 600; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 339 | `.td-sub { font-size: 11px; color: var(--text-muted); margin-top: 2px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 340 | `` | Baris kosong untuk memisahkan blok style. |
| 341 | `/* ---------- Status Badges ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 342 | `.badge {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 343 | `  display: inline-flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 344 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 345 | `  gap: 5px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 346 | `  padding: 4px 10px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 347 | `  border-radius: 99px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 348 | `  font-size: 12px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 349 | `  font-weight: 600;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 350 | `}` | Menutup blok selector CSS. |
| 351 | `.badge-aman    { background: var(--success-bg); color: var(--success); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 352 | `.badge-menipis { background: var(--warning-bg); color: var(--warning); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 353 | `.badge-kosong  { background: var(--danger-bg);  color: var(--danger); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 354 | `.badge-info    { background: #dbeafe; color: #1d4ed8; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 355 | `.badge-neutral { background: #f1f5f9; color: var(--text-muted); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 356 | `` | Baris kosong untuk memisahkan blok style. |
| 357 | `/* ---------- Stats Cards ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 358 | `.stats-grid {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 359 | `  display: grid;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 360 | `  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 361 | `  gap: 12px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 362 | `  margin-bottom: 1.25rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 363 | `}` | Menutup blok selector CSS. |
| 364 | `.stat-card {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 365 | `  background: var(--bg-card);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 366 | `  border: 1px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 367 | `  border-radius: var(--radius-lg);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 368 | `  padding: 1rem 1.25rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 369 | `  box-shadow: var(--shadow);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 370 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 371 | `  flex-direction: column;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 372 | `  gap: 4px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 373 | `}` | Menutup blok selector CSS. |
| 374 | `.stat-label { font-size: 11px; font-weight: 600; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.5px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 375 | `.stat-value { font-size: 26px; font-weight: 800; line-height: 1.2; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 376 | `.stat-sub   { font-size: 11px; color: var(--text-muted); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 377 | `.stat-aman    .stat-value { color: var(--success); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 378 | `.stat-menipis .stat-value { color: var(--warning); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 379 | `.stat-kosong  .stat-value { color: var(--danger); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 380 | `.stat-total   .stat-value { color: var(--primary); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 381 | `` | Baris kosong untuk memisahkan blok style. |
| 382 | `/* ---------- Modal ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 383 | `.modal-overlay {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 384 | `  position: fixed; inset: 0;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 385 | `  background: rgba(15,23,42,0.6);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 386 | `  z-index: 200;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 387 | `  display: flex; align-items: center; justify-content: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 388 | `  padding: 1rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 389 | `  backdrop-filter: blur(3px);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 390 | `  animation: fadeIn 0.15s ease;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 391 | `}` | Menutup blok selector CSS. |
| 392 | `.modal-box {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 393 | `  background: var(--bg-card);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 394 | `  border-radius: var(--radius-lg);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 395 | `  width: 100%;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 396 | `  max-width: 640px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 397 | `  box-shadow: var(--shadow-lg);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 398 | `  animation: slideUp 0.2s ease;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 399 | `  max-height: 90vh;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 400 | `  overflow-y: auto;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 401 | `}` | Menutup blok selector CSS. |
| 402 | `.modal-header {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 403 | `  padding: 1.1rem 1.5rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 404 | `  border-bottom: 1px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 405 | `  display: flex; align-items: center; justify-content: space-between;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 406 | `}` | Menutup blok selector CSS. |
| 407 | `.modal-title { font-size: 16px; font-weight: 800; color: var(--primary-dark); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 408 | `.modal-body  { padding: 1.5rem; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 409 | `.modal-footer {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 410 | `  padding: 1rem 1.5rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 411 | `  border-top: 1px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 412 | `  display: flex; justify-content: flex-end; gap: 10px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 413 | `}` | Menutup blok selector CSS. |
| 414 | `@keyframes fadeIn  { from { opacity: 0; } to { opacity: 1; } }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 415 | `@keyframes slideUp { from { transform: translateY(20px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 416 | `` | Baris kosong untuk memisahkan blok style. |
| 417 | `/* ---------- Alert / Toast ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 418 | `.alert {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 419 | `  padding: 12px 16px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 420 | `  border-radius: var(--radius);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 421 | `  font-size: 13px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 422 | `  font-weight: 500;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 423 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 424 | `  align-items: flex-start;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 425 | `  gap: 10px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 426 | `  margin-bottom: 1rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 427 | `  border: 1px solid transparent;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 428 | `}` | Menutup blok selector CSS. |
| 429 | `.alert-success { background: var(--success-bg); color: var(--success); border-color: #bbf7d0; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 430 | `.alert-warning { background: var(--warning-bg); color: var(--warning); border-color: #fde68a; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 431 | `.alert-danger  { background: var(--danger-bg); color: var(--danger); border-color: #fecaca; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 432 | `.alert-info    { background: #dbeafe; color: #1d4ed8; border-color: #bfdbfe; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 433 | `` | Baris kosong untuk memisahkan blok style. |
| 434 | `/* ---------- Toast Notification ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 435 | `.toast-container {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 436 | `  position: fixed;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 437 | `  top: 80px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 438 | `  right: 20px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 439 | `  z-index: 999;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 440 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 441 | `  flex-direction: column;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 442 | `  gap: 8px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 443 | `}` | Menutup blok selector CSS. |
| 444 | `.toast {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 445 | `  background: var(--primary-dark);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 446 | `  color: #fff;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 447 | `  padding: 12px 18px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 448 | `  border-radius: var(--radius);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 449 | `  font-size: 13px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 450 | `  font-weight: 500;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 451 | `  box-shadow: var(--shadow-md);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 452 | `  animation: slideInRight 0.3s ease, fadeOut 0.3s ease 2.7s forwards;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 453 | `  display: flex; align-items: center; gap: 8px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 454 | `}` | Menutup blok selector CSS. |
| 455 | `.toast.toast-success { background: var(--success); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 456 | `.toast.toast-warning { background: var(--warning); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 457 | `.toast.toast-danger  { background: var(--danger); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 458 | `@keyframes slideInRight { from { transform: translateX(100px); opacity: 0; } to { transform: translateX(0); opacity: 1; } }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 459 | `@keyframes fadeOut      { from { opacity: 1; } to { opacity: 0; transform: translateX(10px); } }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 460 | `` | Baris kosong untuk memisahkan blok style. |
| 461 | `/* ---------- Tracking Timeline ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 462 | `.timeline { display: flex; flex-direction: column; gap: 0; margin-top: 1rem; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 463 | `.timeline-item {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 464 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 465 | `  gap: 14px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 466 | `  padding-bottom: 20px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 467 | `  position: relative;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 468 | `}` | Menutup blok selector CSS. |
| 469 | `.timeline-item:last-child { padding-bottom: 0; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 470 | `.timeline-line {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 471 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 472 | `  flex-direction: column;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 473 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 474 | `  flex-shrink: 0;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 475 | `}` | Menutup blok selector CSS. |
| 476 | `.timeline-dot {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 477 | `  width: 14px; height: 14px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 478 | `  border-radius: 50%;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 479 | `  background: var(--primary);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 480 | `  border: 2px solid #fff;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 481 | `  box-shadow: 0 0 0 2px var(--primary);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 482 | `  flex-shrink: 0;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 483 | `  margin-top: 3px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 484 | `}` | Menutup blok selector CSS. |
| 485 | `.timeline-item:first-child .timeline-dot { background: var(--accent); box-shadow: 0 0 0 2px var(--accent); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 486 | `.timeline-connector {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 487 | `  width: 2px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 488 | `  flex: 1;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 489 | `  background: var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 490 | `  margin-top: 4px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 491 | `  min-height: 16px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 492 | `}` | Menutup blok selector CSS. |
| 493 | `.timeline-item:last-child .timeline-connector { display: none; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 494 | `.timeline-content { flex: 1; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 495 | `.timeline-time { font-size: 11px; color: var(--text-muted); font-family: var(--font-mono); margin-bottom: 2px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 496 | `.timeline-text { font-size: 13px; color: var(--text); font-weight: 500; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 497 | `` | Baris kosong untuk memisahkan blok style. |
| 498 | `/* ---------- Tracking DO Card ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 499 | `.do-card {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 500 | `  background: var(--bg-card);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 501 | `  border: 1px solid var(--border);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 502 | `  border-radius: var(--radius-lg);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 503 | `  padding: 1.25rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 504 | `  box-shadow: var(--shadow);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 505 | `  margin-bottom: 1rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 506 | `  transition: box-shadow var(--transition);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 507 | `}` | Menutup blok selector CSS. |
| 508 | `.do-card:hover { box-shadow: var(--shadow-md); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 509 | `.do-card-header { display: flex; align-items: flex-start; justify-content: space-between; margin-bottom: 10px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 510 | `.do-number { font-family: var(--font-mono); font-size: 16px; font-weight: 700; color: var(--primary); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 511 | `.do-info-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 8px 16px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 512 | `.do-info-item { display: flex; flex-direction: column; gap: 2px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 513 | `.do-info-label { font-size: 10px; font-weight: 700; text-transform: uppercase; color: var(--text-muted); letter-spacing: 0.5px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 514 | `.do-info-value { font-size: 13px; color: var(--text); font-weight: 500; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 515 | `` | Baris kosong untuk memisahkan blok style. |
| 516 | `/* ---------- Empty State ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 517 | `.empty-state {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 518 | `  text-align: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 519 | `  padding: 3rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 520 | `  color: var(--text-muted);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 521 | `}` | Menutup blok selector CSS. |
| 522 | `.empty-state .empty-icon { font-size: 48px; margin-bottom: 1rem; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 523 | `.empty-state .empty-text { font-size: 14px; font-weight: 600; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 524 | `.empty-state .empty-sub  { font-size: 12px; margin-top: 4px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 525 | `` | Baris kosong untuk memisahkan blok style. |
| 526 | `/* ---------- Detail Paket (Tracking) ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 527 | `.paket-detail {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 528 | `  background: #eff6ff;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 529 | `  border: 1px solid #bfdbfe;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 530 | `  border-radius: var(--radius);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 531 | `  padding: 10px 14px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 532 | `  margin-top: 8px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 533 | `  font-size: 12px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 534 | `  color: #1d4ed8;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 535 | `}` | Menutup blok selector CSS. |
| 536 | `.paket-detail .paket-isi-title { font-weight: 700; margin-bottom: 4px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 537 | `.paket-detail ul { padding-left: 1.2em; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 538 | `` | Baris kosong untuk memisahkan blok style. |
| 539 | `/* ---------- Search Box ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 540 | `.search-box {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 541 | `  position: relative;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 542 | `}` | Menutup blok selector CSS. |
| 543 | `.search-box .search-icon {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 544 | `  position: absolute; left: 10px; top: 50%; transform: translateY(-50%);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 545 | `  color: var(--text-muted); font-size: 14px; pointer-events: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 546 | `}` | Menutup blok selector CSS. |
| 547 | `.search-box input { padding-left: 32px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 548 | `` | Baris kosong untuk memisahkan blok style. |
| 549 | `/* ---------- Utility ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 550 | `.flex { display: flex; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 551 | `.items-center { align-items: center; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 552 | `.justify-between { justify-content: space-between; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 553 | `.gap-2 { gap: 8px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 554 | `.gap-3 { gap: 12px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 555 | `.mt-1 { margin-top: 4px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 556 | `.mt-2 { margin-top: 8px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 557 | `.mt-3 { margin-top: 12px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 558 | `.mb-1 { margin-bottom: 4px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 559 | `.mb-2 { margin-bottom: 8px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 560 | `.mb-3 { margin-bottom: 12px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 561 | `.text-muted { color: var(--text-muted); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 562 | `.text-sm   { font-size: 12px; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 563 | `.fw-bold   { font-weight: 700; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 564 | `.text-right { text-align: right; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 565 | `.d-none { display: none; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 566 | `.separator { height: 1px; background: var(--border); margin: 1rem 0; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 567 | `[v-cloak] { display: none; }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 568 | `` | Baris kosong untuk memisahkan blok style. |
| 569 | `/* ---------- Hero (index.html) ---------- */` | Komentar CSS sebagai penanda bagian style. |
| 570 | `.hero {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 571 | `  min-height: calc(100vh - 64px);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 572 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 573 | `  flex-direction: column;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 574 | `  align-items: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 575 | `  justify-content: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 576 | `  text-align: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 577 | `  padding: 2rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 578 | `  background: linear-gradient(135deg, #0f3060 0%, #1a4f8a 50%, #2563b0 100%);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 579 | `  position: relative;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 580 | `  overflow: hidden;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 581 | `}` | Menutup blok selector CSS. |
| 582 | `.hero::before {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 583 | `  content: '';` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 584 | `  position: absolute;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 585 | `  inset: 0;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 586 | `  background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 587 | `}` | Menutup blok selector CSS. |
| 588 | `.hero-logo {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 589 | `  width: 80px; height: 80px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 590 | `  background: rgba(255,255,255,0.12);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 591 | `  border: 2px solid rgba(255,255,255,0.2);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 592 | `  border-radius: 24px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 593 | `  display: flex; align-items: center; justify-content: center;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 594 | `  font-size: 40px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 595 | `  margin-bottom: 1.5rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 596 | `  backdrop-filter: blur(8px);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 597 | `}` | Menutup blok selector CSS. |
| 598 | `.hero-title {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 599 | `  font-size: 42px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 600 | `  font-weight: 900;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 601 | `  color: #fff;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 602 | `  letter-spacing: -1px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 603 | `  margin-bottom: 0.5rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 604 | `}` | Menutup blok selector CSS. |
| 605 | `.hero-title span { color: var(--accent); }` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 606 | `.hero-sub {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 607 | `  font-size: 16px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 608 | `  color: rgba(255,255,255,0.65);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 609 | `  margin-bottom: 3rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 610 | `  max-width: 480px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 611 | `}` | Menutup blok selector CSS. |
| 612 | `.menu-grid {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 613 | `  display: grid;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 614 | `  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 615 | `  gap: 1.25rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 616 | `  width: 100%;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 617 | `  max-width: 620px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 618 | `  position: relative;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 619 | `  z-index: 1;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 620 | `}` | Menutup blok selector CSS. |
| 621 | `.menu-card {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 622 | `  background: rgba(255,255,255,0.08);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 623 | `  border: 1px solid rgba(255,255,255,0.18);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 624 | `  border-radius: var(--radius-lg);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 625 | `  padding: 2rem 1.5rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 626 | `  text-decoration: none;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 627 | `  color: #fff;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 628 | `  text-align: left;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 629 | `  transition: all 0.25s ease;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 630 | `  backdrop-filter: blur(8px);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 631 | `  display: flex;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 632 | `  flex-direction: column;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 633 | `  gap: 10px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 634 | `}` | Menutup blok selector CSS. |
| 635 | `.menu-card:hover {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 636 | `  background: rgba(255,255,255,0.16);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 637 | `  transform: translateY(-4px);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 638 | `  box-shadow: 0 16px 40px rgba(0,0,0,0.3);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 639 | `  border-color: rgba(255,255,255,0.35);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 640 | `}` | Menutup blok selector CSS. |
| 641 | `.menu-card .menu-icon {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 642 | `  font-size: 32px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 643 | `  margin-bottom: 4px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 644 | `  display: block;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 645 | `}` | Menutup blok selector CSS. |
| 646 | `.menu-card .menu-title {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 647 | `  font-size: 18px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 648 | `  font-weight: 800;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 649 | `  letter-spacing: -0.3px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 650 | `}` | Menutup blok selector CSS. |
| 651 | `.menu-card .menu-desc {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 652 | `  font-size: 13px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 653 | `  color: rgba(255,255,255,0.6);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 654 | `  line-height: 1.5;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 655 | `}` | Menutup blok selector CSS. |
| 656 | `.menu-card .menu-arrow {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 657 | `  margin-top: 6px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 658 | `  font-size: 18px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 659 | `  color: var(--accent);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 660 | `  font-weight: 800;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 661 | `}` | Menutup blok selector CSS. |
| 662 | `.hero-footer {` | Membuka selector CSS untuk mengatur tampilan elemen/kelas tersebut. |
| 663 | `  position: absolute;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 664 | `  bottom: 1.5rem;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 665 | `  font-size: 11px;` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 666 | `  color: rgba(255,255,255,0.35);` | Mengatur properti CSS pada selector aktif, seperti warna, layout, ukuran, jarak, border, atau animasi. |
| 667 | `}` | Menutup blok selector CSS. |