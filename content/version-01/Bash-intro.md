---
date: 2026-12-29T09:00:00+07:00
title: "Bash intro (Bourne Again SHell)"
group: "bash"
sorts: 2
terms: "programing"
owner: Yodit semdanu wibisono khalif
description: "A basic introductory guide to Bash, a brief history, functions, attributes, and simple script usage examples for beginners." 
---
## General
Bash adalah sebuah program penerjemah perintah (*command processor*) sekaligus bahasa pemrograman skrip yang banyak digunakan pada sistem operasi berbasis Unix dan Linux. Di sebagian besar distribusi Linux, Bash berfungsi sebagai antarmuka baris perintah (*shell*) bawaan. Sementara itu, meskipun macOS telah beralih menggunakan `zsh` sebagai *shell* utama sejak tahun 2019, pengguna macOS tetap dapat mengakses dan menjalankan Bash di perangkat mereka.

Secara teknis, terdapat sedikit perbedaan antara istilah *shell* dan *Bash shell*. *Shell* adalah sebutan umum untuk program apa pun yang bertugas membaca serta mengeksekusi perintah yang diketik pengguna. Sedangkan Bash (singkatan dari *Bourne Again SHell*) adalah salah satu jenis *shell* yang paling populer. Karena kepopulerannya yang sangat tinggi, banyak orang secara otomatis merujuk pada Bash ketika membicarakan tentang *shell*.

Bash pertama kali dikembangkan pada tahun 1989 oleh Brian Fox sebagai pengganti gratis (*free replacement*) untuk *Bourne shell* (`sh`). Seiring waktu, Bash mengadopsi berbagai fitur unggulan dari *shell* lain seperti *Korn shell* (`ksh`) dan *C shell* (`csh`). Hal ini menjadikannya alat yang sangat serbaguna bagi administrator sistem (untuk otomatisasi tugas, operasi sistem, dan pemrosesan data) maupun pengembang perangkat lunak (untuk otomatisasi *build*, pengujian, *deployment*, dan manipulasi data).

## Attribute
Berikut adalah beberapa atribut utama yang mendefinisikan dokumentasi dan karakteristik Bash:
- **Nama Lengkap:** Bourne Again SHell (Bash)
- **Pengembang Awal:** Brian Fox (Proyek GNU)
- **Tahun Rilis:** 1989
- **Paradigma:** Skrip prosedural, antarmuka baris perintah (CLI)
- **Lisensi:** GNU General Public License (GPL) - Perangkat lunak bebas dan sumber terbuka (*open-source*)
- **Ekstensi File Umum:** `.sh` atau tanpa ekstensi (dengan deklarasi *shebang* `#!/bin/bash` di baris pertama)

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk memahami cara kerja dasarnya:

### code snipet 1
Menampilkan teks sederhana ke layar terminal menggunakan perintah `echo`.

```bash
#!/bin/bash
# Menampilkan pesan sapaan sederhana
echo "Halo! Selamat belajar pemrograman Bash."
```

### code snipet 2
Menggunakan variabel untuk menyimpan data dan menampilkannya kembali.

```bash
#!/bin/bash
# Mendeklarasikan variabel
nama="Budi"
peran="System Administrator"

# Memanggil variabel dengan tanda $
echo "Nama saya adalah $nama dan saya bekerja sebagai $peran."
```

### code snipet 3
Meminta input dari pengguna menggunakan perintah `read`.

```bash
#!/bin/bash
# Meminta pengguna mengetikkan kota asal
echo "Dari kota mana Anda berasal?"
read kota

echo "Senang bertemu dengan Anda dari kota $kota!"
```

### code snipet 4
Penggunaan percabangan sederhana (`if...else`) untuk mengecek sebuah nilai.

```bash
#!/bin/bash
umur=20

if [ $umur -ge 18 ]; then
    echo "Anda sudah cukup umur."
else
    echo "Anda masih di bawah umur."
fi
```

### code snipet 5
Perulangan sederhana (`for loop`) untuk mencetak daftar angka.

```bash
#!/bin/bash
# Melakukan perulangan dari 1 sampai 5
for i in 1 2 3 4 5
do
    echo "Hitungan ke-$i"
done
```

## Security and Privacy
Penggunaan Bash memberikan akses yang sangat luas terhadap sistem operasi, sehingga aspek keamanan dan privasi harus diperhatikan dengan serius:
- **Validasi Input:** Selalu validasi input pengguna pada skrip untuk mencegah serangan *command injection*.
- **Hak Akses (Permissions):** Hindari menjalankan skrip yang tidak dipercaya menggunakan hak akses `root` atau `sudo`. Gunakan perintah `chmod` secara bijak agar skrip hanya bisa dieksekusi oleh pengguna yang berwenang.
- **Data Sensitif:** Jangan pernah menuliskan kata sandi, *API key*, atau kredensial rahasia secara langsung (*hardcoded*) di dalam file skrip Bash karena file teks biasa sangat mudah dibaca.
- **Penggunaan Tanda Kutip:** Selalu bungkus variabel dengan tanda kutip ganda (contoh: `"$variabel"`) untuk mencegah pemisahan kata yang tidak disengaja atau eksekusi karakter khusus (*globbing*).

## Technical Summary
Secara teknis, Bash bertindak sebagai jembatan antara pengguna dan kernel sistem operasi. Ketika pengguna mengetikkan sebuah perintah atau menjalankan file skrip, Bash akan membaca teks tersebut baris demi baris (sifatnya *interpreted*, bukan *compiled*). Bash kemudian memecah perintah menjadi token, melakukan ekspansi variabel, mengelola pengalihan input/output (*redirection* seperti `>` dan `|`), serta memanggil utilitas sistem atau program yang diminta oleh kernel.

## Spesifications
Berikut adalah spesifikasi teknis dasar dari lingkungan Bash:
- **Jenis Eksekusi:** *Interpreter* (dieksekusi baris demi baris saat dijalankan).
- **Standar Kepatuhan:** Sebagian besar mematuhi standar POSIX (*Portable Operating System Interface*) untuk *shell*.
- **Manajemen Memori & Proses:** Mendukung eksekusi latar belakang (*background jobs*), *subshells*, dan manajemen sinyal sistem (seperti `SIGINT` atau `SIGTERM`).
- **Fitur Interaktif:** Mendukung *auto-completion* (dengan tombol Tab), riwayat perintah (*command history*), dan kustomisasi *prompt*.

## Compability
Berikut adalah tabel kompatibilitas Bash terhadap berbagai sistem operasi dan teknologi terkait:

| Teknologi / Sistem Operasi | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux (Ubuntu, Debian, Fedora, dll.)** | Penuh (Bawaan) | Menjadi *shell* default pada sebagian besar distribusi Linux. |
| **macOS** | Didukung (Tersedia) | Sejak 2019 *shell* bawaan adalah `zsh`, namun Bash masih terinstal dan bisa digunakan. |
| **Windows (via WSL)** | Penuh | Berjalan secara native di dalam *Windows Subsystem for Linux*. |
| **Windows (via Git Bash / Cygwin)** | Didukung | Menggunakan lapisan emulasi untuk menjalankan perintah Bash di Windows. |
| **Unix / BSD** | Didukung | Dapat diinstal melalui pengelola paket (*package manager*) masing-masing. |

## Reference
- W3Schools. (n.d.). *Bash Introduction*. https://www.w3schools.com/bash/bash_intro.php
