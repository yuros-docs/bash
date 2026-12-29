---
date: 2026-12-28T12:30:00+07:00
title: Bash Compress (zip)
group: Bash
sorts: 4
terms: programing
owner: Hilwa Rachma Nurfauzi
description: Penjelasan Bash Compress (zip)
---

## General

Bash `zip` merupakan perintah yang digunakan untuk menggabungkan beberapa file atau direktori ke dalam satu arsip dengan format ZIP sekaligus melakukan kompresi. Perintah ini memudahkan pengguna dalam mengelola, menyimpan, dan mendistribusikan sejumlah file dalam satu berkas arsip.

Untuk membuat arsip ZIP, gunakan zip archive.zip file1 file2.

```bash
zip archive.zip file1 file2
adding: file1 (stored 0%)
adding: file2 (stored 0%)
```

## Attribute

| Atribut | Fungsi |
|---|---|
| `-r` | Mengompres folder secara rekursif |
| `-u` | Memperbarui file dalam arsip jika lebih baru |
| `-d` | Menghapus file dari arsip |
| `-e` | Mengenkripsi isi arsip |
| `-x` | Mengecualikan file tertentu |

## Example

###  code snipet 1 - Opsi -r (Rekursif)

Mengompres folder beserta seluruh isinya.

```bash
zip -r archive.zip folder/
adding: folder/ (stored 0%)
adding: folder/file1 (stored 0%)
adding: folder/file2 (stored 0%)
adding: folder/subfolder/ (stored 0%)
adding: folder/subfolder/file3 (stored 0%)
```

###  code snipet 2 - Opsi -u (Update)

Memperbarui file dalam arsip hanya jika lebih baru daripada yang sudah ada.

```bash
zip -u archive.zip file1 file2
updating: file1 (deflated 60%)
updating: file2 (deflated 60%)
```

###  code snipet 3 - Opsi -d (Hapus)

Menghapus file tertentu dari arsip.

```bash
zip -d archive.zip file1
deleting: file1
```

###  code snipet 4 - Opsi -e (Enkripsi)

Mengenkripsi isi arsip, sehingga perlu kata sandi untuk membukanya.

```bash
zip -e archive.zip file1 file2
Enter password:
Verify password:
adding: file1 (stored 0%)
adding: file2 (stored 0%)
```

###  code snipet 5 - Opsi -x (Kecualikan)

Mengecualikan file tertentu agar tidak dimasukkan ke arsip.

```bash
zip archive.zip file1 file2 -x file2
adding: file1 (stored 0%)
```

## Security and Privacy

Opsi -e memberi kata sandi pada arsip. Fitur ini dapat membantu membatasi akses terhadap isi arsip sehingga tidak semua orang dapat membukanya tanpa mengetahui kata sandi yang digunakan. Namun, pengguna tetap perlu memperhatikan keamanan kata sandi yang dibuat, karena dokumentasi sumber tidak menjelaskan algoritma maupun tingkat kekuatan enkripsi yang digunakan.

## Technical Summary

- Perintah Bash zip melakukan pengarsipan dan kompresi file ke dalam format ZIP. 
- Perintah ini menyediakan beberapa opsi tambahan untuk mengelola isi arsip, seperti menambahkan direktori secara rekursif, memperbarui file, menghapus file, mengenkripsi arsip, serta mengecualikan file tertentu.

## Spesifications
- Nama perintah: `zip`
- Fungsi: Menggabungkan dan mengompresi file ke dalam arsip ZIP.
- Format arsip: .zip
- Sintaks umum: `zip archive.zip file1 file2 ...`
- Opsi perintah:
  - `-r` : Mengompresi direktori beserta seluruh isi di dalamnya secara rekursif.
  - `-u` : Memperbarui file dalam arsip berdasarkan file yang lebih baru.
  - `-d` : Menghapus file dari arsip ZIP.
  - `-e` : Mengenkripsi isi arsip ZIP.
  - `-x` : Mengecualikan file tertentu agar tidak dimasukkan ke arsip.
    
## Compability

| Teknologi | Keterangan |
|---|---|
| Format ZIP | `zip` mengemas dan mengompres file menjadi arsip ZIP |
| Enkripsi kata sandi | Arsip bisa dikunci lewat opsi `-e` |

## Reference

- W3Schools. (n.d.). *Bash Compress (zip)*. Retrieved December 28, 2026, from https://www.w3schools.com/bash/bash_zip.php
