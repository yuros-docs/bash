---
date: 2026-12-28T09:00:00+07:00
title: "Bash Pattern Scan (awk)"
group: "bash"
sorts: 1
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "Dokumentasi materi bash awk berdasarkan page 20"
---

## General
### Penggunaan Perintah awk
`awk` merupakan bahasa pemindaian dan pemrosesan pola yang berguna untuk mengolah file teks, mengekstraksi data, serta membuat laporan.

#### A. Penggunaan Dasar (Basic Use)
Perintah `awk` dapat digunakan untuk mengekstrak bidang atau kolom tertentu dari sebuah file maupun melakukan perhitungan. Sebagai contoh, kita dapat menggunakan file `example_data.csv` yang berisi data berikut:
```text
id,Created,Amount,Currency,Description,Customer
1,2024-11-01,100,USD,Payment,John Doe
2,2024-11-02,200,EUR,Refund,Jane Smith
3,2024-11-03,150,USD,Purchase,Emily Davis
4,2024-11-04,175,GBP,Subscription,Michael Brown
```
Untuk menampilkan isi kolom pertama dari sebuah file, gunakan perintah berikut:
```bash
awk -F"," '{print $1}' filename
```
Untuk menampilkan kolom pertama dari file di atas, kata `filename` diganti dengan `example_data.csv`:
```bash
awk -F"," '{print $1}' example_data.csv
```
**Hasilnya:**
```text
id
1
2
3
4
```

#### B. Opsi (Options)
Perintah awk memiliki beberapa opsi yang dapat digunakan untuk mengubah cara kerjanya, yaitu:

**- '-F' (Pemisah Kolom (Field Separator)):**
Opsi `-F` digunakan untuk menentukan karakter yang menjadi pemisah antar kolom ketika memproses data. Opsi ini berguna ketika menangani file CSV atau data yang menggunakan karakter pemisah tertentu.

Contoh penggunaan opsi `-F`:
```bash
echo "2024-11-01" | awk -F"-" '{print $3 "/" $2 "/" $1}'
```
**Hasilnya:**
```text
01/11/2024
```

**- '-v' (Menetapkan Variabel (Set Variables)):**
Opsi `-v` memungkinkan kita untuk menetapkan variabel yang nantinya digunakan dalam skrip `awk`. Opsi ini juga dapat digunakan untuk meneruskan nilai dari luar skrip.

Contoh penggunaan opsi `-v`:
```bash
awk -F"," -v var="Amount:" '{print var, $3}' example_data.csv
```
**Hasilnya:**
```text
Amount: Amount
Amount: 100
Amount: 200
Amount: 150
Amount: 175
```

**- '-f':**
Menggunakan file sebagai sumber program atau skrip AWK yang akan dijalankan.

#### C. Penggunaan AWK untuk Manipulasi Data
`awk` dapat melakukan berbagai tugas manipulasi data yang kompleks, seperti menghitung jumlah seluruh nilai pada kolom `Amount` dari `example_data.csv`. Baris judul (*header*) pada kolom tersebut berisi teks `Amount`, dan `awk` menghitung teks sebagai nilai `0` sehingga tidak memengaruhi hasil penjumlahan (`625`). Kita dapat menggunakan perintah berikut:

```bash
awk -F"," '{sum += $3} END {print sum}' example_data.csv
```
**Hasilnya:**
```text
625
```

#### D. Kesalahan Umum dan Pemecahan Masalah
Saat menggunakan awk, terdapat beberapa kesalahan yang mungkin terjadi, seperti:

**- "awk: syntax error":** Kesalahan ini biasanya terjadi karena penulisan sintaks perintah yang tidak tepat. Untuk mengatasinya, periksa kembali penulisan perintah yang digunakan.

**- "awk: cannot open file":** Kesalahan ini terjadi ketika AWK tidak dapat membuka file. Pastikan lokasi atau jalur file sudah benar dan file tersebut dapat diakses.

Tips *debugging* yang dapat dilakukan adalah menggunakan pernyataan `print` untuk memeriksa nilai variabel dan alur logika dalam skrip.

## Attribute
- **'-F'** (Pemisah Kolom / Field Separator) — Menentukan karakter yang memisahkan kolom data; berguna untuk file CSV atau data dengan pemisah tertentu.
  
- **'-v'** (Menetapkan Variabel / Set Variables) — Menetapkan variabel untuk digunakan dalam skrip `awk`, termasuk meneruskan nilai dari luar skrip.

- **'-f'** — Menggunakan file sebagai sumber program `awk`.

## Example

Contoh-contoh berikut ini menggunakan sampel berupa data alat tulis. Semua perintah menggunakan file sampel `data_produk.csv` berikut kecuali pada contoh 2:
```text
kode,nama_barang,harga,stok
B01,Buku Tulis,5000,12
B02,Pulpen,3000,20
B03,Penghapus,4000,10
B04,Pensil,2000,15
```

### code snipet 1
Contoh berikut ini menampilkan isi kolom kedua (`nama_barang`) dari file `data_produk.csv` dengan menentukan `,` sebagai pemisah kolom menggunakan opsi `-F`.

```bash
awk -F"," '{print $2}' data_produk.csv
```
**Hasilnya:**
```text
nama_barang
Buku Tulis
Pulpen
Penghapus
Pensil
```

### code snipet 2
Contoh berikut memanfaatkan *pipeline* (`|`) dan opsi `-F":"` untuk memecah string data barang berdasarkan tanda titik dua, lalu memformat ulang tampilannya menjadi baris informasi produk.

```bash
echo "Pensil:2000:15" | awk -F":" '{print $1 " - Rp" $2 " (Stok: " $3 ")"}'
```
**Hasilnya:**
```text
Pensil - Rp2000 (Stok: 15)
```

### code snipet 3
Contoh berikut menggunakan opsi `-v` untuk menetapkan variabel `label` dari luar skrip, kemudian mencetak nilai variabel tersebut bersama isi kolom ketiga (`harga`) pada setiap baris file `data_produk.csv`.

```bash
awk -F"," -v label="Harga:" '{print label, $3}' data_produk.csv
```
**Hasilnya:**
```text
Harga: harga
Harga: 5000
Harga: 3000
Harga: 4000
Harga: 2000
```

### code snipet 4
Contoh berikut menampilkan isi kolom pertama (`kode`) dan kolom kedua (`nama_barang`) sekaligus dari file `data_produk.csv`.

```bash
awk -F"," '{print $1, $2}' data_produk.csv
```
**Hasilnya:**
```text
kode nama_barang
B01 Buku Tulis
B02 Pulpen
B03 Penghapus
B04 Pensil
```

### code snipet 5
Contoh berikut menghitung jumlah seluruh nilai pada kolom keempat (`stok`) dengan variabel akumulator `total` dan mencetak hasilnya di akhir pembacaan file melalui blok `END`. Teks judul kolom `stok` pada baris pertama otomatis dihitung sebagai `0` oleh `awk` sehingga tidak memengaruhi total akhir.

```bash
awk -F"," '{total += $4} END {print total}' data_produk.csv
```
**Hasilnya:**
```text
57
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Technical Summary
- `awk` adalah bahasa pemindaian dan pemrosesan pola untuk menangani file teks, ekstraksi data, dan pembuatan laporan.
- Perintah `awk` digunakan untuk pemrosesan teks, mengekstraksi kolom tertentu dari file, melakukan perhitungan, hingga manipulasi data yang kompleks.
- Opsi perintah yang dibahas meliputi `-F` (menentukan pemisah kolom), `-v` (menetapkan variabel dalam skrip dari luar), dan `-f` (menggunakan file sebagai sumber program AWK).
- Dalam perhitungan numerik seperti penjumlahan kolom `Amount` pada `example_data.csv`, teks pada baris judul (*header*) dihitung oleh AWK sebagai nilai `0` sehingga tidak mengubah hasil penjumlahan.
- Kesalahan umum yang mungkin ditemui adalah `awk: syntax error` (penulisan sintaks tidak tepat) dan `awk: cannot open file` (jalur file perlu dipastikan benar dan dapat diakses).
- Pernyataan `print` dapat digunakan sebagai *debugging* untuk memeriksa nilai variabel dan alur logika.

## Spesifications
Informasi mengenai spesifikasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Compability

| Varian | Keterangan Kompatibilitas |
| --- | --- |
| Umum | Informasi mengenai kompatibilitas tidak dicantumkan pada materi maupun sumber referensi yang digunakan. |

## Reference
- W3Schools. (n.d.). *Bash awk - Pattern scanning and processing language*. https://www.w3schools.com/bash/bash_awk.php
