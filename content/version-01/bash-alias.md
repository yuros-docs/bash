---
date: 2026-12-28T22:01:00+07:00
title: Bash Alias
group: Bash
sorts: 6
terms: Programing
owner: Nur Fitriana Agustin
description: Panduan membuat, melihat, menghapus, dan menyimpan alias permanen di Bash.
---

## General

Fitur `alias` di Bash memungkinkan kita membuat pintasan (*shortcut*) untuk perintah yang panjang atau sering dipakai. Dengan begitu, perintah yang kompleks bisa dijalankan cukup menggunakan kata kunci singkat.

Sintaks dasarnya adalah `alias name='command'`, di mana `name` merupakan nama pintasan yang diinginkan dan `command` adalah perintah lengkap yang akan dijalankan.

## Attribute

Beberapa perintah dan berkas yang digunakan dalam mengelola alias:

* `alias name='command'`: Membuat alias baru untuk perintah tertentu.
* `alias`: Menampilkan daftar seluruh alias yang sedang aktif jika dijalankan tanpa argumen.
* `unalias name`: Menghapus alias yang sudah dibuat.
* `~/.bashrc` atau `~/.bash_profile`: Berkas konfigurasi tempat menyimpan alias agar bersifat permanen.
* `source ~/.bashrc`: Menerapkan perubahan yang baru ditambahkan pada berkas `~/.bashrc` ke sesi terminal aktif.

## Example

### code snipet 1
Membuat alias `ll` untuk menampilkan daftar seluruh file dalam format panjang (*long format*):
```bash
[user@localhost] $ alias ll='ls -la'
```

### code snipet 2
Membuat alias `gs` sebagai pintasan untuk `git status`:
```bash
[user@localhost] $ alias gs='git status'
```

### code snipet 3
Melihat daftar semua alias yang sedang aktif:
```bash
[user@localhost] $ alias
alias gs='git status'
alias ll='ls -la'
```

### code snipet 4
Menghapus alias `gs`:
```bash
[user@localhost] $ unalias gs
```

### code snipet 5
Membuat alias permanen dengan mengedit `~/.bashrc`, menambahkan baris alias, lalu memuat ulang konfigurasi:
```bash
[user@localhost] $ nano ~/.bashrc
```
Tambahkan baris berikut di dalam file:
```bash
alias ll='ls -la'
```
Simpan file, lalu terapkan perubahannya:
```bash
[user@localhost] $ source ~/.bashrc
```

## Security and Privacy

Saat membuat alias, hindari menamai alias sama dengan perintah penting bawaan sistem apabila dapat mengubah perilaku dasarnya secara tidak sengaja (misalnya mengganti fungsi `rm` tanpa disadari). Jika ingin menambahkan alias permanen ke dalam `~/.bashrc` atau `~/.bash_profile`, pastikan hanya menambahkan perintah yang sudah dipahami fungsinya karena berkas tersebut akan dimuat otomatis setiap kali sesi terminal dibuka.

## Technical Summary

Secara teknis, `alias` adalah fitur bawaan (*built-in*) shell Bash yang mengganti sebuah kata kunci di awal perintah dengan teks perintah lengkap sebelum dieksekusi oleh shell. Alias yang dibuat langsung di terminal hanya berlaku sementara selama sesi tersebut aktif. Untuk membuatnya permanen, definisi alias perlu ditulis ke berkas inisialisasi shell seperti `~/.bashrc` atau `~/.bash_profile`, lalu dimuat ulang menggunakan `source`.

## Spesifications

* **Nama Perintah:** `alias` dan `unalias`
* **Sintaks Dasar:** `alias name='command'` / `unalias name`
* **Kategori:** Konfigurasi & Pintasan Terminal (*Bash Commands*)
* **Berkas Konfigurasi Permanen:** `~/.bashrc` atau `~/.bash_profile`
* **Output:** Kosong saat membuat/menghapus alias; menampilkan daftar alias aktif jika perintah `alias` dijalankan tanpa argumen.

## Compability

| Lingkungan / OS | Status | Catatan |
| :--- | :--- | :--- |
| Linux (GNU Bash) | Didukung | Fitur bawaan di semua distribusi Linux. |
| macOS (Terminal) | Didukung | Mendukung `alias` dan `unalias` pada Bash maupun Zsh. |
| Windows (Git Bash / WSL) | Didukung | Berjalan normal di lingkungan emulasi Unix/Linux. |
| Windows (PowerShell / CMD) | Berbeda | PowerShell memiliki mekanisme alias sendiri (`Set-Alias`), bukan sintaks Bash. |

## Reference

* W3Schools. (n.d.). *Bash alias*. https://www.w3schools.com/bash/
