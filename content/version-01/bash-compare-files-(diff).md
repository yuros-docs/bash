---
date: 2026-12-28T09:00:00+07:00
title: "Bash Compare Files (diff)"
group: "bash"
sorts: 10
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "Dokumentasi materi bash diff berdasarkan page 20"
---

## General
### Penggunaan Perintah diff
Perintah `diff` digunakan untuk membandingkan dua file baris demi baris. Hasil perbandingan akan menunjukkan bagian atau baris yang memiliki perbedaan antara kedua file tersebut.

Contoh dalam bagian ini menggunakan dua file berikut:

File `colors1.txt`:
```text
red
green
blue
```

File `colors2.txt`:
```text
red
yellow
blue
```

#### A. Penggunaan Dasar (Basic Usage)
Perintah `diff` digunakan dengan memasukkan nama dua file yang ingin dibandingkan. Baris yang diawali tanda `<` menunjukkan isi yang hanya terdapat pada file pertama, sedangkan tanda `>` menunjukkan isi yang hanya terdapat pada file kedua.

Contoh: Membandingkan Dua File
```bash
diff colors1.txt colors2.txt
```
**Hasilnya:**
```text
2c2
< green
---
> yellow
```
Kode `2c2` menunjukkan bahwa baris kedua pada file pertama mengalami perubahan menjadi baris kedua pada file kedua.

Selain kode `c` yang menunjukkan perubahan, terdapat kode lain, yaitu `a` (ditambahkan) dan `d` (dihapus):
- **`2a3`:** Menunjukkan bahwa setelah baris kedua pada file pertama, baris ketiga dari file kedua perlu ditambahkan.
- **`3d2`:** Menunjukkan bahwa baris ketiga pada file pertama perlu dihapus agar kedua file sesuai hingga baris kedua pada file kedua.

Jika kedua file tidak memiliki perbedaan, perintah `diff` tidak akan menghasilkan output.

#### B. Format Terpadu (Unified Format -u)
Opsi `-u` digunakan untuk menampilkan perubahan dengan menyertakan beberapa baris di sekitar bagian yang berbeda. Dalam format ini, tanda `-` menunjukkan baris yang dihapus, sedangkan tanda `+` menunjukkan baris yang ditambahkan.

Format terpadu ini juga digunakan oleh Git dan sebagian besar alat untuk meninjau kode.

Contoh: Menggunakan Format Terpadu
```bash
diff -u colors1.txt colors2.txt
```
**Hasilnya:**
```text
--- colors1.txt  2026-11-04 10:00:00.000000000 +0000
+++ colors2.txt  2026-11-04 10:05:00.000000000 +0000
@@ -1,3 +1,3 @@
 red
-green
+yellow
 blue
```

#### C. Memeriksa Apakah File Berbeda (-q)
Opsi `-q` digunakan untuk mengetahui apakah dua file memiliki perbedaan tanpa menampilkan rincian bagian yang berbeda.

Contoh: Pemeriksaan Perbedaan File
```bash
diff -q colors1.txt colors2.txt
```
**Hasilnya:**
```text
Files colors1.txt and colors2.txt differ
```

#### D. Mengabaikan Perbedaan Huruf Besar dan Spasi (-i dan -w)
Perintah `diff` memiliki opsi `-i` untuk mengabaikan perbedaan huruf besar dan kecil. Selain itu, opsi `-w` dapat digunakan untuk mengabaikan seluruh perbedaan spasi ketika membandingkan dua file.

Contoh: Mengabaikan Huruf Besar dan Kecil
```bash
echo "Hello" > a.txt
echo "HELLO" > b.txt
diff -i a.txt b.txt
```
**Hasilnya:** Tidak ada output yang ditampilkan. Hal ini menunjukkan bahwa kedua file dianggap sama ketika perbedaan huruf besar dan kecil diabaikan.

#### E. Menggunakan diff dalam Script (Use diff in Scripts)
Perintah `diff` menghasilkan kode keluar (*exit code*) berdasarkan hasil perbandingan. Kode `0` menunjukkan bahwa kedua file memiliki isi yang sama, sedangkan kode `1` menunjukkan bahwa kedua file memiliki perbedaan.

Kode keluar tersebut dapat digunakan dalam pernyataan `if` untuk menentukan tindakan berdasarkan hasil perbandingan.

Contoh: Memeriksa Perbedaan Menggunakan Pernyataan IF
```bash
if diff -q colors1.txt colors2.txt > /dev/null; then echo "Same"; else echo "Different"; fi
```
**Hasilnya:**
```text
Different
```

#### F. Ringkasan Opsi (Options Overview)
Berikut beberapa opsi yang tersedia pada perintah `diff`:

**- '-u':**
Menampilkan perbedaan dalam format terpadu dengan tanda `+` dan `-`.

**- '-q':**
Hanya memberikan informasi apakah kedua file memiliki perbedaan.

**- '-i':**
Mengabaikan perbedaan huruf besar dan kecil.

**- '-w':**
Mengabaikan seluruh perbedaan spasi.

**- '-r':**
Membandingkan direktori beserta subdirektorinya.

## Attribute
**- '-u'**
— Menampilkan perbedaan dalam format terpadu dengan tanda `+` dan `-`.

**- '-q'**
— Hanya memberikan informasi apakah kedua file memiliki perbedaan.

**- '-i'**
— Mengabaikan perbedaan huruf besar dan kecil.

**- '-w'**
— Mengabaikan seluruh perbedaan spasi.

**- '-r'**
— Membandingkan direktori beserta subdirektorinya.

## Example

Contoh-contoh berikut menggunakan sampel daftar minuman. Contoh 1, 2, 3, dan 5 menggunakan dua file sampel `menu1.txt` dan `menu2.txt` berikut, sedangkan contoh 4 membuat file `teks1.txt` dan `teks2.txt` secara langsung menggunakan perintah `echo`.

File `menu1.txt`:
```text
kopi
teh
susu
```

File `menu2.txt`:
```text
kopi
jus
susu
```

### code snipet 1
Contoh berikut membandingkan isi file `menu1.txt` dan `menu2.txt` baris demi baris. Kode `2c2` menunjukkan bahwa baris kedua pada file pertama (`teh`) berubah menjadi baris kedua pada file kedua (`jus`).

```bash
diff menu1.txt menu2.txt
```
**Hasilnya:**
```text
2c2
< teh
---
> jus
```

### code snipet 2
Contoh berikut menggunakan opsi `-u` untuk menampilkan perbedaan antara `menu1.txt` dan `menu2.txt` dalam format terpadu lengkap dengan baris di sekitarnya (waktu modifikasi pada dua baris pertama akan menyesuaikan waktu masing-masing file saat dijalankan).

```bash
diff -u menu1.txt menu2.txt
```
**Hasilnya:**
```text
--- menu1.txt  2026-12-28 09:00:00.000000000 +0700
+++ menu2.txt  2026-12-28 09:05:00.000000000 +0700
@@ -1,3 +1,3 @@
 kopi
-teh
+jus
 susu
```

### code snipet 3
Contoh berikut menggunakan opsi `-q` untuk memeriksa apakah file `menu1.txt` dan `menu2.txt` memiliki perbedaan tanpa menampilkan rincian baris yang berbeda.

```bash
diff -q menu1.txt menu2.txt
```
**Hasilnya:**
```text
Files menu1.txt and menu2.txt differ
```

### code snipet 4
Contoh berikut menggunakan opsi `-i` untuk membandingkan isi file `teks1.txt` dan `teks2.txt` dengan mengabaikan perbedaan huruf besar dan kecil.

```bash
echo "Kopi" > teks1.txt
echo "KOPI" > teks2.txt
diff -i teks1.txt teks2.txt
```
**Hasilnya:** Tidak ada output yang ditampilkan, karena kedua file dianggap sama ketika perbedaan huruf besar dan kecil diabaikan.

### code snipet 5
Contoh berikut memanfaatkan kode keluar (*exit code*) dari `diff -q` di dalam pernyataan `if` untuk menampilkan teks `"Sama"` apabila kedua file identik atau `"Berbeda"` apabila terdapat perbedaan.

```bash
if diff -q menu1.txt menu2.txt > /dev/null; then echo "Sama"; else echo "Berbeda"; fi
```
**Hasilnya:**
```text
Berbeda
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Technical Summary
- Perintah `diff` digunakan untuk membandingkan dua file baris demi baris dan menampilkan bagian yang berbeda. Jika kedua file sama, `diff` tidak menghasilkan output.
- Pada format standar, baris berawalan `<` hanya terdapat di file pertama dan `>` hanya terdapat di file kedua, dengan kode `c` (perubahan), `a` (penambahan), dan `d` (penghapusan), seperti `2c2`, `2a3`, dan `3d2`.
- Opsi yang dibahas meliputi `-u` (format terpadu dengan tanda `+` dan `-`), `-q` (hanya melaporkan apakah file berbeda), `-i` (mengabaikan perbedaan huruf besar dan kecil), `-w` (mengabaikan seluruh perbedaan spasi), dan `-r` (membandingkan direktori beserta subdirektorinya).
- Perintah `diff` menghasilkan kode keluar (*exit code*) `0` apabila kedua file sama dan `1` apabila berbeda, sehingga dapat digunakan dalam pernyataan `if` pada skrip.

## Spesifications
Informasi mengenai spesifikasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Compability

| Alat | Format | Keterangan Kompatibilitas |
| --- | --- | --- |
| Git | Format terpadu (`-u`) | Format terpadu digunakan oleh Git. |
| Alat peninjauan kode (*code review tools*) | Format terpadu (`-u`) | Format terpadu digunakan oleh sebagian besar alat untuk meninjau kode. |

## Reference
- W3Schools. (n.d.). *Bash diff command - Compare files*. https://www.w3schools.com/bash/bash_diff.php
