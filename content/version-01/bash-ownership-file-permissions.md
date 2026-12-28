---
date: 2026-12-28T15:00:00+07:00
title: Bash Ownership
group: Bash
sorts: 7
terms: programing
owner: Hilwa Rachma Nurfauzi
description: Penjelasan Bash Ownership
---

## General

Pada sistem operasi mirip Unix, izin dan kepemilikan file sangat penting untuk mengatur akses ke file dan folder. Setiap file punya pemilik, grup, dan sekumpulan izin yang menentukan siapa yang bisa membaca, menulis, atau menjalankan file.

Setiap file terkait dengan satu pemilik dan satu grup. Pemilik biasanya pengguna yang membuat file, sedangkan grup adalah kumpulan pengguna yang berbagi akses ke file. Perintah chown dan chgrp dipakai untuk mengganti pemilik dan grup file.

## Attribute

| Atribut | Fungsi |
|---|---|
| `r` | Izin baca |
| `w` | Izin tulis |
| `x` | Izin eksekusi |
| `0` | Tanpa izin |
| `1` | Eksekusi |
| `2` | Tulis |
| `3` | Tulis dan eksekusi |
| `4` | Baca |
| `5` | Baca dan eksekusi |
| `6` | Baca dan tulis |
| `7` | Baca, tulis, dan eksekusi |
| `chmod` | Mengubah izin file |
| `chown` | Mengubah pemilik file |
| `chgrp` | Mengubah grup pemilik |

## Example

###  code snipet 1 - Notasi huruf

Contoh: rwxr-xr-- berarti pemilik bisa membaca, menulis, dan menjalankan file; grup bisa membaca dan menjalankan; pengguna lain hanya bisa membaca.

```bash
rwxr-xr--
```

###  code snipet 2 - Notasi angka

Contoh: izin 755 berarti pemilik bisa membaca, menulis, dan menjalankan (7), sedangkan grup dan pengguna lain bisa membaca dan menjalankan (5).

```bash
755
```

## Security and Privacy

- Izin dan kepemilikan menentukan siapa yang boleh mengakses file. Izin yang terlalu longgar membuat data bisa dibaca atau diubah orang lain.

## Technical Summary

File Permissions and Ownership merupakan mekanisme pengelolaan hak akses dan kepemilikan file dalam sistem operasi berbasis Unix/Linux. Sistem ini menggunakan tiga jenis izin, yaitu read, write, dan execute, yang diberikan kepada owner, group, dan others.

Pengelolaan hak akses dilakukan menggunakan perintah chmod, sedangkan pengaturan kepemilikan menggunakan chown dan chgrp. Hak akses juga dapat direpresentasikan dalam bentuk numerik dengan nilai 0 hingga 7 untuk mempermudah pengaturan melalui terminal.

## Compability

| Teknologi | Keterangan |
|---|---|
| Sistem berbasis UNix/Linux yang menerapkan pengaturan hak akses dan kepemilikan | Berlaku pada sistem operasi mirip Unix. Ex: macOS |

## Reference

- W3Schools. (n.d.). *Bash Ownership*. Retrieved December 28, 2026, from https://www.w3schools.com/bash/bash_permissions.php
