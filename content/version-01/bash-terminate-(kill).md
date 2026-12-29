---
date: 2026-12-29T09:00:00+07:00
title: Bash Terminate (kill)
group: Bash
sorts: 6
terms: Programing
owner: Naila Islamiyati
description: Mempelajari perintah kill untuk menghentikan proses dan mengirimkan sinyal pada proses di sistem operasi Unix-like.
---

## General

Perintah `kill` digunakan untuk menghentikan proses yang sedang berjalan pada sistem operasi Unix-like. Perintah ini berguna untuk mengelola sumber daya sistem agar proses yang tidak diperlukan atau tidak merespons tidak terus berjalan.

Perintah `kill` umumnya digunakan untuk:
- Menghentikan proses yang tidak merespons.
- Mengelola sumber daya sistem dengan menghentikan proses yang tidak diperlukan.
- Mengirimkan sinyal tertentu kepada proses untuk penanganan khusus.

Sintaks dasar:

```bash
kill [OPTION]... <pid>...
```

## Attribute

Perintah `kill` memiliki beberapa opsi yang dapat digunakan sesuai kebutuhan:

- `-9`: Menghentikan proses secara paksa dengan mengirimkan sinyal SIGKILL.
- `-l`: Menampilkan seluruh nama sinyal yang tersedia.
- `-s [signal]`: Menentukan sinyal yang akan dikirimkan kepada proses.

Sinyal SIGKILL (`-9`) menghentikan proses secara paksa tanpa memberikan kesempatan kepada proses untuk menyimpan data atau membersihkan file sementara. Oleh karena itu, sebaiknya coba perintah `kill` biasa terlebih dahulu.

## Example

### Code Snippet 1: Menghentikan Proses

```bash
kill 1234
```

Perintah tersebut mengirimkan sinyal penghentian standar kepada proses dengan PID 1234. Jika berhasil, proses akan berhenti.

### Code Snippet 2: Menghentikan Proses Secara Paksa

```bash
kill -9 1234
```

Perintah tersebut mengirimkan sinyal SIGKILL untuk menghentikan proses dengan PID 1234 secara paksa.

### Code Snippet 3: Menampilkan Nama Sinyal

```bash
kill -l
```

Output:

```text
1) SIGHUP       2) SIGINT       3) SIGQUIT      4) SIGILL       5) SIGTRAP
6) SIGABRT      7) SIGBUS       8) SIGFPE       9) SIGKILL     10) SIGUSR1
11) SIGSEGV     12) SIGUSR2     13) SIGPIPE     14) SIGALRM     15) SIGTERM
16) SIGSTKFLT   17) SIGCHLD     18) SIGCONT     19) SIGSTOP     20) SIGTSTP
21) SIGTTIN     22) SIGTTOU     23) SIGURG      24) SIGXCPU     25) SIGXFSZ
26) SIGVTALRM   27) SIGPROF     28) SIGWINCH    29) SIGIO       30) SIGPWR
31) SIGSYS      34) SIGRTMIN    35) SIGRTMIN+1  36) SIGRTMIN+2  37) SIGRTMIN+3
38) SIGRTMIN+4  39) SIGRTMIN+5  40) SIGRTMIN+6  41) SIGRTMIN+7  42) SIGRTMIN+8
43) SIGRTMIN+9  44) SIGRTMIN+10 45) SIGRTMIN+11 46) SIGRTMIN+12 47) SIGRTMIN+13
48) SIGRTMIN+14 49) SIGRTMIN+15 50) SIGRTMAX-14 51) SIGRTMAX-13 52) SIGRTMAX-12
53) SIGRTMAX-11 54) SIGRTMAX-10 55) SIGRTMAX-9  56) SIGRTMAX-8  57) SIGRTMAX-7
58) SIGRTMAX-6  59) SIGRTMAX-5  60) SIGRTMAX-4  61) SIGRTMAX-3  62) SIGRTMAX-2
63) SIGRTMAX-1  64) SIGRTMAX
```

Perintah tersebut menampilkan daftar nama sinyal yang tersedia pada sistem.

### Code Snippet 4: Mengirimkan Sinyal SIGTERM

```bash
kill -s SIGTERM 1234
```

Perintah tersebut mengirimkan sinyal SIGTERM kepada proses dengan PID 1234 untuk meminta proses berhenti.

### Code Snippet 5: Mengirimkan Sinyal SIGINT

```bash
kill -s SIGINT 1234
```

Perintah tersebut mengirimkan sinyal SIGINT kepada proses dengan PID 1234. Sinyal ini dapat digunakan untuk meminta proses menghentikan aktivitasnya.

**Catatan:** Angka `1234` merupakan contoh PID. Sebelum menjalankan perintah, pastikan PID yang digunakan benar dan merupakan proses yang memang ingin dihentikan.

## Security and Privacy

Perintah `kill` perlu digunakan dengan hati-hati karena dapat menghentikan proses yang sedang berjalan. Penggunaan opsi `-9` secara langsung dapat menyebabkan data yang belum tersimpan hilang. Sebaiknya gunakan perintah `kill` biasa terlebih dahulu.

## Technical Summary

Perintah `kill` berfungsi untuk menghentikan proses atau mengirimkan sinyal tertentu kepada proses berdasarkan Process ID (PID). Opsi yang tersedia dalam materi ini adalah `-9`, `-l`, dan `-s`.

## Spesifications

- **Nama Perintah:** `kill`
- **Fungsi:** Menghentikan proses dan mengirimkan sinyal.
- **Sistem Operasi:** Unix-like.
- **Sintaks:** `kill [OPTION]... <pid>...`
- **Opsi:** `-9`, `-l`, `-s [signal]`.

## Compability

| Komponen | Keterangan |
|---|---|
| Lingkungan | Sistem operasi berbasis Unix-like, seperti Linux dan Unix. |
| Perintah | `kill` |
| Kegunaan | Menghentikan proses berdasarkan Process ID (PID). |
| Opsi | `-9`, `-l`, `-s` |

## Reference

W3Schools. (n.d.). *Bash Terminate (kill)*. https://www.w3schools.com/bash/bash_kill.php
