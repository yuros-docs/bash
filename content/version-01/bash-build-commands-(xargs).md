---
date: 2026-12-28T23:22:00+07:00
title: Bash Build Commands (xargs)
group: Bash
sorts: 9
terms: Programing
owner: Nur Fitriana Agustin
description: Panduan menggunakan perintah xargs di Bash untuk mengubah input dari pipe menjadi argumen bagi perintah lain.
---

## General

Beberapa perintah di Bash, seperti `rm`, `touch`, dan `echo`, tidak membaca data secara langsung dari *pipe*. Perintah-perintah tersebut membutuhkan argumen yang ditulis di baris perintah (*command line*).

Perintah `xargs` hadir untuk mengatasi hal ini. Cara kerjanya adalah membaca item dari masukan (*input*), lalu memasukkannya sebagai argumen ke perintah berikutnya.

Contoh-contoh di bawah ini menggunakan isi file `names.txt` berikut:
```text
Liam
Emma
Noah
```

## Attribute

Beberapa opsi yang digunakan pada perintah `xargs`:

* `-n 1`: Menjalankan perintah satu kali untuk setiap item input secara terpisah.
* `-I {}`: Menentukan posisi penempatan item di dalam perintah; setiap tanda `{}` akan diganti dengan item yang dibaca.
* `-0`: Memproses nama file yang dipisahkan karakter *null* (dipasangkan dengan `find -print0`) agar aman menangani nama file yang mengandung spasi.
* `-p`: Menampilkan perintah yang akan dijalankan dan meminta konfirmasi pengguna terlebih dahulu (ketik `y` untuk menjalankan).

## Example

### code snipet 1
Meneruskan seluruh baris dari `names.txt` sebagai argumen sekaligus ke perintah `echo` (setara dengan mengetik `echo Hello Liam Emma Noah`):
```bash
[user@localhost] $ cat names.txt | xargs echo Hello
Hello Liam Emma Noah
```

### code snipet 2
Menjalankan perintah satu kali untuk setiap baris menggunakan `-n 1`:
```bash
[user@localhost] $ cat names.txt | xargs -n 1 echo Hello
Hello Liam
Hello Emma
Hello Noah
```

### code snipet 3
Membuat satu file per nama dengan menempatkan item menggunakan `-I {}`:
```bash
[user@localhost] $ cat names.txt | xargs -I {} touch {}.txt
[user@localhost] $ ls Liam.txt Emma.txt Noah.txt
Emma.txt  Liam.txt  Noah.txt
```

### code snipet 4
Menggabungkan `find` dan `xargs` untuk menghitung baris di semua file `.sh`, serta menangani spasi pada nama file dengan `-print0` dan `-0`:
```bash
[user@localhost] $ find project -name "*.sh" | xargs wc -l
1 project/scripts/test.sh
1 project/scripts/build.sh
2 total

[user@localhost] $ find . -name "*.tmp" -print0 | xargs -0 rm
```

### code snipet 5
Meminta konfirmasi sebelum menjalankan setiap perintah menggunakan `-p`:
```bash
[user@localhost] $ cat names.txt | xargs -p -n 1 echo
echo Liam?...y
Liam
```

## Security and Privacy

Saat memadukan `xargs` dengan perintah penghapusan seperti `rm`, sebaiknya gunakan opsi `-p` terlebih dahulu agar sistem meminta konfirmasi sebelum setiap perintah dieksekusi. Selain itu, apabila daftar input berasal dari `find` dan ada kemungkinan nama file mengandung spasi, selalu gunakan pasangan `find -print0` dan `xargs -0` supaya nama file tidak terpotong dan tidak salah sasaran.

## Technical Summary

Secara teknis, `xargs` membaca aliran data dari masukan standar (`stdin`), memecahnya menjadi daftar item, lalu menyusunnya sebagai argumen untuk perintah yang ditentukan. Secara bawaan, semua item akan digabungkan dalam satu kali pemanggilan perintah. Penggunaan `-n 1` memaksa eksekusi satu per satu per item, sementara `-I {}` memungkinkan penyisipan item di posisi mana pun dalam perintah.

## Spesifications

* **Nama Perintah:** `xargs`
* **Sintaks Dasar:** `[command] | xargs [opsi] [target_command]`
* **Kategori:** *Pipes and Redirection*
* **Opsi Utama:** `-n`, `-I`, `-0`, `-p`
* **Perintah Pendukung Umum:** `find`, `cat`, `echo`, `touch`, `rm`, `wc`

## Compability

| Lingkungan / OS | Status | Catatan |
| :--- | :--- | :--- |
| Linux (GNU Bash) | Didukung | Perintah bawaan standar di semua distribusi Linux. |
| macOS (Terminal) | Didukung | Mendukung opsi `-n`, `-I`, `-0`, dan `-p`. |
| Windows (Git Bash / WSL) | Didukung | Berjalan normal di lingkungan emulasi Unix/Linux. |
| Windows (PowerShell / CMD) | Tidak Tersedia | Tidak tersedia bawaan; di PowerShell biasanya diganti dengan `ForEach-Object`. |

## Reference

* W3Schools. (n.d.). *Bash xargs Command - Build Commands from Input*. https://www.w3schools.com/bash/
