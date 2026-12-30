---
date: 2026-12-29T17:23:00+07:00
title: Bash Case
group: bash
sorts: 58
terms: programing
owner: Inesa Aryani
description: A guide to multi-pattern case...esac branching in Bash scripting, complete with unique code examples, security notes, and a compatibility table.
---
## General
Pernyataan case memeriksa satu nilai terhadap beberapa pola (pattern), lalu menjalankan kode untuk pola pertama yang cocok. Ini merupakan cara yang lebih rapi untuk menulis rangkaian panjang pernyataan if...elif...else.

## Attribute
Sintaks Dasar: Setiap pola diakhiri tanda kurung tutup ), setiap blok perintah diakhiri ;;, dan keseluruhan pernyataan ditutup dengan esac (kebalikan ejaan dari case).

Pola Default (*)): Mencocokkan nilai apa pun yang tersisa sehingga berfungsi seperti else saat tidak ada pola sebelumnya yang cocok.

Multi-Pola (|): Memisahkan beberapa pola dengan karakter | untuk menjalankan blok kode yang sama bagi salah satu pola yang cocok.

Wildcard Patterns: Mendukung pencocokan pola menggunakan * (karakter apa pun), ? (satu karakter), dan [...] (salah satu karakter di dalam daftar).

Penulisan Satu Baris: Blok kode yang singkat dapat ditulis dalam satu baris dengan tetap mengakhirinya menggunakan ;;.

## Example

Conain of example of code

###  code snipet 1
```#!/bin/bash
fruit=$1
case $fruit in
  apple)
    echo "Apples are red or green."
    ;;
  banana)
    echo "Bananas are yellow."
    ;;
  *)
    echo "I don't know that fruit."
    ;;
esac
```

###  code snipet 2
```#!/bin/bash
case $1 in
  Mon|Tue|Wed|Thu|Fri)
    echo "Weekday"
    ;;
  Sat|Sun)
    echo "Weekend"
    ;;
  *)
    echo "Not a day"
    ;;
esac
```

###  code snipet 3
```#!/bin/bash
case $1 in
  *.jpg|*.png)
    echo "Image file"
    ;;
  *.txt)
    echo "Text file"
    ;;
  *)
    echo "Other file"
    ;;
esac
```

###  code snipet 4
```#!/bin/bash
case $1 in
  [Yy]|[Yy]es)
    echo "You said yes"
    ;;
  [Nn]|[Nn]o)
    echo "You said no"
    ;;
esac
```

###  code snipet 5
#!/bin/bash
choice=$1
case $choice in
  1) echo "Starting..." ;;
  2) echo "Stopping..." ;;
  3) echo "Restarting..." ;;
  *) echo "Choose 1, 2 or 3" ;;
esac

## Security and Privacy

Quoting pada Variabel: Biasakan menggunakan tanda kutip ganda seperti case "$1" in untuk konsistensi dan menghindari masalah pembacaan argumen kosong atau berspasi.

Penanganan Input Tak Terduga: Selalu sertakan pola default *) untuk menangani input pengguna yang tidak valid atau berada di luar daftar pilihan yang diizinkan.

## Technical Summary

Pernyataan `case` mencocokkan hasil ekspansi satu kata terhadap daftar pola *pathname expansion* (*glob*) secara berurutan dari atas ke bawah. Pada penggunaan standar POSIX, eksekusi berhenti pada pola pertama yang cocok ketika bertemu `;;`.


## Spesifications

- **Bahasa/Shell:** Bash (Bourne-Again SHell)
- **Kata Kunci Kontrol:** `case`, `in`, `esac`
- **Operator Pola:** `|`, `*`, `?`, `[...]`
- **Terminator:** `;;` (standar), `;&` dan `;;&` (ekstensi Bash 4+)

## Compability

| Teknologi / Sistem | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux** | Didukung penuh | Sintaks `case ... in ... esac` dan *wildcard* dasar berjalan standar. |
| **macOS** | Didukung | Kompatibel dengan Bash maupun `zsh`. |
| **Windows (WSL / Git Bash)** | Didukung | Berjalan normal di lingkungan Bash. |
| **POSIX `sh`** | Didukung penuh | Pernyataan `case` dengan `|`, `;;`, `*`, `?`, dan `[...]` merupakan bagian standar POSIX shell. |


## Reference

list of reference for documentation compilation, Use APA Style of citation
- Free Software Foundation. (2024). Bash reference manual. GNU Project. https://www.gnu.org/software/bash/manual/
- W3Schools. (n.d.). Bash syntax. https://www.w3schools.com/bash/
