---
date: 2026-12-29T10:38:00+07:00
title: "Perintah mv pada Bash (Move or Rename Files)"
group: "bash"
sorts: 11
terms: "programing"
owner: Yodit Semdanu Wibisono Khalif
description: "A complete guide on using the mv command in Bash to move files and directories, rename files, and manage security options to prevent overwriting important data. ."
---

## General
Perintah `mv` (singkatan dari *move*) adalah perintah dasar pada Bash dan sistem operasi berbasis Unix/Linux yang memiliki dua fungsi utama: **memindahkan** file atau direktori dari satu lokasi ke lokasi lain, serta **mengganti nama** (*rename*) file atau direktori tersebut. Tidak seperti perintah `cp` yang membuat salinan baru, perintah `mv` benar-benar memindahkan objek asli ke tujuan barunya.

Secara default, jika tujuan pemindahan atau penggantian nama sudah ditempati oleh file lain dengan nama yang sama, `mv` akan langsung menimpanya tanpa konfirmasi. Untuk mengatur perilaku tersebut, beberapa opsi (*flags*) yang sering digunakan meliputi:
- **`-i` (*interactive*):** Meminta konfirmasi pengguna terlebih dahulu sebelum menimpa file yang sudah ada di lokasi tujuan.
- **`-n` (*no-clobber*):** Mencegah `mv` menimpa file tujuan yang sudah ada.
- **`-v` (*verbose*):** Menampilkan keterangan detail di layar terminal mengenai proses pemindahan atau penggantian nama yang dilakukan.
- **`-u` (*update*):** Hanya memindahkan file jika file sumber lebih baru daripada file tujuan, atau jika file tujuan belum ada.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi perintah `mv`:
- **Topik:** Perintah Dasar `mv` (*Move or Rename Files and Directories*)
- **Kategori:** Manajemen File, Penggantian Nama, dan Organisasi Direktori
- **Sintaks Dasar:** `mv [opsi]... <sumber> <tujuan>`
- **Jenis Perintah:** Perintah Eksternal (*External Command*, umumnya terletak di `/bin/mv`)
- **Pemilik Dokumen:** Yodit Semdanu Wibisono Khalif
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 10:38:00 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk mempraktikkan berbagai variasi penggunaan perintah `mv`:

### code snipet 1
Mengganti nama sebuah file di dalam direktori yang sama.

```bash
#!/bin/bash
# Membuat file awal lalu mengganti namanya
echo "Catatan harian" > draf.txt
mv draf.txt catatan_final.txt

echo "File draf.txt berhasil diubah menjadi catatan_final.txt"
```

### code snipet 2
Memindahkan sebuah file ke dalam direktori lain.

```bash
#!/bin/bash
# Membuat folder arsip dan memindahkan file ke dalamnya
mkdir -p arsip
mv catatan_final.txt arsip/

echo "File telah dipindahkan ke dalam folder arsip/"
```

### code snipet 3
Memindahkan beberapa file sekaligus ke satu direktori tujuan menggunakan opsi verbose (`-v`).

```bash
#!/bin/bash
# Membuat beberapa file dan memindahkannya sekaligus
touch file1.txt file2.txt
mv -v file1.txt file2.txt arsip/
```

### code snipet 4
Mengganti nama sebuah direktori (folder) tanpa perlu menggunakan opsi `-r`.

```bash
#!/bin/bash
# Mengubah nama folder arsip menjadi arsip_2026
mv arsip arsip_2026

echo "Nama folder berhasil diubah menjadi arsip_2026"
```

### code snipet 5
Memindahkan file dengan opsi interaktif (`-i`) agar meminta izin sebelum menimpa file yang sudah ada.

```bash
#!/bin/bash
# Meminta konfirmasi pengguna jika file tujuan sudah ada
touch baru.txt
mv -i baru.txt arsip_2026/catatan_final.txt
```

## Security and Privacy
Saat menggunakan perintah `mv`, penting untuk memperhatikan beberapa hal terkait keamanan dan integritas data:
- **Risiko Kehilangan Data Akibat Penimpaan:** Karena `mv` secara bawaan langsung menimpa file tujuan yang bernama sama tanpa peringatan, biasakan menggunakan opsi `-i` (*interactive*) atau `-n` (*no-clobber*) saat memindahkan atau mengganti nama file penting.
- **Berhati-hati dengan Hak Akses `sudo`:** Memindahkan atau mengganti nama file konfigurasi sistem menggunakan `sudo mv` dapat menyebabkan sistem operasi atau aplikasi gagal berjalan jika lokasi atau namanya tidak sesuai.
- **Integritas Jalur Tujuan:** Pastikan direktori tujuan sudah benar dan ada sebelum memindahkan banyak file sekaligus dengan *wildcard* (misalnya `mv *.txt folder_tujuan/`). Jika nama folder tujuan salah ketik, file bisa berpindah ke lokasi yang tidak diinginkan atau bahkan gagal.

## Technical Summary
Secara teknis, `mv` merupakan program eksternal yang tergabung dalam paket utilitas GNU Coreutils pada sistem operasi Linux (umumnya terletak di `/bin/mv`). Apabila pemindahan atau penggantian nama dilakukan **dalam satu sistem file (*filesystem*/partisi) yang sama**, `mv` hanya memperbarui *metadata* atau *pointer* entri direktori menuju *inode* yang sama melalui *system call* `rename()`, sehingga prosesnya berlangsung instan tanpa peduli seberapa besar ukuran file tersebut. Namun, jika sumber dan tujuan berada di **sistem file/partisi yang berbeda**, `mv` akan menyalin file tersebut ke lokasi tujuan terlebih dahulu lalu menghapus file aslinya setelah penyalinan selesai.

## Spesifications
Berikut adalah spesifikasi teknis dan perilaku umum pada perintah `mv`:
- **Pemindahan Direktori:** Berbeda dengan `cp` dan `rm` yang membutuhkan opsi `-r`, perintah `mv` dapat langsung memindahkan atau mengganti nama direktori beserta seluruh isinya tanpa opsi tambahan.
- **Opsi Umum Tambahan:**
  - `-f` (*force*): Memaksa pemindahan dan menimpa file tujuan tanpa meminta konfirmasi.
  - `-t <direktori>` (*target-directory*): Memungkinkan penentuan direktori tujuan di bagian awal perintah.
  - `-b` (*backup*): Membuat salinan cadangan otomatis dari setiap file tujuan yang akan ditimpa.
- **Status Keluar (*Exit Status*):** Mengembalikan nilai `0` jika seluruh proses berhasil, dan nilai selain `0` jika terjadi kesalahan (seperti file sumber tidak ditemukan atau izin akses ditolak).

## Compability
Berikut adalah tabel kompatibilitas perintah `mv` pada berbagai sistem operasi dan lingkungan:

| Sistem Operasi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux (Ubuntu, Debian, Fedora, dll.)** | Penuh (Bawaan) | Menggunakan implementasi GNU Coreutils dengan dukungan penuh opsi pendek dan panjang (`--interactive`, `--verbose`). |
| **macOS** | Didukung (Berbasis BSD) | Opsi dasar seperti `-i`, `-n`, `-v`, `-f` berfungsi identik, namun beberapa opsi panjang ala GNU tidak tersedia. |
| **Windows (via WSL)** | Penuh | Berjalan secara native menggunakan utilitas Linux di dalam lingkungan WSL. |
| **Windows (via Git Bash)** | Penuh | Menyediakan versi `mv` dari lingkungan MSYS2/GNU yang sangat mirip dengan Linux. |
| **Unix / BSD Lainnya** | Penuh | Mematuhi standar POSIX dasar untuk perintah `mv`. |

## Reference
- W3Schools. (n.d.). *Bash mv Command*. https://www.w3schools.com/bash/bash_mv.php
