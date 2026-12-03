# Panduan Kontribusi opensourcek7si

Terima kasih telah tertarik untuk berkontribusi pada **opensourcek7si**! Proyek ini
adalah API sederhana berbasis PHP yang saat ini menyediakan endpoint registrasi
pengguna (`api/register.php`). Kami terbuka untuk perbaikan bug, penambahan fitur,
perbaikan dokumentasi, maupun peningkatan kualitas kode.

Panduan ini menjelaskan cara mengajukan issue, alur kerja Git, standar Pull Request,
proses code review, dan pengujian lokal yang perlu dilakukan sebelum kontribusi
di-merge ke `main`.

## Sebelum Berkontribusi

- Baca [README.md](README.md) untuk memahami endpoint dan cara menjalankan proyek.
- Pastikan Anda memiliki akun GitHub serta Git dan PHP yang sudah terpasang.
- Cari issue atau Pull Request yang sudah ada sebelum membuat yang baru agar tidak
  terjadi duplikasi.
- Jaga komunikasi tetap sopan dan konstruktif. Lihat bagian Code of Conduct pada
  panduan ini.

## Mengajukan Issue

Semua laporan bug dan usulan fitur diajukan melalui menu **Issues** di repositori
GitHub. Gunakan judul yang singkat, jelas, dan spesifik.

### Melaporkan Bug

Sebelum membuat laporan, pastikan bug belum pernah dilaporkan. Sertakan informasi
berikut agar masalah dapat direproduksi:

1. **Judul** yang menggambarkan masalah, misalnya
   `Bug: endpoint register mengembalikan 500 saat body bukan JSON`.
2. **Langkah reproduksi** secara berurutan.
3. **Perilaku yang diharapkan** dan **perilaku yang terjadi**.
4. **Lingkungan** yang digunakan: sistem operasi, versi PHP, serta alat uji
   (curl, Postman, browser, dan sebagainya).
5. **Contoh request dan response**, termasuk kode status HTTP. Sensor token dan
   data pribadi sebelum menempelkannya.
6. **Log atau screenshot** bila relevan.

Contoh format laporan bug:

```markdown
## Deskripsi
Endpoint `POST /api/register.php` mengembalikan 500 ketika body bukan JSON valid.

## Langkah Reproduksi
1. Jalankan `php -S localhost:8000`.
2. Kirim request POST dengan body `bukan-json`.

## Perilaku yang Diharapkan
Server mengembalikan 400 Bad Request dengan pesan kesalahan yang jelas.

## Perilaku yang Terjadi
Server mengembalikan 500 Internal Server Error.

## Lingkungan
- OS: Windows 11
- PHP: 8.2
- Alat uji: curl
```

### Mengusulkan Fitur

Usulan fitur juga diajukan melalui **Issues**. Jelaskan:

1. **Masalah atau kebutuhan** yang ingin diselesaikan, bukan hanya solusinya.
2. **Usulan solusi** beserta gambaran perubahan yang diperlukan.
3. **Alternatif** yang sudah dipertimbangkan.
4. **Dampak** terhadap endpoint, dokumentasi, atau kompatibilitas yang ada.

Issue yang disetujui akan diberi label dan dapat dikerjakan oleh kontributor.
Diskusikan pendekatan terlebih dahulu pada issue sebelum menulis kode dalam jumlah
besar agar pekerjaan tidak bertabrakan dengan kontributor lain.

### Melaporkan Masalah Keamanan

Jangan membuka issue publik untuk kerentanan keamanan. Laporkan secara privat
kepada maintainer melalui fitur **Security Advisory** di GitHub atau hubungi
maintainer secara langsung. Sertakan langkah reproduksi dan dampaknya, lalu beri
waktu yang wajar sebelum detail dipublikasikan.
