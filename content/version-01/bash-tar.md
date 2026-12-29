---
date: 2026-12-28T14:00:00+07:00
title: Bash TAR Archive
group: Bash
sorts: 6
terms: programing
owner: Hilwa Rachma Nurfauzi
description: Penjelasan Bash TAR Archive
---

## General

Perintah tar merupakan utilitas dalam sistem berbasis Unix/Linux yang digunakan untuk membuat, memelihara, memodifikasi, serta mengekstrak file dari sebuah arsip. Perintah ini memungkinkan beberapa file dan direktori digabungkan menjadi satu berkas arsip sehingga lebih mudah dalam proses penyimpanan maupun pemindahan data.

## Attribute

| Atribut | Fungsi |
|---|---|
| `-c` | Membuat arsip baru |
| `-x` | Mengekstrak file dari arsip |
| `-t` | Menampilkan isi arsip |
| `-z` | Memproses arsip lewat gzip |
| `-v` | Menampilkan daftar file yang diproses |
| `-f` | Menentukan nama file arsip |

## Example

###  code snipet 1 - Opsi -c (Buat)

Membuat arsip baru berisi file yang ditentukan.

```bash
tar -cvf archive.tar file1 file2
file1
file2
```

###  code snipet 2 - Opsi -x (Ekstrak)

Mengekstrak file dari arsip.

```bash
tar -xvf archive.tar
file1
file2
```

###  code snipet 3 - Opsi -t (Daftar)

Menampilkan isi arsip tanpa mengekstraknya.

```bash
tar -tvf archive.tar
-rw-r--r-- user/user 1234 2025-04-10 12:00 file1
-rw-r--r-- user/user 5678 2025-04-10 12:00 file2
```

###  code snipet 4 - Opsi -z (Gzip)

Memproses arsip lewat gzip, untuk mengompres atau mendekompresnya.

```bash
tar -czvf archive.tar.gz file1 file2
file1
file2
```

###  code snipet 5 - Opsi -f (File)

Menentukan nama arsip yang akan dibuat atau diolah. Opsi ini sebaiknya diletakkan paling akhir, tepat sebelum nama arsip.

```bash
tar -cvf archive.tar file1 file2
file1
file2
```

###  code snipet 6 - Opsi -v (Verbose)

Menampilkan keluaran rinci, yaitu daftar file saat diproses.

```bash
tar -xvf archive.tar
file1
file2
```

## Security and Privacy

- perintah `tar` yang dikombinasikan dengan `gzip` hanya melakukan kompresi data dan tidak secara otomatis memberikan perlindungan melalui enkripsi atau kata sandi.
- Ekstraksi bisa menimpa file yang sudah ada, jadi harus periksa isi arsip dengan `-t` lebih dulu.

## Technical Summary

- Perintah Bash tar digunakan untuk mengelola file arsip melalui terminal. 
- Perintah ini menyediakan berbagai opsi untuk membuat arsip baru, mengekstrak file, menampilkan daftar isi arsip, mengintegrasikan kompresi gzip, serta menampilkan informasi file yang sedang diproses.
- Dapat mengelola sejumlah file dalam satu arsip sehingga proses penyimpanan.

## Spesifications
- Nama perintah: `tar`
- Fungsi: Membuat, mengelola, memodifikasi, menampilkan isi, dan mengekstrak file dari arsip.
- Format arsip: .tar
- Format kompresi: .tar.gz menggunakan Gzip.
- Sintaks umum: `tar [options] archive_name file1 file2 ...`
- Opsi perintah:
  - `-c` : Membuat arsip baru.
  - `-x` : Mengekstrak file dari arsip.
  - `-t` : Menampilkan daftar isi arsip.
  - `-z` : Menggunakan Gzip untuk kompresi atau dekompresi.
  - `-v` : Menampilkan proses secara terperinci.
  - `-f` : Menentukan nama file arsip.

## Compability

| Teknologi | Keterangan |
|---|---|
| gzip | Arsip bisa dikompres atau didekompres lewat opsi `-z` |
| Format TAR | `tar` dapat membuat, melihat isi, dan mengekstrak arsip |

## Reference

- W3Schools. (n.d.). *Bash TAR Archive*. Retrieved December 28, 2026, from https://www.w3schools.com/bash/bash_tar.php
