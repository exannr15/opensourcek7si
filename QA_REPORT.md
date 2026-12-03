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
