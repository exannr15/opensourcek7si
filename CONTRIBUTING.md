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

## Alur Kerja Git

Kontribusi dilakukan melalui **fork** dan **Pull Request**. Jangan melakukan push
langsung ke `main` pada repositori utama.

### 1. Fork dan Clone Repositori

Fork repositori melalui tombol **Fork** di GitHub, lalu clone hasil fork tersebut:

```bash
git clone https://github.com/<username-anda>/opensourcek7si.git
cd opensourcek7si
```

Tambahkan repositori utama sebagai `upstream` agar mudah menyinkronkan perubahan:

```bash
git remote add upstream https://github.com/exannr15/opensourcek7si.git
git remote -v
```

### 2. Sinkronkan Branch main

Selalu mulai pekerjaan dari `main` yang terbaru:

```bash
git checkout main
git pull upstream main
```

### 3. Buat Branch Baru

Gunakan nama branch yang deskriptif dengan prefiks sesuai jenis perubahan:

| Prefiks     | Kegunaan                              | Contoh                        |
| ----------- | ------------------------------------- | ----------------------------- |
| `feat/`     | Fitur baru                            | `feat/validasi-format-email`  |
| `fix/`      | Perbaikan bug                         | `fix/respons-401-tanpa-token` |
| `docs/`     | Dokumentasi                           | `docs/panduan-kontribusi`     |
| `refactor/` | Perubahan struktur tanpa ubah perilaku | `refactor/validasi-register`  |
| `test/`     | Penambahan atau perbaikan pengujian    | `test/register-endpoint`      |
| `chore/`    | Tugas pemeliharaan                    | `chore/update-license`        |

```bash
git checkout -b feat/validasi-format-email
```

Gunakan satu branch untuk satu topik. Jika pekerjaan berbeda cakupannya, buat
branch dan Pull Request terpisah.

### 4. Commit dengan Conventional Commits

Semua pesan commit wajib mengikuti format **Conventional Commits**:

```text
<type>(<scope>): <deskripsi>

[body opsional]

[footer opsional]
```

Jenis (`type`) yang digunakan:

| Type       | Kegunaan                                             |
| ---------- | ---------------------------------------------------- |
| `feat`     | Fitur baru                                           |
| `fix`      | Perbaikan bug                                        |
| `docs`     | Perubahan dokumentasi saja                           |
| `style`    | Formatting, spasi, titik koma (tanpa ubah logika)    |
| `refactor` | Perubahan kode tanpa menambah fitur atau memperbaiki bug |
| `perf`     | Peningkatan performa                                 |
| `test`     | Menambah atau memperbaiki pengujian                  |
| `build`    | Perubahan sistem build atau dependensi               |
| `ci`       | Perubahan konfigurasi CI                             |
| `chore`    | Tugas pemeliharaan lain                              |

Aturan penulisan:

- Gunakan kalimat imperatif dan huruf kecil, misalnya `tambahkan`, bukan
  `menambahkan` atau `menambahkan fitur`.
- Jangan akhiri judul commit dengan tanda titik.
- Batasi baris judul maksimal sekitar 72 karakter.
- Isi `scope` sesuai area yang diubah, misalnya `api`, `readme`, atau `docs`.
- Jelaskan **alasan** perubahan pada body bila diperlukan, bukan hanya apa yang
  diubah.
- Referensikan issue terkait pada footer, misalnya `Closes #12`.

Contoh pesan commit yang benar:

```text
feat(api): tambahkan validasi format email pada registrasi

fix(api): kembalikan 400 saat body request bukan JSON valid

docs(readme): perjelas contoh request registrasi pengguna

test(api): tambahkan skenario password kurang dari 8 karakter
```

### 5. Push Branch

```bash
git push -u origin feat/validasi-format-email
```

Setelah branch ter-push, buka Pull Request melalui tautan yang ditampilkan Git
atau melalui halaman repositori di GitHub.

## Standar Pull Request

Pull Request (PR) adalah tempat perubahan ditinjau sebelum masuk ke `main`.
Perhatikan standar berikut:

- **Target branch** adalah `main` pada repositori utama.
- **Judul PR** mengikuti format Conventional Commits, sama seperti pesan commit.
- **Satu PR untuk satu topik.** Hindari mencampur perbaikan bug, fitur baru, dan
  perubahan format dalam satu PR.
- **Sertakan konteks**: apa yang diubah, mengapa diubah, dan bagaimana cara
  mengujinya.
- **Tautkan issue** yang diselesaikan, misalnya `Closes #12`.
- **Sinkronkan dengan `main`** sebelum meminta review bila branch sudah tertinggal
  jauh. Gunakan `git rebase upstream/main` atau merge dari `main` sesuai kebiasaan
  yang disepakati.
- **Jangan meng-commit rahasia** seperti token produksi, kredensial, atau data
  pribadi. Token `secret-token-123` pada proyek ini hanya contoh untuk pengembangan.
- **Perbarui dokumentasi** (`README.md` atau `CONTRIBUTING.md`) bila perilaku
  endpoint berubah.
- **Tandai sebagai draft** bila pekerjaan belum selesai, lalu ubah menjadi *Ready
  for review* setelah siap.

Gunakan deskripsi PR dengan struktur berikut:

```markdown
## Ringkasan
Penjelasan singkat tentang perubahan.

## Perubahan
- Poin perubahan pertama.
- Poin perubahan kedua.

## Cara Menguji
1. Jalankan `php -S localhost:8000`.
2. Kirim request `POST /api/register.php` dengan body valid.
3. Pastikan respons `201 Created`.

## Issue Terkait
Closes #12

## Checklist
- [ ] Sudah diuji secara lokal
- [ ] Dokumentasi diperbarui
- [ ] Tidak ada rahasia atau kode debug yang ikut ter-commit
```
