---
date: 2026-12-24T09:00:00+07:00
title: Bash If...Else
group: 3D
sorts: 58
terms: programing
owner: Inesa Aryani
description: description: A guide to conditional branching with if, elif, else, and nested statements in Bash scripting, complete with unique code examples, security notes, and a compatibility table
---

## General
Bagian ini menjelaskan cara menggunakan pernyataan kondisional (conditional statements) dalam skrip Bash untuk mengeksekusi kode berdasarkan kondisi tertentu.

## Attribute
If Statement: Mengeksekusi blok kode jika kondisi bernilai benar; kondisi umumnya berada di dalam [ ... ] dan ditutup dengan fi.

If...Else Statement: Menyediakan blok alternatif (else) saat kondisi utama tidak terpenuhi.

Elif Statement: Memeriksa beberapa kondisi secara berurutan (elif) sebelum jatuh ke else (bila ada).

Nested If Statement: Menempatkan blok if di dalam blok if lain untuk logika yang lebih kompleks; setiap if harus ditutup dengan fi masing-masing.

## Example

Conain of example of code

###  code snipet 1
```Bash
#!/bin/bash
berkas_backup="${1:-snapshot.tar.gz}"
if [ -f "$berkas_backup" ]; then
  echo "Arsip sudah ada: $berkas_backup"
fi
```
###  code snipet 2

```num=8
if [ "$num" -gt 10 ]; then
  echo "Number is greater than 10"
else
  echo "Number is 10 or less"
fi
```
###  code snipet 3

```# If...else statement
num=8
if [ "$num" -gt 10 ]; then
  echo "Number is greater than 10"
else
  echo "Number is 10 or less"
fi
```
###  code snipet 4


```num=5
if [ "$num" -gt 0 ]; then
  if [ "$num" -lt 10 ]; then
    echo "Number is between 1 and 9"
  fi
fi
```
###  code snipet 5

```target="/tmp"
if [ -d "$target" ]; then
  echo "$target adalah direktori"
elif [ -f "$target" ]; then
  echo "$target adalah file reguler"
else
  echo "$target tidak ditemukan"
fi
```
## Security and Privacy
Quoting pada Variabel: Selalu gunakan tanda kutip ganda (seperti "$num") di dalam [ ... ] untuk mencegah word splitting dan error sintaks jika variabel kosong atau mengandung spasi.

Validasi Input: Pastikan nilai yang dibandingkan dengan operator numerik (-gt, -eq, -lt) memang berupa angka agar tidak memicu kegagalan evaluasi atau perilaku tak terduga.

## Technical Summary
Struktur `if` mengevaluasi *exit status* perintah atau ekspresi terakhir di bagian kondisi (`0` = benar, bukan `0` = salah), lalu melompat ke blok `then`, `elif`, atau `else` yang sesuai dan menutupnya dengan `fi`. Konstruksi `[[ ... ]]` mencegah *word splitting* pada ekspansi variabel di Bash.

## Spesifications
- **Bahasa/Shell:** Bash (Bourne-Again SHell)
- **Kata Kunci Kontrol:** `if`, `then`, `elif`, `else`, `fi`
- **Ekspresi Uji:** `[ ... ]` (POSIX), `[[ ... ]]` (Bash)
- **Status Evaluasi:** `0` (benar), non-zero (salah)

## Compability
| Teknologi / Sistem | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux** | Didukung penuh | Sintaks `if`, `elif`, `else`, `fi`, dan `[ ... ]` berjalan standar. |
| **macOS** | Didukung | Kompatibel dengan Bash maupun `zsh` untuk struktur dasar percabangan ini. |
| **Windows (WSL / Git Bash)** | Didukung | Berjalan normal di lingkungan Bash. |
| **POSIX `sh`** | Didukung penuh | Struktur `if...elif...else...fi` dan `[ ... ]` merupakan bagian standar POSIX shell. |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- Free Software Foundation. (2024). Bash reference manual. GNU Project. https://www.gnu.org/software/bash/manual/
- W3Schools. (n.d.). Bash syntax. https://www.w3schools.com/bash/
