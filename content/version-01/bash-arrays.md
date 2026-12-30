---
date: 2026-12-28 19:33:00 +0700
title: "Bash Arrays"
group: Bash
sorts: 3
terms: programing
owner: Cahya Amanda
description: "Menyimpan banyak nilai dalam satu variabel"
---

## General

Array menyimpan beberapa nilai dalam satu variabel. Indeksnya dimulai dari 0.

## Attribute

| Atribut | Keterangan |
|---|---|
| `${a[0]}` | Elemen pertama |
| `${a[@]}` | Semua elemen |
| `${#a[@]}` | Jumlah elemen |
| `+=( )` | Menambah elemen |
| `unset` | Menghapus elemen |

## Example

### Code Snippet 1: Membuat dan mengakses array

```bash
buah=("apel" "pisang" "ceri")
echo "${buah[0]}"
```

Output:

```text
apel
```

### Code Snippet 2: Mengubah elemen

```bash
buah=("apel" "pisang" "ceri")
buah[1]="mangga"
echo "${buah[@]}"
```

Output:

```text
apel mangga ceri
```

### Code Snippet 3: Menambah dan menghitung

```bash
buah=("apel" "pisang")
buah+=("jeruk")
echo "Jumlah: ${#buah[@]}"
```

Output:

```text
Jumlah: 3
```

### Code Snippet 4: Perulangan array

```bash
buah=("apel" "pisang" "ceri")
for item in "${buah[@]}"; do
  echo "Saya suka $item"
done
```

Output:

```text
Saya suka apel
Saya suka pisang
Saya suka ceri
```

### Code Snippet 5: Menghapus elemen

```bash
buah=("apel" "pisang" "ceri")
unset 'buah[1]'
echo "${buah[@]}"
```

Output:

```text
apel ceri
```

## Security and Privacy

Apit array dengan tanda kutip (`"${a[@]}"`) agar nilai yang mengandung spasi tidak terpecah.

## Technical Summary

Bash mendukung array satu dimensi: array berindeks dan array asosiatif (`declare -A`).

## Spesifications

Indeks mulai dari 0. Array asosiatif membutuhkan Bash 4 atau lebih baru.

## Compability

| Teknologi | Didukung | Catatan |
|---|---|---|
| Linux | Ya | Bash umumnya sudah terpasang |
| macOS | Sebagian | Shell bawaannya zsh; jalankan dengan bash (bawaan versi 3.2) |
| Windows | Ya | Lewat WSL atau Git Bash |

## Reference

- W3Schools. (n.d.). *Bash Arrays*. https://www.w3schools.com/bash/bash_arrays.php
