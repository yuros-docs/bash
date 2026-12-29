---
date: 2026-12-29T10:32:00+07:00
title: "Perintah cp pada Bash (Copy Files and Directories)"
group: "bash"
sorts: 10
terms: "programing"
owner: Yodit Semdanu Wibisono Khalif
description: "A complete guide to using the cp command in Bash to copy files and directories, use the overwrite security option, and preserve file attributes ."
---

## General
Perintah `cp` (singkatan dari *copy*) adalah perintah dasar pada Bash dan sistem operasi berbasis Unix/Linux yang digunakan untuk menyalin file maupun direktori dari satu lokasi ke lokasi lainnya. Perintah ini dapat dipakai untuk membuat salinan cadangan (*backup*) dari sebuah file di folder yang sama dengan nama berbeda, maupun menyalin beberapa file sekaligus ke dalam direktori lain.

Secara default, jika perintah `cp` digunakan untuk menyalin file ke nama file tujuan yang sudah ada, file lama tersebut akan langsung ditimpa tanpa peringatan. Untuk mengontrol perilaku ini serta menyalin folder beserta isinya, Anda dapat memanfaatkan berbagai opsi (*flags*) berikut:
- **`-r` atau `-R` (*recursive*):** Wajib digunakan saat menyalin sebuah direktori beserta seluruh subdirektori dan file di dalamnya.
- **`-i` (*interactive*):** Meminta konfirmasi pengguna terlebih dahulu sebelum menimpa file tujuan yang sudah ada.
- **`-v` (*verbose*):** Menampilkan detail proses penyalinan di layar terminal agar pengguna tahu file apa saja yang sedang disalin.
- **`-u` (*update*):** Hanya menyalin file jika file sumber lebih baru daripada file tujuan, atau jika file tujuan belum ada.
- **`-p` (*preserve*):** Mempertahankan atribut asli file seperti izin akses (*permissions*), kepemilikan, dan waktu modifikasi (*timestamps*).

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi perintah `cp`:
- **Topik:** Perintah Dasar `cp` (*Copy Files and Directories*)
- **Kategori:** Manajemen File, *Backup*, dan Manipulasi Direktori
- **Sintaks Dasar:** `cp [opsi]... <sumber> <tujuan>`
- **Jenis Perintah:** Perintah Eksternal (*External Command*, umumnya terletak di `/bin/cp`)
- **Pemilik Dokumen:** Yodit Semdanu Wibisono Khalif
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 10:32:00 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk mempraktikkan berbagai variasi penggunaan perintah `cp`:

### code snipet 1
Menyalin satu file ke file baru di direktori yang sama sebagai cadangan.

```bash
#!/bin/bash
# Membuat file asli lalu menyalinnya menjadi file cadangan
echo "Data penting" > data.txt
cp data.txt data_backup.txt

echo "File data_backup.txt berhasil dibuat."
```

### code snipet 2
Menyalin sebuah file ke dalam direktori lain dengan menampilkan detail proses (`-v`).

```bash
#!/bin/bash
# Membuat folder tujuan dan menyalin file ke dalamnya
mkdir -p folder_tujuan
cp -v data.txt folder_tujuan/
```

### code snipet 3
Menyalin seluruh isi direktori beserta subdirektorinya menggunakan opsi rekursif (`-r`).

```bash
#!/bin/bash
# Menyalin folder_tujuan menjadi folder_cadangan
cp -r folder_tujuan folder_cadangan

echo "Direktori beserta isinya berhasil disalin."
```

### code snipet 4
Menyalin file dengan opsi interaktif (`-i`) agar meminta konfirmasi sebelum menimpa file yang sudah ada.

```bash
#!/bin/bash
# Meminta izin pengguna sebelum menimpa file tujuan
cp -i data.txt data_backup.txt
```

### code snipet 5
Menyalin file sekaligus mempertahankan atribut asli seperti waktu modifikasi dan izin akses menggunakan opsi `-p`.

```bash
#!/bin/bash
# Menyalin file dengan mempertahankan metadata aslinya
cp -p data.txt data_arsip.txt

echo "File berhasil disalin beserta atribut aslinya."
```

## Security and Privacy
Saat menggunakan perintah `cp`, penting untuk memperhatikan beberapa aspek keamanan dan pengelolaan data berikut:
- **Risiko Penimpaan Data Tanpa Sengaja:** Perintah `cp` secara default langsung menimpa file tujuan jika namanya sama. Gunakan opsi `-i` (*interactive*) atau `-n` (*no-clobber*) saat bekerja dengan file penting untuk mencegah kehilangan data.
- **Izin Akses File Salinan:** Tanpa opsi `-p`, file hasil salinan akan mengikuti aturan *umask* pengguna saat ini dan kepemilikannya berubah menjadi pengguna yang menjalankan `cp`. Berhati-hatilah saat menyalin file konfigurasi atau skrip sensitif agar izin aksesnya tidak menjadi terlalu terbuka.
- **Penggunaan Hak Akses `sudo`:** Hindari menyalin file ke direktori sistem (seperti `/etc` atau `/usr/bin`) menggunakan `sudo` kecuali Anda benar-benar yakin dengan asal dan isi file sumbernya.

## Technical Summary
Secara teknis, `cp` adalah program eksternal yang termasuk dalam paket utilitas GNU Coreutils di sistem operasi Linux (biasanya tersimpan di `/bin/cp`). Saat dijalankan, `cp` akan membuka file sumber untuk dibaca, membuat atau membuka file tujuan untuk ditulis, lalu menyalin blok data secara bertahap melalui *buffer* memori sistem. Apabila argumen tujuan berupa sebuah direktori, `cp` akan otomatis membuat file baru di dalam direktori tersebut dengan menggunakan nama yang sama seperti file sumbernya.

## Spesifications
Berikut adalah spesifikasi teknis dan perilaku umum pada perintah `cp`:
- **Penanganan Banyak Sumber:** Mendukung penyalinan beberapa file sekaligus dalam satu perintah dengan syarat argumen terakhir harus berupa direktori (contoh: `cp file1.txt file2.txt folder_tujuan/`).
- **Opsi Umum Tambahan:**
  - `-a` (*archive*): Sama seperti `-dR --preserve=all`, sangat ideal untuk membuat *backup* lengkap.
  - `-n` (*no-clobber*): Tidak akan menimpa file yang sudah ada di lokasi tujuan.
  - `-f` (*force*): Memaksa penyalinan dengan menghapus file tujuan jika tidak bisa dibuka untuk ditulis.
- **Status Keluar (*Exit Status*):** Mengembalikan nilai `0` jika seluruh proses penyalinan berhasil, dan nilai selain `0` jika terjadi kesalahan (seperti file sumber tidak ditemukan atau izin akses ditolak).

## Compability
Berikut adalah tabel kompatibilitas perintah `cp` pada berbagai sistem operasi dan lingkungan:

| Sistem Operasi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux (Ubuntu, Debian, Fedora, dll.)** | Penuh (Bawaan) | Menggunakan implementasi GNU Coreutils dengan dukungan penuh opsi pendek dan panjang (`--recursive`, `--interactive`). |
| **macOS** | Didukung (Berbasis BSD) | Opsi dasar seperti `-r`, `-i`, `-v`, `-p` berfungsi identik, namun beberapa opsi panjang ala GNU tidak tersedia. |
| **Windows (via WSL)** | Penuh | Berjalan secara native menggunakan utilitas Linux di dalam lingkungan WSL. |
| **Windows (via Git Bash)** | Penuh | Menyediakan versi `cp` dari lingkungan MSYS2/GNU yang sangat mirip dengan Linux. |
| **Unix / BSD Lainnya** | Penuh | Mematuhi standar POSIX dasar untuk perintah `cp`. |

## Reference
- W3Schools. (n.d.). *Bash cp Command*. https://www.w3schools.com/bash/bash_cp.php
