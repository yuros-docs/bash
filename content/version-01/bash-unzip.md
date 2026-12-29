---
date: 2026-12-28T13:00:00+07:00
title: Bash Extract (unzip)
group: Bash
sorts: 5
terms: programing
owner: Hilwa Rachma Nurfauzi
description: Penjelasan Bash Extract (unzip)
---

## General

Perintah unzip merupakan perintah dalam lingkungan Bash yang digunakan untuk mengekstrak file yang telah dikompresi dan disimpan dalam arsip berformat ZIP. Perintah ini memungkinkan pengguna mengakses kembali file-file yang sebelumnya digabungkan ke dalam satu arsip.

Untuk mengekstrak file, gunakan unzip archive.zip.

```bash
unzip archive.zip
Archive: archive.zip
extracting: file1
extracting: file2
```

## Attribute

| Atribut | Fungsi |
|---|---|
| `-l` | Menampilkan daftar file dalam arsip |
| `-t` | Menguji file arsip |
| `-d` | Mengekstrak ke folder lain |
| `-o` | Menimpa file yang ada tanpa bertanya |
| `-x` | Mengecualikan file tertentu saat ekstrak |

## Example

###  code snipet 1 - Opsi -l (Daftar)

Menampilkan semua file dalam arsip tanpa mengekstraknya.

```bash
unzip -l archive.zip
Archive: archive.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
        6  2025-04-10 12:00   file1
        6  2025-04-10 12:00   file2
---------                     -------
       12                     2 files
```

###  code snipet 2 - Opsi -t (Uji)

Menguji keutuhan file di dalam arsip ZIP.

```bash
unzip -t archive.zip
Archive: archive.zip
testing: file1 OK
testing: file2 OK
No errors detected in compressed data of archive.zip.
```

###  code snipet 3 - Opsi -d (Ekstrak ke Folder)

Mengekstrak file ke folder yang ditentukan.

```bash
unzip -d extracted/ archive.zip
Archive: archive.zip
extracting: extracted/file1
extracting: extracted/file2
```

###  code snipet 4 - Opsi -o (Timpa)

Menimpa file yang sudah ada tanpa konfirmasi.

```bash
unzip -o archive.zip
Archive: archive.zip
extracting: file1
extracting: file2
```

###  code snipet 5 - Opsi -x (Kecualikan)

Mengecualikan file tertentu agar tidak diekstrak.

```bash
unzip archive.zip -x file1
Archive: archive.zip
extracting: file2
```

## Security and Privacy

- opsi -t dapat digunakan untuk memeriksa integritas arsip ZIP sebelum file diekstrak. Pemeriksaan ini membantu pengguna mengetahui apakah terdapat kesalahan pada data yang dikompresi.
- opsi -o perlu digunakan secara hati-hati karena dapat menggantikan file yang sudah tersedia tanpa meminta konfirmasi. Hal tersebut berpotensi menyebabkan hilangnya versi file sebelumnya.

## Technical Summary

- Perintah Bash unzip merupakan utilitas yang digunakan untuk mengekstrak file dari arsip berformat ZIP. 
- Perintah ini menyediakan berbagai opsi untuk membantu pengguna mengelola proses ekstraksi, seperti melihat daftar isi arsip, menguji integritas file, menentukan lokasi penyimpanan, menimpa file yang sudah ada, dan mengecualikan file tertentu.

## Spesifications
- Nama perintah: `unzip`
- Fungsi: Mengekstrak file yang tersimpan di dalam arsip ZIP.
- Format arsip yang digunakan: .zip
- Sintaks umum: `unzip [options] archive.zip`
- Opsi perintah:
  - `-l` : Menampilkan daftar file di dalam arsip ZIP tanpa mengekstraknya.
  - `-t` : Menguji integritas arsip ZIP.
  - `-d` : Menentukan direktori tujuan ekstraksi.
  - `-o` : Menimpa file yang sudah ada tanpa meminta konfirmasi.
  - `-x` : Mengecualikan file tertentu dari proses ekstraksi.

## Compability

| Teknologi | Keterangan |
|---|---|
| Sistem berbasis Linux/Unix yang menyediakan `unzip` | Digunakan untuk mengekstrak arsip berformat ZIP. |

## Reference

- W3Schools. (n.d.). *Bash Extract (unzip)*. Retrieved December 28, 2026, from https://www.w3schools.com/bash/bash_unzip.php
