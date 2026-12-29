---
date: 2026-12-29T10:24:00+07:00
title: "Perintah cat pada Bash (Concatenate and Display Files)"
group: "bash"
sorts: 9
terms: "programing"
owner: Yodit Semdanu Wibisono Khalif
description: "A complete guide on using the cat command in Bash to read file contents, merge multiple files, create new text files, and display line numbers. ."
---

## General
Perintah `cat` (singkatan dari *concatenate*) adalah salah satu utilitas paling populer dan serbaguna dalam Bash serta sistem operasi berbasis Unix/Linux. Meskipun nama aslinya merujuk pada fungsi untuk menggabungkan beberapa file, dalam penggunaan sehari-hari `cat` paling sering dimanfaatkan untuk membaca dan menampilkan seluruh isi file teks langsung ke layar terminal (*standard output*).

Selain menampilkan isi file, `cat` juga dapat digunakan untuk membuat file teks baru, menyalin isi suatu file ke file lain, serta menambahkan baris teks ke akhir file yang sudah ada dengan bantuan operator pengalihan (*redirection* seperti `>` dan `>>`).

Beberapa opsi (*flags*) yang sering digunakan bersama perintah `cat` antara lain:
- **`-n` (*number*):** Menampilkan nomor urut pada setiap baris teks (termasuk baris kosong).
- **`-b` (*number-nonblank*):** Menampilkan nomor urut hanya pada baris yang memiliki isi (mengabaikan baris kosong).
- **`-s` (*squeeze-blank*):** Memadatkan beberapa baris kosong yang berurutan menjadi satu baris kosong saja agar output lebih ringkas.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi perintah `cat`:
- **Topik:** Perintah Dasar `cat` (*Concatenate Files and Print on the Standard Output*)
- **Kategori:** Inspeksi File, Penggabungan Teks, dan Manipulasi *Standard Output*
- **Sintaks Dasar:** `cat [opsi]... [file]...`
- **Jenis Perintah:** Perintah Eksternal (*External Command*, umumnya terletak di `/bin/cat`)
- **Pemilik Dokumen:** Yodit Semdanu Wibisono Khalif
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 10:24:00 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk mempraktikkan berbagai variasi penggunaan perintah `cat`:

### code snipet 1
Menampilkan seluruh isi dari sebuah file teks sederhana ke layar terminal.

```bash
#!/bin/bash
# Membuat file contoh lalu menampilkan isinya dengan cat
echo "Halo, ini adalah isi dari file catatan.txt" > catatan.txt
cat catatan.txt
```

### code snipet 2
Menampilkan isi file beserta nomor urut di setiap barisnya menggunakan opsi `-n`.

```bash
#!/bin/bash
# Menampilkan teks dengan nomor baris
printf "Apel\nJeruk\nMangga\n" > buah.txt
cat -n buah.txt
```

### code snipet 3
Menggabungkan isi dari dua file berbeda menjadi satu file baru.

```bash
#!/bin/bash
# Membuat dua file terpisah lalu menggabungkannya ke dalam gabungan.txt
echo "Isi bagian pertama." > bagian1.txt
echo "Isi bagian kedua." > bagian2.txt

cat bagian1.txt bagian2.txt > gabungan.txt
cat gabungan.txt
```

### code snipet 4
Membuat file multi-baris secara langsung menggunakan *Here Document* (`<< EOF`).

```bash
#!/bin/bash
# Menuliskan beberapa baris teks ke dalam file profil.txt
cat << EOF > profil.txt
Nama: Yodit
Bahasa: Bash Scripting
Status: Sedang Belajar
EOF

cat profil.txt
```

### code snipet 5
Menambahkan isi satu file ke bagian akhir file lainnya menggunakan operator `>>`.

```bash
#!/bin/bash
# Menambahkan baris baru dari file tambahan ke file utama
echo "Ini baris tambahan di paling bawah." > tambahan.txt
cat tambahan.txt >> profil.txt

cat profil.txt
```

## Security and Privacy
Saat menggunakan perintah `cat` di lingkungan Bash, penting untuk memperhatikan beberapa aspek keamanan dan privasi berikut:
- **Risiko Membuka File Sensitif:** Hindari menjalankan `cat` pada file yang berisi kredensial rahasia (seperti file `.env`, *private key*, atau file konfigurasi basis data) di layar yang dibagikan atau di dalam log CI/CD, karena seluruh isinya akan langsung tercetak secara terbuka.
- **Berhati-hati dengan Operator Penimpaan (`>`):** Penggunaan `cat file1 > file2` akan langsung menghapus dan menimpa seluruh isi `file2` jika file tersebut sudah ada. Pastikan nama file tujuan sudah benar agar tidak kehilangan data penting.
- **Waspadai File Biner:** Jangan menggunakan `cat` pada file biner berukuran besar (seperti gambar, video, atau arsip `.zip`). Menampilkan karakter kontrol biner ke terminal dapat merusak tampilan *prompt* terminal Anda. Gunakan `less` atau `file` untuk memeriksa jenis file terlebih dahulu.

## Technical Summary
Secara teknis, `cat` adalah program eksternal yang merupakan bagian dari paket utilitas GNU Coreutils pada sistem operasi Linux (biasanya berada di `/bin/cat`). Cara kerja `cat` sangat sederhana: ia membuka setiap file yang diberikan sebagai argumen secara berurutan, membaca isinya dari awal hingga akhir (*end-of-file*), dan menuliskannya langsung ke *standard output* (`stdout`). Jika tidak ada nama file yang diberikan atau argumennya berupa tanda hubung tunggal (`-`), `cat` akan membaca input dari *standard input* (`stdin`).

## Spesifications
Berikut adalah spesifikasi teknis dan perilaku umum pada perintah `cat`:
- **Aliran Data (*Streams*):** Membaca dari file argumen atau `stdin` (FD `0`), dan menulis ke `stdout` (FD `1`).
- **Opsi Pengformatan Populer:**
  - `-n`: Memberi nomor pada semua baris output.
  - `-b`: Memberi nomor hanya pada baris yang tidak kosong.
  - `-s`: Menekan baris kosong berulang.
  - `-E` (`--show-ends`): Menampilkan simbol `$` di akhir setiap baris.
  - `-T` (`--show-tabs`): Menampilkan karakter tab sebagai `^I`.
- **Status Keluar (*Exit Status*):** Mengembalikan nilai `0` jika seluruh file berhasil dibaca tanpa kesalahan, dan nilai selain `0` jika ada file yang tidak ditemukan atau tidak memiliki izin baca.

## Compability
Berikut adalah tabel kompatibilitas perintah `cat` pada berbagai sistem operasi dan lingkungan:

| Sistem Operasi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux (Ubuntu, Debian, Fedora, dll.)** | Penuh (Bawaan) | Menggunakan implementasi GNU Coreutils dengan dukungan penuh opsi pendek dan panjang (`--number`, `--show-all`). |
| **macOS** | Didukung (Berbasis BSD) | Opsi dasar seperti `-n`, `-b`, `-s` berfungsi identik, namun beberapa opsi panjang ala GNU tidak tersedia. |
| **Windows (via WSL)** | Penuh | Berjalan secara native menggunakan utilitas Linux di dalam lingkungan WSL. |
| **Windows (via Git Bash)** | Penuh | Menyediakan versi `cat` dari lingkungan MSYS2/GNU yang sangat mirip dengan Linux. |
| **Unix / BSD Lainnya** | Penuh | Mematuhi standar POSIX dasar untuk perintah `cat`. |

## Reference
- W3Schools. (n.d.). *Bash cat Command*. https://www.w3schools.com/bash/bash_cat.php
