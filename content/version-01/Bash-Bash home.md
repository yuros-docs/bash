---
date: 2026-12-28T09:00:00+07:00
title: "Bash Home"
group: "3D"
sorts: 1
terms: "programing"
owner: Syah Bandan Nuzi
description: "Description of the Bash programming language, Bash Home"
---

## General
__Bash Home__  

__Memahami Shell__  
Shell adalah antarmuka berbasis teks yang memungkinkan Anda berkomunikasi dengan komputer Anda.  
Terdapat berbagai jenis shell, tetapi Bash (Bourne Again SHell) adalah yang paling populer karena kuat dan mudah digunakan.  

__Jenis-jenis Shell__:  
- Bourne Shell (sh): Shell Unix asli, dikembangkan oleh Stephen Bourne.
- C Shell (csh): Dikenal karena sintaksnya yang mirip C, populer untuk penggunaan interaktif.
- Korn Shell (ksh): Menggabungkan fitur-fitur sh dan csh, menawarkan kemampuan scripting tingkat lanjut.
- Bash (Bourne Again SHell): Versi sh yang disempurnakan, dengan fitur tambahan seperti riwayat perintah dan penyelesaian otomatis dengan tombol Tab.

__Mengapa Menggunakan Bash?__  
- Fitur ini tersedia secara luas di sistem Unix/Linux, sehingga skrip menjadi portabel.
- Mendukung fitur scripting yang canggih, termasuk perulangan, kondisi, dan fungsi.
- Menyediakan riwayat perintah dan penyelesaian otomatis dengan tombol Tab untuk kemudahan penggunaan.
- Dapat diintegrasikan dengan alat Unix/Linux lainnya untuk otomatisasi.

__Belajar Melalui Contoh__  
Dalam tutorial ini, kami akan menunjukkan kepada Anda perintah Bash seperti ini:
```
bash --version
GNU bash, version 5.2.21(1)-release (x86_64-pc-linux-gnu)
Copyright (C) 2022 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>

This is free software; you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
```
Bagi pengguna baru, menggunakan tampilan terminal mungkin tampak agak rumit.  
Jangan khawatir! Kami akan membuatnya sangat sederhana, dan belajar dengan cara ini akan memberi Anda pemahaman yang baik tentang cara kerja Bash.  

Pada kode di atas, Anda dapat melihat perintah (input) dan output.  
Baris seperti ini adalah perintah yang kita masukkan:  
`bash --version`  
Baris seperti ini adalah output/respons terhadap perintah kita:  
```
GNU bash, version 5.2.21(1)-release (x86_64-pc-linux-gnu)
Copyright (C) 2022 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later

This is free software; you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  
```
Secara umum, baris yang $ diawali dengan adalah input. Ini adalah perintah yang dapat Anda salin dan jalankan di terminal Anda.  

---
## Attribute  
- Fitur utama ada pada riwayat perintah, tab completion, perulangan, kondisi, fungsi, otomatisasi Unix/Linux

---
## Example
1. Berguna untuk memastikan posisi folder saat ini dan melihat file di dalamnya.
```
$ pwd
/home/user/proyek

$ ls -la
drwxr-xr-x 2 user user 4096 Dec 27 13:00 .
drwxr-xr-x 5 user user 4096 Dec 27 12:40 ..
-rw-r--r-- 1 user user  256 Dec 27 13:00 catatan.txt
```
2. Berguna saat memulai proyek baru tanpa klik manual di file manager.
```
$ mkdir -p tugas_bash/src tugas_bash/docs
$ touch tugas_bash/src/main.sh tugas_bash/docs/README.md
$ ls -R tugas_bash
tugas_bash:
docs  src

tugas_bash/docs:
README.md

tugas_bash/src:
main.sh
```
3. Berguna untuk menelusuri log, konfigurasi, atau catatan tanpa membuka satu per satu.
```
$ grep -n "ERROR" /var/log/syslog
142: Dec 27 11:05:12 host app[910]: ERROR connection timeout
389: Dec 27 12:18:04 host worker[912]: ERROR retry failed
```
4. Menunjukkan kekuatan Bash sebagai bahasa scripting untuk otomatisasi tugas berulang.
```
$ for file in laporan_1.txt laporan_2.txt laporan_3.txt; do echo "Memproses $file"; done
Memproses laporan_1.txt
Memproses laporan_2.txt
Memproses laporan_3.txt
```
5. Menjalankan perintah berulang untuk setiap nama berkas dalam daftar secara otomatis.
```
for file in laporan_1.txt laporan_2.txt laporan_3.txt; do
  echo "Memproses $file"
done
```

---
## Security and Privacy

Tidak ada

---
## Technical Summary

- Shell & portabilitas: Bash tersedia luas di lingkungan Unix/Linux dan mendukung integrasi pipeline serta utilitas baris perintah.
- Perintah inti pada materi: Cek versi (bash --version), navigasi/daftar berkas (pwd, ls -la, ls -R), pembuatan struktur (mkdir -p, touch), pencarian teks (grep -n), dan iterasi (for).

---
## Spesifications

- GNU bash 5.2.21(1)-release (x86_64-pc-linux-gnu), lisensi GPLv3+.
- Flag yang dipakai: -la, -R, -p, -n.

---
## Compability 

| Alat / Komponen | Cocok? | Keterangan singkat |
| :--- | :--- | :--- |
| Linux / Unix (`bash`) | Ya | Dukungan bawaan paling lengkap untuk seluruh perintah di materi. |
| `sh` / `dash` | Bersyarat | Perintah dasar jalan, tetapi fitur spesifik Bash bisa berbeda. |
| `csh` / `ksh` | Bersyarat | Sintaks kontrol dan riwayat tidak selalu identik dengan Bash. |
| Windows CMD / PowerShell | Kurang | Memerlukan WSL, Git Bash, atau lapisan kompatibilitas POSIX. |  

---
## Reference
- Haskell.org. (n.d.). Documentation. https://www.haskell.org/documentation/  


