---
date: 2026-12-28T09:00:00+07:00
title: Bash Remote Connect (ssh)
group: Bash
sorts: 1
terms: programing
owner: Hilwa Rachma Nurfauzi
description: Penjelasan perintah ssh untuk terhubung ke komputer jarak jauh
---

## General
Perintah `ssh` (secure shell) digunakan untuk menghubungkan komputer dari jarak jauh secara aman melalui jaringan. Perintah yang telah diketik akan dijalankan pada komputer tujuan setelah berhasil login. Perintah `ssh` ini biasanya sering digunakan untuk mengelola server tanpa harus dekat dengan mesin yang digunakan. 

Contoh:

`[user@localhost] $ ssh user@example.com`
`user@example.com's password:`
`Linux raspberrypi 6.6.74+rpt-rpi-2712 #1 SMP PREEMPT Debian 1:6.6.74-1+rpt1 (2025-01-27) aarch64`

`The programs included with the Debian GNU/Linux system are free software;`
`the exact distribution terms for each program are described in the`
`individual files in /usr/share/doc/*/copyright.`

`Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent`
`permitted by applicable law.`
`Last login: Thu Apr 10 13:09:32 2025 from 203.0.113.10`
`user@raspberrypi:~ $`

## Attribute
| Opsi | Fungsi |
|---|---|
| `-p` | Menentukan port tujuan (bawaan: 22) |
| `-i` | Menentukan file kunci privat untuk autentikasi |
| `-v` | Menampilkan detail proses koneksi (debugging) |
| `-C` | Mengompres data yang dikirim |
| `-X` | Meneruskan tampilan aplikasi grafis dari server (X11) |
| `-o` | Menentukan opsi konfigurasi lewat baris perintah |

## Example

###  code snipet 1 - Opsi -p (Port)
Menentukan port tujuan pada host jarak jauh. Secara bawaan SSH memakai port 22.

```ssh -p 2222 user@example.com
user@example.com's password:
```

###  code snipet 2 - Opsi -i (File Identitas)

Menentukan file kunci privat untuk autentikasi. Berguna jika kamu punya kunci khusus untuk suatu server.

```ssh -i /path/to/private_key user@example.com
user@raspberrypi:~ $
```

###  code snipet 3 - Opsi -v (Mode Verbose)

Menampilkan informasi rinci tentang proses koneksi SSH. Berguna untuk mencari penyebab masalah (debugging).

```ssh -v user@example.com`
OpenSSH_9.6p1, OpenSSL 3.2.1 30 Jan 2024`
debug1: Reading configuration data /home/user/.ssh/config`
debug1: Reading configuration data /etc/ssh/ssh_config`
debug1: Connecting to example.com [93.184.215.14] port 22.`
debug1: Connection established.
..... ```


### code snipet 4 - Opsi -C (Kompresi)

Mengaktifkan kompresi, yang bisa mempercepat transfer karena data yang dikirim lewat jaringan jadi lebih kecil.

```ssh -C user@example.com
user@example.com's password:
```

###  code snipet 5 - Opsi -X (X11 Forwarding)

Memungkinkan untuk menjalankan aplikasi grafis di server jarak jauh dan menampilkannya di komputer.

```ssh -X user@example.com
user@example.com's password:
```

### code snipet 6 - Opsi -o (Menentukan Opsi)

Menentukan opsi SSH langsung di baris perintah. Berguna untuk menimpa pengaturan konfigurasi.

```ssh -o StrictHostKeyChecking=no user@example.com
user@example.com's password:
```

## Security and Privacy

- Data yang dikirim, termasuk kata sandi telah dienkripsi.
- Login dengan kunci lebih aman daripada kata sandi yang lemah. Lindungi kunci privat dengan passphrase dan jangan dibagikan.
- Saat pertama terhubung, periksa sidik jari (fingerprint) server sebelum menyetujuinya.
- Hindari `StrictHostKeyChecking=no` pada server asli, karena pemeriksaan identitas server jadi dimatikan.
- Di sisi server, sebaiknya login root langsung dinonaktifkan.

## Technical Summary
SSH memakai model client-server. Perintah `ssh` adalah client, sedangkan server menjalankan layanan `sshd`. Koneksi berjalan di atas TCP, umumnya pada port 22. Urutan sederhananya dimulai dari client menghubungi server, lalu keduanya menyepakati kunci enkripsi, identitas server diperiksa, pengguna diautentikasi, lalu sesi dimulai.

## Spesifications

- Protokol: SSH versi 2 (RFC 4251 sampai 4254)
- Transport: TCP, port bawaan 22
- Autentikasi: kata sandi atau kunci publik

## Compability

| Teknologi | Keterangan |
|---|---|
| X11 | Aplikasi grafis dari server bisa ditampilkan lewat opsi `-X` |
| Kunci privat | Mendukung autentikasi memakai file kunci lewat opsi `-i` |

## Reference
- W3Schools. (n.d.). Bash ssh command. Retrieved December 28, 2026, from https://www.w3schools.com/bash/bash_ssh.php
- Microsoft. (n.d.). *OpenSSH for Windows overview*. Microsoft Learn. Retrieved December 28, 2026, from https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-overview


