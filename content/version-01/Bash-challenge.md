---
date: 2026-12-29T10:46:52+07:00
title: "Bash Challenge pada W3Schools (45 Tantangan)"
group: "Shell Scripting"
sorts: 2
terms: "programing"
owner: Ahmad Aby Prasetyo
description: "Penjelasan lengkap 45 tantangan Bash Challenge W3Schools, tempat menulis perintah dan script sendiri di editor untuk menyelesaikan tugas file, teks, arsip, izin, dan pemrograman Bash."
---

## General
Bash Challenge adalah halaman tantangan praktik Bash di W3Schools yang berisi 45 tantangan. Berbeda dengan exercise yang berbentuk pilihan ganda, drag-and-drop, dan isi titik-titik, di challenge kita menulis perintah atau script sendiri di editor, lalu sistem memeriksa apakah hasilnya sudah cocok. Jadi yang dilatih adalah menyusun penyelesaian sendiri sampai output-nya benar, bukan sekadar memilih jawaban. Tantangannya mulai dari `echo`, `ls`, `cd`, dan operasi file dasar, naik ke pipe, `grep`, `awk`, `sed`, arsip `tar`, izin file, lalu pemrograman Bash seperti variabel, kondisi, perulangan, fungsi, argumen script, `read`, exit code, array, string, heredoc, dan `trap`. Di bawah ini penjelasan setiap tantangan dipertahankan lengkap sesuai urutan halamannya.


Challenge itu beda rasa dari exercise. Di sini kamu nulis perintah atau script sendiri di editor, lalu sistem ngecek hasilnya cocok atau nggak. Jadi yang dilatih bukan milih jawaban, tapi nyusun sendiri sampai output-nya bener. Kerjainnya pelan-pelan aja, pecah tugasnya jadi langkah kecil, dan kalau hasilnya beda dikit, cek spasi sama tanda kutip dulu, dua itu biang kerok paling sering.

1. **Get Started** — Tampilkan Hello, World! dan satu baris kedua pakai `echo`. Latihan paling dasar: nulis perintah dan lihat hasilnya.
2. **ls** — Daftarkan isi folder proyek pakai `ls -a`, termasuk file tersembunyi `.config`. Ngelatih flag tampilkan semua dalam situasi nyata.
3. **cd** — Masuk ke `docs/2026`, lihat isinya, naik lagi pakai `cd ..`, lalu lihat isi folder atasnya. Latihan jalan-jalan folder bolak-balik.
4. **pwd** — Masuk ke `shop/orders`, tampilkan nama foldernya saja pakai `basename "$(pwd)"`, naik satu tingkat, ulangi. Ngelatih ngambil nama folder dari alamat lengkap.
5. **echo** — Tampilkan teks menyambung dalam satu baris pakai `echo -n`, lalu dua baris pakai `echo -e` dengan `\n`. Bedain baris baru otomatis sama yang diatur sendiri.
6. **cat** — Gabungkan `part1.txt` dan `part2.txt` jadi `poem.txt` pakai `cat` dan `>`, lalu tampilkan hasilnya. Latihan menyambung file dan menyimpan hasilnya.
7. **cp** — Salin folder photos jadi backup pakai `cp -r`, salin cat.jpg jadi kitten.jpg di dalamnya, lalu daftarkan isi backup. Rangkaian salin folder, salin file, dan verifikasi.
8. **mv** — Pindahkan dan ganti nama file pakai `mv`, lalu buktikan dengan daftar isi folder. Ngelatih bedain mindahin sama nyalin dalam praktik.
9. **rm** — Hapus file dan folder pakai `rm`, lalu verifikasi sudah hilang. Sekalian latihan hati-hati, karena yang dihapus nggak balik.
10. **touch** — Bikin dan perbarui file pakai `touch`. Dasar menyiapkan file kosong.
11. **Files and Folders** — Gabungan operasi bikin, daftar, dan pindah file serta folder. Ini ujian kecil buat semua perintah dasar file sekaligus.
12. **find** — Temukan file berdasarkan nama dan tipe pakai `find`. Latihan nyaring file di antara banyak file lain.
13. **alias** — Definisikan alias perintah lalu pakai alias itu. Bikin jalan pintas dan membuktikan dia bekerja.
14. **Redirection** — Arahkan output ke file pakai `>` dan `>>`. Bedain menimpa sama menambah, dalam praktik langsung.
15. **Pipes** — Rangkai perintah pakai `|` buat mengolah output. Inti cara kerja terminal: perintah kecil-kecil disambung.
16. **xargs** — Bangun perintah dari masukan pakai `xargs`. Daftar teks diubah jadi argumen perintah.
17. **grep** — Cari pola teks di dalam file. Keterampilan nyari baris penting di log dan kode.
18. **awk** — Ambil dan olah kolom data pakai `awk`. Buat data yang tersusun per kolom.
19. **sed** — Ubah dan ganti teks pakai `sed`. Penggantian massal tanpa buka editor.
20. **cut** — Ambil kolom atau potongan baris pakai `cut`. Ngambil bagian yang dibutuhkan saja dari tiap baris.
21. **sort** — Urutkan baris-baris teks. Dasar merapikan daftar.
22. **head and tail** — Tampilkan awal dan akhir file. Intip dua ujung file tanpa membuka semuanya.
23. **wc** — Hitung baris, kata, dan karakter. Ngukur isi file secara cepat.
24. **uniq** — Laporkan atau buang baris dobel. Biasanya digabung sama pengurutan dulu.
25. **tr** — Ganti atau hapus karakter. Pengolahan teks per karakter, misalnya ubah huruf besar-kecil.
26. **diff** — Bandingkan dua file dan lihat bedanya. Berguna buat cek perubahan.
27. **tar** — Bikin, daftar, dan buka arsip tar. Rangkaian lengkap arsip khas Linux.
28. **Permissions** — Periksa dan atur izin file. Baca siapa boleh apa, lalu ubah seperlunya.
29. **chmod** — Ubah izin file pakai cara angka dan huruf. Dua gaya menulis izin yang sama.
30. **Syntax** — Sintaks script dasar, komentar, dan `echo`. Fondasi nulis script yang benar.
31. **Scripts** — Tulis dan jalankan script Bash kecil. Dari ngetik perintah satu-satu naik kelas jadi file script.
32. **Variables** — Isi variabel lalu tampilkan isinya. Menyimpan nilai buat dipakai lagi.
33. **Data Types** — Teks, angka, array, dan hitungan. Bedain cara Bash memperlakukan tiap jenis nilai.
34. **Operators** — Operator hitungan dan perbandingan. Bahan dasar buat kondisi dan perhitungan.
35. **If...Else** — Percabangan berdasarkan kondisi. Script mulai bisa milih jalan sendiri.
36. **case** — Pencocokan banyak cabang pakai `case`. Pilihan rapi buat banyak kemungkinan.
37. **Loops** — Perulangan `for` dan `while`. Kerja berulang tanpa nulis ulang.
38. **Functions** — Definisikan dan panggil fungsi dengan argumen. Blok perintah yang bisa dipakai ulang.
39. **Script Arguments** — Pakai `$1`, `$#`, dan `$@`. Script nerima masukan dari yang menjalankannya.
40. **read** — Minta masukan pengguna lalu pakai masukan itu. Script yang interaktif.
41. **Exit Codes** — Pakai `$?` dan status keluar. Script bisa ngasih tahu sukses atau gagal.
42. **Arrays** — Bikin array, ambil elemennya, dan mengitarinya. Banyak nilai dalam satu variabel.
43. **Strings** — Panjang teks, potongan teks, dan menyambung teks. Pengolahan tulisan sehari-hari.
44. **Here Documents** — Masukan teks banyak baris pakai heredoc. Nulis teks panjang di dalam script.
45. **trap** — Tangani sinyal dan bersih-bersih pas keluar pakai `trap`. Script yang rapi pas dihentikan.

Catatan kecil: nggak ada challenge khusus cron, chown, atau chgrp. Urusan pemilik dan izin diwakili challenge Permissions dan chmod.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi ini:
- **Topik:** Tantangan Praktik Bash (Challenge)
- **Kategori:** Manajemen File, Pengolahan Teks, Arsip, Izin File, dan Pemrograman Bash
- **Sumber Latihan:** W3Schools Bash Tutorial (https://www.w3schools.com/bash/bash_challenges.php)
- **Mata Kuliah:** Algoritma dan Struktur Data
- **Nama:** Ahmad Aby Prasetyo
- **NIM:** 1251170102
- **Pemilik Dokumen:** Ahmad Aby Prasetyo
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 10:46:52 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk mempraktikkan materi pada halaman ini:

### code snipet 1
Tantangan dasar: menampilkan dua baris teks dengan echo.

```bash
#!/bin/bash
# Menampilkan Hello, World! dan satu baris kedua
echo "Hello, World!"
echo "Saya sedang belajar Bash"
```

### code snipet 2
Masuk ke folder, melihat isinya, lalu naik lagi satu tingkat.

```bash
#!/bin/bash
# Membuat struktur folder, masuk ke dalamnya, lalu kembali naik
mkdir -p docs/2026
cd docs/2026
pwd
ls -a
cd ..
pwd
```

### code snipet 3
Menggabungkan dua file menjadi satu dengan cat dan redirection.

```bash
#!/bin/bash
# Membuat dua potongan puisi, lalu menggabungkannya jadi satu file
echo "Baris pertama puisi" > part1.txt
echo "Baris kedua puisi" > part2.txt
cat part1.txt part2.txt > poem.txt
cat poem.txt
```

### code snipet 4
Menyaring, mengurutkan, dan membuang baris dobel memakai pipe.

```bash
#!/bin/bash
# Membuat daftar buah yang ada dobelnya, lalu merapikannya
printf "apel\nmangga\napel\njeruk\nmangga\n" > buah.txt
sort buah.txt | uniq -c
```

### code snipet 5
Fungsi dengan argumen dan membaca masukan pengguna.

```bash
#!/bin/bash
# Mendefinisikan fungsi sapaan, lalu memanggilnya dengan argumen
sapa() {
  echo "Halo, $1!"
}
read -p "Masukkan nama kamu: " nama
sapa "$nama"
```

## Security and Privacy
Saat mengerjakan Bash Challenge, penting untuk memperhatikan beberapa hal terkait keamanan dan integritas data:
- **Editor challenge aman, terminal asli tidak selalu:** Di halaman challenge, perintah dijalankan di lingkungan latihan W3Schools. Kalau perintah yang sama dicoba di komputer sendiri, perintah penghapus dan penimpa seperti `rm`, `mv`, dan `>` benar-benar mengubah file asli, jadi cek dulu folder dan nama filenya.
- **Periksa tujuan sebelum menghapus atau menimpa:** Tantangan yang melibatkan `rm`, redirection, dan `rsync --delete` melatih perintah yang kuat. Di pemakaian nyata, biasakan melihat daftar file dulu dengan `ls` dan memakai opsi konfirmasi seperti `-i` sebelum menghapus atau menimpa data penting.
- **Berhati-hati dengan `sudo` dan izin file:** Mengubah izin dan pemilik file sistem dengan `sudo chmod` atau `sudo chown` dapat mengunci akses atau merusak layanan. Latihan izin file sebaiknya dilakukan pada file buatan sendiri di folder latihan.

## Technical Summary
Secara teknis, Bash Challenge melatih cara kerja Bash yang sesungguhnya: perintah diketik atau script ditulis, lalu shell membacanya baris demi baris, menjalankan perintah bawaan (*builtin*) seperti `cd` dan `echo` di dalam proses shell itu sendiri, dan menjalankan program eksternal seperti `ls`, `grep`, `awk`, dan `tar` sebagai proses anak. Hasil setiap perintah berupa output teks dan exit code, dengan nilai `0` berarti sukses dan nilai selain `0` berarti ada kesalahan. Tantangan-tantangannya disusun supaya penyelesaian sering membutuhkan rangkaian beberapa perintah yang disambung pipe, redirection ke file, atau struktur script seperti variabel, kondisi, perulangan, dan fungsi. Karena yang diperiksa adalah hasil akhir, challenge melatih ketelitian terhadap hal-hal kecil yang menentukan benar atau salahnya output, seperti spasi, tanda kutip, urutan argumen, dan flag yang dipakai.

## Spesifications
Berikut adalah spesifikasi dan cakupan materi Bash Challenge:
- **Jumlah Tantangan:** 45 tantangan praktik.
- **Bentuk Tantangan:** Menulis perintah atau script sendiri di editor, lalu sistem memeriksa hasil output-nya.
- **Kelompok Materi Awal:** Perintah dasar dan operasi file, seperti Get Started, `ls`, `cd`, `pwd`, `echo`, `cat`, `cp`, `mv`, `rm`, `touch`, Files and Folders, `find`, dan `alias`.
- **Kelompok Materi Tengah:** Pengolahan teks, seperti redirection, pipe, `xargs`, `grep`, `awk`, `sed`, `cut`, `sort`, head and tail, `wc`, `uniq`, `tr`, dan `diff`.
- **Kelompok Materi Lanjutan:** Arsip dan izin file, seperti `tar`, Permissions, dan `chmod`.
- **Kelompok Materi Script:** Sintaks, script, variabel, tipe data, operator, If...Else, `case`, perulangan, fungsi, argumen script, `read`, exit code, array, string, heredoc, dan `trap`.
- **Catatan:** Tidak ada challenge khusus `cron`, `chown`, atau `chgrp`; urusan pemilik dan izin diwakili challenge Permissions dan `chmod`.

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
- W3Schools. (n.d.). *Bash Challenges*. https://www.w3schools.com/bash/bash_challenges.php
- Free Software Foundation. (2024). *GNU Bash reference manual*. https://www.gnu.org/software/bash/manual/
