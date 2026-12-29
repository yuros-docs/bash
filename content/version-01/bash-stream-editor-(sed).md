---
date: 2026-12-28T09:00:00+07:00
title: "Bash Stream Editor (sed)"
group: "bash"
sorts: 2
terms: "programing"
owner: Nabila Faadhillah Hasna
description: "Dokumentasi materi bash sed berdasarkan page 20"
---

## General
### Penggunaan Perintah sed
`sed` merupakan editor aliran (*stream editor*) yang digunakan untuk melakukan perubahan atau manipulasi dasar pada teks dari sumber masukan (*input stream*), seperti file maupun input yang berasal dari *pipeline*. Perintah ini berguna untuk melakukan pengeditan teks secara cepat pada file maupun aliran data.

Seluruh contoh penjelasan pada bagian ini menggunakan file `example_text.txt` yang berisi data berikut:
```text
Hello World
Line 1
Line 2
```

#### A. Penggunaan Dasar (Basic Usage)
Perintah `sed` dapat digunakan untuk mengganti kemunculan pertama suatu pola pada setiap baris dalam file menggunakan sintaks berikut:
```bash
sed 's/old/new/' filename
```
Pada sintaks tersebut, `old` merupakan teks yang ingin diganti, `new` merupakan teks penggantinya, dan `filename` merupakan nama file yang akan diproses.

Sebagai contoh, untuk mengganti kata `World` menjadi `Bash` pada file `example_text.txt`:
```bash
sed 's/World/Bash/' example_text.txt
```
**Hasilnya:**
```text
Hello Bash
Line 1
Line 2
```

#### B. Opsi (Options)
Perintah `sed` memiliki beberapa opsi yang dapat digunakan untuk mengatur cara kerjanya dalam memproses teks, yaitu:

**- '-i' (Edit In Place):**
Opsi -i digunakan untuk mengubah isi file secara langsung tanpa harus menyimpan hasilnya secara terpisah. Tanpa opsi ini, hasil pengolahan sed ditampilkan ke keluaran standar (*standard output*), sehingga perlu dialihkan ke file lain untuk menyimpan perubahan. Khusus pada macOS, opsi ini memerlukan tambahan string kosong setelah opsi (`sed -i ''`).

**- '-e' (Expression):**
Opsi -e digunakan untuk menambahkan skrip atau ekspresi perintah ke dalam perintah sed yang akan dijalankan.

**- '-n' (Suppress Printing):**
Opsi -n digunakan untuk menghentikan pencetakan otomatis pada *pattern space*. Secara default, sed mencetak setiap baris dari input ke output, sehingga opsi ini biasanya bersama perintah p—untuk menentukan baris tertentu saja yang ingin ditampilkan.

**- '-E' (Extended Regular Expressions):**
psi -E digunakan untuk mengaktifkan ekspresi reguler yang diperluas agar pencocokan pola teks lebih fleksibel dibandingkan ekspresi reguler dasar yang digunakan secara default. GNU sed juga menerima opsi -r, tetapi opsi -E dapat digunakan pada Linux maupun macOS.

**- '-f' (Script from a File):**
Opsi -f digunakan untuk menambahkan dan menjalankan skrip perintah sed dari sebuah file. Opsi ini berguna ketika menangani beberapa perintah sekaligus atau perintah yang kompleks, karena tanpa opsi ini skrip harus dituliskan langsung pada baris perintah.

**- '-l' (Specify Line Length):**
Opsi -l digunakan untuk menentukan batas panjang baris yang ditampilkan oleh perintah l, yaitu perintah yang mencetak baris termasuk karakter yang tidak dapat dicetak (*non-printable characters*). Opsi ini berguna untuk mengatur tampilan output saat menangani baris yang panjang.

#### C. Mengedit File Secara Langsung (Edit Files In Place)
Opsi `-i` memungkinkan perubahan langsung pada isi file tanpa harus menyimpan hasilnya secara terpisah. Jika opsi ini tidak digunakan, hasil pengolahan `sed` ditampilkan ke keluaran standar (*standard output*), sehingga hasil perlu dialihkan ke file lain untuk menyimpan perubahan.

Pada contoh sumber, pengeditan dilakukan pada file salinan (`copy.txt`) agar file asli `example_text.txt` tetap memiliki isi `"Hello World"`:
```bash
cp example_text.txt copy.txt
sed -i 's/World/Bash/g' copy.txt
cat copy.txt
```
**Hasilnya:**
```text
Hello Bash
Line 1
Line 2
```

Khusus pada macOS, opsi `-i` memerlukan tambahan string kosong setelah opsi tersebut:
```bash
sed -i '' 's/World/Bash/g' copy.txt
```

#### D. Mengatur Baris yang Ditampilkan (Suppress Printing)
Secara default, `sed` mencetak setiap baris dari input ke output. Opsi `-n` menghentikan pencetakan otomatis pada *pattern space*, sehingga pengguna dapat menentukan baris tertentu yang ingin ditampilkan—biasanya bersama perintah `p`.

```bash
sed -n 's/World/Bash/p' example_text.txt
```
**Hasilnya:**
```text
Hello Bash
```

#### E. Ekspresi Reguler yang Diperluas (Extended Regular Expressions)
Opsi `-E` memungkinkan penggunaan ekspresi reguler yang diperluas (*extended regular expressions*) untuk pencocokan pola yang lebih kuat. Tanpa opsi ini, `sed` menggunakan ekspresi reguler dasar. GNU `sed` juga menerima opsi `-r`, tetapi opsi `-E` dapat digunakan pada Linux maupun macOS.

Dalam pola ekspresi reguler tersebut, tanda `|` digunakan untuk memisahkan beberapa pola yang ingin dicocokkan, sedangkan `g` digunakan agar seluruh kemunculan pola yang sesuai dalam setiap baris ikut diganti.

```bash
sed -E 's/(World|Line)/Hello/g' example_text.txt
```
**Hasilnya:**
```text
Hello Hello
Hello 1
Hello 2
```

#### F. Menggunakan Skrip dari File (Script from a File)
Opsi `-f` memungkinkan penambahan skrip `sed` dari sebuah file, berguna untuk menjalankan beberapa perintah atau perintah yang kompleks. Tanpa opsi ini, skrip harus dituliskan langsung pada baris perintah.

Isi file `script.sed`:
```text
s/World/Bash/g
```

Perintah untuk menjalankannya pada `example_text.txt`:
```bash
sed -f script.sed example_text.txt
```
**Hasilnya:**
```text
Hello Bash
Line 1
Line 2
```

#### G. Menentukan Panjang Baris (Specify Line Length)
Opsi `-l` menentukan batas panjang baris untuk perintah `l`, yaitu perintah yang mencetak baris termasuk karakter yang tidak dapat dicetak (*non-printable characters*). Opsi ini berguna untuk mengatur tampilan output saat menangani baris yang panjang.

```bash
sed -l 10 'l' example_text.txt
```
**Hasilnya:**
```text
Hello Wor\
ld$
Hello World
Line 1$
Line 1
Line 2$
Line 2
```

Pada hasil tersebut, tanda `$` berasal dari perintah `l` untuk menandai akhir setiap baris, sedangkan tanda `\` menunjukkan tempat `-l 10` memotong baris yang panjang. Karena opsi `-n` tidak digunakan, setiap baris juga tetap dicetak dalam bentuk normal.

#### H. Mengalihkan Output ke File (Redirect Output to a File)
Untuk menyimpan hasil perubahan `sed` tanpa menimpa file asli, output dapat dialihkan ke file baru menggunakan operator `>`:

```bash
sed 's/World/Bash/' example_text.txt > new_example_text.txt
cat new_example_text.txt
```
**Hasilnya:**
```text
Hello Bash
Line 1
Line 2
```

#### I. Penggunaan sed untuk Pengolahan Teks Tingkat Lanjut (Advanced Text Processing)
Selain mengganti teks, `sed` dapat melakukan pengolahan teks tingkat lanjut seperti menambahkan awalan (*prefix*) pada setiap baris menggunakan pola `^` yang menandai awal setiap baris:

```bash
sed 's/^/Prefix: /' example_text.txt
```
**Hasilnya:**
```text
Prefix: Hello World
Prefix: Line 1
Prefix: Line 2
```

#### J. Kesalahan Umum dan Pemecahan Masalah (Common Errors and Troubleshooting)
Saat menggunakan `sed`, terdapat beberapa kesalahan yang mungkin terjadi, seperti:

**- "sed: command garbled":** Kesalahan ini terjadi karena penulisan sintaks perintah tidak sesuai. Untuk mengatasinya, periksa kembali sintaks perintah yang digunakan.

**- "sed: can't read file":** Kesalahan ini terjadi ketika `sed` tidak dapat membaca file. Pastikan jalur file sudah benar dan dapat diakses.

Tips *debugging* yang dapat dilakukan adalah menggunakan perintah `echo` untuk menampilkan hasil sementara dan memverifikasi logika perintah.

## Attribute
**- '-i'** (Edit In Place)
— Mengubah isi file secara langsung tanpa harus menyimpan hasilnya secara terpisah.

**- '-e'** (Expression)
— Menambahkan skrip ke dalam perintah `sed` yang akan dijalankan.

**- '-n'** (Suppress Printing)
— Menghentikan pencetakan baris secara otomatis (*pattern space*).

**- '-E'** (Extended Regular Expressions)
— Menggunakan ekspresi reguler yang diperluas untuk pencocokan pola teks (GNU `sed` juga menerima `-r`, tetapi `-E` dapat digunakan pada Linux maupun macOS).

**- '-f'** (Script from a File)
— Menambahkan skrip perintah `sed` dari sebuah file.

**- '-l'** (Specify Line Length)
— Menentukan panjang baris yang ditampilkan oleh perintah `l`.

## Example

Contoh-contoh berikut menggunakan sampel berupa catatan belajar. Semua perintah menggunakan file sampel `catatan.txt` berikut:
```text
Belajar Linux
Tugas 1
Tugas 2
```

### code snipet 1
Contoh berikut mengganti kemunculan pertama kata `Linux` menjadi `Ubuntu` pada setiap baris di file `catatan.txt` tanpa mengubah isi file aslinya.

```bash
sed 's/Linux/Ubuntu/' catatan.txt
```
**Hasilnya:**
```text
Belajar Ubuntu
Tugas 1
Tugas 2
```

### code snipet 2
Contoh berikut menggunakan opsi `-i` untuk mengedit file secara langsung pada salinan file (`salinan.txt`) sehingga file asli `catatan.txt` tetap utuh. Bendera `g` mengganti seluruh kemunculan kata `Tugas` menjadi `Latihan` pada setiap baris. (Khusus di macOS, gunakan `sed -i '' 's/Tugas/Latihan/g' salinan.txt`.)

```bash
cp catatan.txt salinan.txt
sed -i 's/Tugas/Latihan/g' salinan.txt
cat salinan.txt
```
**Hasilnya:**
```text
Belajar Linux
Latihan 1
Latihan 2
```

### code snipet 3
Contoh berikut menggabungkan opsi `-n` dan perintah `p` agar `sed` hanya mencetak baris yang berubah setelah kata `Linux` diganti menjadi `Ubuntu`.

```bash
sed -n 's/Linux/Ubuntu/p' catatan.txt
```
**Hasilnya:**
```text
Belajar Ubuntu
```

### code snipet 4
Contoh berikut menggunakan opsi `-E` untuk mengaktifkan ekspresi reguler yang diperluas sehingga dua pola (`Linux` dan `Tugas`) dapat diganti sekaligus menjadi `Materi` menggunakan pemisah `|` dan bendera `g`.

```bash
sed -E 's/(Linux|Tugas)/Materi/g' catatan.txt
```
**Hasilnya:**
```text
Belajar Materi
Materi 1
Materi 2
```

### code snipet 5
Contoh berikut menambahkan awalan `Catatan: ` di awal setiap baris pada file `catatan.txt` menggunakan pola `^` tanpa menghapus isi teks sebelumnya.

```bash
sed 's/^/Catatan: /' catatan.txt
```
**Hasilnya:**
```text
Catatan: Belajar Linux
Catatan: Tugas 1
Catatan: Tugas 2
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Technical Summary
- `sed` adalah editor aliran (*stream editor*) untuk melakukan perubahan atau manipulasi teks dasar pada *input stream* (file atau *pipeline*).
- Secara default, `sed` menggunakan ekspresi reguler dasar dan mencetak seluruh baris input ke keluaran standar (*standard output*).
- Format `s/old/new/` mengganti kemunculan pertama pola pada tiap baris, tanda `|` memisahkan beberapa pola pada ekspresi reguler diperluas, `g` mengganti seluruh kemunculan pola pada tiap baris, dan `^` menandai awal setiap baris.
- Opsi yang dibahas meliputi `-i` (edit langsung; memerlukan string kosong `''` di macOS), `-e` (menambahkan perintah/skrip), `-n` (menghentikan pencetakan otomatis, umumnya bersama `p`), `-E` (ekspresi reguler diperluas; GNU `sed` juga mendukung `-r`), `-f` (skrip dari file), dan `-l` (batas panjang baris untuk perintah `l`).
- Pengalihan output (`>`) menyimpan hasil pengolahan ke file baru tanpa menimpa file asli.
- Pada perintah `l` dengan opsi `-l`, tanda `$` menandai akhir setiap baris dan tanda `\` menandai posisi pemotongan baris panjang; tanpa `-n`, baris normal juga ikut ditampilkan.
- Kesalahan umum meliputi `"sed: command garbled"` (periksa sintaks perintah) dan `"sed: can't read file"` (pastikan jalur file benar dan dapat diakses). Perintah `echo` dapat digunakan untuk *debugging* hasil sementara.

## Spesifications
Informasi mengenai spesifikasi tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Compability

| Varian | Opsi | Keterangan Kompatibilitas |
| --- | --- | --- |
| Linux | `-E` (Extended Regular Expressions) | Dapat digunakan pada Linux maupun macOS. |
| macOS | `-E` (Extended Regular Expressions) | Dapat digunakan pada Linux maupun macOS. |
| macOS | `-i` (Edit In Place) | Memerlukan tambahan string kosong setelah opsi (`sed -i ''`). |
| GNU `sed` | `-r` | Didukung sebagai opsi ekspresi reguler diperluas, sementara `-E` dapat digunakan pada Linux maupun macOS. |

## Reference
- W3Schools. (n.d.). *Bash sed command - Stream editor*. https://www.w3schools.com/bash/bash_sed.php
