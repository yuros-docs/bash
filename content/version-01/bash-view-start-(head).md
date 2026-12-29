---
date: 2026-12-28T09:00:00+07:00
title: "Bash View Start (head)"
group: "bash"
sorts: 6
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "Dokumentasi materi bash head berdasarkan page 20"
---

## General
### Penggunaan Perintah head
Perintah `head` digunakan untuk menampilkan bagian awal dari sebuah file. Perintah ini berguna untuk melihat pratinjau awal file sehingga pengguna dapat memahami strukturnya.

Seluruh contoh pada bagian ini menggunakan file `logfile.txt` yang berisi data berikut:
```text
line 01
line 02
line 03
line 04
line 05
line 06
line 07
line 08
line 09
line 10
...
```

#### A. Penggunaan Dasar (Basic Usage)
Secara umum, perintah `head` menampilkan 10 baris pertama dari sebuah file.

Contoh: Menampilkan 10 Baris Pertama
```bash
head logfile.txt
```
**Hasilnya:**
```text
line 01
line 02
line 03
line 04
line 05
line 06
line 07
line 08
line 09
line 10
```

#### B. Opsi (Options)
Perintah `head` memiliki beberapa opsi untuk mengatur perilakunya, yaitu:

**- '-n [number]':**
Menampilkan sejumlah `[number]` baris pertama dari file.

**- '-c [number]':**
Menampilkan sejumlah `[number]` byte pertama dari file.

**- '-q':**
Menyembunyikan pencetakan header nama file saat memproses beberapa file sekaligus.

#### C. Menampilkan Jumlah Baris Tertentu (-n [number])
Opsi `-n` digunakan untuk menentukan jumlah baris pertama yang ingin ditampilkan. Secara default, perintah `head` menampilkan 10 baris pertama.

Contoh: Menampilkan 5 Baris Pertama
```bash
head -n 5 logfile.txt
```
**Hasilnya:**
```text
line 01
line 02
line 03
line 04
line 05
```

#### D. Menampilkan Jumlah Byte Tertentu (-c [number])
Opsi `-c` digunakan untuk menampilkan sejumlah byte pertama dari sebuah file, bukan berdasarkan jumlah baris.

Contoh: Menampilkan 20 Byte Pertama
```bash
head -c 20 logfile.txt
```
**Hasilnya:**
```text
line 01
line 02
line
```
Hasil tersebut berakhir di tengah baris ketiga karena setiap karakter baris baru (*newline*) juga dihitung sebagai satu byte.

#### E. Menampilkan Beberapa File (Multiple Files)
Perintah `head` dapat digunakan untuk menampilkan bagian awal dari beberapa file sekaligus. Secara default, nama setiap file akan dicetak sebagai header sebelum isi masing-masing file.

Contoh: Menampilkan 3 Baris Pertama dari Beberapa File
```bash
head -n 3 logfile.txt logfile2.txt
```
**Hasilnya:**
```text
==> logfile.txt <==
line 01
line 02
line 03

==> logfile2.txt <==
line 01
line 02
line 03
```

#### F. Menyembunyikan Header (-q)
Opsi `-q` digunakan untuk menyembunyikan pencetakan header ketika beberapa file diproses secara bersamaan. Opsi ini berguna ketika pengguna ingin melihat isi beberapa file tanpa menampilkan nama masing-masing file.

Contoh: Menyembunyikan Header
```bash
head -q -n 3 logfile.txt logfile2.txt
```
**Hasilnya:**
```text
line 01
line 02
line 03
line 01
line 02
line 03
```

#### G. Penggunaan Umum (Common Uses)
Perintah `head` umumnya digunakan untuk keperluan berikut:
- Melihat pratinjau bagian awal file untuk memahami strukturnya.
- Memeriksa isi file secara cepat tanpa harus membuka seluruh bagian file.
- Mengambil informasi header dari sebuah file data.

## Attribute
**- '-n [number]'**
— Menampilkan sejumlah `[number]` baris pertama dari file.

**- '-c [number]'**
— Menampilkan sejumlah `[number]` byte pertama dari file.

**- '-q'**
— Menyembunyikan pencetakan header nama file ketika memproses beberapa file sekaligus.

## Example

Contoh-contoh berikut menggunakan sampel daftar item. Contoh 1 hingga 3 menggunakan file `daftar_a.txt`, sedangkan contoh 4 dan 5 menggunakan gabungan file `daftar_a.txt` dan `daftar_b.txt` (masing-masing baris diakhiri satu karakter baris baru).

Isi file `daftar_a.txt`:
```text
item 01
item 02
item 03
item 04
item 05
item 06
item 07
item 08
item 09
item 10
item 11
item 12
```

Isi file `daftar_b.txt`:
```text
item 13
item 14
item 15
item 16
```

### code snipet 1
Contoh berikut menampilkan 10 baris pertama dari file `daftar_a.txt` menggunakan perilaku bawaan perintah `head`.

```bash
head daftar_a.txt
```
**Hasilnya:**
```text
item 01
item 02
item 03
item 04
item 05
item 06
item 07
item 08
item 09
item 10
```

### code snipet 2
Contoh berikut menggunakan opsi `-n` untuk menampilkan 4 baris pertama dari file `daftar_a.txt`.

```bash
head -n 4 daftar_a.txt
```
**Hasilnya:**
```text
item 01
item 02
item 03
item 04
```

### code snipet 3
Contoh berikut menggunakan opsi `-c` untuk menampilkan 22 byte pertama dari file `daftar_a.txt`. Keluaran berhenti di tengah baris ketiga (`item 0`) karena karakter baris baru (*newline*) dihitung sebagai satu byte.

```bash
head -c 22 daftar_a.txt
```
**Hasilnya:**
```text
item 01
item 02
item 0
```

### code snipet 4
Contoh berikut menampilkan 2 baris pertama dari dua file sekaligus (`daftar_a.txt` dan `daftar_b.txt`), lengkap dengan header nama file secara default.

```bash
head -n 2 daftar_a.txt daftar_b.txt
```
**Hasilnya:**
```text
==> daftar_a.txt <==
item 01
item 02

==> daftar_b.txt <==
item 13
item 14
```

### code snipet 5
Contoh berikut menambahkan opsi `-q` untuk menampilkan 2 baris pertama dari file `daftar_a.txt` dan `daftar_b.txt` tanpa mencetak header nama masing-masing file.

```bash
head -q -n 2 daftar_a.txt daftar_b.txt
```
**Hasilnya:**
```text
item 01
item 02
item 13
item 14
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Technical Summary
- Perintah `head` digunakan untuk menampilkan bagian awal dari sebuah file, terutama untuk melihat pratinjau struktur awal file.
- Secara default, perintah `head` menampilkan 10 baris pertama dari sebuah file.
- Opsi yang dibahas meliputi `-n [number]` (menampilkan sejumlah baris pertama), `-c [number]` (menampilkan sejumlah byte pertama), dan `-q` (menyembunyikan header nama file saat memproses beberapa file sekaligus).
- Pada opsi `-c`, keluaran dapat berakhir di tengah baris karena setiap karakter baris baru (*newline*) turut dihitung sebagai satu byte.
- Saat memproses beberapa file sekaligus, `head` secara default mencetak nama file sebagai header (`==> namafile <==`) sebelum isi masing-masing file.
- Penggunaan umum perintah `head` meliputi pratinjau struktur awal file, pemeriksaan isi file secara cepat tanpa membukanya penuh, dan pengambilan informasi header dari file data.

## Spesifications
Informasi mengenai spesifikasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Compability
Informasi mengenai kompatibilitas tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Reference
- W3Schools. (n.d.). *Bash head command - Display the beginning*. https://www.w3schools.com/bash/bash_head.php
