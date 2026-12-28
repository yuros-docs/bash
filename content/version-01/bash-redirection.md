---
date: 2026-12-28 23:01:00 +0700
title: Bash Redirection
group: Bash
sorts: 7
terms: Programing
owner: Nur Fitriana Agustin
description: Panduan mengarahkan input, output, dan pesan error perintah terminal di Bash menggunakan operator redirection.
---

## General

Secara normal, setiap perintah di terminal akan menampilkan keluarannya (*output*) langsung ke layar. Fitur *redirection* di Bash memungkinkan kita mengalihkan keluaran tersebut ke tempat lain, misalnya ke dalam sebuah file. Selain itu, kita juga bisa mengatur agar sebuah perintah membaca masukan (*input*) dari file alih-alih dari ketikan *keyboard*.

## Attribute

Operator yang digunakan dalam *redirection* di Bash:

* `>`: Menulis *output* perintah ke sebuah file (jika file belum ada maka akan dibuat, tetapi jika sudah ada isinya akan ditimpa).
* `>>`: Menambahkan *output* perintah ke bagian akhir file tanpa menghapus isi sebelumnya.
* `<`: Membaca *input* untuk suatu perintah dari dalam file.
* `2>`: Mengarahkan pesan *error* (*stderr*) saja ke dalam sebuah file.
* `&>`: Mengarahkan *output* normal dan pesan *error* secara bersamaan ke satu file yang sama (bentuk lamanya adalah `> file 2>&1`).
* `/dev/null`: File khusus yang berfungsi membuang semua *output* yang diarahkan ke dalamnya, berguna untuk menyembunyikan pesan yang tidak diperlukan.

## Example

### code snipet 1
Menyimpan *output* perintah ke dalam file baru menggunakan `>`:
```bash
[user@localhost] $ echo "Hello World" > greeting.txt
[user@localhost] $ cat greeting.txt
Hello World
```

### code snipet 2
Menambahkan baris baru ke akhir file menggunakan `>>`:
```bash
[user@localhost] $ echo "First line" > log.txt
[user@localhost] $ echo "Second line" >> log.txt
[user@localhost] $ cat log.txt
First line
Second line
```

### code snipet 3
Membaca *input* dari file menggunakan `<` (karena `wc -l` membaca dari *input*, nama file tidak ikut ditampilkan):
```bash
[user@localhost] $ wc -l < names.txt
3
```

### code snipet 4
Mengarahkan pesan *error* saja ke dalam file menggunakan `2>`:
```bash
[user@localhost] $ ls names.txt missing.txt 2> errors.txt
names.txt
[user@localhost] $ cat errors.txt
ls: cannot access 'missing.txt': No such file or directory
```

### code snipet 5
Mengarahkan *output* normal sekaligus pesan *error* ke satu file menggunakan `&>`, atau membuang pesan *error* ke `/dev/null`:
```bash
[user@localhost] $ ls names.txt missing.txt &> all.txt
[user@localhost] $ cat all.txt
ls: cannot access 'missing.txt': No such file or directory
names.txt

[user@localhost] $ ls names.txt missing.txt 2> /dev/null
names.txt
```

## Security and Privacy

Berhati-hatilah saat menggunakan operator `>`. Jika file tujuan sudah ada sebelumnya, operator ini akan langsung menimpa seluruh isi file tersebut tanpa konfirmasi. Apabila hanya ingin menambahkan data baru di bagian akhir file, gunakan `>>`. Selain itu, saat membuang pesan *error* ke `/dev/null`, pastikan hal tersebut tidak menyembunyikan informasi gangguan penting yang sebenarnya perlu diperiksa.

## Technical Summary

Pada sistem berbasis Unix/Linux, setiap perintah memiliki jalur aliran data standar (*streams*), yaitu masukan standar (`stdin` / nomor 0), keluaran normal (`stdout` / nomor 1), dan pesan *error* (`stderr` / nomor 2). Operator `>` dan `>>` mengalihkan `stdout`, `<` mengalihkan `stdin`, sedangkan `2>` mengalihkan `stderr`. Sementara itu, `&>` menggabungkan pengalihan aliran 1 dan 2 ke satu tujuan file yang sama.

## Spesifications

* **Fitur:** *Input/Output Redirection*
* **Sintaks Dasar:** `[command] [operator] [file]`
* **Kategori:** *Pipes and Redirection*
* **Operator Utama:** `>`, `>>`, `<`, `2>`, `&>`, `2>&1`
* **File Khusus:** `/dev/null`

## Compability

| Lingkungan / OS | Status | Catatan |
| :--- | :--- | :--- |
| Linux (GNU Bash) | Didukung | Fitur standar di seluruh distribusi Linux. |
| macOS (Terminal) | Didukung | Mendukung operator *redirection* pada Bash maupun Zsh. |
| Windows (Git Bash / WSL) | Didukung | Berjalan normal di lingkungan emulasi Unix/Linux. |
| Windows (PowerShell / CMD) | Sebagian | Operator dasar seperti `>`, `>>`, dan `2>` tersedia, namun sintaks `&>` dan `/dev/null` berbeda. |

## Reference

* W3Schools. (n.d.). *Bash Redirection*. https://www.w3schools.com/bash/
