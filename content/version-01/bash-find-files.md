---
date: 2026-12-28 18:02:00 +0700
title: Bash Find Files (find)
group: Bash
sorts: 4
terms: Programing
owner: Nur Fitriana Agustin
description: Cara cari file dan folder di terminal pakai perintah find di Bash beserta opsi-opsinya.
---

## General

Perintah `find` dipakai buat mencari file atau folder di dalam suatu direktori sekaligus seluruh subfolder di dalamnya. Kita bisa mencari berdasarkan nama, tipe, ukuran, umur file, bahkan langsung menjalankan perintah tertentu ke setiap file yang ketemu.

Semua contoh di bawah pakai struktur folder ini:
```text
project/
  index.html
  style.css
  notes.txt
  README.TXT
  logs/
    app.log
  scripts/
    build.sh
    test.sh
```

Argumen pertama yang berupa titik (`.`) artinya `find` mulai mencari dari folder tempat kita berada sekarang.

## Attribute

Opsi-opsi yang ada di perintah `find`:

* `-name` buat mencocokkan nama file secara *case-sensitive* (huruf besar dan kecil dibedakan).
* `-iname` sama seperti `-name`, tapi mengabaikan huruf besar atau kecil (*case-insensitive*).
* `-type f` / `-type d` buat menyaring hasil agar cuma menampilkan file (`f`) atau folder (`d`).
* `-maxdepth` buat membatasi seberapa dalam pencarian masuk ke subfolder (`-maxdepth 1` berarti cuma cek folder aktif saja).
* `-size` buat nyari berdasarkan ukuran file (pakai `+` untuk lebih besar, `-` untuk lebih kecil; `k` kilobyte, `M` megabyte).
* `-mtime` buat nyari berdasarkan kapan terakhir file diubah dalam hitungan hari (`-7` berarti kurang dari 7 hari lalu).
* `-exec` buat menjalankan perintah lain ke tiap file yang ketemu. Tanda `{}` bakal diganti jadi nama file, lalu ditutup pakai `\;`.
* `-delete` buat langsung menghapus setiap file yang cocok dengan pencarian.

## Example

### code snipet 1
Cari semua file `.txt` pakai `-name` (bungkus pola pakai tanda kutip biar `*` nggak diproses duluan oleh Bash):
```bash
[user@localhost] $ find . -name "*.txt"
./notes.txt
```

### code snipet 2
Cari file tanpa peduli huruf besar atau kecil pakai `-iname`:
```bash
[user@localhost] $ find . -iname "*.txt"
./README.TXT
./notes.txt
```

### code snipet 3
Cari folder saja, atau gabungkan filter tipe file dengan nama:
```bash
[user@localhost] $ find . -type d
.
./scripts
./logs

[user@localhost] $ find . -type f -name "*.sh"
./scripts/test.sh
./scripts/build.sh
```

### code snipet 4
Batasi kedalaman pencarian di folder aktif saja, plus contoh cari berdasarkan ukuran dan waktu ubah:
```bash
[user@localhost] $ find . -maxdepth 1 -type f
./README.TXT
./notes.txt
./style.css
./index.html

[user@localhost] $ find . -type f -size +10M
[user@localhost] $ find . -type f -mtime -7
```

### code snipet 5
Jalankan perintah tambahan ke tiap hasil (`-exec`) atau hapus file yang cocok (`-delete`):
```bash
[user@localhost] $ find . -name "*.sh" -exec wc -l {} \;
1 ./scripts/test.sh
1 ./scripts/build.sh

[user@localhost] $ find . -name "*.log" -delete
```

## Security and Privacy

Hati-hati waktu pakai opsi `-delete`, karena `find` langsung menghapus file tanpa bertanya dulu. Biasakan jalankan perintah yang sama tanpa `-delete` terlebih dahulu buat ngecek file mana saja yang bakal kena hapus. Selain itu, jangan lupa pakai tanda kutip di pola *wildcard* seperti `"*.txt"` biar nggak langsung diekspansi oleh Bash sebelum dibaca `find`.

## Technical Summary

Perintah `find` menelusuri struktur pohon direktori secara rekursif mulai dari *path* awal yang diberikan. Setiap file atau folder yang dilewati diuji terhadap syarat yang ditulis—mulai dari pola nama (`-name`/`-iname`), tipe objek (`-type`), ukuran (`-size`), sampai waktu modifikasi (`-mtime`). Kalau pakai `-exec`, perintah lanjutan itu bakal dieksekusi satu per satu memakai nama *path* yang menggantikan `{}`.

## Spesifications

* **Nama Perintah:** `find`
* **Sintaks:** `find [lokasi_awal] [opsi] [kriteria]`
* **Kategori:** Manajemen File & Folder (*Bash Commands*)
* **Opsi:** `-name`, `-iname`, `-type`, `-maxdepth`, `-size`, `-mtime`, `-exec`, `-delete`
* **Output:** Daftar *path* file atau folder yang cocok, satu baris per item.

## Compability

| Lingkungan / OS | Status | Catatan |
| :--- | :--- | :--- |
| Linux (GNU Bash) | Didukung | Bawaan di semua distro Linux. |
| macOS (Terminal) | Didukung | Tersedia bawaan; sebagian perilaku opsi ikut standar BSD `find`. |
| Windows (Git Bash / WSL) | Didukung | Jalan di lingkungan Unix/Linux. |
| Windows (PowerShell / CMD) | Berbeda | Di Windows `find` fungsinya cari teks di dalam file, bukan cari nama file. |

## Reference

* W3Schools. (n.d.). *Bash find Command - Search for Files*. https://www.w3schools.com/bash/
