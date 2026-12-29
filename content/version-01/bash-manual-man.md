---
date: 2026-12-28T21:48:00+07:00
title: Bash Manual (man)
group: Bash
sorts: 5
terms: Programing
owner: Nur Fitriana Agustin
description: Panduan penggunaan perintah man di Bash untuk melihat dokumentasi perintah terminal.
---

## General

Perintah `man` berfungsi untuk menampilkan buku panduan (*user manual*) dari perintah yang dapat dijalankan di terminal. Perintah ini sangat membantu ketika kita perlu memeriksa cara kerja, opsi yang tersedia, maupun contoh penggunaan suatu perintah tanpa harus keluar dari terminal.

Sintaks dasarnya cukup ditulis sebagai `man [command]`.

## Attribute

Beberapa kegunaan utama halaman `man`:

* Mempelajari berbagai opsi dan cara penggunaan suatu perintah.
* Memahami susunan sintaks beserta contoh penerapannya.
* Membaca dokumentasi mendetail sebagai referensi saat melakukan *troubleshooting*.

## Example

### code snipet 1
Sintaks dasar untuk membuka halaman manual:
```bash
[user@localhost] $ man [command]
```

### code snipet 2
Membuka dokumentasi perintah `ls`:
```bash
[user@localhost] $ man ls
```

### code snipet 3
Membuka dokumentasi perintah `grep`:
```bash
[user@localhost] $ man grep
```

### code snipet 4
Alternatif pada Git Bash untuk Windows karena perintah `man` tidak didukung:
```bash
[user@localhost] $ ls --help
```

### code snipet 5
Membuka dokumentasi perintah `grep` di Git Bash Windows menggunakan opsi `--help`:
```bash
[user@localhost] $ grep --help
```

## Security and Privacy

Perintah `man` aman dijalankan karena hanya bersifat membaca (*read-only*) dan menampilkan teks panduan. Perintah ini tidak akan mengubah maupun menghapus file di sistem. Sebaliknya, `man` justru membantu mencegah kesalahan saat mengeksekusi perintah lain karena kita dapat memastikan fungsinya terlebih dahulu.

## Technical Summary

Ketika dijalankan, `man` mencari berkas dokumentasi lokal (*man pages*) yang tersimpan di sistem sesuai nama perintah yang dimasukkan, lalu menampilkannya melalui program *pager* agar dapat digulir halaman demi halaman di layar terminal. Karena dokumentasi ini disimpan secara lokal, isinya tetap bisa diakses meskipun komputer tidak terhubung ke internet.

## Spesifications

* **Nama Perintah:** `man` (*manual*)
* **Sintaks:** `man [command]`
* **Kategori:** Dokumentasi & Bantuan (*Bash Commands*)
* **Alternatif Git Bash Windows:** `[command] --help` (contoh: `ls --help`)
* **Output:** Teks halaman manual lengkap yang dapat digulir di terminal.

## Compability

| Lingkungan / OS | Status | Catatan |
| :--- | :--- | :--- |
| Linux (GNU Bash) | Didukung | Tersedia bawaan di hampir semua distribusi Linux. |
| macOS (Terminal) | Didukung | Tersedia bawaan untuk membaca panduan perintah Unix/macOS. |
| Windows (WSL) | Didukung | Berjalan normal di lingkungan Linux pada Windows. |
| Windows (Git Bash) | Tidak Didukung | Gunakan alternatif `[command] --help` (contoh: `ls --help`). |

## Reference

* W3Schools. (n.d.). *Bash man Command - User Manual*. https://www.w3schools.com/bash/
