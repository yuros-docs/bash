---
date: 2026-12-28T09:00:00+07:00
title: "Bash Translate (tr)"
group: "bash"
sorts: 9
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "Dokumentasi materi bash tr berdasarkan page 20"
---

## General
### Penggunaan Perintah tr (Translate)
Perintah `tr` (*translate*) digunakan untuk mengganti suatu karakter dengan karakter lainnya. Selain itu, perintah ini juga dapat menghapus karakter atau menggabungkan karakter yang berulang menjadi satu karakter saja.

Perintah `tr` hanya menerima masukan (*input*). Oleh karena itu, teks perlu dikirimkan melalui *pipe* (`|`) atau menggunakan tanda `<`.

#### A. Mengganti Karakter (Replace Characters)
Perintah `tr` dapat menerima dua kumpulan karakter. Setiap karakter pada kumpulan pertama akan digantikan dengan karakter yang berada pada posisi yang sama dalam kumpulan kedua.

Contoh: Mengganti Karakter
```bash
echo "hello" | tr "el" "ip"
```
**Hasilnya:**
```text
hippo
```
Pada contoh tersebut, karakter `e` diganti menjadi `i`, sedangkan setiap karakter `l` diganti menjadi `p`.

#### B. Mengubah Huruf Besar dan Kecil (Change Upper and Lower Case)
Perintah `tr` dapat menggunakan rentang karakter seperti `a-z` dan `A-Z` untuk mengubah huruf kecil menjadi huruf kapital maupun sebaliknya.

Contoh: Mengubah Menjadi Huruf Kapital
```bash
echo "Hello World" | tr "a-z" "A-Z"
```
**Hasilnya:**
```text
HELLO WORLD
```

Selain menggunakan rentang karakter, perintah `tr` juga dapat menggunakan kelas karakter bernama `[:lower:]` dan `[:upper:]`.

Contoh: Mengubah Menjadi Huruf Kecil
```bash
echo "Hello World" | tr "[:upper:]" "[:lower:]"
```
**Hasilnya:**
```text
hello world
```

#### C. Menghapus Karakter (-d)
Opsi `-d` digunakan untuk menghapus seluruh karakter yang termasuk dalam kumpulan karakter yang ditentukan.

Contoh: Menghapus Semua Angka
```bash
echo "Order 123 is ready" | tr -d "0-9"
```
**Hasilnya:**
```text
Order  is ready
```

#### D. Menggabungkan Karakter Berulang (-s)
Opsi `-s` digunakan untuk mengubah rangkaian karakter yang sama dan berulang menjadi satu karakter saja.

Contoh: Menggabungkan Spasi Berulang
```bash
echo "too    many     spaces" | tr -s " "
```
**Hasilnya:**
```text
too many spaces
```

#### E. Memisahkan Setiap Kata ke Baris Baru (One Word per Line)
Salah satu penggunaan umum perintah `tr` adalah mengganti karakter spasi dengan karakter baris baru (`\n`). Dengan cara ini, setiap kata akan ditampilkan pada baris yang berbeda.

Contoh: Memisahkan Kata ke Dalam Baris
```bash
echo "red green blue" | tr " " "\n"
```
**Hasilnya:**
```text
red
green
blue
```

#### F. Ringkasan Opsi (Options Overview)
Berikut beberapa bentuk penggunaan dan opsi yang tersedia pada perintah `tr`:

**- 'tr SET1 SET2':**
Mengganti karakter pada `SET1` dengan karakter yang sesuai pada `SET2`.

**- '-d':**
Menghapus karakter yang ditentukan.

**- '-s':**
Menggabungkan karakter berulang menjadi satu.

**- '-c':**
Menggunakan setiap karakter yang tidak termasuk dalam kumpulan karakter yang ditentukan.

## Attribute
**- 'tr SET1 SET2'**
— Mengganti karakter pada `SET1` dengan karakter yang sesuai pada `SET2`.
**- '-d'**
— Menghapus karakter yang ditentukan.
**- '-s'**
— Menggabungkan karakter berulang menjadi satu.
**- '-c'**
— Menggunakan setiap karakter yang tidak termasuk dalam kumpulan karakter yang ditentukan.

## Example

Contoh-contoh berikut menerapkan penggunaan perintah `tr` dengan teks masukan langsung melalui *pipe* (`|`) untuk mengganti karakter, mengubah huruf menjadi kapital, menghapus angka, menggabungkan spasi berulang, serta memisahkan setiap kata ke baris baru.

### code snipet 1
Contoh berikut mengganti karakter `u` menjadi `a` dan karakter `k` menjadi `t` pada kata `buku`. Setiap karakter pada kumpulan pertama (`"uk"`) digantikan oleh karakter pada posisi yang sama di kumpulan kedua (`"at"`).

```bash
echo "buku" | tr "uk" "at"
```
**Hasilnya:**
```text
bata
```

### code snipet 2
Contoh berikut menggunakan rentang karakter `"a-z"` dan `"A-Z"` untuk mengubah seluruh huruf kecil pada teks `Belajar Linux` menjadi huruf kapital.

```bash
echo "Belajar Linux" | tr "a-z" "A-Z"
```
**Hasilnya:**
```text
BELAJAR LINUX
```

### code snipet 3
Contoh berikut menggunakan opsi `-d` dengan rentang `"0-9"` untuk menghapus seluruh karakter angka dari teks. Perhatikan bahwa dua spasi tetap tersisa di antara kata `Kelas` dan `dimulai` karena hanya angkanya yang dihapus.

```bash
echo "Kelas 2026 dimulai" | tr -d "0-9"
```
**Hasilnya:**
```text
Kelas  dimulai
```

### code snipet 4
Contoh berikut menggunakan opsi `-s` untuk menggabungkan beberapa karakter spasi yang berulang pada teks menjadi satu spasi saja.

```bash
echo "nama   file    baru" | tr -s " "
```
**Hasilnya:**
```text
nama file baru
```

### code snipet 5
Contoh berikut mengganti setiap karakter spasi (`" "`) dengan karakter baris baru (`"\n"`) agar masing-masing kata ditampilkan pada baris yang berbeda.

```bash
echo "apel jeruk mangga" | tr " " "\n"
```
**Hasilnya:**
```text
apel
jeruk
mangga
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Technical Summary
- Perintah `tr` (*translate*) digunakan untuk mengganti karakter dengan karakter lainnya, menghapus karakter, atau menggabungkan karakter yang berulang menjadi satu karakter.
- Perintah `tr` hanya menerima masukan (*input*), sehingga teks perlu dikirimkan melalui *pipe* (`|`) atau menggunakan tanda `<`.
- Penggantian karakter menerima dua kumpulan karakter (`SET1` dan `SET2`), di mana setiap karakter pada `SET1` digantikan oleh karakter pada posisi yang sama di `SET2`.
- Pengubahan huruf besar dan kecil dapat dilakukan dengan rentang karakter (`a-z` dan `A-Z`) maupun kelas karakter bernama (`[:lower:]` dan `[:upper:]`).
- Opsi yang dibahas meliputi `-d` (menghapus karakter yang ditentukan), `-s` (menggabungkan karakter yang sama dan berulang menjadi satu), dan `-c` (menggunakan setiap karakter yang tidak termasuk dalam kumpulan karakter yang ditentukan).
- Karakter spasi dapat diganti dengan karakter baris baru (`\n`) untuk menampilkan setiap kata pada baris yang berbeda.

## Spesifications
Informasi mengenai spesifikasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Compability
Informasi mengenai kompatibilitas tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Reference
- W3Schools. (n.d.). *Bash tr command - Translate or delete characters*. https://www.w3schools.com/bash/bash_tr.php
