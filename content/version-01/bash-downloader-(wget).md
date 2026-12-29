---
date: 2026-12-29T09:00:00+07:00
title: Bash Downloader (wget)
group: Bash
sorts: 10
terms: Programing
owner: Naila Islamiyati
description: Perintah wget untuk mengunduh file dari web, baik satu file maupun beberapa file sekaligus.
---

## General

Perintah `wget` digunakan untuk mengunduh file dari web. Perintah ini dapat digunakan untuk mengunduh satu file, seluruh situs web, maupun beberapa file sekaligus.

Penggunaan dasar untuk mengunduh file adalah:

```bash
wget url
```

Contoh:

```bash
wget http://example.com/file.txt
```

## Attribute

Perintah `wget` memiliki beberapa opsi untuk mengatur proses pengunduhan:

- `-b`: Menjalankan proses pengunduhan di latar belakang (background).
- `-q`: Menjalankan perintah dalam mode tenang (quiet mode) tanpa menampilkan output.
- `-r`: Mengunduh direktori secara rekursif, termasuk isi di dalamnya.
- `-c`: Melanjutkan pengunduhan file yang sebelumnya terhenti atau belum selesai.
- `--limit-rate`: Membatasi kecepatan pengunduhan.
- `-i`: Mengunduh beberapa file berdasarkan daftar URL yang terdapat dalam file teks.

Output dari perintah `wget` dapat berbeda tergantung opsi yang digunakan. Beberapa informasi yang ditampilkan meliputi:

- **Download Progress:** Menunjukkan perkembangan proses pengunduhan.
- **File Size:** Menunjukkan ukuran file yang sedang diunduh.
- **Download Speed:** Menunjukkan kecepatan pengunduhan.
- **Time Remaining:** Menunjukkan perkiraan waktu yang tersisa sampai pengunduhan selesai.

## Example

### Code Snippet 1: Mengunduh File dari Web

```bash
wget http://example.com/file.txt
```

Perintah tersebut digunakan untuk mengunduh file `file.txt` dari alamat web yang ditentukan.

### Code Snippet 2: Menjalankan Pengunduhan di Background

```bash
wget -b http://example.com/file.txt
```

Opsi `-b` digunakan untuk menjalankan proses pengunduhan di latar belakang. Fitur ini berguna untuk pengunduhan yang membutuhkan waktu lama sehingga pengguna tidak perlu terus memantau prosesnya.

### Code Snippet 3: Mengunduh dalam Quiet Mode

```bash
wget -q http://example.com/file.txt
```

Opsi `-q` digunakan untuk menjalankan `wget` tanpa menampilkan output. Fitur ini berguna untuk skrip atau tugas otomatis yang tidak membutuhkan tampilan informasi proses pengunduhan.

### Code Snippet 4: Mengunduh Direktori secara Rekursif

```bash
wget -r http://example.com/directory/
```

Opsi `-r` digunakan untuk mengunduh direktori beserta isi di dalamnya secara rekursif. Fitur ini dapat digunakan untuk mengunduh kumpulan file dalam suatu direktori atau situs web.

### Code Snippet 5: Melanjutkan Pengunduhan File

```bash
wget -c http://example.com/largefile.zip
```

Opsi `-c` digunakan untuk melanjutkan pengunduhan file yang sebelumnya terhenti atau belum selesai. Dengan demikian, proses pengunduhan tidak harus selalu dimulai dari awal.

### Code Snippet 6: Membatasi Kecepatan Pengunduhan

```bash
wget --limit-rate=200k http://example.com/file.txt
```

Opsi `--limit-rate=200k` digunakan untuk membatasi kecepatan pengunduhan hingga 200 kilobyte per detik. Fitur ini berguna untuk mengatur penggunaan bandwidth jaringan.

### Code Snippet 7: Mengunduh Beberapa File Sekaligus (Batch Downloads)

Sebelum menjalankan perintah, buat file teks bernama `urls.txt` yang berisi daftar alamat URL, satu URL pada setiap baris.

Isi file `urls.txt`:

```text
http://example.com/file1.txt
http://example.com/file2.txt
http://example.com/file3.txt
```

Perintah:

```bash
wget -i urls.txt
```

Opsi `-i` digunakan untuk membaca daftar URL dari file `urls.txt` dan mengunduh seluruh file yang tercantum di dalamnya.

## Security and Privacy

Penggunaan perintah `wget` perlu memperhatikan keamanan sumber file yang diunduh. Pastikan alamat URL berasal dari situs yang terpercaya agar terhindar dari file berbahaya. Selain itu, hindari mengunduh file yang berisi informasi pribadi dari sumber yang tidak dikenal.

## Technical Summary

Perintah `wget` digunakan untuk mengunduh file dari web secara non-interaktif. Perintah ini mendukung pengunduhan satu file, direktori secara rekursif, melanjutkan unduhan yang terhenti, membatasi kecepatan unduhan, serta mengunduh beberapa file sekaligus menggunakan daftar URL.

## Spesifications

- **Nama Perintah:** `wget`
- **Fungsi:** Mengunduh file dari web.
- **Sintaks Dasar:** `wget url`
- **Opsi:** `-b`, `-q`, `-r`, `-c`, `--limit-rate`, dan `-i`.
- **Informasi Output:** Download Progress, File Size, Download Speed, dan Time Remaining.

## Compability

| Komponen | Keterangan |
|---|---|
| Lingkungan | Sistem operasi berbasis Unix-like, seperti Linux. |
| Perintah | `wget` |
| Kegunaan | Mengunduh file dari web secara non-interaktif. |
| Opsi | `-b`, `-q`, `-r`, `-c`, `--limit-rate`, `-i` |

## Reference

W3Schools. (n.d.). *Bash wget command - Non-interactive network downloader*. https://www.w3schools.com/bash/bash_wget.php
