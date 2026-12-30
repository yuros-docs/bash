---
date: 2026-12-29T21:04:00+07:00
title: Bash Loops
group: bash
sorts: 59
terms: programing
owner: Inesa Aryani
description: A guide to for, while, and until loops, break/continue control, and nested loops in Bash scripting, complete with 5-line code examples and a compatibility table.
---

## General
Bagian ini membahas penggunaan perulangan (loops) dalam skrip Bash, meliputi for loop, while loop, dan until loop.

## Attribute
For Loop: Melakukan iterasi atas daftar item atau rentang nilai; blok perulangan diawali `do` dan diakhiri `done`.

While Loop: Menjalankan blok kode selama kondisi di dalam `[ ... ]` bernilai benar; ditutup dengan done.

Until Loop: Menjalankan blok kode hingga kondisi di dalam `[ ... ]` menjadi benar; ditutup dengan done.

Break dan Continue: Mengontrol alur perulangan — `break` keluar dari loop, sedangkan `continue` melompat ke iterasi berikutnya.

Nested Loops: Menempatkan satu loop di dalam loop lain untuk pola iterasi yang lebih kompleks; setiap loop harus ditutup dengan `done` masing-masing.

## Example

###  code snipet 1

```total=0
for angka in {2..10..2}; do
  echo "Menambahkan angka: $angka"
  total=$((total + angka))
done
echo "Total akhir: $total"
```
###  code snipet 2

```detik=5
while [ "$detik" -gt 0 ]; do
  echo "Proses dimulai dalam $detik detik..."
  ((detik--))
done
echo "Selesai! Proses berjalan."
```
###  code snipet 3

```percobaan=1
maks_percobaan=4
until [ "$percobaan" -gt "$maks_percobaan" ]; do
  echo "Mencoba menghubungkan (percobaan ke-$percobaan)..."
  ((percobaan++))
done
echo "Batas percobaan tercapai."
```
###  code snipet 4

```for nomor in {1..10}; do
  if [ $((nomor % 2)) -ne 0 ]; then
    continue
  fi
  echo "Memproses angka genap: $nomor"
  if [ "$nomor" -eq 6 ]; then
    echo "Batas tercapai, menghentikan loop."
    break
  fi
done
```
###  code snipet 5
```for baris in {1..3}; do
  for kolom in {1..3}; do
    hasil=$((baris * kolom))
    echo "$baris x $kolom = $hasil"
  done
  echo "---"
done
```

## Security and Privacy

Quoting pada Variabel: Gunakan tanda kutip ganda (seperti `"$detik"`, `"$percobaan"`, dan `"$nomor"`) saat evaluasi kondisi agar tidak terjadi word splitting atau error sintaks.

Pencegahan Infinite Loop: Pastikan kondisi pada `while` dan `until` berubah menuju terminasi (serta batasi iterasi bila membaca input eksternal) agar skrip tidak menggantung.

## Technical Summary

Perulangan `for`, `while`, dan `until` mengatur eksekusi berulang berdasarkan urutan nilai atau *exit status* kondisi uji. Ekspresi aritmetika seperti `((detik--))` dan `$((total + angka))` memperbarui nilai secara numerik, sementara `continue` dan `break` memodifikasi alur iterasi secara langsung di dalam blok `do ... done` yang sedang aktif.

## Spesifications

Bahasa/Shell:** Bash (Bourne-Again SHell)
- **Kata Kunci Kontrol:** `for`, `in`, `while`, `until`, `do`, `done`, `break`, `continue`
- **Ekspansi Rentang:** `{awal..akhir}` dan `{awal..akhir..step}` (misalnya `{2..10..2}`)
- **Pembaruan Penghitung:** `((variabel++))`, `((variabel--))`, dan `$((...))`

## Compability
| Teknologi / Sistem | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux** | Didukung penuh | `for`, `while`, `until`, `break`, `continue`, dan `nested loops` berjalan standar. |
| **macOS** | Didukung | Kompatibel dengan Bash maupun `zsh` untuk pola perulangan dasar ini. |
| **Windows (WSL / Git Bash)** | Didukung | Berjalan normal di lingkungan Bash. |
| **POSIX `sh`** | Sebagian kompatibel | `for`, `while`, `until`, `break`, dan `continue` didukung; brace expansion `{2..10..2}` dan `((...))` merupakan ekstensi Bash/non-POSIX. |


## Reference

list of reference for documentation compilation, Use APA Style of citation
- Free Software Foundation. (2024). Bash reference manual. GNU Project. https://www.gnu.org/software/bash/manual/
- W3Schools. (n.d.). Bash syntax. https://www.w3schools.com/bash/
