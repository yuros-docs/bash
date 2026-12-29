---
date: 2026-12-29T10:08:00+07:00
title: "Perintah pwd pada Bash (Print Working Directory)"
group: "bash"
sorts: 7
terms: "programing"
owner: Yodit Semdanu Wibisono Khalif
description: "A guide on using the pwd command in Bash to accurately display the current working directory location, both logically and physically. ."
---

## General
Perintah `pwd` (singkatan dari *print working directory*) adalah perintah dasar pada Bash dan sistem operasi berbasis Unix/Linux yang berfungsi untuk menampilkan jalur lengkap (*absolute path*) dari direktori kerja tempat Anda berada saat ini.

Saat menavigasi berbagai folder menggunakan terminal—terutama jika *prompt* terminal tidak menampilkan jalur lengkapnya—perintah `pwd` menjadi alat paling cepat untuk memastikan posisi Anda di dalam hierarki sistem file. Perintah ini juga sangat berguna di dalam skrip Bash untuk mencatat lokasi eksekusi atau menentukan jalur file relatif secara otomatis.

Secara umum, `pwd` memiliki dua opsi utama yang sering digunakan:
- **`-L` (*logical*):** Menampilkan jalur logis dari variabel lingkungan `$PWD`, termasuk nama tautan simbolik (*symbolic links*) jika Anda masuk ke folder melalui *symlink* (ini adalah perilaku bawaan).
- **`-P` (*physical*):** Menampilkan jalur fisik asli dari sistem file dengan menyelesaikan (*resolve*) seluruh tautan simbolik yang ada.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi perintah `pwd`:
- **Topik:** Perintah Dasar `pwd` (*Print Working Directory*)
- **Kategori:** Navigasi Direktori dan Informasi Jalur (*Path*)
- **Sintaks Dasar:** `pwd [opsi]`
- **Jenis Perintah:** Tersedia sebagai *Shell Built-in* maupun Perintah Eksternal (`/bin/pwd`)
- **Pemilik Dokumen:** Yodit Semdanu Wibisono Khalif
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 10:08:00 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk mempraktikkan berbagai penggunaan perintah `pwd`:

### code snipet 1
Menampilkan jalur lengkap direktori kerja saat ini secara sederhana.

```bash
#!/bin/bash
# Menampilkan lokasi direktori aktif saat ini
echo "Direktori kerja Anda saat ini adalah:"
pwd
```

### code snipet 2
Menyimpan hasil perintah `pwd` ke dalam sebuah variabel untuk digunakan kembali di dalam skrip.

```bash
#!/bin/bash
# Menyimpan lokasi aktif ke dalam variabel
lokasi_sekarang=$(pwd)

echo "Skrip ini dijalankan dari folder: $lokasi_sekarang"
```

### code snipet 3
Menampilkan jalur fisik asli tanpa tautan simbolik (*symbolic link*) menggunakan opsi `-P`.

```bash
#!/bin/bash
# Membandingkan jalur logis (-L) dan jalur fisik (-P)
echo "Jalur logis : $(pwd -L)"
echo "Jalur fisik : $(pwd -P)"
```

### code snipet 4
Mengecek perubahan lokasi sebelum dan sesudah berpindah direktori.

```bash
#!/bin/bash
# Menampilkan lokasi awal dan lokasi setelah berpindah ke /tmp
echo "Sebelum pindah: $(pwd)"
cd /tmp
echo "Setelah pindah: $(pwd)"
```

### code snipet 5
Mencatat hasil `pwd` beserta waktu eksekusi ke dalam sebuah file log sederhana.

```bash
#!/bin/bash
# Menyimpan lokasi direktori ke dalam file catatan_lokasi.txt
echo "Waktu: $(date) | Lokasi: $(pwd)" >> catatan_lokasi.txt
echo "Lokasi berhasil dicatat ke catatan_lokasi.txt"
```

## Security and Privacy
Meskipun `pwd` hanya bersifat membaca informasi lokasi direktori, tetap ada beberapa hal terkait keamanan dan privasi yang perlu diperhatikan:
- **Verifikasi Sebelum Eksekusi Berbahaya:** Biasakan menjalankan `pwd` sebelum mengeksekusi perintah penghapusan massal (seperti `rm -rf *`) atau modifikasi massal agar Anda yakin tidak sedang berada di direktori sistem atau folder penting lainnya.
- **Privasi Struktur Direktori:** Saat membagikan hasil *output* terminal atau log skrip kepada publik, periksa kembali apakah jalur yang ditampilkan oleh `pwd` membocorkan informasi sensitif (seperti nama pengguna asli atau struktur direktori internal server).
- **Waspadai *Symlink* dalam Skrip:** Dalam skrip yang membutuhkan tingkat keamanan tinggi, gunakan `pwd -P` untuk mendapatkan jalur fisik sebenarnya agar skrip tidak tertipu oleh tautan simbolik (*symlink*) yang mengarah ke lokasi lain.

## Technical Summary
Secara teknis, `pwd` di lingkungan Bash berjalan sebagai **perintah bawaan (*shell built-in*)** yang membaca nilai dari variabel lingkungan `$PWD` atau memanggil *system call* `getcwd()` ke kernel untuk menelusuri struktur *inode* hingga ke direktori akar (`/`). Selain versi *built-in*, sistem operasi Linux juga menyediakan program eksternal mandiri di `/bin/pwd` (bagian dari GNU Coreutils) yang dapat dipanggil secara eksplisit dengan mengetikkan `/bin/pwd`.

## Spesifications
Berikut adalah spesifikasi teknis dan perilaku umum pada perintah `pwd`:
- **Variabel Lingkungan Terkait:** `$PWD` (menyimpan jalur logis direktori kerja saat ini).
- **Opsi Standar POSIX:**
  - `-L`: Menggunakan `$PWD` jika berisi jalur absolut yang valid dan tidak mengandung komponen `.` atau `..`.
  - `-P`: Mengabaikan tautan simbolik (*symlink*) dan menampilkan jalur fisik sesungguhnya.
- **Format Output:** Selalu mencetak jalur absolut yang diawali garis miring `/` dan diakhiri karakter baris baru (*newline*).
- **Status Keluar (*Exit Status*):** Mengembalikan nilai `0` jika berhasil, dan nilai selain `0` jika terjadi kegagalan (misalnya direktori saat ini telah dihapus oleh proses lain atau izin baca pada direktori induk dicabut).

## Compability
Berikut adalah tabel kompatibilitas perintah `pwd` pada berbagai sistem operasi dan lingkungan *shell*:

| Sistem Operasi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux (Ubuntu, Debian, Fedora, dll.)** | Penuh (Bawaan) | Tersedia sebagai *built-in* di Bash dan *binary* eksternal di `/bin/pwd`. |
| **macOS** | Penuh (Bawaan) | Berfungsi identik baik di `zsh` (default macOS) maupun di Bash. |
| **Windows (via WSL)** | Penuh | Menampilkan jalur format Linux di dalam lingkungan WSL. |
| **Windows (via Git Bash)** | Penuh | Menampilkan jalur gaya Unix seperti `/c/Users/...`. |
| **Unix / BSD Lainnya** | Penuh | Mematuhi standar POSIX untuk perintah `pwd`. |

## Reference
- W3Schools. (n.d.). *Bash pwd Command*. https://www.w3schools.com/bash/bash_pwd.php
