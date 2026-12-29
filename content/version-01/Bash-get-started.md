---
date: 2026-12-29T09:22:00+07:00
title: "Memulai dengan Bash (Getting Started)"
group: "bash"
sorts: 3
terms: "programing"
owner: Yodit Semdanu Wibisono Khalif
description: "A practical step-by-step guide to setting up, checking versions, installing, and running your first Bash commands and scripts ."
---

## General
Sebagian besar sistem operasi berbasis Unix dan Linux sudah dilengkapi dengan Bash secara bawaan (*pre-installed*), sehingga pengguna dapat langsung menggunakannya tanpa instalasi tambahan. Untuk memastikan apakah Bash sudah terpasang di perangkat Anda, cukup buka aplikasi terminal dan jalankan perintah pengecekan versi.

Jika ternyata Bash belum tersedia, proses instalasi dapat dilakukan dengan mudah melalui pengelola paket (*package manager*) masing-masing sistem operasi:
- **Ubuntu/Debian:** Gunakan perintah `sudo apt-get install bash`.
- **macOS:** Gunakan Homebrew dengan perintah `brew install bash`.
- **Windows:** Anda dapat memanfaatkan *Windows Subsystem for Linux* (WSL) untuk menjalankan lingkungan Linux secara langsung, atau menginstal aplikasi *Git Bash for Windows*.

Selain mengetikkan perintah secara langsung satu per satu di terminal, Anda juga dapat mengumpulkan daftar perintah ke dalam sebuah file skrip berekstensi `.sh`. Skrip tersebut diawali dengan baris *shebang* (`#!/bin/bash`) dan dapat dieksekusi kapan saja menggunakan perintah `bash nama_file.sh`.

## Attribute
Berikut adalah atribut utama yang berkaitan dengan panduan memulai dan instalasi Bash:
- **Topik:** Persiapan Lingkungan (*Setup*) dan Eksekusi Skrip Pertama
- **Prasyarat:** Akses ke Terminal / *Command Prompt*
- **Ekstensi Skrip:** `.sh`
- **Deklarasi Utama (*Shebang*):** `#!/bin/bash`
- **Metode Eksekusi Dasar:** `bash <nama_file>.sh`
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 09:22:00 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk mempraktikkan cara menjalankan perintah dan skrip dasar:

### code snipet 1
Memeriksa informasi direktori kerja aktif saat ini dan tanggal sistem.

```bash
#!/bin/bash
# Menampilkan lokasi direktori saat ini dan waktu sistem
echo "Anda sedang berada di direktori:"
pwd
echo "Waktu sistem saat ini:"
date
```

### code snipet 2
Membuat sebuah folder baru dan langsung membuat file teks kosong di dalamnya.

```bash
#!/bin/bash
# Membuat folder latihan dan file catatan
mkdir latihan_bash
touch latihan_bash/catatan.txt
echo "Folder dan file berhasil dibuat!"
```

### code snipet 3
Menuliskan teks ke dalam sebuah file dan membaca kembali isinya.

```bash
#!/bin/bash
# Menulis teks ke file lalu menampilkannya
echo "Ini adalah baris pertama skrip saya." > info.txt
cat info.txt
```

### code snipet 4
Melakukan operasi penjumlahan matematika sederhana menggunakan ekspansi aritmetika.

```bash
#!/bin/bash
angka1=12
angka2=8
hasil=$((angka1 + angka2))

echo "Hasil penjumlahan $angka1 + $angka2 adalah $hasil"
```

### code snipet 5
Memeriksa apakah sebuah file sudah ada di direktori saat ini menggunakan kondisi `if`.

```bash
#!/bin/bash
file_target="info.txt"

if [ -f "$file_target" ]; then
    echo "File $file_target ditemukan."
else
    echo "File $file_target tidak ada."
fi
```

## Security and Privacy
Saat mulai belajar menginstal dan menjalankan skrip Bash, penting untuk menerapkan kebiasaan aman berikut:
- **Sumber Instalasi Resmi:** Pastikan Anda selalu menginstal Bash melalui repositori resmi sistem operasi (seperti `apt`, `brew`, atau situs resmi Git/Microsoft) untuk menghindari perangkat lunak berbahaya.
- **Periksa Isi Skrip Sebelum Dijalankan:** Jangan sembarangan menjalankan skrip `.sh` yang diunduh dari internet sebelum membaca dan memahami setiap baris perintah di dalamnya.
- **Berhati-hati dengan `sudo`:** Penggunaan `sudo` memberikan hak akses administrator penuh. Gunakan hanya saat benar-benar diperlukan (misalnya saat proses instalasi paket).
- **Izin Eksekusi Terbatas:** Simpan dan jalankan skrip latihan Anda di direktori pengguna (*home directory*), bukan di direktori sistem utama.

## Technical Summary
Secara teknis, ketika perintah `bash --version` dijalankan, terminal akan memanggil *binary* program Bash dan menampilkan metadata penting seperti nomor versi rilis (misalnya versi 5.2.x), arsitektur sistem (contoh: `x86_64-pc-linux-gnu`), serta informasi lisensi GNU GPLv3+. Saat menjalankan sebuah file skrip menggunakan `bash nama_file.sh`, *interpreter* Bash akan membaca file tersebut dari atas ke bawah secara berurutan, mengabaikan baris komentar yang diawali tanda `#`, lalu menerjemahkan setiap perintah ke dalam instruksi yang dapat dipahami oleh sistem operasi.

## Spesifications
Berikut adalah spesifikasi dasar lingkungan untuk mulai menjalankan Bash:
- **Arsitektur yang Didukung:** x86, x86_64, ARM, ARM64.
- **Format Encoding File Skrip:** Teks biasa (*plain text*) dengan standar UTF-8 dan format baris akhir Unix (`LF`), bukan Windows (`CRLF`).
- **Pengelola Paket Umum:** `apt` (Debian/Ubuntu), `dnf`/`yum` (Fedora/RHEL), `brew` (macOS), `pacman` (Arch Linux).
- **Lisensi:** GNU General Public License versi 3 atau yang lebih baru (GPLv3+).

## Compability
Berikut adalah tabel metode instalasi dan kompatibilitas Bash pada berbagai platform:

| Sistem Operasi | Status Awal | Metode Instalasi / Akses |
| :--- | :--- | :--- |
| **Ubuntu / Debian (Linux)** | Terinstal Bawaan | `sudo apt-get install bash` (jika belum ada) |
| **macOS** | Tersedia (Default: `zsh`) | `brew install bash` (melalui Homebrew) |
| **Windows 10 / 11 (WSL)** | Perlu Aktivasi | Mengaktifkan *Windows Subsystem for Linux* |
| **Windows (Git Bash)** | Perlu Instalasi | Mengunduh dan memasang *Git Bash for Windows* |
| **Unix / BSD Lainnya** | Opsional | Melalui *package manager* masing-masing OS |

## Reference
- W3Schools. (n.d.). *Getting Started with Bash*. https://www.w3schools.com/bash/bash_getstarted.php
