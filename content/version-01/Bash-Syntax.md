---
date: 2026-12-29T09:00:00+07:00
title: Bash Syntax
group: bash
sorts: 52
terms: programing
owner: Inesa Aryani
description: Panduan sintaks dasar Bash scripting, mencakup shebang, komentar, pencetakan output, variabel, input pengguna, dan status keluar
---


## General
Bagian ini memperkenalkan struktur dan aturan sintaks dasar dalam penulisan skrip Bash agar dapat dibaca, dieksekusi dengan benar, dan mudah dipelihara.

## Attribute
Shebang (#!/bin/bash): Baris pertama skrip yang memberi tahu sistem operasi interpreter mana yang harus digunakan.

Komentar (#): Digunakan untuk menulis catatan atau dokumentasi di dalam kode yang akan diabaikan saat eksekusi.

Output (echo): Menampilkan teks atau nilai variabel ke layar terminal.

Variabel: Menyimpan nilai tanpa spasi di sekitar tanda =, dan diakses kembali menggunakan awalan $.

Eksekusi & Izin: Skrip biasanya dijalankan setelah diberi izin eksekusi menggunakan chmod +x nama_skrip.sh.


## Example

###  code snipet 1
#!/bin/bash
# Menampilkan pesan awal sistem
pesan="Selamat datang di skrip otomatisasi Bash"
echo "$pesan"

###  code snipet 2
#!/bin/bash
pengguna="Raka"
peran="Admin"
echo "Halo, $pengguna. Anda masuk sebagai $peran."

###  code snipet 3
#!/bin/bash
# Mengambil waktu saat ini dari perintah date
waktu_sekarang=$(date "+%Y-%m-%d %H:%M")
echo "Laporan dibuat pada: $waktu_sekarang" # Output waktu eksekusi

###  code snipet 4
#!/bin/bash
read -r -p "Masukkan nama proyek Anda: " nama_proyek
echo "Menyiapkan struktur untuk proyek: $nama_proyek"

###  code snipet 5
#!/bin/bash
echo "Pengecekan awal selesai."
echo "Status perintah sebelumnya: $?"
exit 0

## Security and Privacy

Quoting pada Variabel: Selalu bungkus variabel dengan tanda kutip ganda (seperti "$pesan" dan "$nama_proyek") untuk mencegah word splitting dan masalah karakter khusus.

Input Aman (read -r): Gunakan opsi -r pada perintah read agar karakter backslash (\) tidak ditafsirkan sebagai karakter escape.

## Technical Summary
Interpreter Bash membaca skrip baris demi baris sesuai urutan eksekusi, mengabaikan baris komentar yang diawali #, dan melakukan ekspansi variabel serta command substitution ($(...)) sebelum menjalankan perintah. Baris shebang memastikan skrip dieksekusi oleh /bin/bash ketika dijalankan langsung sebagai executable.

## Spesifications

- ***Bahasa/Shell***: Bash (Bourne-Again SHell)

- ***Karakter Komentar***: # (single-line comment)

- ***Pemisah Perintah***: Baris baru (\n) atau titik koma (;)

- ***Paradigma Eksekusi***: Sekuensial (top-to-bottom)

## Compability
| Teknologi / Sistem | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux** | Didukung penuh | `#!/bin/bash`, komentar `#`, `echo`, `read`, dan `$(...)` berjalan standar. |
| **macOS** | Didukung | Kompatibel dengan Bash maupun `zsh` untuk sintaks dasar (kecuali beberapa opsi `read`). |
| **Windows (WSL / Git Bash)** | Didukung | Berjalan normal di lingkungan Bash. |
| **POSIX `sh`** | Sebagian kompatibel | Komentar, `echo`, dan `$(...)` standar POSIX; jalur `#!/bin/bash` khusus Bash (gunakan `#!/bin/sh` bila ingin portabel ke POSIX). |

## Reference

- Free Software Foundation. (2024). Bash reference manual. GNU Project. https://www.gnu.org/software/bash/manual/

- W3Schools. (n.d.). Bash syntax. https://www.w3schools.com/bash/

