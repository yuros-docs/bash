---
date: 2026-12-29T15:00:00+07:00
title: Bash Variabels
group: "3D"
sorts: 54
terms: "programing"
owner: Inesa Aryani
description: A guide to declaring, quoting, expanding default values, performing arithmetic, and managing read-only or unset variables in Bash."
---

## General
Variabel di Bash digunakan untuk menyimpan data yang dapat dipakai dan dimanipulasi sepanjang skrip atau sesi baris perintah (command-line session). Variabel Bash bersifat untyped (tidak terikat tipe data tertentu), artinya dapat menampung berbagai jenis data.

## Attribute
Deklarasi Variabel: Dideklarasikan dengan menetapkan nilai ke nama variabel tanpa spasi di sekitar tanda = (variable_name=value).

Akses Nilai Variabel: Menggunakan awalan tanda dolar ($variable_name).

Environment Variables: Variabel khusus yang memengaruhi cara proses berjalan di sistem, misalnya menyimpan lokasi executable (PATH) atau editor bawaan.

Local vs. Global Variables: Variabel lokal hanya berlaku di dalam blok kode tempat ia didefinisikan (seperti di dalam fungsi), sedangkan variabel global dapat diakses dari mana saja di dalam skrip.

Operasi Umum: Mencakup penggabungan string (concatenation) dan perhitungan aritmetika ($((...))).

## Example

Conain of example of code

###  code snipet 1
```#!/bin/bash
nama_aplikasi="portal-arsip"
versi_rilis="2.4.1"
echo "Menjalankan $nama_aplikasi"
echo "Versi aktif: v$versi_rilis"
```

###  code snipet 2
```#!/bin/bash
folder_induk="/var/log/layanan"
nama_berkas="audit harian.log"
jalur_lengkap="$folder_induk/$nama_berkas"
echo "Lokasi log: $jalur_lengkap"
```

###  code snipet 3
```#!/bin/bash
env_aktif="${APP_ENV:-staging}"
host_db="localhost"
port_db=5432
info_koneksi="${env_aktif}://${host_db}:${port_db}"
echo "Target koneksi: $info_koneksi (dibuat $(date '+%Y-%m-%d'))"
```

###  code snipet 4
```#!/bin/bash
kuota_harian=120
terpakai=47
sisa=$((kuota_harian - terpakai))
echo "Terpakai: $terpakai | Sisa kuota: $sisa"
```

###  code snipet 5
```#!/bin/bash
readonly NAMA_MODUL="indexer-ddc"
token_sementara="tmp-9841"
echo "Modul: $NAMA_MODUL (token: $token_sementara)"
unset token_sementara
```

## Security and Privacy
Kredensial & Rahasia: Hindari menyimpan kredensial, kunci API, atau token sensitif secara plaintext di dalam variabel skrip maupun menampilkannya lewat echo.

Modifikasi PATH: Berhati-hatilah saat mengubah atau menambahkan direktori ke PATH agar tidak menyisipkan direktori yang tidak tepercaya (risiko command hijacking).

Isolasi Cakupan: Gunakan kata kunci local di dalam fungsi untuk membatasi umur dan visibilitas data agar tidak bocor ke cakupan global.

## Technical Summary
Bash memperlakukan variabel sebagai string secara internal dan tidak mewajibkan deklarasi tipe saat penugasan. Penulisan nama=nilai tanpa spasi wajib diikuti karena spasi memicu word splitting dan interpretasi perintah. Untuk operasi matematika bilangan bulat, ekspansi $((...)) mengevaluasi ekspresi aritmetika, sementara kata kunci local membatasi variabel ke frame fungsi yang sedang aktif.

## Spesifications
Bahasa/Shell: Bash (Bourne-Again SHell)

Sistem Tipe: Untyped (berbasis teks/string; evaluasi numerik dilakukan saat konteks aritmetika)

Sintaks Penugasan: variable_name=value (tanpa spasi di sekitar =)

Sintaks Akses: $variable_name

Aritmetika Bilangan Bulat: $((ekspresi))

Pembatas Cakupan Fungsi: local

## Compability

| Teknologi / Sistem | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux** | Didukung penuh | Deklarasi variabel, *quoting*, `readonly`, `unset`, dan `${VAR:-default}` berjalan standar. |
| **macOS** | Didukung | Kompatibel dengan Bash maupun `zsh` untuk operasi variabel dasar. |
| **Windows (WSL / Git Bash)** | Didukung | Berjalan normal di lingkungan Bash. |
| **POSIX `sh`** | Didukung penuh | Penugasan variabel, `readonly`, `unset`, `$(...)`, dan `${VAR:-default}` merupakan bagian standar POSIX shell. |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- Free Software Foundation. (2024). Bash reference manual. GNU Project. https://www.gnu.org/software/bash/manual/
- W3Schools. (n.d.). Bash syntax. https://www.w3schools.com/bash/
