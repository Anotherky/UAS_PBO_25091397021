# PetCare – Pet Adoption & Care Management System

Proyek UAS Pemrograman Berorientasi Objek • D4 Manajemen Informatika 2025A • Universitas Negeri Surabaya

PetCare menghubungkan pencarian hewan, pengajuan adopsi, keputusan admin, dan perawatan di rumah. Prototipe ini menggunakan HTML, CSS dan JavaScript murni. Seluruh foto, ikon dan huruf tersedia secara lokal.

## 1. Mulai dalam satu menit

1. Di Windows, klik kanan arsip ZIP dan pilih **Extract All / Ekstrak Semua**. Buka folder **PetCare** hasil ekstraksi.
2. Klik dua kali **index.html**. Gunakan Chrome atau Edge versi baru dengan JavaScript dan penyimpanan lokal diizinkan. Tidak perlu XAMPP, internet, instalasi paket atau server.
3. Pilih **Masuk / Daftar** di kanan atas. Tekan **Demo Adopter** atau **Demo Admin**. Untuk mencoba login manual, gunakan tabel di bawah.
4. Saat berganti peran, gunakan **Ganti akun** di tab yang sama. Adopter membuka menu nama di kanan atas. Admin memakai menu samping atau bagian atas pada layar kecil.
5. Di HP, menu tiga garis menampilkan navigasi adopter. Buka berkas dari folder lengkap menggunakan browser yang mendukung akses ke berkas lokal pendamping. Aplikasi pratinjau ZIP atau pengelola berkas tertentu hanya memuat HTML.

| Tombol | Email | Kata sandi | Akses |
|---|---|---|---|
| Demo Adopter | adopter@petcare.test | Adopsi123 | Favorit, pengajuan pribadi, perawatan |
| Demo Admin | admin@petcare.test | Admin123 | Statistik, hewan, keputusan, CSV |

**Simulasi lokal untuk demonstrasi.** Gunakan nama, nomor telepon, dan kata sandi fiktif. Registrasi membuat akun adopter. Tombol demo langsung memilih akun contoh. Data tersimpan di browser, dapat diubah melalui alat pengembang, dan tidak disinkronkan antarperangkat. Hash SHA-256 dengan salt hanya menghindari penyimpanan kata sandi polos. Login lokal tidak memberikan perlindungan setara autentikasi server.

- Data disimpan di localStorage dengan kunci `petcare.data.v1`. Sesi berisi ID akun di sessionStorage dengan kunci `petcare.session.v1`. Keluar hanya menghapus sesi.
- Gunakan browser, profil, lokasi berkas dan tab yang sama selama presentasi. Akses penyimpanan untuk URL lokal bisa berbeda antarbrowser. Memindahkan folder, memakai mode privat atau menghapus data browser dapat membuat data lama tidak muncul.
- Untuk latihan ulang tanpa mengubah data utama, gunakan profil browser baru atau satu jendela privat baru jika penyimpanan diizinkan. Tutup semua jendela privat setelah latihan. Sebelum UAS, pastikan Milo masih **Tersedia** di profil yang akan digunakan.
- Jika tampilan polos, pastikan seluruh isi ZIP diekstrak. Jika halaman melaporkan masalah penyimpanan, periksa izin data situs dan ruang penyimpanan. Gunakan browser desktop terbaru untuk demonstrasi utama.

## 2. Demo UAS sekitar lima menit

| Urutan | Yang dilakukan | Yang dijelaskan |
|---|---|---|
| 1 | Masuk lewat **Demo Adopter**. Buka **Katalog Hewan**. Pilih Kucing, Tersedia, Termuda. | Dari delapan profil awal, muncul Milo 8 bulan, Nala 10 bulan dan Luna 14 bulan. |
| 2 | Cari Milo. Tekan hati, buka Favorit, lalu klik profil Milo. | Milo adalah kucing Domestic Shorthair jantan, aktif dan manja. Jelaskan perbedaan tips Milo dan Bruno melalui metode yang sama. |
| 3 | Klik **Ajukan adopsi** dan isi contoh di bawah. Centang persetujuan, lalu **Kirim pengajuan**. | Pengajuan berstatus Menunggu. Milo masih tersedia bagi pemohon lain. Muat ulang halaman untuk memeriksa penyimpanan. |
| 4 | Buka nama akun, **Ganti akun**, **Demo Admin**, lalu **Kelola Pengajuan**. Klik **Tinjau keputusan** milik Adopter Demo. | Periksa identitas, pengalaman dan alasan. Pilih **Setujui pengajuan**, tulis catatan, lalu **Simpan keputusan**. |
| 5 | Tunjukkan **Riwayat Keputusan**, **Dashboard** dan **Ekspor CSV**. | Status Milo menjadi Diadopsi. Pemohon lain yang masih menunggu Milo otomatis ditolak. CSV memuat satu baris per pengajuan dan satu baris per hewan tanpa pengajuan. |
| 6 | **Ganti akun** ke Demo Adopter. Buka **Pengajuan Saya**, lalu **Perawatan**. | Baca catatan admin. Tambahkan jadwal untuk Milo pukul 08.00 dan pilih **Tandai selesai**. Muat ulang untuk memeriksa hasil. |

**Isian slide 16–17**

- Pemohon Adopter Demo, nomor contoh 081234567890.
- Pengalaman “Pernah merawat kucing”.
- Alasan “Saya punya waktu untuk bermain dengan Milo setiap hari dan sudah menyiapkan tempat tinggalnya.”
- Catatan admin “Hubungi pengelola untuk menentukan waktu penjemputan.”
- Kegiatan “Bersihkan kotak pasir Milo” pukul 08.00.

**Variasi untuk pertanyaan dosen**

- Dua pemohon dapat dicoba setelah langkah 3. Pilih **Ganti akun → Daftar**, buat adopter kedua, lalu ajukan Milo. Setujui hanya Adopter Demo. Masuk lagi sebagai adopter kedua untuk melihat penolakan otomatis.
- Untuk mencoba pembatalan atau penolakan, gunakan Nala. Pemohon dapat membatalkan saat menunggu. Admin harus memberi alasan penolakan minimal 8 karakter. Kedua tindakan mempertahankan status hewan.
- Untuk demo CRUD, buka **Kelola Hewan → Tambah hewan**. Pilih jenis serta satu dari empat foto lokal per jenis, lalu simpan. Coba edit, lihat detail dan hapus profil baru. Profil yang sudah memiliki riwayat dilindungi agar referensi tetap utuh. Selesaikan antrean lewat tinjauan sebelum mengubah status. Hewan yang pengajuannya sudah disetujui tetap Diadopsi.
- Oreo sudah diadopsi sebelum data simulasi dimulai. Hanya hewan dengan pengajuan disetujui milik akun yang sedang masuk muncul di Perawatan.

## 3. Peta proyek

| Berkas | Isi |
|---|---|
| index.html | Kerangka aplikasi, area halaman, dialog dan notifikasi |
| style.css | Palet warna, desain responsif, kartu, panel admin, formulir dan transisi |
| script.js | Tujuh kelas, penyimpanan, logika adopsi, tampilan dan navigasi |
| assets/images/ | Delapan potret, gambar beranda dan ikon telapak kaki |
| assets/fonts/ | DM Sans dan Fraunces beserta lisensi SIL Open Font License |
| diagram-kelas.svg | Diagram vektor yang bisa dibuka di browser atau dimasukkan ke slide |
| tests/uji.html, tests/uji.js | Halaman uji mandiri dan skenario otomatis |
| tests/node.cjs | Pelaksana uji opsional untuk pengembang, tanpa dependensi tambahan |

Gambar hewan dibuat khusus sebagai ilustrasi profil fiktif. Ikon antarmuka berupa SVG lokal. Tidak ada permintaan data ke server.

## 4. Diagram kelas dan implementasi PBO

![Diagram kelas PetCare](diagram-kelas.svg)

Buka script.js dan gunakan Ctrl+F untuk menuju nama kelas atau fungsi berikut. Tanda minus pada diagram berarti privat, tanda tambah berarti publik. Segitiga mengarah ke induk. Satu pengajuan berhubungan dengan satu adopter dan satu hewan. Admin peninjau bersifat opsional selama pengajuan belum ditinjau atau sudah dibatalkan.

| Kelas | Konstruktor dan metode | Pemakaian nyata |
|---|---|---|
| User | `constructor(data)` menyimpan ID, peran dan informasi login. Setter `profile` memeriksa nama dan email. Getter `profile` memberi salinan, sedangkan getter `name` dan `email` membaca identitas. `canManage()` dan `canAdopt()` bernilai false secara default. `toJSON()` menyertakan nama dan email dari data privat. | Menu akun, registrasi, login dan pengisian nama pemohon. |
| Adopter | `constructor(data)` memanggil super dengan peran adopter dan mengisi favorites. `canAdopt()` mengembalikan true. | Menyimpan favorit, mengajukan, membatalkan dan mengatur jadwal. |
| Admin | `constructor(data)` memanggil super dengan peran admin. `canManage()` mengembalikan true. | Mengelola profil, meninjau dan mengekspor data. |
| Animal | `constructor(data)` memeriksa usia dan isian profil. Getter `status` membaca #status. Setter `status` membatasi nilai ke available, care, adopted. `getCareInfo()` memberi saran dasar. `toJSON()` menyertakan status privat. | Badge, detail, validasi adopsi dan pembaruan status. |
| Cat | `constructor(data)` memanggil super dengan jenis Kucing. `getCareInfo()` menambahkan tips kotak pasir, tempat mencakar dan bermain. | Profil dan perawatan Milo. |
| Dog | `constructor(data)` memanggil super dengan jenis Anjing. `getCareInfo()` menambahkan tips tempat istirahat, jalan dan bermain. | Profil dan perawatan Bruno. |
| AdoptionRequest | `constructor(data)` menyimpan pemohon, hewan, isian, waktu, status dan keputusan. `validate(user, animal, requests)` memeriksa peran, ID, ketersediaan, duplikasi, identitas, pengalaman, alasan minimal 20 karakter dan persetujuan. `toJSON()` menghasilkan objek data biasa. | Pengajuan dibuat di applyFor, dibatalkan di cancelRequest dan diputuskan di review. |

### Contoh penjelasan lisan

1. **Encapsulation** ada di User dan Animal. “Kode luar membaca status lewat getter. Saat saya mengisi sold, setter melempar error sebelum mengubah #status. Getter profil memberi salinan supaya perubahan pada salinan tidak mengubah akun.”
2. **Inheritance** terlihat di `extends` dan `super()`. “Adopter dan Admin memakai identitas dari User. Cat dan Dog memakai data usia, ras dan status dari Animal.”
3. **Polymorphism** terlihat pada `detail()` dan `care()`. “Saya memanggil a.getCareInfo() tanpa mengecek jenisnya di tampilan. Objek Cat dan Dog memberikan tips berbeda. canAdopt dan canManage juga memberi hasil berbeda sesuai peran.”
4. **Pemulihan objek** terjadi di `readDB()`. “JSON menyimpan data, bukan metode kelas. Setelah JSON.parse, saya menggunakan map dan constructor untuk membuat instance kembali. Saat menyimpan, JSON.stringify memanggil toJSON sehingga atribut privat yang dibutuhkan tetap tercatat.”

### Struktur data dan fungsi pendukung

| Konsep | Lokasi di script.js | Cara kerja |
|---|---|---|
| Array dan object | seed, readDB | db berisi users, animals, requests dan tasks. Jadwal berupa objek biasa dengan userId, animalId, title, date, time dan done. |
| filter | results, requestsFor | Memilih nama atau ras, jenis dan status. Riwayat adopter dibatasi ke userId sendiri. |
| sort | results | Urutan termuda memakai a.age - b.age. Array hasil filter diurutkan sehingga array asli tetap utuh. |
| find | byId, pet, current | Menghubungkan ID ke objek yang sesuai. |
| map | cards, readDB | Membuat kartu dari array atau mengubah data penyimpanan menjadi instance kelas. |
| some | AdoptionRequest.validate | Memeriksa apakah pemohon yang sama masih memiliki pengajuan menunggu untuk hewan yang sama. |
| update, review | Bagian 2–3 | Baca ulang data, validasi, ubah status dan tulis satu salinan JSON. Jika perubahan gagal, baca kembali data tersimpan. Ini tidak mengunci penulisan serentak dari banyak tab. |
| reportCSV, exportCSV | Bagian 6 | Menyusun baris berformat CSV, mengutip nilai, lalu mengunduh berkas dengan Blob. Gunakan pemisah koma ketika mengimpor ke aplikasi spreadsheet. |
| render, handle, submitForm | Bagian 8 | Menentukan halaman per peran, menangani klik, dan meneruskan data formulir ke fungsi yang sesuai. |

## 5. Pengujian dan batas verifikasi

**Sudah dijalankan** di Node.js 24 dengan pengganti DOM dan penyimpanan berbasis memori. Sebanyak 15 kelompok uji lulus, ditambah satu uji pemulihan di konteks JavaScript baru. Struktur HTML pada 17 tampilan dan dialog diperiksa terpisah untuk referensi aset, tautan, ID dan nama aksi. Uji ini memanggil logika yang sama dengan aplikasi.

| Skenario | Hasil yang diamati pada uji logika |
|---|---|
| Pengajuan valid | Milo tetap tersedia dan status pengajuan Menunggu. |
| Admin mengajukan | Ditolak oleh validasi peran. |
| Pengajuan ganda | Pengajuan kedua ditolak, jumlah tetap satu. |
| Hewan sudah diadopsi | Oreo ditolak. Coco dalam perawatan juga ditolak. |
| Alasan singkat | “Saya suka Milo” ditolak. |
| Dua pengguna | Satu disetujui, Milo Diadopsi dan pemohon lain otomatis ditolak. |
| Status tidak valid | sold ditolak, status awal Milo tidak berubah. |
| Refresh | Simulasi memuat ulang script dengan data tersimpan memulihkan akun, kelas dan pengajuan. F5 di browser belum diuji. |
| Ganti akun | Pergantian peran menjaga data dan memisahkan riwayat adopter. |

Pengujian lain meliputi pencarian, urutan usia, tips, favorit, validasi profil, registrasi, login manual akun demo, pembatalan, alasan penolakan, CRUD, isi CSV dan penandaan jadwal. Data uji tidak disertakan sebagai data akun utama.

**Belum diverifikasi langsung di browser** karena browser pengujian tidak tersedia. Tampilan laptop dan HP, interaksi klik atau sentuhan, F5 dengan penyimpanan browser, eksekusi halaman uji di browser, serta unduhan CSV ke disk masih membutuhkan pemeriksaan perangkat nyata.

### Cara mengulang pemeriksaan

1. Buka **tests/uji.html** pada browser modern. Halaman menjalankan uji JavaScript sendiri memakai kunci penyimpanan acak khusus pengujian. Hasil ditampilkan di halaman. Buka kembali **index.html** untuk demo.
2. Jika memiliki Node.js 22 atau lebih baru, jalankan `node tests/node.cjs` dari folder PetCare. Langkah ini opsional. Aplikasi tidak menggunakan Node.js saat dijalankan.
3. Untuk uji manual, lakukan alur bagian 2. Tekan F5 setelah mengirim pengajuan dan setelah menandai jadwal selesai. Pastikan data masih ada. Buka CSV hasil unduhan dan periksa baris Milo. Ulangi navigasi pada lebar 390 piksel dan layar laptop. Periksa tidak ada tombol tertutup maupun gulir mendatar.

## 6. Checklist rubrik UAS

Tanda centang menyatakan komponen sudah disiapkan. Penilaian akhir mengikuti dosen.

- [x] Encapsulation 10% melalui #profile, #status, getter, setter dan validasi.
- [x] Inheritance 10% melalui empat kelas turunan dan super.
- [x] Polymorphism 10% melalui getCareInfo, canManage dan canAdopt.
- [x] Implementasi fitur dan keterbacaan kode 20% dengan bagian fungsi, komentar Indonesia dan pengujian logika.
- [ ] Verifikasi aplikasi di browser perangkat presentasi.
- [x] Class diagram 15% dengan atribut, metode dan hubungan antarkelas.
- [ ] Laporan proyek 25% dalam PDF dibuat setelah aplikasi diuji. Sertakan konsep PBO, diagram, alur, fitur, cara penggunaan, screenshot aktual, tantangan serta solusi. Masukkan PDF ke repositori.
- [x] Bahan kreativitas ide 10% berupa kesinambungan dari adopsi ke rutinitas di rumah.
- [x] Fitur tambahan 10% berupa favorit, tips, jadwal, statistik dan ekspor CSV.
- [x] Desain dan interaksi 10% berupa antarmuka responsif, dialog, notifikasi dan badge.
- [ ] Unggah ke repositori yang ditentukan dengan riwayat commit jelas, kemudian presentasikan aplikasi dan diagram.

Pedoman menuliskan komponen utama berjumlah 90% dan kreativitas sebagai tambahan 30%. Angka ini disalin sesuai kategori dosen tanpa memperkirakan nilai akhir.

## 7. Panduan GitHub

Gunakan repositori yang ditentukan dosen. Jangan mengunggah data pemohon nyata, CSV lokal, atau kata sandi pribadi. Perintah berikut untuk Git di terminal Windows.

**Jika repositori sudah berisi berkas**, clone dahulu melalui `git clone URL_REPOSITORI`. Salin isi folder PetCare ke dalam folder hasil clone, lalu buka terminal di sana. Lewati git init dan penambahan remote. Periksa nama cabang dengan `git branch --show-current`.

**Jika repositori kosong**, buka terminal di folder yang berisi index.html. Ganti URL_REPOSITORI dengan URL HTTPS yang disalin dari GitHub.

```bash
git init
git branch -M main
git remote add origin URL_REPOSITORI
```

Contoh pengelompokan commit berdasarkan berkas. Periksa isi setiap kelompok sebelum menyimpan commit. Jika dosen menentukan cabang lain, ganti main sesuai cabang itu.

```bash
git status
git add index.html style.css assets
git commit -m "Tambahkan kerangka PetCare, tampilan responsif dan aset lokal"
git add script.js
git commit -m "Terapkan tujuh kelas PBO, alur adopsi dan pengelolaan data lokal"
git add tests
git commit -m "Tambahkan pengujian aturan adopsi dan pemulihan data"
git add README.md diagram-kelas.svg
git commit -m "Dokumentasikan diagram kelas dan panduan demo UAS"
git log --oneline
git push -u origin main
```

Sesudah laporan akhir siap, salin PDF ke repositori dan jalankan perintah berikut dengan nama berkas yang sesuai.

```bash
git add Laporan-PetCare.pdf
git commit -m "Tambahkan laporan akhir dan bukti uji aplikasi"
git push
```

Buka repositori di GitHub. Periksa aset, berkas aplikasi, dokumentasi dan riwayat commit. Coba unduh ulang sebagai ZIP dan jalankan dari folder ekstraksi baru sebelum dikumpulkan.
