---
date: 2026-12-28T09:00:00+07:00
title: "Bash Remove Section (cut)"
group: "bash"
sorts: 3
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "Dokumentasi materi bash cut berdasarkan page 20"
---

## General
### Penggunaan Perintah cut
`cut` merupakan perintah yang digunakan untuk mengambil atau menghapus bagian tertentu dari setiap baris dalam sebuah file. Perintah ini berguna untuk mengekstrak bidang (*field*) atau kolom data tertentu dari sebuah file maupun aliran keluaran (*output stream*).

Seluruh contoh pada bagian ini menggunakan file `example_data.txt` yang berisi data berikut (dipisahkan karakter *tab* antar tiga kolom pertama dan koma sebelum nama negara):
```text
Kai	Refsnes	30,Norway
Robin	Smith	25,Denmark
Sienna	Davis	40,Germany
```

#### A. Penggunaan Dasar (Basic Usage)
Perintah `cut` dapat digunakan untuk mengambil kolom pertama dari sebuah file menggunakan sintaks berikut:
```bash
cut -f1 filename
```
Sebagai contoh, untuk mengambil kolom pertama dari file `example_data.txt`, gunakan perintah berikut:
```bash
cut -f1 example_data.txt
```
**Hasilnya:**
```text
Kai
Robin
Sienna
```
Secara default, `cut` menggunakan karakter *tab* sebagai pemisah antar kolom.

#### B. Opsi (Options)
Perintah `cut` memiliki beberapa opsi yang dapat digunakan untuk mengatur cara kerjanya, yaitu:

**- '-d' (Delimiter):**
Digunakan untuk menentukan karakter yang berfungsi sebagai pemisah antar kolom.

**- '-f' (Fields):**
Digunakan untuk memilih kolom tertentu yang ingin ditampilkan.

**- '--complement' (Complement):**
Digunakan untuk menampilkan seluruh kolom selain kolom yang telah dipilih.

#### C. Menentukan Pembatas (Specify a Delimiter)
Opsi -d digunakan untuk menentukan karakter yang berfungsi sebagai pemisah antar kolom ketika memproses data. Secara default, cut menggunakan karakter *tab* sebagai pembatas, dan pembatas yang ditentukan harus berupa satu karakter.

Sebagai contoh, untuk menentukan koma sebagai pembatas dan menampilkan kolom pertama:
```bash
cut -d',' -f1 example_data.txt
```
**Hasilnya:**
```text
Kai	Refsnes	30
Robin	Smith	25
Sienna	Davis	40
```

#### D. Memilih Kolom Tertentu (Select Specific Fields)
Opsi -f digunakan untuk memilih bidang atau kolom tertentu yang ingin ditampilkan dari setiap baris, termasuk rentang kolom (seperti 1-2 atau 2-3). Penomoran bidang dan posisi pada cut dimulai dari angka 1.

Sebagai contoh, untuk mengambil kolom pertama dan kedua:
```bash
cut -f1-2 example_data.txt
```
**Hasilnya:**
```text
Kai	Refsnes
Robin	Smith
Sienna	Davis
```

#### E. Menampilkan Kolom Selain yang Dipilih (Show Complement)
Opsi --complement digunakan untuk menampilkan seluruh bidang atau kolom kecuali kolom yang telah dipilih melalui opsi -f.

Sebagai contoh, untuk menampilkan seluruh kolom selain kolom pertama:
```bash
cut --complement -f1 example_data.txt
```
**Hasilnya:**
```text
Refsnes	30,Norway
Smith	25,Denmark
Davis	40,Germany
```

#### F. Ekstraksi Bidang Tingkat Lanjut (Advanced Field Extraction)
`cut` juga dapat digunakan untuk mengambil beberapa kolom sekaligus berdasarkan rentang kolom yang ditentukan.

Sebagai contoh, untuk mengambil kolom kedua hingga kolom ketiga dari file `example_data.txt`:
```bash
cut -f2-3 example_data.txt
```
**Hasilnya:**
```text
Refsnes	30,Norway
Smith	25,Denmark
Davis	40,Germany
```

#### G. Kesalahan Umum dan Pemecahan Masalah (Common Errors and Troubleshooting)
Saat menggunakan `cut`, terdapat beberapa kesalahan yang mungkin terjadi, di antaranya:

**- "cut: delimiter must be a single character":** Kesalahan ini terjadi ketika karakter pembatas yang digunakan bukan berupa satu karakter. Untuk mengatasinya, pastikan karakter pembatas sudah ditentukan dengan benar.

**- "cut: fields and positions are numbered from 1":** Kesalahan ini terjadi karena penomoran bidang atau posisi tidak sesuai. Perlu diingat bahwa penomoran bidang dan posisi pada `cut` dimulai dari angka `1`.

Tips *debugging* yang dapat dilakukan adalah memeriksa kembali karakter pembatas dan spesifikasi bidang untuk memastikan keduanya sudah sesuai dengan format file.

## Attribute
**- '-d'** (Delimiter)
— Digunakan untuk menentukan karakter yang berfungsi sebagai pemisah antar kolom.

**- '-f'** (Fields)
— Digunakan untuk memilih bidang atau kolom tertentu yang ingin ditampilkan.

**- '--complement'** (Complement)
— Digunakan untuk menampilkan seluruh kolom selain kolom yang telah dipilih.

## Example

Contoh-contoh berikut menggunakan sampel berupa data peserta. Semua perintah menggunakan file sampel `data_peserta.txt` berikut (antar kolom nama depan, nama belakang, dan umur dipisahkan karakter *tab*, sedangkan umur dan kota dipisahkan koma `,`):
```text
Raka	Pratama	20,Bandung
Dina	Lestari	22,Jakarta
Bima	Saputra	21,Surabaya
```

### code snipet 1
Contoh berikut mengambil kolom pertama (nama depan) dari file `data_peserta.txt` menggunakan pemisah bawaan (*tab*).

```bash
cut -f1 data_peserta.txt
```
**Hasilnya:**
```text
Raka
Dina
Bima
```

### code snipet 2
Contoh berikut menggunakan opsi `-d` untuk menentukan koma (`,`) sebagai pemisah dan opsi `-f2` untuk mengambil kolom kedua (kota) dari file `data_peserta.txt`.

```bash
cut -d',' -f2 data_peserta.txt
```
**Hasilnya:**
```text
Bandung
Jakarta
Surabaya
```

### code snipet 3
Contoh berikut menggunakan opsi `-f1-2` untuk memilih dan menampilkan kolom pertama hingga kolom kedua (nama depan dan nama belakang) dari file `data_peserta.txt`.

```bash
cut -f1-2 data_peserta.txt
```
**Hasilnya:**
```text
Raka	Pratama
Dina	Lestari
Bima	Saputra
```

### code snipet 4
Contoh berikut menggunakan opsi `--complement` dengan `-f2` untuk menampilkan seluruh kolom selain kolom kedua (nama belakang) dari file `data_peserta.txt`.

```bash
cut --complement -f2 data_peserta.txt
```
**Hasilnya:**
```text
Raka	20,Bandung
Dina	22,Jakarta
Bima	21,Surabaya
```

### code snipet 5
Contoh berikut mengambil rentang kolom kedua hingga kolom ketiga (nama belakang serta gabungan umur dan kota) dari file `data_peserta.txt`.

```bash
cut -f2-3 data_peserta.txt
```
**Hasilnya:**
```text
Pratama	20,Bandung
Lestari	22,Jakarta
Saputra	21,Surabaya
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Technical Summary
- `cut` digunakan untuk menghapus atau mengambil bagian tertentu dari setiap baris dalam sebuah file guna mengekstrak bidang atau kolom data dari file maupun aliran keluaran.
- Secara default, `cut` menggunakan karakter *tab* sebagai pemisah antar kolom.
- Opsi yang dibahas meliputi `-d` (menentukan karakter pemisah kolom), `-f` (memilih kolom tertentu, termasuk rentang kolom seperti `1-2` atau `2-3`), dan `--complement` (menampilkan seluruh kolom selain yang dipilih).
- Penomoran bidang (*field*) dan posisi pada `cut` dimulai dari angka `1`.
- Kesalahan umum meliputi `"cut: delimiter must be a single character"` (karakter pembatas harus satu karakter) dan `"cut: fields and positions are numbered from 1"` (pastikan penomoran dimulai dari `1`).
- Tips *debugging* yang dapat dilakukan adalah memeriksa kembali karakter pembatas dan spesifikasi bidang agar sesuai dengan format file.

## Spesifications
Informasi mengenai spesifikasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Compability
Informasi mengenai kompatibilitas tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Reference
- W3Schools. (n.d.). *Bash cut command - Remove sections from each line of files*. https://www.w3schools.com/bash/bash_cut.php
