---
date: 2026-12-28 19:33:00 +0700
title: "Bash Read Input (read)"
group: Bash
sorts: 1
terms: programing
owner: Cahya Amanda
description: "Read user input with read"
---

## General

Perintah `read` menunggu pengguna mengetik satu baris lalu menekan Enter, kemudian menyimpannya ke dalam variabel. Jika diberi beberapa nama variabel, input dipecah berdasarkan spasi dan variabel terakhir menerima sisanya.

## Attribute

| Atribut | Keterangan |
|---|---|
| `-p` | Menampilkan teks pertanyaan sebelum input |
| `-s` | Menyembunyikan ketikan, misalnya untuk kata sandi |
| `-r` | Backslash dibaca apa adanya |

## Example

### Code Snippet 1: Menanyakan nama

```bash
echo "Siapa nama kamu?"
read -r nama
echo "Halo, $nama!"
```

Contoh input: `Budi`

Output:

```text
Siapa nama kamu?
Halo, Budi!
```

### Code Snippet 2: Pertanyaan di baris yang sama

```bash
# -p menampilkan pertanyaan
read -r -p "Masukkan umur: " umur
echo "Umur kamu $umur tahun."
```

Contoh input: `20`

Output:

```text
Umur kamu 20 tahun.
```

### Code Snippet 3: Membaca beberapa nilai

```bash
read -r -p "Nama depan dan belakang: " depan belakang
echo "Depan: $depan"
echo "Belakang: $belakang"
```

Contoh input: `Siti Aminah`

Output:

```text
Depan: Siti
Belakang: Aminah
```

### Code Snippet 4: Input tersembunyi

```bash
# -s menyembunyikan ketikan
read -r -s -p "Kata sandi: " sandi
echo
echo "Kata sandi kamu ${#sandi} karakter."
```

Contoh input: `rahasia1`

Output:

```text

Kata sandi kamu 8 karakter.
```

### Code Snippet 5: Membaca file baris per baris

```bash
# Buat file contoh
printf "Andi\nDewi\n" > nama.txt
while IFS= read -r baris; do
  echo "Nama: $baris"
done < nama.txt
```

Output:

```text
Nama: Andi
Nama: Dewi
```

## Security and Privacy

Gunakan `read -s` untuk kata sandi, jangan mencetaknya ke layar, dan selalu periksa input sebelum dipakai dalam perintah.

## Technical Summary

`read` adalah perintah bawaan (builtin) Bash. Gunakan `IFS= read -r` saat membaca file agar spasi dan backslash tidak berubah.

## Spesifications

Sumber input: standard input (keyboard, pipe, atau file). Sintaks: `read [opsi] variabel...`

## Compability

| Teknologi | Didukung | Catatan |
|---|---|---|
| Linux | Ya | Bash umumnya sudah terpasang |
| macOS | Sebagian | Shell bawaannya zsh; jalankan dengan bash (bawaan versi 3.2) |
| Windows | Ya | Lewat WSL atau Git Bash |

## Reference

- W3Schools. (n.d.). *Bash read Command - Read User Input*. https://www.w3schools.com/bash/bash_read.php
