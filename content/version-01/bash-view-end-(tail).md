---
date: 2026-12-28T09:00:00+07:00
title: "Bash View End (tail)"
group: "bash"
sorts: 5
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "Dokumentasi materi bash tail berdasarkan page 20"
---

## General
### Penggunaan Perintah tail
Perintah `tail` digunakan untuk menampilkan bagian akhir dari sebuah file. Perintah ini berguna untuk melihat bagian terakhir file log maupun file lain yang sedang mengalami pembaruan secara langsung (*real-time*).

#### A. Sintaks Dasar (Syntax)
Sintaks dasar untuk menggunakan perintah `tail` adalah:
```bash
tail [OPTION]... [FILE]...
```
Contoh:
```bash
tail logfile.txt
```
**Hasilnya:**
```text
line 91
line 92
line 93
line 94
line 95
line 96
line 97
line 98
line 99
line 100
```

#### B. Opsi (Options)
Perintah `tail` memiliki beberapa opsi untuk mengatur bagian file yang ingin ditampilkan maupun cara kerjanya, yaitu:

**- '-n [number]':**
Menampilkan sejumlah `[number]` baris terakhir dari file.

**- '-f':**
Mengikuti perubahan pada file seiring bertambahnya ukuran file, berguna untuk memantau file log.

**- '-c [number]':**
Menampilkan sejumlah `[number]` byte terakhir dari file.

**- '--pid=[pid]':**
Menghentikan proses `tail` setelah proses dengan PID yang ditentukan selesai.

**- '--retry':**
Terus mencoba membuka file meskipun file tersebut belum dapat diakses.

#### C. Menampilkan Jumlah Baris Tertentu (-n [number])
Opsi `-n` digunakan untuk menentukan jumlah baris terakhir yang ingin ditampilkan. Secara default, perintah `tail` menampilkan 10 baris terakhir dari sebuah file.

Contoh: Menampilkan 5 Baris Terakhir
```bash
tail -n 5 logfile.txt
```
**Hasilnya:**
```text
line 96
line 97
line 98
line 99
line 100
```

#### D. Mengikuti Perubahan File (-f)
Opsi `-f` digunakan untuk mengikuti perkembangan isi file seiring bertambahnya ukuran file. Opsi ini berguna ketika ingin memantau perubahan pada file log secara langsung (*real-time*).

Contoh: Memantau File Log
```bash
tail -f logfile.txt
```
**Hasilnya:**
```text
line 91
line 92
line 93
line 94
line 95
line 96
line 97
line 98
line 99
line 100
line 101
```

#### E. Menampilkan Jumlah Byte Tertentu (-c [number])
Opsi `-c` digunakan untuk menampilkan sejumlah byte terakhir dari sebuah file, bukan berdasarkan jumlah baris.

Contoh: Menampilkan 20 Byte Terakhir
```bash
tail -c 20 logfile.txt
```
**Hasilnya:**
```text
98
line 99
line 100
```
Bagian 20 byte terakhir dimulai dari tengah baris `line 98` karena setiap karakter baris baru (*newline*) juga dihitung sebagai satu byte.

#### F. Menghentikan Proses Berdasarkan PID (--pid=[pid])
Opsi `--pid` digunakan untuk menghentikan proses `tail` ketika proses dengan PID yang ditentukan berakhir. Opsi ini berguna untuk mengakhiri pemantauan file setelah proses yang berkaitan selesai.

Contoh: Menghentikan Pemantauan Setelah Proses Berakhir
```bash
tail -f --pid=1234 logfile.txt
```
**Hasilnya:**
```text
line 91
line 92
line 93
...
```

#### G. Mencoba Membuka File Kembali (--retry)
Opsi `--retry` membuat perintah `tail` terus mencoba membuka file meskipun file tersebut belum dapat diakses. Opsi ini berguna untuk file yang tidak tersedia sementara waktu.

Untuk terus mengikuti file yang belum tersedia, gunakan opsi `-F`. Opsi ini setara dengan `--follow=name --retry`, yaitu menunggu sampai file muncul kemudian mulai mengikuti perubahannya.

Contoh: Mencoba Membuka File Kembali
```bash
tail -F logfile.txt
```
**Hasilnya:**
```text
tail: cannot open 'logfile.txt' for reading: No such file or directory
tail: 'logfile.txt' has appeared; following new file
line 91
line 92
line 93
...
```

#### H. Kasus Penggunaan (Use Cases)
Beberapa situasi umum yang membuat perintah `tail` berguna antara lain:
- Memantau log server untuk mendeteksi masalah secara langsung (*real-time*).
- Memeriksa entri terbaru dalam file yang terus diperbarui.
- Melakukan *debugging* aplikasi dengan meninjau entri log terbaru.

## Attribute
**- '-n [number]'**
— Menampilkan sejumlah `[number]` baris terakhir dari file.

**- '-f'**
— Mengikuti perubahan pada file seiring bertambahnya ukuran file, berguna untuk memantau file log.

**- '-c [number]'**
— Menampilkan sejumlah `[number]` byte terakhir dari file.

**- '--pid=[pid]'**
— Menghentikan proses `tail` setelah proses dengan PID yang ditentukan selesai.

**- '--retry'**
— Terus mencoba membuka file meskipun file tersebut belum dapat diakses.

## Example

Contoh-contoh berikut menggunakan sampel berupa catatan log aplikasi. Semua perintah menggunakan file sampel `log_aplikasi.txt` berikut (dengan satu karakter baris baru pada setiap akhir baris termasuk baris terakhir):
```text
log 01
log 02
log 03
log 04
log 05
log 06
log 07
log 08
log 09
log 10
log 11
log 12
```

### code snipet 1
Contoh berikut menggunakan opsi `-n` untuk menampilkan 4 baris terakhir dari file `log_aplikasi.txt`.

```bash
tail -n 4 log_aplikasi.txt
```
**Hasilnya:**
```text
log 09
log 10
log 11
log 12
```

### code snipet 2
Contoh berikut menggunakan opsi `-f` untuk memantau penambahan baris baru pada file `log_aplikasi.txt` secara *real-time* (dimulai dari 10 baris terakhir, lalu menampilkan `log 13` saat baris tersebut ditambahkan).

```bash
tail -f log_aplikasi.txt
```
**Hasilnya:**
```text
log 03
log 04
log 05
log 06
log 07
log 08
log 09
log 10
log 11
log 12
log 13
```

### code snipet 3
Contoh berikut menggunakan opsi `-c` untuk menampilkan 17 byte terakhir dari file `log_aplikasi.txt`. Output dimulai dari tengah baris `log 10` karena setiap karakter baris baru (*newline*) dihitung sebagai satu byte.

```bash
tail -c 17 log_aplikasi.txt
```
**Hasilnya:**
```text
10
log 11
log 12
```

### code snipet 4
Contoh berikut menggabungkan opsi `-f` dan `--pid` agar pemantauan file `log_aplikasi.txt` otomatis berhenti ketika proses dengan PID `5678` berakhir.

```bash
tail -f --pid=5678 log_aplikasi.txt
```
**Hasilnya:**
```text
log 03
log 04
log 05
...
```

### code snipet 5
Contoh berikut menggunakan opsi `-F` (setara dengan `--follow=name --retry`) untuk terus menunggu file `log_aplikasi.txt` saat file tersebut belum tersedia, lalu otomatis mengikuti isinya begitu file muncul.

```bash
tail -F log_aplikasi.txt
```
**Hasilnya:**
```text
tail: cannot open 'log_aplikasi.txt' for reading: No such file or directory
tail: 'log_aplikasi.txt' has appeared; following new file
log 03
log 04
log 05
...
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Technical Summary
- Perintah `tail` digunakan untuk menampilkan bagian akhir dari sebuah file, terutama untuk memantau file log atau file yang diperbarui secara *real-time*.
- Sintaks dasar perintah adalah `tail [OPTION]... [FILE]...`, dan secara default `tail` menampilkan 10 baris terakhir dari file.
- Opsi yang dibahas meliputi `-n [number]` (menampilkan sejumlah baris terakhir), `-f` (mengikuti penambahan isi file secara *real-time*), `-c [number]` (menampilkan sejumlah byte terakhir), `--pid=[pid]` (menghentikan proses setelah PID terkait berakhir), dan `--retry` (terus mencoba membuka file yang belum dapat diakses).
- Pada opsi `-c`, keluaran dapat dimulai dari tengah baris karena karakter baris baru (*newline*) turut dihitung sebagai satu byte.
- Opsi `-F` setara dengan `--follow=name --retry`, yaitu menunggu sampai file muncul kembali lalu mulai mengikuti perubahan isinya.
- Kasus penggunaan utama meliputi pemantauan log server secara *real-time*, pemeriksaan entri terbaru pada file yang terus diperbarui, dan *debugging* aplikasi melalui catatan log terbaru.

## Spesifications
Informasi mengenai spesifikasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Compability
Informasi mengenai kompatibilitas tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Reference
- W3Schools. (n.d.). *Bash tail command - Display last part of files*. https://www.w3schools.com/bash/bash_tail.php
