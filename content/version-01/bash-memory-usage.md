---
date: 2026-12-29T09:00:00+07:00
title: Bash Memory Usage (free)
group: Bash
sorts: 5
terms: Programing
owner: Naila Islamiyati
description: Dokumentasi perintah Bash free untuk menampilkan penggunaan memori pada sistem.
---

## General

Perintah `free` digunakan untuk menampilkan jumlah memori yang tersedia dan yang sedang digunakan pada sistem.

Perintah ini berguna untuk memantau penggunaan memori dan mengelola sumber daya sistem.

## Attribute

Hasil keluaran dari perintah `free` menampilkan beberapa informasi mengenai penggunaan memori, yaitu:

- **Total:** Jumlah keseluruhan memori.
- **Used:** Jumlah memori yang sedang digunakan.
- **Free:** Jumlah memori yang masih kosong.
- **Shared:** Jumlah memori yang digunakan bersama.
- **Buff/cache:** Jumlah memori yang digunakan untuk buffer dan cache.
- **Available:** Perkiraan jumlah memori yang tersedia untuk digunakan oleh aplikasi.
- **Mem:** Informasi penggunaan memori utama (RAM).
- **Swap:** Informasi penggunaan memori swap.

Perintah `free` memiliki beberapa opsi untuk mengubah cara informasi ditampilkan:

- `-h`: Menampilkan ukuran memori dalam format yang mudah dibaca manusia.
- `-b`: Menampilkan ukuran memori dalam byte.
- `-k`: Menampilkan ukuran memori dalam kilobyte (KB).
- `-m`: Menampilkan ukuran memori dalam megabyte (MB).
- `-g`: Menampilkan ukuran memori dalam gigabyte (GB).
- `-s [interval]`: Menampilkan penggunaan memori secara berulang dalam interval tertentu.
- `-t`: Menampilkan jumlah total memori.

## Example

### Code Snippet 1: Basic Usage

Perintah `free -k` digunakan untuk menampilkan informasi penggunaan memori dalam satuan kilobyte (KB).

**Kode:**

```bash
free -k
```

**Contoh output:**

```text
              total        used        free      shared  buff/cache   available
Mem:        8176588     1256228     5869188      146532     1051172     6352280
Swap:       2097148           0     2097148
```

Contoh Try it Yourself pada W3Schools dijalankan pada server bersama. Oleh karena itu, angka yang ditampilkan dapat berbeda dan berubah setiap kali perintah dijalankan.

### Code Snippet 2: Show Memory in Human-Readable Format

Opsi `-h` digunakan untuk menampilkan ukuran memori dalam format yang mudah dibaca manusia, seperti KB, MB, atau GB.

**Kode:**

```bash
free -h
```

**Contoh output:**

```text
              total        used        free      shared  buff/cache   available
Mem:          7.8Gi       1.2Gi       5.6Gi       143Mi       1.0Gi       6.1Gi
Swap:         2.0Gi          0B       2.0Gi
```

Pada hasil keluaran tersebut, `Gi` menunjukkan gibibyte dan `Mi` menunjukkan mebibyte.

Tanpa menggunakan opsi ini, ukuran memori ditampilkan dalam kilobyte secara default.

### Code Snippet 3: Show Memory in Bytes

Opsi `-b` digunakan untuk menampilkan ukuran memori dalam satuan byte sehingga memberikan pengukuran yang lebih terperinci.

**Kode:**

```bash
free -b
```

**Contoh output:**

```text
              total        used        free      shared  buff/cache   available
Mem:     8372826112  1286377472  6010048512   150048768  1076400128  6504734720
Swap:    2147479552           0  2147479552
```

### Code Snippet 4: Show Memory in Kilobytes

Opsi `-k` digunakan untuk menampilkan ukuran memori dalam satuan kilobyte (KB).

Opsi ini merupakan perilaku default dari perintah `free`.

**Kode:**

```bash
free -k
```

**Contoh output:**

```text
              total        used        free      shared  buff/cache   available
Mem:        8176588     1256228     5869188      146532     1051172     6352280
Swap:       2097148           0     2097148
```

### Code Snippet 5: Show Memory in Megabytes

Opsi `-m` digunakan untuk menampilkan ukuran memori dalam satuan megabyte (MB). Satuan ini dapat mempermudah pembacaan kapasitas memori yang lebih besar.

**Kode:**

```bash
free -m
```

**Contoh output:**

```text
              total        used        free      shared  buff/cache   available
Mem:           7985        1227        5730         143        1026        6199
Swap:          2047           0        2047
```

### Code Snippet 6: Show Memory in Gigabytes

Opsi `-g` digunakan untuk menampilkan ukuran memori dalam satuan gigabyte (GB). Opsi ini berguna untuk sistem yang memiliki kapasitas memori besar.

**Kode:**

```bash
free -g
```

**Contoh output:**

```text
              total        used        free      shared  buff/cache   available
Mem:              7           1           5           0           1           6
Swap:             1           0           1
```

### Code Snippet 7: Continuously Display Memory Usage

Opsi `-s` digunakan untuk menampilkan informasi penggunaan memori secara terus-menerus dalam interval waktu tertentu.

**Kode:**

```bash
free -s 5
```

**Keterangan:**

Perintah tersebut akan memperbarui informasi penggunaan memori setiap 5 detik sehingga pengguna dapat memantau perubahan penggunaan memori dari waktu ke waktu.

### Code Snippet 8: Display Total Memory

Opsi `-t` digunakan untuk menambahkan baris yang menampilkan jumlah total memori, yaitu gabungan memori yang digunakan dan yang masih tersedia untuk RAM maupun swap.

**Kode:**

```bash
free -t
```

**Contoh output:**

```text
              total        used        free      shared  buff/cache   available
Mem:        8176588     1256228     5869188      146532     1051172     6352280
Swap:       2097148           0     2097148
Total:     10273736     1256228     7966336
```

Informasi total tersebut memberikan gambaran keseluruhan sumber daya memori pada sistem.

## Security and Privacy

Perintah `free` digunakan untuk menampilkan informasi penggunaan memori sistem, seperti RAM dan swap.

## Technical Summary

Perintah `free` digunakan untuk menampilkan informasi jumlah memori yang tersedia dan yang sedang digunakan pada sistem.

Informasi yang ditampilkan meliputi total memori, memori yang digunakan, memori kosong, shared memory, buffer/cache, dan available memory.

Perintah `free` memiliki beberapa opsi, yaitu `-h`, `-b`, `-k`, `-m`, `-g`, `-s`, dan `-t`. Opsi tersebut digunakan untuk mengatur satuan ukuran memori, menampilkan pembaruan berkala, serta menampilkan jumlah total memori.

## Spesifications

| Perintah/Opsi | Fungsi |
|---|---|
| `free -k` | Menampilkan penggunaan memori dalam KB. |
| `free -h` | Menampilkan ukuran memori dalam format yang mudah dibaca manusia. |
| `free -b` | Menampilkan penggunaan memori dalam byte. |
| `free -m` | Menampilkan penggunaan memori dalam MB. |
| `free -g` | Menampilkan penggunaan memori dalam GB. |
| `free -s 5` | Memperbarui informasi memori setiap 5 detik. |
| `free -t` | Menampilkan jumlah total memori. |

## Compability

| Komponen | Keterangan |
|---|---|
| Sistem yang dibahas | Linux |
| Perintah | `free` |
| Fungsi | Memantau penggunaan memori |
| Jenis memori | RAM dan Swap |
| Satuan ukuran | Byte, KB, MB, GB |
| Opsi | `-h`, `-b`, `-k`, `-m`, `-g`, `-s`, `-t` |

## Reference

W3Schools. (n.d.). *Bash free command - Display free and used memory*. https://www.w3schools.com/bash/bash_free.php
