---
date: 2026-12-28T09:00:00+07:00
title: "1. Bash Pattern Scan (awk)"
group: "bash"
sorts: 1
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "content description"
---

## General
### Penggunaan Perintah AWK
AWK merupakan bahasa pemindaian dan pemrosesan pola yang berguna untuk mengolah file teks, mengekstraksi data, serta membuat laporan.

#### A. Penggunaan Dasar (Basic Use)
Perintah AWK dapat digunakan untuk mengekstrak bidang atau kolom tertentu dari sebuah file maupun melakukan perhitungan. Sebagai contoh, kita dapat menggunakan file example_data.csv yang berisi data berikut:

id,Created,Amount,Currency,Description,Customer

1,2024-11-01,100,USD,Payment,John Doe

2,2024-11-02,200,EUR,Refund,Jane Smith

3,2024-11-03,150,USD,Purchase,Emily Davis

4,2024-11-04,175,GBP,Subscription,Michael Brown

Untuk menampilkan isi kolom pertama dari sebuah file, gunakan perintah berikut:
```bash
awk -F"," '{print $1}' filename
```
Karena nama file yang digunakan dalam contoh ini adalah example_data.csv, maka kata filename diganti dengan nama file tersebut.
Perintahnya menjadi:

```bash
awk -F"," '{print $1}' example_data.csv
```
**Hasilnya:**
```
id

1

2

3

4
```

#### B. Opsi (Options)

Perintah AWK memiliki beberapa opsi yang dapat digunakan untuk mengubah cara kerjanya, yaitu:

##### 1.) -F (Pemisah Kolom (Field Separator)):

Menentukan karakter yang digunakan sebagai pemisah antar kolom dalam pemrosesan data. Opsi -F digunakan untuk menentukan karakter yang menjadi pemisah antar kolom ketika memproses data. Opsi ini berguna ketika menangani file CSV atau data yang menggunakan karakter pemisah tertentu.

Contoh penggunaan:
```bash
echo "2024-11-01" | awk -F"-" '{print $3 "/" $2 "/" $1}'
```
**Hasilnya:**
```
01/11/2024
```
##### 2.) -v (Menetapkan Variabel (Set Variables):

Menetapkan variabel yang akan digunakan dalam skrip AWK. Opsi ini juga dapat digunakan untuk meneruskan nilai dari luar skrip. Opsi -v memungkinkan kita untuk menetapkan variabel yang nantinya digunakan dalam skrip AWK. Opsi ini berguna untuk memasukkan nilai dari luar skrip agar dapat digunakan dalam proses pengolahan data.

Contoh penetapan variabel:
```bash
awk -F"," -v var="Amount:" '{print var, $3}' example_data.csv
```
**Hasilnya:**
```
Amount: Amount

Amount: 100

Amount: 200

Amount: 150

Amount: 175
```

##### 3.) -f: Menggunakan file sebagai sumber program atau skrip AWK yang akan dijalankan.

#### C. Penggunaan AWK untuk Manipulasi Data

AWK dapat digunakan untuk melakukan berbagai manipulasi data, termasuk perhitungan pada kolom tertentu. Sebagai contoh, jika ingin menghitung jumlah seluruh nilai pada kolom Amount, kita dapat menggunakan perintah berikut:

```bash
awk -F"," '{sum += $3} END {print sum}' example_data.csv
```
**Hasilnya:**
```
625
```
Pada contoh tersebut, baris pertama merupakan judul kolom yang berisi teks Amount. Ketika digunakan dalam perhitungan, AWK memperlakukan teks tersebut sebagai nilai 0 sehingga tidak memengaruhi hasil penjumlahan.

#### F. Kesalahan Umum dan Pemecahan Masalah

Saat menggunakan AWK, terdapat beberapa kesalahan yang mungkin terjadi, seperti:

- "awk: syntax error": Kesalahan ini biasanya terjadi karena penulisan sintaks perintah yang tidak tepat. Untuk mengatasinya, periksa kembali penulisan perintah yang digunakan.

- "awk: cannot open file": Kesalahan ini terjadi ketika AWK tidak dapat membuka file. Pastikan lokasi atau jalur file sudah benar dan file tersebut dapat diakses.

Selain itu, proses debugging dapat dilakukan dengan menggunakan pernyataan print untuk memeriksa nilai variabel dan alur logika dalam skrip.

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1

###  code snipet 2

###  code snipet 3

###  code snipet 4

###  code snipet 5

## Security and Privacy

Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things


## Spesifications

Contain of information about technology spesification

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- ref 2



