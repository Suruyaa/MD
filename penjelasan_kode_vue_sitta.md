# Penjelasan Kode Vue.js SITTA UT — Versi Ringkas Fokus Penilaian

Dokumen ini berisi penjelasan bagian-bagian penting dari project Vue.js SITTA UT. Penjelasan tidak dibuat per baris, tetapi difokuskan pada fitur yang sesuai dengan kriteria tugas.

---

## 1. Gambaran Umum Aplikasi

Project ini membuat aplikasi website **SITTA UT (Sistem Informasi Tiras & Transaksi Bahan Ajar)**. Aplikasi terdiri dari dua fitur utama:

1. **Stok Bahan Ajar**  
   Digunakan untuk melihat, mencari, memfilter, mengurutkan, menambah, dan mengedit data stok bahan ajar.

2. **Tracking Delivery Order (DO)**  
   Digunakan untuk melihat daftar DO, melihat detail pengiriman, dan menambah data DO baru.

Aplikasi dibuat menggunakan **Vue.js versi CDN**, sehingga file HTML langsung memanggil Vue tanpa build tools seperti Vite atau Vue CLI.

---

## 2. Struktur Project Vue.js

Struktur file project dibuat sederhana dan dipisahkan berdasarkan fungsi:

```txt
tugas2-vue-ut/
├── index.html
├── stok.html
├── tracking.html
├── css/
│   └── style.css
└── js/
    ├── dataBahanAjar.js
    ├── stok-app.js
    └── tracking-app.js
```

Penjelasannya:

- `index.html` berfungsi sebagai halaman utama atau landing page aplikasi.
- `stok.html` berfungsi sebagai tampilan untuk fitur stok bahan ajar.
- `tracking.html` berfungsi sebagai tampilan untuk fitur tracking DO.
- `style.css` menyimpan seluruh desain tampilan agar file HTML tidak penuh dengan CSS.
- `dataBahanAjar.js` menyimpan data dummy seperti daftar UPBJJ, kategori, stok bahan ajar, paket, dan data tracking.
- `stok-app.js` menyimpan logika Vue untuk halaman stok.
- `tracking-app.js` menyimpan logika Vue untuk halaman tracking.

Dengan struktur ini, project menjadi lebih rapi karena tampilan, data, style, dan logic dipisahkan sesuai perannya.

---

## 3. Data Binding dan Directive Vue.js

### 3.1 Mustache dan `v-text`

Pada halaman stok dan tracking, data ditampilkan menggunakan mustache `{{ }}` dan `v-text`.

Contoh penting:

```html
<div class="stat-value" v-text="statsTotal"></div>
<span v-text="toast.message"></span>
<span v-if="sortLabel"> · Diurutkan: {{ sortLabel }}</span>
```

Bagian ini menunjukkan bahwa data dari Vue dapat langsung ditampilkan ke halaman. `statsTotal` berasal dari computed property, sedangkan `toast.message` berasal dari array notifikasi.

---

### 3.2 `v-html`

Project juga menggunakan `v-html` untuk menampilkan catatan bahan ajar yang mengandung tag HTML.

Contoh:

```html
<span class="text-sm" v-html="item.catatanHTML"></span>
```

Data seperti:

```js
catatanHTML: "<strong>Cover baru</strong>"
```

akan tampil sebagai teks dengan format tebal. Ini membuktikan penggunaan `v-html` untuk merender isi HTML dari data.

---

### 3.3 `v-bind`

`v-bind` digunakan untuk menghubungkan atribut HTML dengan data atau method Vue. Pada kode, bentuk singkatnya ditulis memakai tanda `:`.

Contoh:

```html
<option v-for="upbjj in upbjjList" :key="upbjj" :value="upbjj" v-text="upbjj"></option>
```

Artinya:

- `:key="upbjj"` digunakan agar Vue dapat mengenali setiap item list secara unik.
- `:value="upbjj"` membuat nilai option mengikuti data dari array `upbjjList`.

---

### 3.4 `v-model`

`v-model` digunakan untuk two-way data binding, yaitu input pengguna langsung terhubung dengan data Vue.

Contoh pada halaman stok:

```html
<input v-model="searchQuery" />
<select v-model="filterUpbjj"></select>
<input type="checkbox" v-model="filterReorder" />
```

Jika pengguna mengetik pencarian, memilih UPBJJ, atau mencentang filter reorder, data di Vue langsung berubah dan tampilan otomatis ikut berubah.

Pada form tambah bahan ajar, `v-model` juga digunakan untuk mengikat input dengan object `formBaru`:

```html
<input v-model="formBaru.kode" />
<input v-model="formBaru.judul" />
<select v-model="formBaru.kategori"></select>
```

---

## 4. List Rendering dengan `v-for`

List rendering digunakan untuk menampilkan data berbentuk array.

Contoh pada halaman stok:

```html
<tr v-for="item in filteredStok" :key="item.kode">
```

Kode ini menampilkan seluruh data bahan ajar dari computed property `filteredStok`. Jadi data yang tampil bukan data mentah, tetapi data yang sudah melewati proses pencarian, filter, dan sorting.

Contoh lain:

```html
<option v-for="kat in kategoriList" :key="kat" :value="kat" v-text="kat"></option>
```

Kode ini digunakan untuk membuat pilihan kategori secara otomatis berdasarkan array `kategoriList`.

Pada halaman tracking, `v-for` juga digunakan untuk menampilkan daftar DO dan riwayat perjalanan pengiriman.

---

## 5. Conditional Rendering

Project menggunakan beberapa bentuk conditional Vue, yaitu `v-if`, `v-else-if`, `v-else`, dan `v-show`.

### 5.1 `v-if`, `v-else-if`, dan `v-else`

Contoh pada status stok:

```html
<span v-if="item.qty === 0">🔴 Kosong</span>
<span v-else-if="item.qty < item.safety">⚠️ Menipis</span>
<span v-else>✅ Aman</span>
```

Logikanya:

- Jika `qty` sama dengan 0, status menjadi **Kosong**.
- Jika `qty` lebih kecil dari `safety`, status menjadi **Menipis**.
- Jika tidak memenuhi dua kondisi tersebut, status menjadi **Aman**.

Ini menunjukkan penggunaan conditional untuk menentukan output berdasarkan kondisi data.

---

### 5.2 `v-show`

Contoh:

```html
<div class="filter-group" v-show="showKategoriFilter">
```

Filter kategori hanya ditampilkan jika pengguna sudah memilih UT-Daerah. Nilai `showKategoriFilter` dikontrol oleh watcher `filterUpbjj`.

Perbedaannya, `v-show` hanya menyembunyikan elemen dengan CSS, sedangkan `v-if` benar-benar menambah atau menghapus elemen dari DOM.

---

## 6. Computed Property

Computed property digunakan untuk data turunan yang dihitung otomatis dari data utama.

### 6.1 `filteredStok`

Bagian paling penting di halaman stok adalah computed property `filteredStok`.

Fungsinya:

- menyalin data stok,
- memfilter berdasarkan pencarian judul atau kode,
- memfilter berdasarkan UPBJJ,
- memfilter berdasarkan kategori,
- memfilter stok reorder,
- memfilter stok kosong,
- mengurutkan data berdasarkan kolom tertentu.

Contoh inti:

```js
filteredStok() {
  var result = this.stok.slice();

  if (this.searchQuery.trim()) {
    var q = this.searchQuery.toLowerCase();
    result = result.filter(function(s) {
      return s.judul.toLowerCase().includes(q) || s.kode.toLowerCase().includes(q);
    });
  }

  return result;
}
```

Computed ini efektif karena Vue akan menghitung ulang hanya ketika data yang dipakai berubah.

---

### 6.2 Statistik Stok

Contoh computed lain:

```js
statsAman()    { return this.stok.filter(function(s) { return s.qty >= s.safety; }).length; },
statsMenipis() { return this.stok.filter(function(s) { return s.qty > 0 && s.qty < s.safety; }).length; },
statsKosong()  { return this.stok.filter(function(s) { return s.qty === 0; }).length; },
statsTotal()   { return this.stok.length; }
```

Bagian ini digunakan untuk menampilkan ringkasan jumlah stok aman, menipis, kosong, dan total bahan ajar.

---

### 6.3 Computed pada Tracking

Pada halaman tracking, computed pentingnya adalah:

```js
nextNoDO()
selectedPaketDetail()
totalHarga()
filteredDO()
doStats()
```

Penjelasan singkat:

- `nextNoDO()` membuat nomor DO baru secara otomatis.
- `selectedPaketDetail()` mengambil detail paket berdasarkan pilihan pengguna.
- `totalHarga()` menghitung harga otomatis dari paket yang dipilih.
- `filteredDO()` memfilter DO berdasarkan pencarian.
- `doStats()` menghitung jumlah DO berdasarkan status.

---

## 7. Methods

Methods digunakan untuk aksi atau fungsi yang dijalankan ketika pengguna berinteraksi dengan aplikasi.

### 7.1 Methods pada Stok

Beberapa method penting:

```js
getStatusClass(s)
getStatusText(s)
formatHarga(val)
setSort(key)
resetFilter()
bukaModalTambah()
validasiForm(form)
simpanBahanAjar()
bukaModalEdit(item, index)
simpanEdit()
addToast(message, type)
```

Penjelasannya:

- `getStatusClass()` menentukan class CSS badge berdasarkan kondisi stok.
- `formatHarga()` mengubah angka menjadi format Rupiah.
- `setSort()` mengatur sorting data.
- `resetFilter()` mengembalikan semua filter ke kondisi awal.
- `validasiForm()` mengecek apakah input pengguna valid.
- `simpanBahanAjar()` menyimpan data bahan ajar baru.
- `simpanEdit()` memperbarui data bahan ajar yang sudah ada.
- `addToast()` menampilkan notifikasi.

---

### 7.2 Methods pada Tracking

Beberapa method penting:

```js
lihatDetail(doItem)
kembaliKeList()
formatHarga(val)
formatTanggal(tgl)
bukaModalTambah()
validasiFormDO()
simpanDO()
isiTanggalHariIni()
```

Penjelasannya:

- `lihatDetail()` membuka detail DO yang dipilih.
- `kembaliKeList()` kembali ke daftar DO.
- `formatTanggal()` mengubah tanggal menjadi format Indonesia.
- `validasiFormDO()` memvalidasi input DO.
- `simpanDO()` membuat DO baru dan memasukkannya ke daftar.
- `isiTanggalHariIni()` mengisi tanggal otomatis dengan tanggal hari ini.

---

## 8. Watchers

Project sudah menggunakan lebih dari dua watcher, sesuai ketentuan tugas.

### 8.1 Watcher `filterUpbjj`

```js
filterUpbjj(newVal) {
  this.showKategoriFilter = newVal !== '';
  this.filterKategori = '';
}
```

Watcher ini memantau perubahan pilihan UT-Daerah. Jika pengguna memilih UPBJJ, filter kategori akan ditampilkan. Jika UPBJJ berubah, kategori direset agar data tidak bentrok.

---

### 8.2 Watcher `stok`

```js
stok: {
  deep: true,
  handler(newStok) {
    var kosong = newStok.filter(function(s) { return s.qty === 0; });
  }
}
```

Watcher ini menggunakan `deep: true` karena memantau array object secara mendalam. Fungsinya untuk mendeteksi perubahan data stok, termasuk stok kosong dan stok menipis.

---

### 8.3 Watcher `formDO.paketKode`

```js
'formDO.paketKode'(newKode) {
  if (newKode) {
    var paket = this.paket.find(function(p) { return p.kode === newKode; });
  }
}
```

Watcher ini memantau paket yang dipilih pada form DO. Ketika paket dipilih, detail paket dan harga otomatis dapat ditampilkan melalui computed property.

---

### 8.4 Watcher `doList`

```js
doList: {
  deep: true,
  handler(newList) {
    console.log('[SITTA DO] Total DO aktif:', newList.length);
  }
}
```

Watcher ini memantau perubahan daftar DO. Jika ada DO baru, Vue dapat mendeteksi perubahan tersebut.

---

## 9. Form Input dan Validasi

### 9.1 Form Tambah Bahan Ajar

Form tambah bahan ajar menggunakan object `formBaru`.

```js
formBaru: {
  kode: '',
  judul: '',
  kategori: '',
  upbjj: '',
  lokasiRak: '',
  harga: '',
  qty: '',
  safety: '',
  catatanHTML: ''
}
```

Setiap input pada form dihubungkan menggunakan `v-model`. Validasi dilakukan dengan method `validasiForm()`.

Contoh validasi:

```js
if (!form.kode.trim()) errors.kode = 'Kode MK wajib diisi';
else if (!/^[A-Z]{4}\d{4}$/.test(form.kode.trim())) errors.kode = 'Format kode: 4 huruf + 4 angka';
```

Artinya kode bahan ajar wajib diisi dan harus mengikuti format 4 huruf kapital + 4 angka, misalnya `EKMA4116`.

Validasi lain:

- judul wajib diisi,
- kategori wajib dipilih,
- UPBJJ wajib dipilih,
- lokasi rak wajib diisi,
- harga tidak boleh negatif,
- stok tidak boleh negatif,
- safety stock tidak boleh negatif,
- kode bahan ajar tidak boleh duplikat.

---

### 9.2 Form Tambah DO

Form tambah DO menggunakan object `formDO`.

```js
formDO: {
  nim: '',
  nama: '',
  ekspedisi: '',
  paketKode: '',
  tanggalKirim: '',
  catatanTambahan: ''
}
```

Validasi dilakukan dengan method `validasiFormDO()`.

Contoh:

```js
if (!this.formDO.nim.trim()) errors.nim = 'NIM wajib diisi';
else if (!/^\d{9}$/.test(this.formDO.nim.trim())) errors.nim = 'NIM harus 9 digit angka';
```

Artinya NIM harus diisi dan harus berupa 9 digit angka.

Validasi lain:

- nama wajib diisi,
- ekspedisi wajib dipilih,
- paket bahan ajar wajib dipilih,
- tanggal kirim wajib diisi.

---

## 10. Kreativitas Interface

Aplikasi tidak hanya menampilkan data biasa, tetapi juga dibuat lebih nyaman digunakan melalui beberapa fitur interface:

1. **Navbar antar halaman**  
   Pengguna bisa berpindah dari halaman utama ke halaman stok dan tracking.

2. **Card statistik**  
   Halaman stok menampilkan jumlah stok total, aman, menipis, dan kosong.

3. **Badge status berwarna**  
   Status stok seperti Aman, Menipis, dan Kosong dibuat dengan badge agar mudah dipahami.

4. **Filter dan search**  
   Pengguna dapat mencari bahan ajar berdasarkan kode atau judul.

5. **Modal form**  
   Form tambah dan edit data ditampilkan dalam modal agar tampilan lebih modern.

6. **Toast notification**  
   Setelah aksi berhasil, aplikasi menampilkan notifikasi singkat.

7. **Responsive design**  
   CSS dibuat agar tampilan tetap rapi di berbagai ukuran layar.

---

## 11. Alur Penjelasan untuk Video

Berikut narasi singkat yang bisa digunakan saat menjelaskan video tugas.

### Pembukaan

> Pada project ini saya membuat aplikasi SITTA UT berbasis Vue.js. Aplikasi ini digunakan untuk mengelola stok bahan ajar dan melakukan tracking Delivery Order. Project ini dibuat dengan struktur file yang dipisahkan antara halaman HTML, file CSS, file data, dan file logic Vue.js agar lebih rapi dan mudah dipahami.

### Struktur Project

> Struktur project terdiri dari index.html sebagai halaman utama, stok.html untuk halaman stok bahan ajar, tracking.html untuk halaman tracking DO, style.css untuk tampilan, dataBahanAjar.js untuk data dummy, stok-app.js untuk logic halaman stok, dan tracking-app.js untuk logic halaman tracking.

### Data Binding dan List Rendering

> Pada project ini saya menggunakan data binding Vue seperti v-text, v-html, v-bind, dan v-model. v-text digunakan untuk menampilkan data, v-html digunakan untuk menampilkan catatan yang mengandung HTML, v-bind digunakan untuk menghubungkan atribut seperti value dan key, sedangkan v-model digunakan pada input form dan filter agar data pengguna langsung terhubung dengan state Vue. Untuk menampilkan daftar bahan ajar dan daftar DO, saya menggunakan v-for.

### Conditional

> Conditional rendering digunakan dengan v-if, v-else-if, v-else, dan v-show. Contohnya pada status stok, jika jumlah stok 0 maka tampil Kosong, jika stok di bawah safety stock maka tampil Menipis, dan selain itu tampil Aman. v-show digunakan untuk menampilkan filter kategori hanya setelah pengguna memilih UT-Daerah.

### Computed dan Methods

> Computed property digunakan untuk data yang dihitung otomatis, seperti filteredStok, statistik stok, total harga paket, nomor DO otomatis, dan hasil pencarian DO. Methods digunakan untuk menjalankan aksi seperti reset filter, sorting, validasi form, menyimpan data bahan ajar, menyimpan DO, menampilkan detail DO, dan menampilkan toast notification.

### Watchers

> Project ini juga menggunakan watcher. Pada halaman stok, watcher filterUpbjj digunakan untuk menampilkan filter kategori dan mereset kategori ketika UPBJJ berubah. Watcher stok digunakan untuk memantau stok kosong dan stok menipis. Pada halaman tracking, watcher formDO.paketKode memantau perubahan paket yang dipilih, dan watcher doList memantau perubahan daftar DO.

### Form dan Validasi

> Form input digunakan pada fitur tambah bahan ajar dan tambah DO. Validasi dibuat sederhana tetapi penting, seperti kode bahan ajar wajib mengikuti format tertentu, harga dan stok tidak boleh negatif, NIM harus 9 digit angka, serta field penting seperti nama, kategori, ekspedisi, dan tanggal kirim wajib diisi.

### Penutup

> Dengan fitur-fitur tersebut, project ini sudah menerapkan struktur Vue.js yang rapi, data binding, list rendering, conditional rendering, computed property, methods, watcher, form input, validasi sederhana, serta tampilan interface yang nyaman digunakan.

---

## 12. Kesimpulan

Bagian paling penting dari project ini adalah penerapan fitur Vue.js berikut:

- `v-text`, `v-html`, `v-bind`, dan `v-model` untuk data binding.
- `v-for` untuk menampilkan daftar stok dan DO.
- `v-if`, `v-else-if`, `v-else`, dan `v-show` untuk conditional rendering.
- `computed` untuk filter, statistik, total harga, dan nomor DO otomatis.
- `methods` untuk aksi pengguna seperti simpan, edit, reset, sorting, dan validasi.
- `watch` untuk memantau perubahan data.
- form input dengan validasi sederhana.
- interface modern menggunakan card, modal, badge, search, filter, dan toast.

Versi penjelasan ini sudah lebih cocok untuk video karena fokus pada fungsi-fungsi penting yang dinilai, bukan menjelaskan semua baris kode satu per satu.
