---
date: 2026-12-28T09:00:00+07:00
title: "Bash Unique Lines (uniq)"
group: "bash"
sorts: 8
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "Dokumentasi materi bash uniq berdasarkan page 20"
---

## General
### Penggunaan Perintah uniq
Perintah `uniq` digunakan untuk menghilangkan baris yang berulang sehingga setiap baris hanya ditampilkan satu kali.

Seluruh contoh pada bagian ini menggunakan file `fruits.txt` yang berisi data berikut:
```text
apple
banana
apple
cherry
banana
apple
```

#### A. uniq Membutuhkan Data yang Sudah Diurutkan (uniq Needs Sorted Input)
Perintah `uniq` hanya menghapus baris duplikat yang posisinya berdekatan. Pada file `fruits.txt`, tidak ada baris yang langsung diikuti oleh baris yang sama, sehingga tidak ada baris yang dihapus.

Contoh: Menggunakan `uniq` pada File yang Belum Diurutkan
```bash
uniq fruits.txt
```
**Hasilnya:**
```text
apple
banana
apple
cherry
banana
apple
```

Agar baris yang sama berada bersebelahan dan dapat dikenali sebagai duplikat, urutkan baris terlebih dahulu menggunakan perintah `sort`.

Contoh: Mengurutkan Data Kemudian Menghapus Duplikat
```bash
sort fruits.txt | uniq
```
**Hasilnya:**
```text
apple
banana
cherry
```

Perintah `sort -u` juga memberikan hasil yang sama dalam satu perintah. Gunakan `uniq` ketika membutuhkan opsi tambahan, seperti menghitung jumlah kemunculan baris.

#### B. Menghitung Kemunculan Setiap Baris (-c)
Opsi -c digunakan untuk menampilkan jumlah kemunculan setiap baris dalam file. Agar seluruh duplikat terhitung dengan benar, data perlu diurutkan terlebih dahulu dengan sort sehingga baris yang sama saling berdekatan.

Contoh: Menghitung Baris Duplikat
```bash
sort fruits.txt | uniq -c
```
**Hasilnya:**
```text
3 apple
2 banana
1 cherry
```

#### C. Menampilkan Baris yang Berulang (-d)
Opsi -d digunakan untuk menampilkan hanya baris yang muncul lebih dari satu kali dalam input yang memiliki duplikat berdekatan.

Contoh: Menampilkan Baris yang Berulang
```bash
sort fruits.txt | uniq -d
```
**Hasilnya:**
```text
apple
banana
```

#### D. Menampilkan Baris yang Tidak Berulang (-u)
Opsi -u digunakan untuk menampilkan hanya baris yang muncul tepat satu kali dan tidak memiliki pengulangan.

Contoh: Menampilkan Baris yang Muncul Sekali
```bash
sort fruits.txt | uniq -u
```
**Hasilnya:**
```text
cherry
```

#### E. Mengabaikan Perbedaan Huruf Besar dan Kecil (-i)
Opsi `-i` digunakan agar perintah `uniq` menganggap huruf besar dan huruf kecil sebagai hal yang sama, sehingga `"Apple"` dan `"apple"` dihitung sebagai duplikat.

Contoh: Mengabaikan Huruf Besar dan Kecil
```bash
printf "Apple\napple\nAPPLE\n" | uniq -i
```
**Hasilnya:**
```text
Apple
```

#### F. Ringkasan Opsi (Options Overview)
Beberapa opsi yang tersedia pada perintah `uniq`, yaitu:

**- '-c':**
Menghitung jumlah kemunculan setiap baris.

**- '-d':**
Menampilkan hanya baris yang berulang.

**- '-u':**
Menampilkan hanya baris yang tidak berulang.

**- '-i':**
Mengabaikan perbedaan huruf besar dan kecil.

## Attribute
**- '-c'**
— Menghitung jumlah kemunculan setiap baris.

**- '-d'**
— Menampilkan hanya baris yang berulang.

**- '-u'**
— Menampilkan hanya baris yang tidak berulang.

**- '-i'**
— Mengabaikan perbedaan huruf besar dan kecil.

## Example

Contoh-contoh berikut menggunakan sampel daftar warna. Contoh 1 hingga 4 menggunakan file sampel `warna.txt` berikut, sedangkan contoh 5 menggunakan input teks langsung dari perintah `printf`:
```text
merah
biru
merah
hijau
biru
merah
```

### code snipet 1
Contoh berikut mengurutkan isi file `warna.txt` terlebih dahulu menggunakan `sort` agar baris yang sama saling berdekatan, lalu menghapus baris duplikat menggunakan `uniq`.

```bash
sort warna.txt | uniq
```
**Hasilnya:**
```text
biru
hijau
merah
```

### code snipet 2
Contoh berikut menggunakan opsi `-c` setelah `sort` untuk menghitung berapa kali setiap warna muncul pada file `warna.txt`.

```bash
sort warna.txt | uniq -c
```
**Hasilnya:**
```text
2 biru
1 hijau
3 merah
```

### code snipet 3
Contoh berikut menggunakan opsi `-d` setelah `sort` untuk menampilkan hanya warna yang muncul lebih dari satu kali pada file `warna.txt`.

```bash
sort warna.txt | uniq -d
```
**Hasilnya:**
```text
biru
merah
```

### code snipet 4
Contoh berikut menggunakan opsi `-u` setelah `sort` untuk menampilkan hanya warna yang muncul tepat satu kali pada file `warna.txt`.

```bash
sort warna.txt | uniq -u
```
**Hasilnya:**
```text
hijau
```

### code snipet 5
Contoh berikut menggunakan opsi `-i` agar perbedaan huruf besar dan kecil diabaikan, sehingga `Merah`, `merah`, dan `MERAH` dianggap sebagai baris yang sama.

```bash
printf "Merah\nmerah\nMERAH\n" | uniq -i
```
**Hasilnya:**
```text
Merah
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Technical Summary
- Perintah `uniq` digunakan untuk menghilangkan baris yang berulang sehingga setiap baris hanya ditampilkan satu kali.
- Perintah `uniq` hanya menghapus baris duplikat yang posisinya berdekatan; baris yang sama tetapi letaknya terpisah tidak akan dihapus.
- Data perlu diurutkan terlebih dahulu dengan `sort` agar baris yang sama berada bersebelahan sebelum diproses oleh `uniq` (misalnya `sort fruits.txt | uniq`).
- Perintah `sort -u` juga memberikan hasil yang sama dalam satu perintah, sedangkan `uniq` digunakan ketika membutuhkan opsi tambahan seperti menghitung jumlah kemunculan baris.
- Opsi yang dibahas meliputi `-c` (menghitung jumlah kemunculan setiap baris), `-d` (menampilkan hanya baris yang berulang), `-u` (menampilkan hanya baris yang tidak berulang / muncul tepat satu kali), dan `-i` (mengabaikan perbedaan huruf besar dan kecil).

## Spesifications
Informasi mengenai spesifikasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Compability
Informasi mengenai kompatibilitas tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Reference
- W3Schools. (n.d.). *Bash uniq command - Remove duplicate lines*. https://www.w3schools.com/bash/bash_uniq.php
