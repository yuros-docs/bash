---
date: 2026-12-28T09:00:00+07:00
title: Bash Secure Copy (scp)
group: Bash
sorts: 2
terms: programing
owner: Hilwa Rachma Nurfauzi
description: Penjelasan perintah Bash Secure Copy (scp)
---

## General

Perintah rsync digunakan untuk mentransfer dan menyinkronkan file antar sistem komputer secara efisien, dengan memeriksa waktu (timestamp) dan ukuran file.

Untuk menyalin file ke host jarak jauh, gunakan scp file user@hostname:/path.

```bash
scp file.txt user@example.com:/home/user/
user@example.com's password:
file.txt 100% 79 38.6KB/s 00:00
```

## Attribute

| Atribut | Fungsi |
|---|---|
| `-r` | Menyalin seluruh folder secara rekursif |
| `-P` | Menentukan port pada host jarak jauh |
| `-i` | Menentukan file identitas (kunci privat) |
| `-C` | Mengaktifkan kompresi |
| `-v` | Mengaktifkan mode verbose |
| `-l` | Membatasi bandwidth penyalinan |

## Example

###  code snipet 1 - Opsi -r (Salin Rekursif)

Menyalin seluruh folder beserta isinya.

```bash
scp -r /path/to/directory user@example.com:/home/user/
user@example.com's password:
1.png 100% 1797KB 2.7MB/s 00:00
2.png 100% 1873KB 3.2MB/s 00:00
3.png 100% 1808KB 3.9MB/s 00:00
...
```

###  code snipet 2 - Opsi -P (Port)

Menentukan port tujuan pada host jarak jauh. Secara bawaan SCP memakai port 22.

```bash
scp -P 2222 file.txt user@example.com:/home/user/
user@example.com's password:
file.txt 100% 79 38.6KB/s 00:00
```

###  code snipet 3 - Opsi -i (File Identitas)

Menentukan file kunci privat untuk autentikasi. Berguna jika kamu punya kunci khusus untuk suatu server.

```bash
scp -i /path/to/private_key file.txt user@example.com:/home/user/
file.txt 100% 79 38.6KB/s 00:00
```

###  code snipet 4 - Opsi -C (Kompresi)

Mengaktifkan kompresi, yang bisa mempercepat transfer file karena data yang dikirim jadi lebih kecil.

```bash
scp -C file.txt user@example.com:/home/user/
user@example.com's password:
file.txt 100% 79 40.1KB/s 00:00
```

###  code snipet 5 - Opsi -v (Mode Verbose)

Menampilkan keluaran rinci tentang proses transfer file. Berguna untuk debugging.

```bash
scp -v file.txt user@example.com:/home/user/
Executing: program /usr/bin/ssh host example.com, user user, command scp -v -t /home/user/
file.txt 100% 1234KB 1.2MB/s 00:01
...
```

###  code snipet 6 - Opsi -l (Batas Bandwidth)

Membatasi bandwidth yang dipakai, berguna untuk mengelola sumber daya jaringan. Satuannya Kbit/s, jadi -l 100 berarti 100 Kbit/s (sekitar 12,5 KB per detik).

```bash
scp -l 100 file.txt user@example.com:/home/user/
user@example.com's password:
file.txt 100% 79 9.6KB/s 00:00
```

## Security and Privacy
- `scp` digunakan untuk menyalin file secara aman antarhost dalam jaringan.
- Opsi `-i` memungkinkan autentikasi memakai file kunci privat.

## Technical Summary
Perintah `scp` digunakan untuk menyalin file secara aman antarhost dalam jaringan. Secara bawaan, `scp` memakai port 22, dan autentikasi bisa menggunakan file kunci privat lewat opsi `-i`. 
Folder dapat disalin beserta isinya dengan opsi `-r`. Keluarannya dapat memuat progres transfer, ukuran file, kecepatan, dan perkiraan sisa waktu.

## Spesifications
- Jenis: perintah untuk menyalin file antarhost secara aman
- Format: `scp file user@hostname:/path`
- Port bawaan: 22
- Autentikasi: kata sandi atau file kunci privat (`-i`)
- Pembatasan bandwidth: opsi `-l`, dalam Kbit/s

## Compability

| Teknologi | Keterangan |
|---|---|
| SSH | Mode verbose (`-v`) menunjukkan `scp` menjalankan program `ssh` |
| Kunci privat | Mendukung autentikasi memakai file kunci lewat opsi `-i` |

## Reference
W3Schools. (n.d.). *Bash Secure Copy (scp)*. Retrieved December 28, 2026, from https://www.w3schools.com/bash/bash_scp.php
