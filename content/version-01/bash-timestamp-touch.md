---
date: 2026-12-28 17:28:00 +0700
title: Bash Timestamp (touch)
group: Bash
sorts: 2
terms: Programing
owner: Nur Fitriana Agustin
description: Cara ubah timestamp file dan bikin file kosong di Bash pakai perintah touch.
---

## General

Perintah `touch` di Bash fungsinya buat memperbarui *timestamp* (waktu akses dan modifikasi) sebuah file. Selain itu, kalau file yang kita tulis namanya ternyata belum ada, `touch` bakal otomatis bikin file kosong baru dengan nama tersebut. Biasanya ini kepakai buat bikin file *placeholder* atau sekadar update waktu file biar terbaca ulang sama sistem *build*.

Cara pakainya simpel, tinggal ketik `touch filename`.

## Attribute

Ada empat opsi dasar yang sering dipakai di `touch`:

* `-a` cuma mengubah *access time* (waktu terakhir file dibaca/dibuka).
* `-m` cuma mengubah *modification time* (waktu terakhir isi file diubah).
* `-t` buat mengatur *timestamp* ke tanggal dan jam tertentu secara manual.
* `-c` supaya `touch` tidak bikin file baru kalau file yang dicari ternyata memang tidak ada.

## Example

### code snipet 1
Update *timestamp* atau bikin file kosong baru:
```bash
[user@localhost] $ touch file.txt
```

### code snipet 2
Ubah *access time* saja pakai `-a`:
```bash
[user@localhost] $ touch -a file.txt
```

### code snipet 3
Ubah *modification time* saja pakai `-m`:
```bash
[user@localhost] $ ls -l
-rw-r--r-- 1 user 197609 208 Apr  9 06:24 my_file.txt
[user@localhost] $ touch -m my_file.txt
[user@localhost] $ ls -l
-rw-r--r-- 1 user 197609 208 Apr  9 08:25 my_file.txt
```

### code snipet 4
Set *timestamp* ke waktu tertentu pakai `-t`:
```bash
[user@localhost] $ ls -l
-rw-r--r-- 1 user 197609 208 Apr  9 06:24 my_file.txt
[user@localhost] $ touch -t 202501010000 my_file.txt
[user@localhost] $ ls -l
-rw-r--r-- 1 user 197609 208 Jan  1 00:00 my_file.txt
```

### code snipet 5
Pakai `-c` biar tidak bikin file baru, dan pakai *wildcard* buat update banyak file sekaligus:
```bash
[user@localhost] $ touch -c non_existent_file.txt
[user@localhost] $ touch *.txt
```

## Security and Privacy

Kalau niatnya cuma mau update waktu pada file yang sudah ada, biasakan tambahin opsi `-c`. Ini penting biar kita tidak sengaja bikin file kosong sampah gara-gara typo nama file. Selain itu, hati-hati juga pas pakai *wildcard* seperti `touch *.txt`, soalnya perintah itu bakal langsung ngubah *timestamp* semua file `.txt` yang ada di folder tersebut tanpa konfirmasi.

## Technical Summary

Saat dijalankan, `touch` langsung mengakses metadata *inode* dari file yang dituju buat mengubah nilai `atime` (*access time*) dan `mtime` (*modification time*). Kalau file-nya belum ada dan kita nggak pakai `-c`, sistem langsung bikin file kosong ukuran 0 byte. Untuk opsi `-t`, format angkanya selalu `YYYYMMDDhhmm`—jadi `202501010000` itu artinya 1 Januari 2025 jam 00:00.

## Spesifications

* **Nama Perintah:** `touch`
* **Sintaks:** `touch [opsi] nama_file`
* **Kategori:** Manajemen File (*Bash Commands*)
* **Opsi:** `-a`, `-m`, `-t`, `-c`
* **Wildcard:** Mendukung pola seperti `*.txt`.

## Compability

| Lingkungan / OS | Status | Catatan |
| :--- | :--- | :--- |
| Linux (GNU Bash) | Didukung | Bawaan di semua distro Linux. |
| macOS (Terminal) | Didukung | Opsi `-a`, `-m`, `-t`, `-c` jalan normal. |
| Windows (Git Bash / WSL) | Didukung | Jalan di lingkungan Unix/Linux. |
| Windows (PowerShell / CMD) | Tidak Ada | Tidak tersedia bawaan; alternatifnya `New-Item` di PowerShell. |

## Reference

* W3Schools. (n.d.). *Bash touch Command - Change File Timestamps*. https://www.w3schools.com/bash/
