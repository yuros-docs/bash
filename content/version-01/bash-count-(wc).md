---
date: 2026-12-28T09:00:00+07:00
title: "Bash Count (wc)"
group: "bash"
sorts: 7
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "Dokumentasi materi bash wc berdasarkan page 20"
---

## General
### Penggunaan Perintah wc
Perintah `wc` (*word count*) digunakan untuk menghitung jumlah baris, kata, dan karakter (dalam satuan byte) dari sebuah file.

Seluruh contoh pada bagian ini menggunakan file `notes.txt` yang berisi data berikut:
```text
Bash is a shell.
It runs commands.
It runs scripts too.
```

#### A. Penggunaan Dasar (Basic Usage)
Tanpa menggunakan opsi tambahan, perintah `wc` akan menampilkan tiga angka secara berurutan, yaitu jumlah baris, kata, dan byte, lalu diikuti dengan nama file.

Contoh: Menghitung Semua Isi File
```bash
wc notes.txt
```
**Hasilnya:**
```text
3 11 56 notes.txt
```

#### B. Menghitung Jumlah Baris (Count Lines)
Opsi `-l` digunakan untuk menghitung jumlah baris dalam sebuah file saja tanpa menampilkan jumlah kata maupun byte.

Contoh: Menghitung Baris
```bash
wc -l notes.txt
```
**Hasilnya:**
```text
3 notes.txt
```

#### C. Menghitung Jumlah Kata (Count Words)
Opsi `-w` digunakan untuk menghitung jumlah kata dalam sebuah file saja. Kata-kata dihitung berdasarkan pemisah berupa spasi atau baris baru (*new lines*).

Contoh: Menghitung Kata
```bash
wc -w notes.txt
```
**Hasilnya:**
```text
11 notes.txt
```

#### D. Menghitung Byte dan Karakter (Count Characters)
Perintah `wc` menyediakan opsi `-c` untuk menghitung byte dan opsi `-m` untuk menghitung karakter.

Hasil perhitungan keduanya hanya berbeda apabila teks mengandung karakter khusus, seperti `é` atau emoji, yang membutuhkan lebih dari satu byte.

Contoh: Menghitung Byte
```bash
wc -c notes.txt
```
**Hasilnya:**
```text
56 notes.txt
```

#### E. Menghitung Beberapa File (Count Several Files)
Perintah `wc` dapat menerima lebih dari satu file. Jika beberapa file diberikan, perintah ini menghitung setiap file dan menampilkan jumlah keseluruhannya (`total`).

Contoh: Menghitung Baris dari Dua File
```bash
wc -l notes.txt names.txt
```
**Hasilnya:**
```text
3 notes.txt
3 names.txt
6 total
```

#### F. Menggunakan wc dengan Pipe (Use wc with a Pipe)
Perintah `wc` sering digunakan pada bagian akhir *pipe* untuk menghitung hasil keluaran dari perintah lain.

Ketika membaca data dari *pipe*, perintah `wc` hanya menampilkan angka hasil perhitungan.

Contoh 1: Menghitung Jumlah File dalam Folder
```bash
ls project | wc -l
```
**Hasilnya:**
```text
6
```

Contoh 2: Menghitung Baris yang Mengandung Kata Tertentu
```bash
grep "runs" notes.txt | wc -l
```
**Hasilnya:**
```text
2
```

#### G. Ringkasan Opsi (Options Overview)
Beberapa opsi yang tersedia pada perintah `wc`, yaitu:

**- '-l':**
Menghitung jumlah baris.

**- '-w':**
Menghitung jumlah kata.

**- '-c':**
Menghitung jumlah byte.

**- '-m':**
Menghitung jumlah karakter.

## Attribute
**- '-l'**
— Menghitung jumlah baris.

**- '-w'**
— Menghitung jumlah kata.

**- '-c'**
— Menghitung jumlah byte.

**- '-m'**
— Menghitung jumlah karakter.

## Example

Contoh-contoh berikut menggunakan sampel berupa teks ringkasan belajar Linux. Contoh 1 hingga 3 dan contoh 5 menggunakan file `ringkasan.txt`, sedangkan contoh 4 menggunakan gabungan file `ringkasan.txt` dan `daftar_modul.txt` (masing-masing baris diakhiri satu karakter baris baru).

Isi file `ringkasan.txt`:
```text
Linux adalah sistem operasi.
Bash digunakan untuk skrip.
Bash sangat praktis.
Skrip itu praktis.
```

Isi file `daftar_modul.txt`:
```text
Pengenalan Linux
Perintah Dasar
Pengolahan Teks
```

### code snipet 1
Contoh berikut menjalankan perintah `wc` tanpa opsi untuk menampilkan jumlah baris, kata, dan byte dari file `ringkasan.txt`, diikuti nama filenya.

```bash
wc ringkasan.txt
```
**Hasilnya:**
```text
4 14 97 ringkasan.txt
```

### code snipet 2
Contoh berikut menggunakan opsi `-w` untuk menghitung jumlah kata saja dalam file `ringkasan.txt` (dipisahkan oleh spasi atau baris baru).

```bash
wc -w ringkasan.txt
```
**Hasilnya:**
```text
14 ringkasan.txt
```

### code snipet 3
Contoh berikut menggunakan opsi `-c` untuk menghitung ukuran isi file `ringkasan.txt` dalam satuan byte. Karena teks tidak mengandung karakter khusus seperti `é` atau emoji, jumlah byte ini sama dengan jumlah karakternya.

```bash
wc -c ringkasan.txt
```
**Hasilnya:**
```text
97 ringkasan.txt
```

### code snipet 4
Contoh berikut menggunakan opsi `-l` pada dua file sekaligus (`ringkasan.txt` dan `daftar_modul.txt`) untuk menghitung jumlah baris masing-masing file beserta total keseluruhannya.

```bash
wc -l ringkasan.txt daftar_modul.txt
```
**Hasilnya:**
```text
4 ringkasan.txt
3 daftar_modul.txt
7 total
```

### code snipet 5
Contoh berikut menggabungkan `grep` dan `wc -l` melalui *pipe* (`|`) untuk menghitung jumlah baris yang mengandung kata `praktis` pada file `ringkasan.txt`. Karena data dibaca melalui *pipe*, output hanya berupa angka.

```bash
grep "praktis" ringkasan.txt | wc -l
```
**Hasilnya:**
```text
2
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Technical Summary
- Perintah `wc` (*word count*) digunakan untuk menghitung jumlah baris, kata, dan karakter (dalam satuan byte) dari sebuah file.
- Tanpa opsi tambahan, `wc` menampilkan tiga angka secara berurutan (baris, kata, dan byte) diikuti nama file.
- Kata dihitung berdasarkan pemisah berupa spasi atau baris baru (*new lines*).
- Opsi yang dibahas meliputi `-l` (jumlah baris), `-w` (jumlah kata), `-c` (jumlah byte), dan `-m` (jumlah karakter). Hasil `-c` dan `-m` hanya berbeda apabila teks mengandung karakter khusus (seperti `é` atau emoji) yang menggunakan lebih dari satu byte.
- Jika menerima lebih dari satu file, `wc` menghitung setiap file lalu menambahkan baris jumlah keseluruhan (`total`).
- Ketika membaca data melalui *pipe*, `wc` hanya mencetak angka hasil perhitungan.

## Spesifications
Informasi mengenai spesifikasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Compability
Informasi mengenai kompatibilitas tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Reference
- W3Schools. (n.d.). *Bash wc command - Count lines, words and characters*. https://www.w3schools.com/bash/bash_wc.php
