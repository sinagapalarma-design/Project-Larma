# Aplikasi Biodata Mahasiswa Tiga Halaman

Tugas Pertemuan 07 mata kuliah Pemrograman Mobile, dengan topik penggunaan Intent pada Android.

**Data Mahasiswa**
- **Nama:** Palar'ma Sinaga
- **NPM:** 2409020238
- **Mata Kuliah:** Pemrograman Mobile
- **Dosen Pengampu:** Mhd. Iqbal Pradipta, S.Si., M.Kom.

## Deskripsi Singkat

Proyek ini adalah aplikasi Android yang ditulis dengan Kotlin. Tujuannya untuk memperlihatkan bagaimana pengguna berpindah dari satu halaman ke halaman lain sambil membawa data, dengan memanfaatkan *Intent*. Ada tiga halaman yang saling terhubung di dalamnya.

## Isi dan Fungsi Aplikasi

- **MainActivity (halaman formulir):** Pengguna mengetik Nama, NIM, dan Program Studi. Sebelum lanjut, aplikasi memeriksa apakah ada kolom yang masih kosong.
- **DetailActivity (halaman rincian):** Menampilkan biodata yang diterima dari halaman formulir. Dari sini pengguna bisa membuka halaman ubah data atau mengirim biodata ke aplikasi lain.
- **EditActivity (halaman ubah data):** Dipakai untuk memperbarui nama dan program studi. Setelah disimpan, nilai terbaru dikirim kembali ke halaman rincian lewat *Activity Result API*.
- **Tombol Bagikan (Implicit Intent):** Menampilkan daftar aplikasi di perangkat yang bisa menerima teks, lalu mengirimkan ringkasan biodata ke aplikasi yang dipilih.

## Konsep yang Dipraktikkan

- **Explicit Intent** untuk berpindah antar halaman di dalam aplikasi, dan **Implicit Intent** untuk membagikan data ke aplikasi lain.
- Data dikirim lewat `extras`, dengan nama kuncinya disimpan sebagai *constant* agar tidak salah ketik.
- Hasil dari halaman kedua diterima memakai **Activity Result API** (`registerForActivityResult`, `setResult`, dan `finish`).
- Blok `ActivityNotFoundException` dipasang supaya aplikasi tidak *crash* ketika tidak ada aplikasi yang bisa menerima data yang dibagikan.
- Halaman internal diberi `android:exported="false"` agar tidak bisa dibuka dari aplikasi lain.
- Elemen tampilan diakses dengan **View Binding** sehingga lebih aman dari kesalahan *id*.

## Hal yang Sudah Diuji

- Formulir tidak bisa dikirim jika ada kolom yang kosong.
- Tombol *Simpan*, *Batal*, *Back*, dan *Bagikan* berjalan sesuai harapan.
- Tampilan dan data tetap utuh saat layar diputar (rotasi).

## Cara Menjalankan

1. Buka folder proyek ini di **Android Studio**.
2. Tunggu hingga sinkronisasi **Gradle** selesai.
3. Siapkan perangkat uji, bisa berupa ponsel Android dengan *USB Debugging* aktif atau sebuah *Emulator*.
4. Klik tombol **Run** untuk memasang dan menjalankan aplikasi.

## Tangkapan Layar

<img src="tampilan1-FormBiodata.png" width="250">
<img src="tampilan2-DetailBiodata.png" width="250">
