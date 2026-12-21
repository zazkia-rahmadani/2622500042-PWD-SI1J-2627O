### Identitas Pengembangan

Nama: Zazkia Rahmadani
NIM: 2622500042
Kelas: SI1J
Mata kuliah: Pemrograman Web Dasar
Topik: CRUD - DELETE melalui POST dan Persiapan UAS
Direktori pengembangan: pertemuan-15/
Baseline: Kode final P14

### A. Pendahuluan

Fokus: menambahkan DELETE melalui POST dan mengintegrasikan CRUD pada satu tabel tbl_kontak_2622500042.
Operasi CREATE, READ, dan UPDATE dari P14 tetap dipertahankan.
Perubahan kode: belum ada.

### B.1 Pemeriksaan Artefak P14

- Status aplikasi: [Dapat/Tidak dapat dijalankan]
- READ: [Berhasil/Tidak]
- CREATE: [Berhasil/Tidak]
- UPDATE: [Berhasil/Tidak]
- DELETE: belum tersedia pada P14.
- Kendala: [isi atau "Tidak ada"]

### B.2 Struktur Direktori dan Lingkungan

- Berkas index.php, fungsi.php, koneksi.php, script.js, style.css, README.md, img/foto-profil.jpeg: [Tersedia/Tidak]
- Apache dan MySQL: [Berjalan/Tidak]
- Alamat: `http://localhost/pwd/2627/ti1a/2622500042-PWD-SI1J-2627O/pertemuan-15/`
- Halaman dapat diakses: [Ya/Tidak]
- Kendala: [isi atau "Tidak ada"]

### B.3 Basis Data dan Tabel Kontak

- Basis data: `db_pwd_2622500042`
- Tabel: `tbl_kontak_2622500042`
- Primary key `id` INT AUTO_INCREMENT: [Sesuai/Tidak]
- Jumlah record: [isi]
- ID untuk pengujian: [isi]

### C. Alur Operasi DELETE

- Alur: tombol Delete, konfirmasi, POST, validasi ID, kueri DELETE, simpan pesan, redirect.
- Perubahan kode: belum ada.

### D.1 Aksi DELETE

- Aksi yang diizinkan: `tambah`, `update`, `hapus`.

### D.2 Validasi Primary Key

- `$idHapus` divalidasi dengan `FILTER_VALIDATE_INT`, minimum 1.
- Pengujian fungsional: tahap G.

### E. Eksekusi DELETE

- MySQLi Prepared Statement dengan `WHERE id = ?`.
- Hasil diperiksa dengan `mysqli_stmt_affected_rows()`.

### F. PRG dan Flash Message

- Redirect ke `index.php#contact` lalu `exit`.
- Pesan memakai mekanisme session dari baseline.
- Tidak ada kode baru.

### G. Formulir DELETE

- Berkas: `index.php` dan `style.css`.
- Konfirmasi: JavaScript `confirm()`.
- Uji Cancel (data tetap ada): [Berhasil/Tidak]
- Uji OK (data terhapus, pesan tampil): [Berhasil/Tidak]
- Data tetap hilang setelah muat ulang: [Berhasil/Tidak]
- Uji ID tidak valid: [Berhasil/Tidak]
- CREATE dan UPDATE setelah perubahan: [Berhasil/Tidak]

### H. Persiapan UAS

- Materi: HTML, CSS, PHP, MySQLi, validasi, session, PRG, Git/GitHub.
- Durasi: 100 menit, individu, Laragon/localhost.
- Status kesiapan: [Sudah/Belum diperiksa]
