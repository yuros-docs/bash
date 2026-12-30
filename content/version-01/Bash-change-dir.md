---
date: 2026-12-29T10:02:00+07:00
title: "Perintah cd pada Bash (Change Directory)"
group: "bash"
sorts: 6
terms: "programing"
owner: Yodit Semdanu Wibisono Khalif
description: "Panduan lengkap penggunaan perintah `cd` di Bash untuk berpindah antar direktori, memahami jalur absolut dan relatif, serta pintasan navigasi folder."
---

## General
Perintah `cd` (singkatan dari *change directory*) adalah salah satu perintah paling dasar dan penting dalam Bash untuk berpindah dari satu direktori ke direktori lainnya di dalam sistem file. Tanpa perintah ini, pengguna akan selalu berada di direktori kerja saat ini (*current working directory*).

Dalam menggunakan perintah `cd`, terdapat dua jenis jalur (*path*) yang dapat digunakan:
- **Jalur Absolut (*Absolute Path*):** Jalur lengkap yang dimulai dari direktori akar (*root*), ditandai dengan garis miring `/` di awal (contoh: `cd /var/log`).
- **Jalur Relatif (*Relative Path*):** Jalur yang dihitung berdasarkan posisi direktori Anda saat ini (contoh: `cd dokumen/proyek`).

Selain itu, perintah `cd` juga mendukung beberapa pintasan navigasi yang sangat membantu mempercepat pekerjaan di terminal:
- **`cd ~` atau `cd` saja:** Langsung kembali ke direktori *home* pengguna.
- **`cd ..`:** Naik satu tingkat ke direktori induk (*parent directory*).
- **`cd -`:** Kembali ke direktori sebelumnya yang baru saja dikunjungi.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi perintah `cd`:
- **Topik:** Perintah Dasar `cd` (*Change Directory*)
- **Kategori:** Navigasi Direktori dan Manajemen *Working Directory*
- **Sintaks Dasar:** `cd [opsi] [direktori]`
- **Jenis Perintah:** Perintah Bawaan (*Shell Built-in Command*)
- **Pemilik Dokumen:** Yodit Semdanu Wibisono Khalif
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 10:02:00 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk mempraktikkan berbagai cara navigasi menggunakan perintah `cd`:

### code snippet 1
Berpindah ke direktori `/tmp` menggunakan jalur absolut dan memastikan lokasinya dengan `pwd`.

```bash
#!/bin/bash
# Berpindah ke direktori /tmp menggunakan path absolut
cd /tmp
echo "Lokasi Anda sekarang:"
pwd
```

### code snippet 2
Kembali ke direktori *home* pengguna menggunakan perintah `cd` tanpa argumen atau dengan tanda `~`.

```bash
#!/bin/bash
# Langsung kembali ke home directory pengguna
cd ~
echo "Berhasil kembali ke direktori home:"
pwd
```

### code snippet 3
Naik satu tingkat ke direktori induk (*parent directory*) menggunakan `cd ..`.

```bash
#!/bin/bash
# Menampilkan lokasi awal lalu naik satu level folder
echo "Awal: $(pwd)"
cd ..
echo "Setelah cd .. : $(pwd)"
```

### code snippet 4
Berpindah ke direktori yang namanya mengandung spasi menggunakan tanda kutip ganda.

```bash
#!/bin/bash
# Membuat folder dengan spasi lalu masuk ke dalamnya
mkdir -p "Folder Latihan"
cd "Folder Latihan"
echo "Sekarang berada di dalam: $(pwd)"
```

### code snippet 5
Menggunakan operator `&&` bersama `cd` agar perintah berikutnya hanya dijalankan jika perpindahan folder berhasil.

```bash
#!/bin/bash
# Pastikan direktori tujuan ada sebelum menjalankan ls
cd /var/log && ls -la | head -n 5
```

## Security and Privacy
Saat menggunakan perintah `cd`, terutama di dalam skrip otomatisasi, ada beberapa praktik keamanan yang perlu diterapkan:
- **Validasi Perpindahan Direktori:** Di dalam skrip Bash, selalu periksa apakah perintah `cd` berhasil (misalnya dengan `cd /path/tujuan || exit 1`). Jika perintah `cd` gagal dan skrip tetap melanjutkan perintah berbahaya seperti `rm -rf *`, file di direktori sebelumnya bisa terhapus tanpa sengaja.
- **Gunakan Tanda Kutip pada Nama Folder:** Selalu bungkus nama direktori dengan tanda kutip ganda (`cd "$nama_folder"`) untuk mencegah kesalahan pembacaan spasi atau karakter khusus.
- **Batasi Akses ke Direktori Sistem:** Hindari berpindah dan melakukan modifikasi file di direktori sistem sensitif (seperti `/etc` atau `/boot`) menggunakan hak akses `root` kecuali benar-benar diperlukan.

## Technical Summary
Secara teknis, `cd` bukanlah sebuah program eksternal terpisah seperti `ls` atau `cp`, melainkan sebuah **perintah bawaan (*shell built-in*)**. Alasannya karena di sistem operasi Unix/Linux, setiap proses eksternal berjalan sebagai *child process* yang memiliki direktori kerja tersendiri dan tidak dapat mengubah direktori kerja *parent process* (*shell* utama). Oleh karena itu, `cd` harus dieksekusi langsung di dalam proses Bash itu sendiri dengan memanggil *system call* `chdir()` ke kernel serta memperbarui variabel lingkungan `$PWD` (direktori saat ini) dan `$OLDPWD` (direktori sebelumnya).

## Spesifications
Berikut adalah spesifikasi teknis dan perilaku umum pada perintah `cd`:
- **Variabel Lingkungan Terkait:**
  - `$HOME`: Menentukan tujuan default saat `cd` dijalankan tanpa argumen.
  - `$PWD`: Menyimpan jalur direktori kerja saat ini (*Present Working Directory*).
  - `$OLDPWD`: Menyimpan jalur direktori kerja sebelumnya (digunakan oleh `cd -`).
- **Opsi Umum:**
  - `-L`: Mengikuti tautan simbolik (*symbolic links*) secara logis (perilaku default).
  - `-P`: Menggunakan struktur direktori fisik tanpa mengikuti tautan simbolik.
- **Status Keluar (*Exit Status*):** Mengembalikan nilai `0` jika berhasil berpindah direktori, dan nilai selain `0` (biasanya `1`) jika direktori tidak ditemukan atau izin akses ditolak.

## Compability
Berikut adalah tabel kompatibilitas perintah `cd` di berbagai sistem operasi dan lingkungan *shell*:

| Sistem Operasi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux (Ubuntu, Debian, Fedora, dll.)** | Penuh (Bawaan) | Merupakan *built-in command* di Bash dan *shell* Linux lainnya. |
| **macOS** | Penuh (Bawaan) | Berfungsi identik baik di `zsh` (default macOS) maupun di Bash. |
| **Windows (via WSL)** | Penuh | Berjalan secara native mengikuti struktur sistem file Linux. |
| **Windows (via Git Bash)** | Penuh | Mendukung jalur gaya Unix seperti `/c/Users/...` untuk berpindah drive. |
| **Unix / BSD Lainnya** | Penuh | Mematuhi standar POSIX untuk perpindahan direktori. |

## Reference
- W3Schools. (n.d.). *Bash cd Command*. https://www.w3schools.com/bash/bash_cd.php
