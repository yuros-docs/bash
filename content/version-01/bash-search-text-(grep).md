---
date: 2026-12-28 23:35:00 +0700
title: Bash Search Text (grep)
group: Bash
sorts: 10
terms: Programing
owner: Nur Fitriana Agustin
description: Panduan menggunakan perintah grep di Bash untuk mencari pola teks tertentu di dalam file maupun direktori.
---

## General

Perintah `grep` digunakan untuk mencari pola teks tertentu di dalam sebuah file maupun di banyak file sekaligus. Perintah ini sangat membantu ketika kita perlu menemukan baris atau kata spesifik di dalam file berukuran besar.

Sintaks dasarnya cukup ditulis sebagai `grep 'pattern' filename`.

## Attribute

Beberapa opsi yang tersedia pada perintah `grep`:

* `-i`: Melakukan pencarian tanpa membedakan huruf besar atau kecil (*case-insensitive*).
* `-r`: Mencari teks secara rekursif ke seluruh file di dalam direktori beserta subdirektorinya.
* `-v`: Menampilkan baris yang justru **tidak** cocok dengan pola yang dicari (*invert match*).

## Example

### code snipet 1
Mencari kata `'shell'` di dalam file `my_file.txt`:
```bash
[user@localhost] $ grep 'shell' my_file.txt
A shell is a text-based interface that lets you talk to your computer
There are different types of shells. Bash (Bourne Again SHell)
```

### code snipet 2
Mencari teks tanpa membedakan huruf besar dan kecil menggunakan `-i`:
```bash
[user@localhost] $ grep -i 'shell' my_file.txt
Understanding Shells
A shell is a text-based interface that lets you talk to your computer
There are different types of shells. Bash (Bourne Again SHell)
```

### code snipet 3
Mencari teks di seluruh file dalam folder beserta subfolder menggunakan `-r`:
```bash
[user@localhost] $ grep -r 'shell' myfolder
myfolder/.my_secret_file:A shell is a text-based interface that lets you
myfolder/.my_secret_file:Bourne Shell (sh): The original Unix shell,
myfolder/my_file.txt:A shell is a text-based interface that lets you
myfolder/my_file.txt:There are different types of shells. Bash (Bourne
myfolder/backup/copy_of_my_file.txt:A shell is a text-based interface
myfolder/backup/copy_of_my_file.txt:There are different types of shel
```

### code snipet 4
Menampilkan baris yang tidak mengandung kata `'shell'` menggunakan `-v`:
```bash
[user@localhost] $ grep -v 'shell' my_file.txt
Understanding Shells

is popular because it's powerful and easy to use.
```

### code snipet 5
Mencari pola yang lebih kompleks menggunakan *regular expression* (contohnya baris yang diawali dengan huruf):
```bash
[user@localhost] $ grep '^[A-Za-z]' my_file.txt
Understanding Shells
A shell is a text-based interface that lets you talk to your computer
There are different types of shells. Bash (Bourne Again SHell)
is popular because it's powerful and easy to use.
```

## Security and Privacy

Perintah `grep` aman dijalankan karena sifatnya hanya membaca (*read-only*) dan tidak mengubah maupun menghapus isi file. Meski demikian, saat melakukan pencarian rekursif dengan `-r` pada folder bersama atau direktori sistem, hasil pencarian dapat memunculkan isi dari file tersembunyi (seperti `.my_secret_file`) yang mungkin memuat informasi sensitif.

## Technical Summary

Secara teknis, `grep` membaca isi file baris demi baris dan membandingkannya dengan pola teks atau *regular expression* (*regex*) yang diberikan. Setiap baris yang sesuai (atau tidak sesuai jika menggunakan `-v`) akan langsung dicetak ke keluaran standar (`stdout`). Pada mode `-r`, `grep` akan menelusuri pohon direktori secara otomatis sekaligus menampilkan nama *path* file di awal setiap baris hasil pencarian.

## Spesifications

* **Nama Perintah:** `grep`
* **Sintaks Dasar:** `grep [opsi] 'pattern' filename`
* **Kategori:** *Text Processing* (*Bash Commands*)
* **Opsi Utama:** `-i`, `-r`, `-v`
* **Dukungan Pola:** Mendukung pencarian teks biasa maupun *regular expressions* (*regex*).

## Compability

| Lingkungan / OS | Status | Catatan |
| :--- | :--- | :--- |
| Linux (GNU Bash) | Didukung | Perintah bawaan standar di semua distribusi Linux. |
| macOS (Terminal) | Didukung | Mendukung opsi `-i`, `-r`, `-v`, dan *regex*. |
| Windows (Git Bash / WSL) | Didukung | Berjalan normal di lingkungan emulasi Unix/Linux. |
| Windows (PowerShell / CMD) | Berbeda | Tidak tersedia bawaan; alternatifnya adalah `Select-String` di PowerShell atau `findstr` di CMD. |

## Reference

* W3Schools. (n.d.). *Bash grep Command - Search Text Using Patterns*. https://www.w3schools.com/bash/
