---
date: 2026-12-29T09:00:00+07:00
title: Bash List Processes (top)
group: Bash
sorts: 2
terms: Programing
owner: Naila Islamiyati
description: Dokumentasi perintah Bash top untuk menampilkan dan memantau proses Linux secara real-time.
---

## General

Perintah `top` digunakan untuk menampilkan proses atau tugas yang sedang berjalan pada sistem Linux.

Perintah ini merupakan alat yang berguna untuk memantau kinerja sistem secara langsung (real-time).

Informasi yang ditampilkan meliputi waktu sistem berjalan, jumlah tugas, penggunaan CPU, penggunaan memori, serta daftar proses yang sedang berjalan.

## Attribute

Hasil keluaran dari perintah `top` terdiri dari beberapa informasi dan kolom yang menunjukkan kondisi proses pada sistem, yaitu:

- **PID (Process ID):** Nomor identitas unik untuk setiap proses.
- **USER:** Akun pengguna yang memiliki proses tersebut.
- **PR:** Tingkat prioritas suatu proses.
- **NI (Nice Value):** Nilai yang memengaruhi prioritas penjadwalan proses.
- **VIRT:** Ukuran memori virtual yang digunakan oleh proses.
- **RES:** Ukuran memori fisik yang digunakan oleh proses dan tidak dipindahkan ke swap.
- **SHR:** Ukuran memori bersama yang digunakan oleh proses.
- **S:** Status proses, contohnya S untuk sleeping dan R untuk running.
- **%CPU:** Persentase penggunaan CPU.
- **%MEM:** Persentase penggunaan memori.
- **TIME+:** Total waktu CPU yang digunakan proses sejak dimulai.
- **COMMAND:** Perintah yang digunakan untuk memulai proses.

Perintah `top` memiliki beberapa opsi untuk mengubah cara kerjanya:

- `-d`: Mengatur waktu jeda antara pembaruan informasi.
- `-p`: Memantau PID tertentu.
- `-u`: Menampilkan tugas dari pengguna tertentu.
- `-n`: Mengatur jumlah pengulangan sebelum perintah `top` berhenti.
- `-b`: Menjalankan perintah dalam mode batch.

## Example

### Code Snippet 1: Basic Usage

Perintah `top` digunakan untuk menampilkan proses atau tugas Linux yang sedang berjalan beserta informasi kinerja sistem secara langsung.

**Kode:**

```bash
top
```

**Contoh output:**

```text
top - 08:11:30 up 18:53,  1 user,  load average: 0.14, 0.21, 0.29
Tasks:  98 total,   1 running,  97 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.7 us,  0.3 sy,  0.0 ni, 98.7 id,  0.3 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem :  8176588 total,  5869188 free,  1256228 used,  1051172 buff/cache
KiB Swap:  2097148 total,  2097148 free,        0 used.  6352280 avail Mem

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
 1234 user      20   0  123456  12345   1234 S   0.3  0.2   0:01.23 bash
 5678 user      20   0  234567  23456   2345 S   0.5  0.3   0:02.34 python
 9101 user      20   0  345678  34567   3456 S   0.7  0.4   0:03.45 node
```

### Code Snippet 2: Set Update Interval

Opsi `-d` digunakan untuk mengatur waktu jeda antara pembaruan informasi. Pada contoh berikut, perintah `top` akan memperbarui informasi setiap 5 detik.

**Kode:**

```bash
top -d 5
```

**Contoh output:**

```text
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
 1234 user      20   0  123456  12345   1234 S   0.3  0.2   0:01.23 bash
 5678 user      20   0  234567  23456   2345 S   0.5  0.3   0:02.34 python
 9101 user      20   0  345678  34567   3456 S   0.7  0.4   0:03.45 node
```

Tampilan layar terlihat sama seperti penggunaan perintah `top` biasa, tetapi informasi diperbarui setiap 5 detik, bukan setiap 3 detik.

### Code Snippet 3: Monitor Specific PIDs

Opsi `-p` digunakan untuk memantau proses berdasarkan nomor PID tertentu.

**Kode:**

```bash
top -p 1234
```

**Contoh output:**

```text
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
 1234 user      20   0  123456  12345   1234 S   0.3  0.2   0:01.23 bash
```

Perintah tersebut hanya menampilkan proses dengan PID 1234.

### Code Snippet 4: Show Tasks for a Specific User

Opsi `-u` digunakan untuk menampilkan tugas atau proses yang dimiliki oleh pengguna tertentu.

**Kode:**

```bash
top -u user
```

**Contoh output:**

```text
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
 1234 user      20   0  123456  12345   1234 S   0.3  0.2   0:01.23 bash
 5678 user      20   0  234567  23456   2345 S   0.5  0.3   0:02.34 python
 9101 user      20   0  345678  34567   3456 S   0.7  0.4   0:03.45 node
```

Hanya proses yang dimiliki oleh pengguna `user` yang ditampilkan.

### Code Snippet 5: Set Number of Iterations

Opsi `-n` digunakan untuk menentukan jumlah pengulangan sebelum perintah `top` berhenti secara otomatis.

**Kode:**

```bash
top -n 2
```

**Contoh output:**

```text
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
 1234 user      20   0  123456  12345   1234 S   0.3  0.2   0:01.23 bash
 5678 user      20   0  234567  23456   2345 S   0.5  0.3   0:02.34 python
 9101 user      20   0  345678  34567   3456 S   0.7  0.4   0:03.45 node
```

Perintah `top` akan menampilkan informasi sebanyak dua kali, kemudian berhenti secara otomatis.

### Code Snippet 6: Batch Mode Operation

Opsi `-b` digunakan untuk menjalankan perintah `top` dalam mode batch. Mode ini sesuai untuk mengirimkan hasil keluaran ke program atau file lain.

**Kode:**

```bash
top -b -n 1
```

**Contoh output:**

```text
top - 08:11:33 up 18:53,  1 user,  load average: 0.14, 0.21, 0.29
Tasks:  98 total,   1 running,  97 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.7 us,  0.3 sy,  0.0 ni, 98.7 id,  0.3 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem :  8176588 total,  5869188 free,  1256228 used,  1051172 buff/cache
KiB Swap:  2097148 total,  2097148 free,        0 used.  6352280 avail Mem

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
 1234 user      20   0  123456  12345   1234 S   0.3  0.2   0:01.23 bash
 5678 user      20   0  234567  23456   2345 S   0.5  0.3   0:02.34 python
 9101 user      20   0  345678  34567   3456 S   0.7  0.4   0:03.45 node
```

Perintah `top -b -n 1` menggabungkan dua opsi, yaitu mode batch dan satu kali pengulangan. Setelah menampilkan hasil sebanyak satu kali, perintah akan berhenti.

## Security and Privacy

Perintah `top` digunakan untuk memantau proses dan penggunaan sumber daya sistem. Informasi yang ditampilkan dapat mencakup nama pengguna dan proses yang sedang berjalan.

## Technical Summary

Perintah `top` digunakan untuk menampilkan dan memantau proses Linux secara real-time.

Informasi yang ditampilkan meliputi identitas proses, pengguna, prioritas, penggunaan memori, status proses, persentase penggunaan CPU, dan waktu penggunaan CPU.

Perintah `top` memiliki beberapa opsi, yaitu `-d`, `-p`, `-u`, `-n`, dan `-b`. Opsi tersebut memungkinkan pengguna mengatur interval pembaruan, memantau PID tertentu, menampilkan proses pengguna tertentu, menentukan jumlah pengulangan, serta menjalankan perintah dalam mode batch.

## Spesifications

| Opsi | Fungsi |
|---|---|
| `top` | Menampilkan proses Linux yang sedang berjalan. |
| `-d` | Mengatur waktu jeda pembaruan informasi. |
| `-p` | Memantau PID tertentu. |
| `-u` | Menampilkan proses pengguna tertentu. |
| `-n` | Mengatur jumlah pengulangan. |
| `-b` | Menjalankan perintah dalam mode batch. |
| `-b -n 1` | Menjalankan mode batch dengan satu kali pengulangan. |

## Compability

| Komponen | Keterangan |
|---|---|
| Sistem yang dibahas | Linux |
| Perintah | `top` |
| Fungsi | Pemantauan proses dan kinerja sistem |
| Informasi | CPU, memori, dan proses |
| Opsi | `-d`, `-p`, `-u`, `-n`, `-b` |

## Reference

W3Schools. (n.d.). *Bash top command - Display Linux tasks*. https://www.w3schools.com/bash/bash_top.php
