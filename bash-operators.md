---
date: 2026-12-29T17:27:00+07:00
title: Bash Operators
group: bash
sorts: 57
terms: "programing"
owner: Inesa Aryani
description: A guide to Bash operators covering arithmetic, numeric and string comparisons, file tests, and logical operators with unique code examples.
---


## General
Bagian ini memberikan gambaran umum mengenai operator yang digunakan dalam skrip Bash, mencakup operator perbandingan, string, aritmetika, logika, dan pengujian file.
Operator di Bash digunakan untuk melakukan perhitungan numerik, membandingkan string atau angka, memeriksa atribut berkas/direktori, serta menggabungkan kondisi logika di dalam skrip.

## Attribute
Comparison Operators: Membandingkan nilai numerik (-eq, -ne, -lt, -le, -gt, -ge).

String Comparison Operators: Membandingkan teks atau urutan alfabet ASCII (=, !=, <, >).

Arithmetic Operators: Melakukan operasi matematika (+, -, *, /, %, **) di dalam ekspansi $((...)).

Logical Operators: Menggabungkan atau membalikkan kondisi logika (&&, ||, !).

File Test Operators: Memeriksa status file atau direktori (-e, -d, -f, -s).

## Example

###  code snipet 1
```#!/bin/bash
total_tugas=47
ukuran_batch=10
sisa_tugas=$((total_tugas % ukuran_batch))
echo "Batch penuh: $((total_tugas / ukuran_batch)) | Sisa: $sisa_tugas"
```

###  code snipet 2

```#!/bin/bash
penggunaan_ram=${1:-78}
if [ "$penggunaan_ram" -ge 85 ]; then
  echo "Peringatan: RAM kritis ($penggunaan_ram%)"
elif [ "$penggunaan_ram" -ge 70 ]; then
  echo "Catatan: RAM mulai tinggi ($penggunaan_ram%)"
fi
```
###  code snipet 3
```code snipet 3
Perbandingan string (!=, -z) untuk memastikan profil lingkungan valid:

#!/bin/bash
profil="${1:-}"
[ -z "$profil" ] && profil="dev"
[ "$profil" != "prod" ] && echo "Mode non-produksi aktif: $profil"
echo "Profil terverifikasi: $profil"
```
###  code snipet 4
```Operator uji berkas (-d, -f, -r) sebelum membaca konfigurasi:

Bash
#!/bin/bash
dir_cfg="./config"
berkas_cfg="$dir_cfg/app.env"
[ -d "$dir_cfg" ] && [ -f "$berkas_cfg" ] && [ -r "$berkas_cfg" ] && echo "Siap dimuat: $berkas_cfg"
echo "Pemeriksaan atribut selesai."
```
###  code snipet 5

```Bash
#!/bin/bash
mode_aman=0
[ ! "$mode_aman" -eq 0 ] && echo "Mode aman aktif" || echo "Mode standar aktif"
command -v bash >/dev/null 2>&1 && echo "Interpreter Bash tersedia."
echo "Validasi logika tuntas."
```
## Security and Privacy

Quoting pada Variabel: Selalu bungkus variabel dengan tanda kutip ganda (misalnya "$a", "$file") saat memakai operator [ ... ] agar string kosong atau spasi tidak memecah sintaks dan memicu error atau perilaku tak terduga.

Pengecekan Path File: Verifikasi keberadaan dan jenis file (-e, -f, -d) sebelum membaca, menulis, atau menghapus agar tidak salah memproses symlink atau direktori.


## Technical Summary
Evaluasi aritmetika di Bash menggunakan aritmetika *integer* bawaan (tanpa koma desimal), sedangkan ekspresi uji `[ ... ]` mengembalikan *exit status* `0` (benar) atau `1` (salah). Rangkaian `&&` dan `||` menerapkan *short-circuit evaluation* sehingga operan kanan hanya dijalankan bila diperlukan oleh hasil operan kiri.

## Spesifications
- **Bahasa/Shell:** Bash (Bourne-Again SHell)
- **Aritmetika:** `$((...))`, `((...))` (`+`, `-`, `*`, `/`, `%`)
- **Relasional Angka:** `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge`
- **String & Berkas:** `=`, `!=`, `-z`, `-n`, `-e`, `-f`, `-d`, `-r`, `-w`, `-x`
- **Logika:** `&&`, `||`, `!`

## Compability

| Teknologi / Sistem | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux** | Didukung penuh | Semua operator aritmetika, uji berkas, perbandingan, dan logika berjalan standar. |
| **macOS** | Didukung | Kompatibel dengan Bash maupun `zsh` untuk ekspresi uji dasar dan aritmetika. |
| **Windows (WSL / Git Bash)** | Didukung | Berjalan normal di lingkungan Bash. |
| **POSIX `sh`** | Didukung penuh | Operator pada `[ ... ]`, `$((...))`, `&&`, `||`, dan `!` merupakan bagian standar POSIX shell. |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- Free Software Foundation. (2024). Bash reference manual. GNU Project. https://www.gnu.org/software/bash/manual/
- W3Schools. (n.d.). Bash syntax. https://www.w3schools.com/bash/
