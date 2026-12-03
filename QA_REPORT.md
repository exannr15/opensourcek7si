# QA Report - API Registrasi

## Identitas Pengujian

| Field | Nilai |
| --- | --- |
| QA Engineer | Al Fathir Faza Kesumo |
| NIM | 2441919062 |
| Endpoint | `POST http://localhost:8000/api/register.php` |
| Tools | Postman |

## Ringkasan Skenario Uji

| No | Skenario | Request Utama | Ekspektasi | Hasil |
| --- | --- | --- | --- | --- |
| 1 | Metode HTTP tidak diizinkan | `GET /api/register.php` | `405 Method Not Allowed` | Pass |
| 2 | Token tidak ada/salah | `POST` tanpa `Authorization` | `401 Unauthorized` | Pass |
| 3 | Input wajib kosong | `POST` dengan `username`, `email`, `password` kosong | `400 Bad Request` | Pass |
| 4 | Password kurang dari 8 karakter | `POST` dengan `password` = `1234567` | `400 Bad Request` | Pass |
| 5 | Registrasi sukses | `POST` dengan data valid dan token benar | `201 Created` | Pass |

## Detail Skenario Pengujian

### 1. Metode HTTP Salah (GET, ekspektasi 405)

- **Method**: `GET`
- **URL**: `http://localhost:8000/api/register.php`
- **Header**: -
- **Body**: -
- **Status Aktual**: `405 Method Not Allowed`
- **Respons Aktual**:

```json
{
  "status": false,
  "message": "Method not allowed"
}
```

### 2. Token Tidak Ada (ekspektasi 401)

- **Method**: `POST`
- **URL**: `http://localhost:8000/api/register.php`
- **Header**:
  - `Content-Type: application/json`
- **Body**:

```json
{
  "username": "faza",
  "email": "faza@test.com",
  "password": "password123"
}
```

- **Status Aktual**: `401 Unauthorized`
- **Respons Aktual**:

```json
{
  "status": false,
  "message": "Invalid or missing token"
}
```

### 3. Data Wajib Kosong (ekspektasi 400)

- **Method**: `POST`
- **URL**: `http://localhost:8000/api/register.php`
- **Header**:
  - `Content-Type: application/json`
  - `Authorization: Bearer secret-token-123`
- **Body**:

```json
{
  "username": "",
  "email": "",
  "password": ""
}
```

- **Status Aktual**: `400 Bad Request`
- **Respons Aktual**:

```json
{
  "status": false,
  "message": "Username, email, dan password wajib diisi"
}
```

### 4. Password Kurang dari 8 Karakter (ekspektasi 400)

- **Method**: `POST`
- **URL**: `http://localhost:8000/api/register.php`
- **Header**:
  - `Content-Type: application/json`
  - `Authorization: Bearer secret-token-123`
- **Body**:

```json
{
  "username": "faza",
  "email": "faza@test.com",
  "password": "1234567"
}
```

- **Status Aktual**: `400 Bad Request`
- **Respons Aktual**:

```json
{
  "status": false,
  "message": "Password minimal 8 karakter"
}
```

### 5. Registrasi Valid (ekspektasi 201)

- **Method**: `POST`
- **URL**: `http://localhost:8000/api/register.php`
- **Header**:
  - `Content-Type: application/json`
  - `Authorization: Bearer secret-token-123`
- **Body**:

```json
{
  "username": "faza",
  "email": "faza@test.com",
  "password": "password123"
}
```

- **Status Aktual**: `201 Created`
- **Respons Aktual**:

```json
{
  "status": true,
  "message": "Registrasi pengguna berhasil diproses ",
  "data": {
    "username": "faza",
    "email": "faza@test.com"
  }
}
```

## Kesimpulan Verifikasi QA

Berdasarkan hasil eksekusi 5 skenario uji pada endpoint `POST http://localhost:8000/api/register.php`, seluruh respons aktual sesuai dengan ekspektasi status code dan pesan yang ditetapkan. Endpoint dinyatakan **LULUS** verifikasi fungsional untuk skenario: penolakan metode selain POST, validasi token Authorization, validasi field wajib, validasi panjang password minimal 8 karakter, dan registrasi sukses dengan data valid.

## Referensi Bukti

- Dokumentasi screenshot/bukti pengujian: [Issue #2 - exannr15/opensourcek7si](https://github.com/exannr15/opensourcek7si/issues/2)
