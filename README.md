# OpenSource K7 SI - User Registration REST API

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

REST API sederhana berbasis PHP untuk menangani registrasi pengguna. Proyek ini dibuat sebagai bagian dari tugas mata kuliah Open Source dan menjadi contoh penerapan praktik pengembangan perangkat lunak terbuka: struktur endpoint yang jelas, validasi input, autentikasi token, serta dokumentasi yang rapi dan mudah digunakan.

API ini menerima data pengguna dalam format JSON, memvalidasi kelengkapan data dan panjang kata sandi, lalu mengembalikan respons terstruktur sesuai standar HTTP.

## Fitur Utama

- **Registrasi Pengguna** melalui endpoint `POST /api/register.php`.
- **Autentikasi Bearer Token** pada header `Authorization`.
- **Validasi Input** untuk memastikan `username`, `email`, dan `password` wajib diisi.
- **Validasi Panjang Kata Sandi** minimal 8 karakter.
- **Respons JSON Terstruktur** dengan status dan pesan yang informatif.
- **Penanganan Metode HTTP** yang mengembalikan `405 Method Not Allowed` untuk metode selain `POST`.
- **Kode Status HTTP Standar**: `201`, `400`, `401`, dan `405`.

## Prasyarat Sistem

Pastikan lingkungan pengembangan Anda telah memenuhi kebutuhan berikut:

| Kebutuhan | Versi / Keterangan |
| --- | --- |
| PHP | 8.x |
| Git | Versi terbaru yang stabil |
| Postman / cURL | Untuk menguji endpoint API |

## Instalasi

Ikuti langkah berikut untuk menjalankan proyek di lingkungan lokal.

1. **Clone repositori**

   ```bash
   git clone https://github.com/exannr15/opensourcek7si.git
   ```

2. **Masuk ke direktori proyek**

   ```bash
   cd opensourcek7si
   ```

3. **Pastikan PHP 8.x terpasang**

   ```bash
   php -v
   ```

4. **Jalankan server pengembangan bawaan PHP**

   ```bash
   php -S localhost:8000
   ```

5. **Akses API**

   Server akan berjalan di `http://localhost:8000`. Endpoint registrasi tersedia di:

   ```text
   http://localhost:8000/api/register.php
   ```

## Spesifikasi Endpoint API

### Registrasi Pengguna

| Atribut | Nilai |
| --- | --- |
| URL | `/api/register.php` |
| Method | `POST` |
| Content-Type | `application/json` |
| Authorization | `Bearer secret-token-123` |

#### Headers

```http
Content-Type: application/json
Authorization: Bearer secret-token-123
```

#### Request Body (JSON)

```json
{
  "username": "exannr15",
  "email": "exan@example.com",
  "password": "password123"
}
```

#### Contoh Respons

**201 Created — Registrasi berhasil**

```json
{
  "status": true,
  "message": "Registrasi pengguna berhasil diproses ",
  "data": {
    "username": "exannr15",
    "email": "exan@example.com"
  }
}
```

**400 Bad Request — Data tidak lengkap**

```json
{
  "status": false,
  "message": "Username, email, dan password wajib diisi"
}
```

**400 Bad Request — Password kurang dari 8 karakter**

```json
{
  "status": false,
  "message": "Password minimal 8 karakter"
}
```

**401 Unauthorized — Token tidak valid atau tidak disertakan**

```json
{
  "status": false,
  "message": "Invalid or missing token"
}
```

**405 Method Not Allowed — Metode selain POST**

```json
{
  "status": false,
  "message": "Method not allowed"
}
```
