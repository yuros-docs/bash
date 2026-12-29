---
date: 2026-12-29T09:00:00+07:00
title: Bash URL Transfer (curl)
group: Bash
sorts: 9
terms: Programing
owner: Naila Islamiyati
description: Perintah curl untuk mengambil dan mengirimkan data dari atau ke server menggunakan berbagai protokol.
---

## General

Perintah `curl` digunakan untuk mentransfer data dari atau ke server menggunakan berbagai protokol, seperti HTTP, HTTPS, FTP, dan lainnya.

Perintah ini dapat digunakan untuk mengunduh file, menguji API, dan berbagai kebutuhan transfer data lainnya.

Penggunaan dasar untuk mengambil halaman web adalah:

```bash
curl url
```

Contoh:

```bash
curl http://example.com/file.txt
```

Output:

```text
Hello, this is a test file.
There are three lines here.
This is the last line.
```

## Attribute

Perintah `curl` memiliki beberapa opsi untuk mengatur cara kerjanya:

- `-O`: Menyimpan file dengan nama yang sama seperti file pada server.
- `-L`: Mengikuti pengalihan (redirect) URL ke lokasi lain.
- `-I`: Mengambil header HTTP saja tanpa mengunduh seluruh isi konten.
- `-d`: Mengirimkan data menggunakan permintaan POST.
- `-u`: Menentukan nama pengguna dan kata sandi untuk autentikasi server.

Output dari perintah `curl` dapat berbeda tergantung opsi yang digunakan. Beberapa informasi yang dapat ditampilkan meliputi:

- **HTTP Status Code:** Menunjukkan keberhasilan atau kegagalan permintaan.
- **Response Headers:** Memberikan informasi atau metadata mengenai respons server.
- **Response Body:** Isi atau konten yang diterima dari server.
- **Progress Meter:** Menampilkan perkembangan dan kecepatan proses unduhan.

## Example

### Code Snippet 1: Mengambil Konten dari URL

```bash
curl http://example.com/file.txt
```

Output:

```text
Hello, this is a test file.
There are three lines here.
This is the last line.
```

Perintah tersebut digunakan untuk mengambil dan menampilkan isi file dari URL yang ditentukan.

### Code Snippet 2: Menyimpan File dengan Nama Aslinya

```bash
curl -O http://example.com/file.txt
```

Output:

```text
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100    79  100    79    0     0    127      0 --:--:-- --:--:-- --:--:--   128
```

Opsi `-O` digunakan untuk mengunduh file dan menyimpannya dengan nama yang sama seperti file pada server, yaitu `file.txt`.

### Code Snippet 3: Mengikuti Pengalihan URL

```bash
curl -L http://example.com/redirect
```

Output:

```text
Hello, this is a test file.
There are three lines here.
This is the last line.
```

Opsi `-L` digunakan agar `curl` mengikuti pengalihan URL menuju lokasi lain sampai mendapatkan respons dari alamat tujuan.

### Code Snippet 4: Mengambil Header HTTP Saja

```bash
curl -I http://example.com
```

Output:

```text
HTTP/1.1 200 OK
Date: Thu, 10 Apr 2025 10:00:00 GMT
Content-Type: text/html; charset=UTF-8
Connection: keep-alive
...
```

Opsi `-I` digunakan untuk mengambil informasi header HTTP tanpa mengunduh seluruh isi halaman. Informasi tersebut dapat digunakan untuk memeriksa respons dari server.

### Code Snippet 5: Mengirimkan Data dengan POST Request

```bash
curl -d "fname=John" https://www.example.com/action_page.php
```

Output:

```html
<h1>Submitted Form Data</h1>
<h2>Your input was received as:</h2>
<div class="w3-container w3-large w3-border" style="word-wrap:break-word">
fname=John</div>
```

Opsi `-d` digunakan untuk mengirimkan data menggunakan metode POST. Contoh tersebut mengirimkan data dengan nama parameter `fname` dan nilai `John`.

### Code Snippet 6: Menentukan Username dan Password

```bash
curl -u user:password http://example.com/protected
```

Output:

```text
Hello, this is a test file.
There are three lines here.
This is the last line.
```

Opsi `-u` digunakan untuk menentukan username dan password ketika mengakses sumber daya server yang dilindungi autentikasi.

**Catatan:** `user:password` hanya contoh. Jangan menggunakan atau membagikan kata sandi asli dalam perintah yang disimpan atau dibagikan.

## Security and Privacy

Perintah `curl` dapat digunakan untuk mengakses sumber daya yang membutuhkan autentikasi. Penggunaan opsi `-u` perlu diperhatikan karena informasi username dan password dapat terlihat dalam perintah yang dijalankan. Hindari menggunakan kredensial asli dalam contoh atau dokumentasi yang dibagikan.

## Technical Summary

Perintah `curl` digunakan untuk mentransfer data dari atau ke server melalui berbagai protokol. Perintah ini dapat mengambil konten URL, mengunduh file, mengikuti pengalihan, mengambil header HTTP, mengirimkan data POST, dan mengakses sumber daya yang memerlukan autentikasi.

## Spesifications

- **Nama Perintah:** `curl`
- **Fungsi:** Mentransfer data dari atau ke server.
- **Protokol:** HTTP, HTTPS, FTP, dan lainnya.
- **Sintaks Dasar:** `curl url`
- **Opsi:** `-O`, `-L`, `-I`, `-d`, dan `-u`.
- **Informasi Output:** HTTP Status Code, Response Headers, Response Body, dan Progress Meter.

## Compability

| Komponen | Keterangan |
|---|---|
| Lingkungan | Linux, macOS, dan Windows. |
| Perintah | `curl` |
| Kegunaan | Mentransfer data dari atau ke server melalui URL. |
| Protokol | HTTP, HTTPS, FTP, dan protokol lainnya. |
| Opsi | `-O`, `-L`, `-I`, `-d`, `-u` |

## Reference

W3Schools. (n.d.). *Bash curl command - Transfer a URL*. https://www.w3schools.com/bash/bash_curl.php
