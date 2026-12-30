---
date: 2026-12-24T15:15:00+07:00
title: bash data type
group: bash
sorts: 55
terms: "programing"
owner: Inesa Aryani
description: A guide to data types in Bash scripting, covering strings, integers, indexed arrays, and associative arrays with unique code examples, scoping notes, and a compatibility table.
---


## General
Bagian ini memperkenalkan berbagai tipe data yang digunakan dalam skrip Bash. Secara praktis, Bash memperlakukan nilai skalar sebagai teks, tetapi menyediakan sintaks dan struktur khusus untuk manipulasi string, operasi bilangan bulat (integer), array berindeks, serta associative array.

## Attribute
Strings: Rangkaian karakter untuk menyimpan teks, mendukung penggabungan (concatenation) dan ekstraksi substring.

Numbers: Nilai numerik yang mendukung operasi aritmetika bilangan bulat secara bawaan (penjumlahan, pengurangan, perkalian, dan pembagian).

Arrays (Indexed): Struktur untuk menyimpan banyak nilai dalam satu variabel yang diakses melalui indeks numerik.

Associative Arrays: Struktur pasangan kunci-nilai (key-value) mirip dictionary, dideklarasikan dengan declare -A.

Keterbatasan Tipe Data: Tidak mendukung aritmetika floating-point secara bawaan; memerlukan utilitas eksternal seperti bc atau awk.

## Example

Conain of example of code

###  code snipet 1
```greeting="Hello"
name="Alice"
full_greeting="$greeting, $name!"
echo "$full_greeting"
```

###  code snipet 2
```num1=5
num2=10
sum=$((num1 + num2))
difference=$((num2 - num1))
product=$((num1 * num2))
quotient=$((num2 / num1))
echo "Sum: $sum, Difference: $difference, Product: $product, Quotient: $quotient"
```

###  code snipet 3

```fruits=("apple" "banana" "cherry")
for fruit in "${fruits[@]}"; do
  echo "$fruit"
done
```

###  code snipet 4

```declare -A colors
colors[apple]="red"
colors[banana]="yellow"
colors[grape]="purple"
unset colors[banana]
echo "${colors[apple]}" # red
echo "${colors[grape]}" # purple
```

###  code snipet 5
```num1=5
num2=2
quotient=$(echo "scale=2; $num1 / $num2" | bc)
echo "Quotient: $quotient"
```

## Security and Privacy

Quoting pada Array & String: Selalu gunakan tanda kutip ganda seperti "${fruits[@]}" dan "$full_greeting" untuk mencegah word splitting dan globbing yang bisa memicu perilaku tak terduga.

Input Eksternal ke bc / awk: Hindari menyalurkan input pengguna yang belum divalidasi langsung ke pipeline utilitas eksternal atau evaluasi ekspresi.

Penghapusan Data Sensitif: unset menghapus referensi variabel dari shell, tetapi tidak menjamin penghapusan memori fisik pada tingkat OS.

## Technical Summary
Ekspansi aritmetika $((...)) di Bash hanya mengevaluasi bilangan bulat (integer) dan melakukan pembulatan ke bawah pada pembagian. Indexed array menggunakan indeks berbasis 0, sedangkan associative array mensyaratkan deklarasi eksplisit declare -A sebelum pengisian kunci. Untuk perhitungan desimal presisi, data biasanya dialirkan ke kalkulator eksternal seperti bc atau awk.

## Spesifications

Bahasa/Shell: Bash (Bourne-Again SHell)

Aritmetika Bawaan: Integer (+, -, *, /) melalui $((...))

Deklarasi Associative Array: declare -A nama_array

Iterasi Seluruh Elemen: "${nama_array[@]}"

Penghapusan Elemen/Variabel: unset nama_array[kunci]

Alternatif Floating-Point: bc, awk

##Compability

| Teknologi / Sistem | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux** | Didukung penuh | Variabel string, integer (`declare -i`), *indexed array*, dan *associative array* (`declare -A`, Bash 4+) berjalan standar. |
| **macOS** | Sebagian kompatibel | Bash bawaan macOS umumnya versi 3.2 (tidak mendukung *associative array* `declare -A`); gunakan Bash 4+/5+ via Homebrew untuk dukungan penuh. |
| **Windows (WSL / Git Bash)** | Didukung penuh | Berjalan normal sesuai versi Bash yang terpasang (umumnya Bash 4+ atau 5+). |
| **POSIX `sh`** | Tidak kompatibel penuh | Hanya mendukung variabel string standar; *arrays* terindeks maupun asosiatif merupakan ekstensi Bash/non-POSIX. |


## Reference

list of reference for documentation compilation, Use APA Style of citation
- Free Software Foundation. (2024). Bash reference manual. GNU Project. https://www.gnu.org/software/bash/manual/
- W3Schools. (n.d.). Bash syntax. https://www.w3schools.com/bash/
