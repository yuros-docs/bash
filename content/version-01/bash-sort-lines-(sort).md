---
date: 2026-12-28T09:00:00+07:00
title: "Bash Sort Lines (sort)"
group: "bash"
sorts: 4
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "Dokumentasi materi bash sort berdasarkan page 20"
---

## General
### Penggunaan Perintah sort
Perintah `sort` digunakan untuk mengurutkan baris-baris dalam sebuah file teks. Perintah ini berguna untuk menyusun data agar lebih teratur.

#### A. Penggunaan Dasar (Basic Usage)
Seluruh contoh pada bagian ini menggunakan file `fruits.txt` yang berisi data berikut:
```text
bananas,2
apples,1
kiwis,3
oranges,20
bananas,4
kiwis,3
```

Untuk mengurutkan isi file, gunakan perintah `sort` diikuti nama file (`sort filename`). Sebagai contoh:
```bash
sort fruits.txt
```
**Hasilnya:**
```text
apples,1
bananas,2
bananas,4
kiwis,3
kiwis,3
oranges,20
```

#### B. Opsi (Options)
Perintah `sort` memiliki beberapa opsi yang dapat digunakan untuk mengatur cara pengurutan data, yaitu:

**- '-r':**
Mengurutkan baris secara terbalik.

**- '-n':**
Mengurutkan angka berdasarkan nilai numeriknya.

**- '-k':**
Mengurutkan data berdasarkan kolom tertentu.

**- '-u':**
Menghapus baris yang memiliki data duplikat.

**- '-t':**
Menentukan karakter pemisah antarkolom.

#### C. Mengurutkan Secara Terbalik (Sort in Reverse Order)
Opsi `-r` digunakan untuk mengurutkan baris dalam urutan terbalik (menurun). Jika opsi ini tidak digunakan, perintah `sort` akan mengurutkan baris secara menaik. 

```bash
sort -r fruits.txt
```
**Hasilnya:**
```text
oranges,20
kiwis,3
kiwis,3
bananas,4
bananas,2
apples,1
```

#### D. Menentukan Pembatas Kolom (Specify a Delimiter for Fields)
Opsi `-t` digunakan untuk menentukan karakter pemisah kolom. Opsi ini berguna ketika file memiliki pemisah kolom tertentu. Jika tidak ditentukan, perintah `sort` menggunakan spasi (*whitespace*) sebagai pembatas secara default.

```bash
sort -t "," -k2,2 fruits.txt
```
**Hasilnya:**
```text
apples,1
bananas,2
oranges,20
kiwis,3
kiwis,3
bananas,4
```
Contoh tersebut juga menggunakan opsi `-k` untuk mengurutkan data berdasarkan kolom kedua.

#### E. Mengurutkan Berdasarkan Kolom Tertentu (Sort by a Specific Column)
Opsi `-k` digunakan untuk menentukan kolom yang menjadi dasar pengurutan. Jika opsi ini tidak digunakan, seluruh baris akan dijadikan sebagai kunci pengurutan.

Opsi ini juga dapat dikombinasikan dengan huruf tambahan pada kuncinya, seperti `n` untuk pengurutan angka dan `r` untuk urutan terbalik. Contohnya, `-k2,2nr` digunakan untuk mengurutkan kolom kedua berdasarkan angka dari nilai terbesar ke terkecil.

```bash
sort -t "," -k2,2nr fruits.txt
```
**Hasilnya:**
```text
oranges,20
bananas,4
kiwis,3
kiwis,3
bananas,2
apples,1
```

#### F. Mengurutkan Angka dengan Benar (Sort Numbers Correctly)
Opsi `-n` digunakan agar angka diurutkan berdasarkan nilai numeriknya. Tanpa opsi ini, angka akan diurutkan secara leksikografis, sehingga angka `"10"` dapat ditempatkan sebelum angka `"2"`.

```bash
sort -t "," -n -k2,2 fruits.txt
```
**Hasilnya:**
```text
apples,1
bananas,2
kiwis,3
kiwis,3
bananas,4
oranges,20
```

#### G. Menghapus Baris Duplikat (Remove Duplicate Lines)
Opsi `-u` digunakan untuk menghilangkan baris yang memiliki isi sama dari hasil pengurutan. Jika opsi ini tidak digunakan, baris duplikat tetap ditampilkan.

```bash
sort -u fruits.txt
```
**Hasilnya:**
```text
apples,1
bananas,2
bananas,4
kiwis,3
oranges,20
```

#### H. Pengurutan Kompleks (Complex Sorting)
Perintah `sort` juga dapat digunakan untuk melakukan pengurutan berdasarkan lebih dari satu kolom. Sebagai contoh, data dapat diurutkan berdasarkan kolom pertama, kemudian dilanjutkan dengan kolom kedua dalam urutan terbalik (`-k1,1 -k2,2r`).

```bash
sort -t "," -k1,1 -k2,2r fruits.txt
```
**Hasilnya:**
```text
apples,1
bananas,4
bananas,2
kiwis,3
kiwis,3
oranges,20
```

## Attribute
**- '-r'**
— Mengurutkan baris secara terbalik.

**- '-n'**
— Mengurutkan angka berdasarkan nilai numeriknya.

**- '-k'**
— Mengurutkan data berdasarkan kolom tertentu.

**- '-u'**
— Menghapus baris yang memiliki data duplikat.

**- '-t'**
— Menentukan karakter pemisah antarkolom.

## Example

Contoh-contoh berikut menggunakan sampel berupa daftar jumlah buku per kategori. Semua perintah menggunakan file sampel `data_buku.txt` berikut:
```text
novel,2
komik,3
kamus,12
ensiklopedia,20
novel,8
komik,3
```

### code snipet 1
Contoh berikut menggunakan opsi `-r` untuk mengurutkan seluruh baris pada file `data_buku.txt` secara terbalik (menurun).

```bash
sort -r data_buku.txt
```
**Hasilnya:**
```text
novel,8
novel,2
komik,3
komik,3
kamus,12
ensiklopedia,20
```

### code snipet 2
Contoh berikut menggunakan opsi `-t` untuk menentukan koma (`,`) sebagai pemisah kolom dan opsi `-k2,2` untuk mengurutkan berdasarkan kolom kedua secara leksikografis (sehingga `12` berada sebelum `2` dan `20` berada sebelum `3`).

```bash
sort -t "," -k2,2 data_buku.txt
```
**Hasilnya:**
```text
kamus,12
novel,2
ensiklopedia,20
komik,3
komik,3
novel,8
```

### code snipet 3
Contoh berikut menambahkan opsi `-n` agar angka pada kolom kedua file `data_buku.txt` diurutkan berdasarkan nilai numeriknya dari kecil ke besar.

```bash
sort -t "," -n -k2,2 data_buku.txt
```
**Hasilnya:**
```text
novel,2
komik,3
komik,3
novel,8
kamus,12
ensiklopedia,20
```

### code snipet 4
Contoh berikut menggunakan opsi `-u` untuk mengurutkan isi file `data_buku.txt` sekaligus menghapus baris yang duplikat (baris `komik,3` hanya ditampilkan satu kali).

```bash
sort -u data_buku.txt
```
**Hasilnya:**
```text
ensiklopedia,20
kamus,12
komik,3
novel,2
novel,8
```

### code snipet 5
Contoh berikut melakukan pengurutan kompleks pada `data_buku.txt`, yaitu mengurutkan kolom pertama secara menaik (`-k1,1`), lalu mengurutkan kolom kedua secara numerik dari nilai terbesar ke terkecil (`-k2,2nr`).

```bash
sort -t "," -k1,1 -k2,2nr data_buku.txt
```
**Hasilnya:**
```text
ensiklopedia,20
kamus,12
komik,3
komik,3
novel,8
novel,2
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Technical Summary
- Perintah `sort` digunakan untuk mengurutkan baris-baris dalam file teks guna menyusun data agar lebih teratur.
- Secara default, `sort` mengurutkan baris secara menaik, menggunakan spasi (*whitespace*) sebagai pembatas kolom, menjadikan seluruh baris sebagai kunci pengurutan, mengurutkan angka secara leksikografis (misalnya `"10"` sebelum `"2"`), serta tetap menampilkan baris duplikat.
- Opsi yang dibahas meliputi `-r` (urutan terbalik), `-n` (pengurutan angka secara numerik), `-k` (pengurutan berdasarkan kolom tertentu), `-u` (menghapus baris duplikat), dan `-t` (menentukan karakter pemisah kolom).
- Opsi `-k` dapat dikombinasikan dengan huruf tambahan seperti `n` dan `r` (contohnya `-k2,2nr`), serta dapat digunakan lebih dari satu kali untuk pengurutan beberapa kolom (contohnya `-k1,1 -k2,2r`).

## Spesifications
Informasi mengenai spesifikasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Compability
Informasi mengenai kompatibilitas tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Reference
- W3Schools. (n.d.). *Bash sort command - Sort lines of text files*. https://www.w3schools.com/bash/bash_sort.php
