---
date: 2026-12-29T09:40:00+07:00
title: "Perintah Dasar Bash (Bash Commands)"
group: "bash"
sorts: 4
terms: "programing"
owner: Yodit Semdanu Wibisono Khalif
description: "A guide to basic Bash commands for directory navigation, file management, viewing system information, and how command options and arguments work."
--- 

## General
Dalam ekosistem Bash, perintah (*commands*) merupakan instruksi utama yang diketikkan pengguna di terminal untuk berinteraksi dengan sistem operasi. Secara umum, struktur sebuah perintah Bash terdiri dari tiga bagian: **nama perintah**, **opsi** (biasanya diawali tanda `-` atau `--` untuk memodifikasi perilaku perintah), dan **argumen** (target objek seperti nama file atau folder yang akan diproses).

Beberapa kategori perintah dasar yang paling sering digunakan meliputi:
- **Navigasi & Direktori:** Seperti `pwd` (mengetahui lokasi folder saat ini), `ls` (melihat daftar isi folder), dan `cd` (berpindah antar direktori).
- **Manajemen File & Folder:** Seperti `mkdir` (membuat folder baru), `touch` (membuat file kosong), `cp` (menyalin), `mv` (memindahkan atau mengganti nama), dan `rm` (menghapus).
- **Membaca Isi File:** Seperti `cat` (menampilkan seluruh isi file), `head` (baris awal), dan `tail` (baris akhir).
- **Informasi Sistem & Bantuan:** Seperti `whoami` (melihat nama pengguna aktif), `clear` (membersihkan layar terminal), dan `man` (membuka halaman manual panduan suatu perintah).

Menguasai kombinasi perintah dasar ini sangat penting karena menjadi fondasi utama sebelum membuat skrip otomatisasi yang lebih kompleks.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi perintah dasar Bash:
- **Topik:** Perintah Dasar (*Basic Commands*), Opsi (*Flags*), dan Argumen
- **Kategori:** Navigasi Sistem, Manajemen File, dan Utilitas Terminal
- **Struktur Sintaks:** `perintah [opsi] [argumen]`
- **Jenis Eksekusi:** Interaktif (melalui terminal) maupun Non-interaktif (di dalam skrip `.sh`)
- **Pemilik Dokumen:** Yodit Semdanu Wibisono Khalif
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 09:40:00 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk mempraktikkan berbagai perintah dasar beserta opsi dan argumennya:

### code snipet 1
Menampilkan daftar isi direktori secara lengkap beserta file tersembunyi menggunakan perintah `ls` dengan opsi `-la`.

```bash
#!/bin/bash
# Menampilkan semua file termasuk file tersembunyi dalam format daftar panjang
echo "Daftar seluruh file di direktori ini:"
ls -la
```

### code snipet 2
Menyalin sebuah file menjadi file cadangan baru menggunakan perintah `cp`.

```bash
#!/bin/bash
# Membuat file asli lalu menyalinnya sebagai cadangan
touch laporan.txt
cp laporan.txt laporan_cadangan.txt
echo "File laporan_cadangan.txt berhasil dibuat."
```

### code snipet 3
Mengganti nama file menggunakan perintah `mv` (*move*).

```bash
#!/bin/bash
# Mengganti nama file lama menjadi nama baru
mv laporan_cadangan.txt arsip_laporan.txt
echo "Nama file telah diubah menjadi arsip_laporan.txt."
```

### code snipet 4
Menampilkan identitas pengguna yang sedang login serta membersihkan layar sebelum menampilkan pesan.

```bash
#!/bin/bash
# Membersihkan layar dan menyapa pengguna aktif
clear
echo "Halo, Anda masuk sebagai pengguna:"
whoami
```

### code snipet 5
Menampilkan tiga baris pertama dari sebuah file teks menggunakan perintah `head` dengan opsi `-n`.

```bash
#!/bin/bash
# Membuat file berisi beberapa baris lalu menampilkan 3 baris pertama
printf "Baris 1\nBaris 2\nBaris 3\nBaris 4\nBaris 5\n" > daftar.txt
head -n 3 daftar.txt
```

## Security and Privacy
Saat mengeksekusi perintah dasar di Bash, pengguna harus selalu berhati-hati terhadap risiko keamanan dan kehilangan data:
- **Risiko Penghapusan Permanen (`rm`):** Perintah `rm` tidak memindahkan file ke *Trash/Recycle Bin*, melainkan langsung menghapusnya secara permanen. Hindari penggunaan `rm -rf` tanpa memeriksa ulang jalur (*path*) direktori.
- **Izin Akses File:** Gunakan perintah `ls -l` secara rutin untuk memastikan file sensitif tidak dapat dibaca atau diubah oleh pengguna lain yang tidak berwenang.
- **Penggunaan Hak Akses `sudo`:** Hanya tambahkan `sudo` di depan perintah jika tugas tersebut benar-benar membutuhkan hak administrator agar terhindar dari kerusakan file sistem.
- **Privasi Riwayat Perintah:** Bash menyimpan daftar perintah yang pernah diketik di file `~/.bash_history`. Jangan pernah menuliskan kata sandi atau token rahasia secara langsung sebagai argumen perintah.

## Technical Summary
Secara teknis, perintah yang dijalankan di Bash terbagi menjadi dua jenis utama: **perintah bawaan (*built-in commands*)** seperti `cd`, `echo`, dan `pwd` yang dieksekusi langsung oleh *shell* tanpa membuat proses baru, serta **perintah eksternal (*external commands*)** seperti `ls`, `cp`, `mkdir`, dan `cat` yang merupakan file program terpisah yang tersimpan di direktori sistem (seperti `/bin` atau `/usr/bin`). Saat Anda mengetikkan perintah eksternal, Bash akan mencarinya melalui variabel lingkungan `$PATH` lalu menjalankannya sebagai proses baru.

## Spesifications
Berikut adalah spesifikasi umum mengenai mekanisme eksekusi perintah di lingkungan Bash:
- **Pemisah Argumen:** Spasi atau tab (*whitespace*).
- **Karakter *Wildcard* (*Globbing*):** Mendukung `*` (cocok dengan karakter apa saja), `?` (satu karakter), dan `[]` (rentang karakter) untuk memproses banyak file sekaligus.
- **Konvensi Opsi:** Tanda hubung tunggal (`-l`) untuk opsi pendek satu huruf (dapat digabung menjadi `-la`), dan tanda hubung ganda (`--all`) untuk opsi panjang.
- **Status Keluar (*Exit Status*):** Setiap perintah mengembalikan kode angka; `0` menandakan perintah berhasil, sedangkan angka selain `0` (1–255) menandakan terjadinya kesalahan.

## Compability
Berikut adalah tabel kompatibilitas perintah dasar Bash di berbagai sistem operasi dan lingkungan:

| Sistem Operasi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux (Ubuntu, Debian, Fedora, dll.)** | Penuh (Bawaan) | Seluruh utilitas GNU Coreutils (`ls`, `cp`, `mv`, `rm`, dll.) tersedia secara native. |
| **macOS** | Didukung (Berbasis BSD) | Sebagian besar perintah dasar sama, namun beberapa opsi lanjutan pada utilitas BSD sedikit berbeda dari versi GNU Linux. |
| **Windows (via WSL)** | Penuh | Menjalankan perintah Bash dan utilitas Linux secara langsung di atas Windows. |
| **Windows (via Git Bash)** | Didukung | Menyediakan perintah dasar Bash yang umum digunakan untuk pengembangan perangkat lunak. |
| **Unix / BSD** | Didukung | Kompatibel dengan perintah standar POSIX seperti `cd`, `ls`, `cp`, `mv`, dan `rm`. |

## Reference
- W3Schools. (n.d.). *Bash Commands*. https://www.w3schools.com/bash/bash_commands.php
