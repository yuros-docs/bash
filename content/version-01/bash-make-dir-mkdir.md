---
date: 2026-12-28T17:46:00+07:00
title: Bash Make Dir (mkdir)
group: Bash
sorts: 3
terms: Programing
owner: Nur Fitriana Agustin
description: Cara bikin folder baru di terminal pakai perintah mkdir di Bash lengkap dengan opsinya.
---

## General

Perintah `mkdir` (singkatan dari *make directory*) dipakai buat bikin folder atau direktori baru langsung dari terminal. Ini cara paling praktis kalau kita mau mengelompokkan dan merapikan file ke dalam folder-folder terpisah.

Cara pakainya simpel, tinggal ketik `mkdir nama_direktori`.

## Attribute

Tiga opsi utama yang biasa dipakai di perintah `mkdir`:

* `-p` otomatis ikut bikin folder induk (*parent directory*) kalau folder tersebut memang belum ada.
* `-v` menampilkan pesan konfirmasi di terminal tiap kali folder selesai dibuat.
* `-m` buat langsung mengatur izin akses (*permissions*) folder pas folder itu dibuat.

## Example

### code snipet 1
Bikin satu folder baru biasa:
```bash
[user@localhost] $ mkdir new_directory
```

### code snipet 2
Bikin folder sekaligus folder induknya pakai `-p`:
```bash
[user@localhost] $ mkdir -p parent/child
```

### code snipet 3
Bikin folder sambil menampilkan pesan konfirmasinya di terminal pakai `-v`:
```bash
[user@localhost] $ mkdir -v new_directory
mkdir: created directory 'new_directory'
```

### code snipet 4
Bikin folder sambil langsung set izin aksesnya pakai `-m`:
```bash
[user@localhost] $ mkdir -m 755 new_directory
```

### code snipet 5
Membuat direktori baru beserta pesan konfirmasi di terminal menggunakan opsi `-v`:
```bash
[user@localhost] $ mkdir -v proyek-baru
mkdir: created directory 'proyek-baru'
```

## Security and Privacy

Kalau pakai opsi `-m` buat ngatur izin akses sejak awal, pastikan jangan asal kasih akses penuh (seperti `777`) ke folder yang isinya data penting. Nilai `755` biasanya sudah cukup aman buat pemakaian standar. Selain itu, cek dulu posisi folder aktif sebelum bikin folder bertingkat pakai `-p` biar strukturnya nggak salah tempat.

## Technical Summary

Saat dijalankan, `mkdir` meminta sistem operasi buat menambahkan entri direktori baru di *path* yang kita tulis. Kalau ditambah opsi `-p`, sistem bakal ngecek tiap tingkatan folder dari atas—kalau belum ada langsung dibuatkan tanpa memunculkan pesan error. Sementara itu, opsi `-m` langsung menerapkan izin akses dalam format angka oktal (seperti `755`) tepat waktu folder dibentuk.

## Specifications

* **Nama Perintah:** `mkdir` (*make directory*)
* **Sintaks:** `mkdir [opsi] nama_direktori`
* **Kategori:** Manajemen File & Folder (*Bash Commands*)
* **Opsi:** `-p`, `-v`, `-m`
* **Output:** Kosong secara bawaan kalau berhasil, kecuali kalau pakai `-v`.

## Compability

| Lingkungan / OS | Status | Catatan |
| :--- | :--- | :--- |
| Linux (GNU Bash) | Didukung | Bawaan di semua distro Linux. |
| macOS (Terminal) | Didukung | Opsi `-p`, `-v`, `-m` jalan normal. |
| Windows (Git Bash / WSL) | Didukung | Jalan di lingkungan Unix/Linux. |
| Windows (PowerShell / CMD) | Didukung | Perintah `mkdir` ada, tapi opsinya beda dengan Bash. |

## Reference

* W3Schools. (n.d.). *Bash mkdir Command - Make Directories*. https://www.w3schools.com/bash/
