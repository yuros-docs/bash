---
date: 2026-12-29T09:00:00+07:00
title: Bash Directory Usage (du)
group: Bash
sorts: 4
terms: Programing
owner: Naila Islamiyati
description: Dokumentasi perintah Bash du untuk memperkirakan penggunaan ruang penyimpanan pada file dan direktori.
---

## General

Perintah `du` (Disk Usage) digunakan untuk memperkirakan jumlah ruang penyimpanan yang digunakan oleh file dan direktori.

Perintah ini berguna untuk mengetahui seberapa banyak ruang penyimpanan yang digunakan oleh suatu file maupun direktori.


## Attribute

Hasil keluaran dari perintah `du` terdiri dari dua kolom utama, yaitu:

- **Size:** Jumlah ruang penyimpanan yang digunakan oleh file atau direktori.
- **Path:** Lokasi atau jalur file maupun direktori.

Perintah `du` memiliki beberapa opsi untuk mengubah cara kerjanya:

- `-h`: Menampilkan ukuran dalam format yang mudah dibaca manusia, seperti KB dan MB.
- `-s`: Menampilkan hanya jumlah total ukuran setiap item.
- `-a`: Menampilkan ukuran seluruh file, bukan hanya direktori.
- `-c`: Menghasilkan jumlah total keseluruhan.
- `--max-depth=N`: Membatasi kedalaman penelusuran direktori.

## Example

### Code Snippet 1: Basic Usage

Perintah `du` digunakan untuk menampilkan perkiraan penggunaan ruang penyimpanan pada file dan direktori.

**Kode:**

```bash
du
```

**Contoh output:**

```text
8    ./dir1/subdir1
16   ./dir1
8    ./dir2/subdir2
20   ./dir2
44   .
```

Tanpa menggunakan opsi tambahan, ukuran dihitung dalam blok 1 KB. Oleh karena itu, angka 44 menunjukkan penggunaan ruang penyimpanan sebesar 44 KB.

### Code Snippet 2: Show Sizes in Human-Readable Format

Opsi `-h` digunakan untuk menampilkan ukuran penyimpanan dalam format yang mudah dibaca manusia, seperti KB dan MB.

**Kode:**

```bash
du -h
```

**Contoh output:**

```text
8.0K    ./dir1/subdir1
16K     ./dir1
8.0K    ./dir2/subdir2
20K     ./dir2
44K     .
```

Dengan opsi ini, ukuran penyimpanan ditampilkan menggunakan satuan yang lebih mudah dipahami.

### Code Snippet 3: Show Only Total Size

Opsi `-s` digunakan untuk menampilkan hanya jumlah total penggunaan ruang penyimpanan dari suatu direktori atau item.

**Kode:**

```bash
du -s
```

**Contoh output:**

```text
44    .
```

Perintah tersebut hanya menampilkan total penggunaan ruang penyimpanan tanpa merinci setiap subdirektori.

### Code Snippet 4: Show Sizes for All Files

Opsi `-a` digunakan untuk menampilkan ukuran seluruh file, bukan hanya direktori.

**Kode:**

```bash
du -a
```

**Contoh output:**

```text
4     ./dir1/a.txt
4     ./dir1/subdir1/b.txt
8     ./dir1/subdir1
16    ./dir1
8     ./dir2/c.txt
4     ./dir2/subdir2/d.txt
8     ./dir2/subdir2
20    ./dir2
4     ./file1.txt
44    .
```

Perintah ini menampilkan ukuran setiap file dan direktori sehingga penggunaan ruang penyimpanan dapat diketahui secara lebih rinci.

### Code Snippet 5: Produce a Grand Total

Opsi `-c` digunakan untuk menghasilkan jumlah total keseluruhan penggunaan ruang penyimpanan.

Opsi ini berguna ketika perintah `du` digunakan pada beberapa direktori sekaligus.

**Kode:**

```bash
du -c dir1 dir2
```

**Contoh output:**

```text
8     dir1/subdir1
16    dir1
8     dir2/subdir2
20    dir2
36    total
```

Hasil tersebut menampilkan penggunaan ruang penyimpanan masing-masing direktori dan jumlah total keseluruhannya.

### Code Snippet 6: Limit Directory Traversal Depth

Opsi `--max-depth=N` digunakan untuk membatasi kedalaman penelusuran direktori.

Contoh berikut menggunakan nilai `1` untuk menampilkan penggunaan ruang penyimpanan pada direktori tingkat atas tanpa menampilkan rincian subdirektori yang lebih dalam.

**Kode:**

```bash
du --max-depth=1
```

**Contoh output:**

```text
16    ./dir1
20    ./dir2
44    .
```

Perintah tersebut menampilkan penggunaan ruang penyimpanan setiap direktori pada tingkat teratas dan jumlah keseluruhannya.

### Code Snippet 7: Limit Directory Traversal Depth to 2

Opsi `--max-depth=2` digunakan untuk membatasi penelusuran direktori hingga kedalaman dua tingkat.

**Kode:**

```bash
du --max-depth=2
```

**Contoh output:**

```text
8     ./dir1/subdir1
16    ./dir1
8     ./dir2/subdir2
20    ./dir2
44    .
```

Dengan nilai kedalaman dua, hasil yang ditampilkan mencakup penggunaan ruang penyimpanan direktori hingga dua tingkat, termasuk subdirektorinya.

### Code Snippet 8: Combining Options

Beberapa opsi dapat digabungkan untuk menampilkan informasi yang lebih lengkap.

Contohnya, `-h` dan `--max-depth=1` digunakan secara bersamaan untuk menampilkan ukuran penyimpanan dalam format yang mudah dibaca dengan membatasi kedalaman penelusuran direktori.

**Kode:**

```bash
du -h --max-depth=1
```

**Contoh output:**

```text
16K    ./dir1
20K    ./dir2
44K    .
```

Penggabungan kedua opsi tersebut memudahkan pengguna melihat ukuran penyimpanan direktori tingkat atas menggunakan format yang mudah dipahami.

## Security and Privacy

Perintah `du` digunakan untuk memeriksa penggunaan ruang penyimpanan file dan direktori pada sistem.

## Technical Summary

Perintah `du` digunakan untuk memperkirakan penggunaan ruang penyimpanan pada file dan direktori.

Informasi yang ditampilkan meliputi ukuran penyimpanan dan lokasi file atau direktori.

Perintah `du` memiliki beberapa opsi, yaitu `-h`, `-s`, `-a`, `-c`, dan `--max-depth=N`. Opsi tersebut dapat digunakan untuk mengatur tampilan ukuran, menampilkan total penggunaan penyimpanan, melihat ukuran seluruh file, serta membatasi kedalaman penelusuran direktori.

## Spesifications

| Perintah/Opsi | Fungsi |
|---|---|
| `du` | Menampilkan perkiraan penggunaan ruang penyimpanan. |
| `-h` | Menampilkan ukuran dalam format yang mudah dibaca manusia. |
| `-s` | Menampilkan jumlah total ukuran setiap item. |
| `-a` | Menampilkan ukuran seluruh file dan direktori. |
| `-c` | Menghasilkan jumlah total keseluruhan. |
| `--max-depth=1` | Membatasi penelusuran hingga satu tingkat. |
| `--max-depth=2` | Membatasi penelusuran hingga dua tingkat. |
| `-h --max-depth=1` | Menggabungkan format ukuran yang mudah dibaca dengan pembatasan kedalaman direktori. |

## Compability

| Komponen | Keterangan |
|---|---|
| Sistem yang dibahas | Linux |
| Perintah | `du` |
| Fungsi | Memperkirakan penggunaan ruang penyimpanan |
| Satuan ukuran | Blok 1 KB, KB, dan MB |
| Objek yang diperiksa | File dan direktori |
| Opsi | `-h`, `-s`, `-a`, `-c`, `--max-depth=N` |

## Reference

W3Schools. (n.d.). *Bash du command - File space usage*. https://www.w3schools.com/bash/bash_du.php
