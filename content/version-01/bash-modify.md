---
date: 2026-12-28T16:00:00+07:00
title: Bash Modify (chmod)
group: Bash
sorts: 8
terms: programing
owner: Hilwa Rachma Nurfauzi
description: Penjelasan Bash Modify (chmod)
---

## General

Perintah chmod digunakan untuk mengubah izin file di sistem mirip Unix, yaitu mengatur siapa yang boleh membaca, menulis, atau menjalankan file.



```bash
chmod [options] mode[,mode] file1 [file2 ...]
```

## Attribute

| Atribut | Fungsi |
|---|---|
| `-R` | Mengubah file dan folder secara rekursif |
| `-v` | Menampilkan pesan untuk setiap file yang diproses |

## Example

###  code snipet 1 - Sintaks

```bash
chmod [options] mode[,mode] file1 [file2 ...]
```

###  code snipet 2 - Opsi -R

Mengubah izin folder beserta seluruh file dan subfolder di dalamnya. Berguna jika ingin menerapkan izin yang sama ke semuanya. Jika dipakai sendiri, -R tidak menampilkan apa-apa, jadi tambahkan -v untuk melihat tiap perubahan.

```bash
chmod -Rv 755 project
mode of 'project' changed from 0700 (rwx------) to 0755 (rwxr-xr-x)
mode of 'project/file2' changed from 0644 (rw-r--r--) to 0755 (rwxr-xr-x)
mode of 'project/file1' changed from 0644 (rw-r--r--) to 0755 (rwxr-xr-x)
```

###  code snipet 3 - Opsi -v

Menampilkan pesan rinci untuk setiap file yang diproses.

```bash
chmod -v 755 file.txt
mode of 'file.txt' changed from 0644 (rw-r--r--) to 0755 (rwxr-xr-x)
```

###  code snipet 4 - Memberi izin eksekusi

Membuat script bisa dijalankan oleh pemiliknya.

```bash
chmod u+x script.sh
```

###  code snipet 5 - Mengatur izin dengan angka

Pemilik bisa membaca dan menulis, sedangkan grup dan pengguna lain hanya bisa membaca.

```bash
chmod 644 file.txt
```

## Security and Privacy

Perintah `chmod` memiliki peran penting dalam menjaga keamanan dan privasi data karena memungkinkan pengguna mengatur hak akses terhadap file dan direktori.

Pemilik file dapat membatasi pihak yang diperbolehkan membaca, mengubah, atau menjalankan suatu file. Pengaturan tersebut membantu mencegah akses yang tidak sesuai dengan kewenangan pengguna.

Penggunaan opsi -R perlu dilakukan secara hati-hati karena perubahan hak akses akan diterapkan pada seluruh file dan subdirektori dalam lokasi yang ditentukan. Kesalahan dalam penggunaannya dapat menyebabkan file tertentu memperoleh izin yang tidak semestinya.

## Technical Summary
Perintah Bash chmod merupakan utilitas yang digunakan untuk mengubah hak akses file dan direktori pada sistem operasi berbasis Unix/Linux. Perintah ini mendukung pengaturan izin membaca, menulis, dan menjalankan file melalui representasi numerik maupun simbolis.

Selain itu, chmod menyediakan opsi -R untuk perubahan hak akses secara rekursif dan -v untuk menampilkan informasi proses perubahan. Penggunaan perintah ini membantu mengelola keamanan serta pengendalian akses terhadap file dan direktori.

## Spesifications
- Nama perintah: `chmod`
- Fungsi: Mnegubah hak akses file dan direktori
- Sintaks: `chmod [options] mode[,mode] file1 [file2 ...]`
- Parameter utama: `option, mode` dan `file`
- Jenis hak akses: Read (r), Write (w), dan Execute (x).
- Metode pengaturan: Numerik dan simbolis
- Opsi yang digunakan: `-R` dan `-V`
- Lingkungan penggunaan: Sistem operasi Unix-like melalui terminal.

## Compability

| Teknologi | Keterangan |
|---|---|
| Sistem mirip Unix dan Linux yang memiliki dukungan akses file melalui `chmod` | Digunakan pada sistem operasi mirip Unix dan Linux |

## Reference

- W3Schools. (n.d.). *Bash Modify (chmod)*. Retrieved December 28, 2026, from https://www.w3schools.com/bash/bash_chmod.php
