---
date: 2026-12-29T10:46:52+07:00
title: "Bash Quiz pada W3Schools (25 Soal)"
group: "Shell Scripting"
sorts: 3
terms: "programing"
owner: Ahmad Aby Prasetyo
description: "Penjelasan lengkap 25 soal Bash Quiz W3Schools yang mencampur perintah dasar Bash, pengolahan teks, proses, arsip, izin file, alias, dan penjadwalan."
---

## General
Bash Quiz adalah kuis pilihan ganda Bash di W3Schools yang berisi 25 soal campuran dari semua topik, tanpa batas waktu. Isinya menguji perintah yang paling sering dipakai sehari-hari, seperti `cd`, `ls`, `pwd`, `mkdir`, `cat`, `cp`, dan `rm`, lalu naik ke `chmod`, `grep`, `wget`, `tail`, `head`, `ps`, `kill`, `man`, `zip`, `unzip`, `tar`, `du`, `uptime`, `alias`, `chown`, dan `cron`. Kuis ini enak dikerjakan setelah exercise beres, buat mengecek bagian mana yang sudah nempel dan mana yang masih bolong. Di bawah ini penjelasan setiap soal dipertahankan lengkap sesuai urutan kuisnya.


Quiz ini campur semua topik, pilihan ganda semua, tanpa batas waktu. Anggap aja cek ombak: bagian mana yang sudah nempel, mana yang masih bolong. Enaknya dikerjain setelah exercise beres, biar hasilnya jujur.

1. **Bash itu singkatan dari apa?** Pilihan: Bourne Again Shell; Basic Application Shell Handler; Binary Automated System Host; Bash Application Shell. — Pembuka ringan soal nama shell-nya.
2. **Perintah buat pindah folder?** Pilihan: `cd`; `move`; `change`; `chdir`. — Perintah navigasi paling dasar.
3. **Perintah buat lihat daftar file?** Pilihan: `dir`; `list`; `ls`; `show`. — Pasangan `cd`, dua perintah yang paling sering diketik.
4. **`pwd` itu singkatan dari apa?** Pilihan: Print Working Directory; Path Working Directory; Program Working Directory; Personal Working Directory. — Nama panjang perintah cek posisi.
5. **Perintah buat bikin folder baru?** Pilihan: `mkdir`; `newdir`; `createdir`; `makedir`. — Bedain dari `touch` yang bikin file.
6. **Perintah buat nampilin isi file?** Pilihan: `cat`; `show`; `display`; `print`. — Baca file langsung di terminal.
7. **Perintah buat menyalin file?** Pilihan: `cp`; `copy`; `move`; `duplicate`. — Singkatan dua huruf yang jadi pola banyak perintah Unix.
8. **Perintah buat menghapus file?** Pilihan: `delete`; `erase`; `remove`; `rm`. — Yang ini perlu diingat sekalian hati-hatinya.
9. **`chmod` itu mengubah apa?** Pilihan: pemilik; izin; lokasi; nama. — Bedain izin file sama pemilik file.
10. **Perintah buat lihat folder yang lagi aktif?** Pilihan: `cwd`; `pwd`; `path`; `cd`. — Cek posisi, bukan pindah posisi.
11. **`grep` gunanya buat apa?** Pilihan: nampilin file; menghapus file; mengubah file; nyari pola. — Alat pencari baris andalan.
12. **Perintah buat download file dari internet?** Pilihan: `fetch`; `wget`; `download`; `getfile`. — Ambil file dari alamat web.
13. **Perintah buat lihat akhir file?** Pilihan: `bottom`; `tail`; `end`; `last`. — Ekor file, tempat log terbaru biasanya.
14. **`head` gunanya buat apa?** Pilihan: nampilin baris pertama; mengubah izin; nampilin baris terakhir; nampilin seluruh file. — Kebalikan `tail`.
15. **Perintah buat lihat proses yang lagi jalan?** Pilihan: `jobs`; `ps`; `top`; `proc`. — Di soal ini ada dua perintah yang sama-sama urusan proses, perhatikan mana yang diminta: daftar prosesnya.
16. **Perintah buat menghentikan proses?** Pilihan: `stop`; `terminate`; `kill`; `end`. — Mematikan proses pakai nomor identitasnya.
17. **`man` gunanya buat apa?** Pilihan: halaman manual; info penulis; riwayat; versi. — Buku petunjuk bawaan terminal, penyelamat pas lupa flag.
18. **Perintah buat mengompres file jadi arsip zip?** Pilihan: `zip`; `compress`; `pack`; `archive`. — Bikin arsip yang gampang dikirim.
19. **Perintah buat membuka arsip zip?** Pilihan: `decompress`; `uncompress`; `unzip`; `gp`. — Pasangan soal sebelumnya.
20. **`tar` gunanya buat apa?** Pilihan: mindahin file; ganti nama file; mengarsipkan file; menghapus file. — Arsip khas Linux, sering digabung kompresi.
21. **Perintah buat lihat pemakaian disk file dan folder?** Pilihan: `space`; `disk`; `du`; `dusage`. — Berburu folder yang makan tempat.
22. **Perintah buat lihat lama sistem nyala?** Pilihan: `time`; `uptime`; `status`; `system`. — Sekalian lihat beban sistemnya.
23. **`alias` gunanya buat apa?** Pilihan: bikin jalan pintas perintah; bikin folder; ngatur pengguna; mengubah file. — Nama pendek buat perintah panjang.
24. **Perintah buat mengganti pemilik file?** Pilihan: `chperm`; `chgrp`; `chmod`; `chown`. — Tiga perintah mirip di satu soal, yang ditanya pemiliknya.
25. **Perintah buat menjadwalkan perintah di waktu tertentu?** Pilihan: `cron`; `at`; `timed`; `schedule`. — Penutup soal penjadwalan otomatis.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi ini:
- **Topik:** Kuis Pilihan Ganda Bash (Quiz)
- **Kategori:** Perintah Dasar, Pengolahan Teks, Proses, Arsip, dan Izin File Bash
- **Sumber Latihan:** W3Schools Bash Tutorial (https://www.w3schools.com/bash/bash_quiz.php)
- **Mata Kuliah:** Algoritma dan Struktur Data
- **Nama:** Ahmad Aby Prasetyo
- **NIM:** 1251170102
- **Pemilik Dokumen:** Ahmad Aby Prasetyo
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 10:46:52 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk mempraktikkan materi pada halaman ini:

### code snipet 1
Perintah navigasi dan melihat isi folder yang paling sering keluar di kuis.

```bash
#!/bin/bash
# Pindah ke folder home, cek posisi, lalu lihat isi folder
cd ~
pwd
ls -la
```

### code snipet 2
Membuat folder, menyalin file, dan menampilkan isinya.

```bash
#!/bin/bash
# Membuat folder dokumen dan file di dalamnya
mkdir -p dokumen
echo "Isi dokumen" > dokumen/file.txt
cp dokumen/file.txt dokumen/file_backup.txt
cat dokumen/file.txt
```

### code snipet 3
Mencari pola teks dan melihat awal serta akhir file.

```bash
#!/bin/bash
# Membuat file log, mencari kata error, lalu melihat ujung-ujung file
printf "mulai\nerror pertama\nproses\nerror kedua\nselesai\n" > log.txt
grep "error" log.txt
head -n 2 log.txt
tail -n 2 log.txt
```

### code snipet 4
Mengompres file menjadi arsip zip lalu membukanya kembali.

```bash
#!/bin/bash
# Membuat file, mengarsipkannya, lalu membuka arsip ke folder hasil
echo "Data penting" > data.txt
zip arsip.zip data.txt
unzip -o arsip.zip -d hasil
ls hasil
```

### code snipet 5
Melihat proses, lama sistem menyala, dan pemakaian disk folder.

```bash
#!/bin/bash
# Mengecek proses yang berjalan, uptime, dan ukuran folder saat ini
ps aux | head -n 5
uptime
du -sh .
```

## Security and Privacy
Saat menjawab dan mempraktikkan materi Bash Quiz, penting untuk memperhatikan beberapa hal terkait keamanan dan integritas data:
- **Perintah penghapus itu permanen:** Soal tentang `rm` dan `kill` mengingatkan bahwa menghapus file dan menghentikan proses di terminal tidak punya tombol undo. Pastikan nama file dan nomor prosesnya benar sebelum menjalankan perintahnya.
- **Izin dan pemilik file jangan diubah sembarangan:** Perintah `chmod` dan `chown` yang keluar di kuis berpengaruh langsung ke siapa yang boleh membaca, menulis, dan menjalankan file. Mengubah izin file sistem, apalagi dengan `sudo`, bisa membuka celah keamanan atau membuat aplikasi gagal berjalan.
- **Unduhan dari internet perlu diperiksa:** Perintah `wget` di kuis memang berguna untuk mengambil file, tetapi file hasil unduhan dari sumber tidak jelas jangan langsung dijalankan, terutama script yang belum dibaca isinya.

## Technical Summary
Secara teknis, Bash Quiz menguji pengenalan perintah-perintah inti Bash dan utilitas Unix yang paling sering dipakai. Bash (Bourne Again Shell) adalah shell yang membaca perintah dari terminal, menjalankan perintah bawaan (*builtin*) seperti `cd` dan `pwd` di dalam prosesnya sendiri, dan memanggil program eksternal seperti `ls`, `cp`, `rm`, `grep`, dan `tar` dari paket utilitas sistem. Setiap perintah mengembalikan exit code, dengan `0` berarti sukses. Soal-soalnya juga menyentuh konsep pendukung seperti izin file yang diatur `chmod`, pemilik file yang diatur `chown`, alias sebagai jalan pintas perintah, halaman manual `man` sebagai dokumentasi bawaan, dan `cron` sebagai penjadwal perintah otomatis. Menguasai nama dan fungsi perintah-perintah ini adalah fondasi sebelum naik ke penulisan script yang lebih panjang.

## Spesifications
Berikut adalah spesifikasi dan cakupan materi Bash Quiz:
- **Jumlah Soal:** 25 soal pilihan ganda campuran semua topik, tanpa batas waktu.
- **Materi Perintah Dasar:** `cd`, `ls`, `pwd`, `mkdir`, `cat`, `cp`, dan `rm`.
- **Materi Pengolahan dan Pencarian Teks:** `grep`, `head`, dan `tail`.
- **Materi Sistem dan Proses:** `ps`, `kill`, `man`, `du`, dan `uptime`.
- **Materi Arsip dan Unduhan:** `wget`, `zip`, `unzip`, dan `tar`.
- **Materi Izin dan Kepemilikan:** `chmod` dan `chown`.
- **Materi Lainnya:** Singkatan Bash, `alias` sebagai jalan pintas perintah, dan `cron` sebagai penjadwal perintah.

## Compability
Berikut adalah tabel kompatibilitas Bash dan perintah-perintah pada halaman ini di berbagai sistem operasi dan lingkungan:

| Sistem Operasi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux (Ubuntu, Debian, Fedora, dll.)** | Penuh (Bawaan) | Bash umumnya sudah terpasang sebagai shell bawaan, lengkap dengan utilitas GNU Coreutils yang dipakai di soal-soal ini. |
| **macOS** | Didukung | Bash tersedia, tetapi versi bawaannya lebih lama dan shell bawaannya sekarang zsh; sebagian opsi panjang ala GNU tidak tersedia. |
| **Windows (via WSL)** | Penuh | Berjalan secara native menggunakan Bash dan utilitas Linux di dalam lingkungan WSL. |
| **Windows (via Git Bash)** | Penuh | Menyediakan Bash dari lingkungan MSYS2/GNU yang sangat mirip dengan Linux untuk perintah-perintah dasar. |
| **Unix / BSD Lainnya** | Didukung | Perintah dasar mengikuti standar POSIX, walaupun sebagian flag khas GNU bisa berbeda. |

## Reference
- W3Schools. (n.d.). *Bash Quiz*. https://www.w3schools.com/bash/bash_quiz.php
- Free Software Foundation. (2024). *GNU Bash reference manual*. https://www.gnu.org/software/bash/manual/
