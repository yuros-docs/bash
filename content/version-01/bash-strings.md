---
date: 2026-12-28 19:33:00 +0700
title: "Bash Strings"
group: Bash
sorts: 4
terms: programing
owner: Cahya Amanda
description: "Mengolah teks di Bash"
---

## General

String adalah kumpulan karakter. Bash bisa menggabungkan, menghitung panjang, memotong, mengganti, dan mengubah huruf besar/kecil.

## Attribute

| Atribut | Keterangan |
|---|---|
| `${#s}` | Panjang string |
| `${s:awal:panjang}` | Mengambil sebagian string |
| `${s/lama/baru}` | Ganti yang pertama |
| `${s//lama/baru}` | Ganti semua |
| `${s^^} / ${s,,}` | Huruf besar / kecil (Bash 4+) |

## Example

### Code Snippet 1: Menggabungkan string

```bash
salam="Halo"
nama="Dunia"
echo "$salam, $nama!"
```

Output:

```text
Halo, Dunia!
```

### Code Snippet 2: Panjang string

```bash
teks="Bash"
echo "${#teks}"
```

Output:

```text
4
```

### Code Snippet 3: Mengambil sebagian string

```bash
teks="Belajar Bash"
echo "${teks:0:7}"
echo "${teks:8}"
```

Output:

```text
Belajar
Bash
```

### Code Snippet 4: Mengganti teks

```bash
teks="Saya suka kucing. kucing itu lucu."
echo "${teks/kucing/kelinci}"
echo "${teks//kucing/kelinci}"
```

Output:

```text
Saya suka kelinci. kucing itu lucu.
Saya suka kelinci. kelinci itu lucu.
```

### Code Snippet 5: Huruf besar dan kecil

```bash
nama="Belajar Bash"
echo "${nama^^}"
echo "${nama,,}"
```

Output:

```text
BELAJAR BASH
belajar bash
```

## Security and Privacy

Selalu apit variabel string dengan tanda kutip agar tidak terjadi pemecahan kata atau ekspansi `*`.

## Technical Summary

Manipulasi string memakai parameter expansion, tanpa program tambahan.

## Spesifications

Posisi karakter dimulai dari 0.

## Compability

| Teknologi | Didukung | Catatan |
|---|---|---|
| Linux | Ya | Bash umumnya sudah terpasang |
| macOS | Sebagian | Shell bawaannya zsh; jalankan dengan bash (bawaan versi 3.2) |
| Windows | Ya | Lewat WSL atau Git Bash |

## Reference

- W3Schools. (n.d.). *Bash Strings*. https://www.w3schools.com/bash/bash_strings.php
