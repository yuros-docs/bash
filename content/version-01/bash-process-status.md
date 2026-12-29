---
date: 2026-12-29T09:00:00+07:00
title: Bash Process Status (ps)
group: Bash
sorts: 1
terms: Programing
owner: Naila Islamiyati
description: Dokumentasi perintah Bash ps untuk menampilkan ringkasan proses yang sedang berjalan pada sistem.
---

## General

Perintah `ps` (Process Status) digunakan untuk menampilkan gambaran atau ringkasan proses-proses yang sedang berjalan pada sistem.

Perintah ini merupakan alat yang berguna untuk memantau dan mengelola proses pada sistem.

Contoh dalam materi ini berasal dari sistem yang sama. Pengguna bernama `user` sedang menjalankan Bash dan sebuah skrip Python dalam satu terminal (`pts/0`), serta server Node.js yang berjalan di latar belakang tanpa terminal.

## Attribute

Hasil keluaran dari perintah `ps` terdiri dari beberapa kolom yang menunjukkan informasi berbeda mengenai proses pada sistem, yaitu:

- **PID (Process ID):** Identitas proses berupa nomor unik untuk setiap proses.
- **TTY (Terminal Type):** Jenis terminal yang berkaitan dengan proses.
- **TIME:** Total waktu CPU yang digunakan oleh proses.
- **CMD (Command):** Perintah yang digunakan untuk memulai proses.

Perintah `ps` memiliki beberapa opsi untuk mengubah cara kerjanya:

- `-e`: Menampilkan seluruh proses.
- `-f`: Menampilkan informasi secara terperinci.
- `-u`: Menampilkan proses dari pengguna tertentu.
- `-a`: Menampilkan seluruh proses yang memiliki terminal.
- `-x`: Menampilkan proses yang tidak memiliki terminal.

## Example

### Code Snippet 1: Basic Usage

Perintah `ps` digunakan untuk menampilkan gambaran proses yang sedang berjalan pada terminal saat ini, termasuk perintah `ps` itu sendiri.

**Kode:**

```bash
ps
```

**Contoh output:**

```text
PID   TTY      TIME     CMD
1234  pts/0    00:00:01 bash
5678  pts/0    00:00:02 python
9200  pts/0    00:00:00 ps
```

### Code Snippet 2: Show All Processes

Opsi `-e` digunakan untuk menampilkan seluruh proses yang sedang berjalan pada sistem.

**Kode:**

```bash
ps -e
```

**Contoh output:**

```text
PID   TTY      TIME     CMD
1     ?        00:00:02 systemd
1234  pts/0    00:00:01 bash
5678  pts/0    00:00:02 python
9101  ?        00:00:03 node
9200  pts/0    00:00:00 ps
```

Keterangan: Tanda `?` pada kolom TTY menunjukkan bahwa proses tersebut tidak memiliki terminal.

### Code Snippet 3: Show Detailed Information

Opsi `-f` digunakan untuk menampilkan informasi proses secara lebih terperinci.

**Kode:**

```bash
ps -f
```

**Keterangan:**

Perintah ini menampilkan informasi proses dengan format yang lebih lengkap dibandingkan penggunaan dasar `ps`.

### Code Snippet 4: Show Processes for a Specific User

Opsi `-u` digunakan untuk menampilkan proses dari pengguna tertentu.

**Kode:**

```bash
ps -u user
```

**Keterangan:**

Perintah ini digunakan untuk melihat proses yang dijalankan oleh pengguna bernama `user`.

### Code Snippet 5: Show Processes Without a Terminal

Opsi `-x` digunakan untuk menampilkan proses yang tidak memiliki terminal.

**Kode:**

```bash
ps -x
```

**Keterangan:**

Perintah ini digunakan untuk menampilkan proses yang berjalan tanpa terminal pengendali.

## Security and Privacy

Perintah ini digunakan untuk menampilkan informasi proses yang berjalan pada sistem. Penggunaannya perlu disesuaikan dengan hak akses yang dimiliki.

## Technical Summary

Perintah `ps` merupakan perintah Bash yang digunakan untuk menampilkan informasi mengenai proses yang sedang berjalan pada sistem.

Informasi yang ditampilkan meliputi PID, TTY, TIME, dan CMD. Perintah ini juga menyediakan beberapa opsi, yaitu `-e`, `-f`, `-u`, `-a`, dan `-x` untuk menampilkan informasi proses dengan cara yang berbeda.

## Spesifications

| Opsi | Fungsi |
|---|---|
| `ps` | Menampilkan proses pada terminal saat ini. |
| `-e` | Menampilkan seluruh proses. |
| `-f` | Menampilkan informasi secara terperinci. |
| `-u` | Menampilkan proses pengguna tertentu. |
| `-a` | Menampilkan proses yang memiliki terminal. |
| `-x` | Menampilkan proses yang tidak memiliki terminal. |

## Compability

| Komponen | Keterangan |
|---|---|
| Lingkungan | Bash |
| Perintah | `ps` |
| Kegunaan | Memantau proses sistem |
| Opsi | `-e`, `-f`, `-u`, `-a`, `-x` |

## Reference
W3Schools. (n.d.). Bash ps command - Snapshot of current processes. https://www.w3schools.com/bash/bash_ps.php
