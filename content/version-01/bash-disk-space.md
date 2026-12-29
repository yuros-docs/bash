---
date: 2026-12-29T09:00:00+07:00
title: Bash Disk Space (df)
group: Bash
sorts: 3
terms: Programing
owner: Naila Islamiyati
description: Dokumentasi perintah Bash df untuk menampilkan penggunaan ruang penyimpanan pada sistem file.
---

## General

Perintah `df` (Disk Free) digunakan untuk menampilkan informasi penggunaan ruang penyimpanan pada sistem file.

Perintah ini merupakan alat yang berguna untuk memeriksa kapasitas penyimpanan yang tersedia pada sistem.

## Attribute

Hasil keluaran dari perintah `df` terdiri dari beberapa kolom yang menunjukkan informasi berbeda mengenai penggunaan ruang penyimpanan pada sistem file, yaitu:

- **Filesystem:** Nama sistem file.
- **1K-blocks:** Ukuran total sistem file dalam blok 1 KB.
- **Used:** Jumlah ruang penyimpanan yang telah digunakan.
- **Available:** Jumlah ruang penyimpanan yang masih tersedia untuk digunakan.
- **Use%:** Persentase ruang penyimpanan yang telah digunakan.
- **Mounted on:** Direktori tempat sistem file dipasang (mount).

Perintah `df` memiliki beberapa opsi untuk mengubah informasi yang ditampilkan:

- `-h`: Menampilkan ukuran dalam format yang mudah dibaca manusia, seperti KB dan MB.
- `-a`: Menampilkan semua sistem file, termasuk yang kosong.
- `-T`: Menampilkan jenis sistem file.
- `-i`: Menampilkan penggunaan inode.
- `-P`: Menggunakan format keluaran POSIX.

## Example

### Code Snippet 1: Basic Usage

Perintah `df` digunakan untuk menampilkan informasi penggunaan ruang penyimpanan pada sistem file.

**Kode:**

```bash
df
```

**Contoh output:**

```text
Filesystem     1K-blocks    Used Available Use% Mounted on
/dev/sda1       20480000 1024000  19456000   5% /
tmpfs            4096000       0   4096000   0% /dev/shm
/dev/sdb1       10240000  512000   9728000   5% /mnt/data
```

Pada contoh tersebut, informasi menunjukkan kapasitas total, ruang yang telah digunakan, ruang yang tersedia, dan persentase penggunaan setiap sistem file.

### Code Snippet 2: Show Sizes in Human-Readable Format

Opsi `-h` digunakan untuk menampilkan ukuran penyimpanan dalam format yang mudah dibaca manusia, seperti KB, MB, dan GB.

**Kode:**

```bash
df -h
```

**Contoh output:**

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        20G 1000M   19G   5% /
tmpfs           4.0G     0  4.0G   0% /dev/shm
/dev/sdb1       9.8G  500M  9.3G   5% /mnt/data
```

Opsi ini mempermudah pengguna dalam membaca ukuran kapasitas penyimpanan tanpa harus menghitung blok 1 KB.

### Code Snippet 3: Show All File Systems

Opsi `-a` digunakan untuk menampilkan semua sistem file, termasuk sistem file yang kosong.

**Kode:**

```bash
df -a
```

**Contoh output:**

```text
Filesystem     1K-blocks    Used Available Use% Mounted on
/dev/sda1       20480000 1024000  19456000   5% /
tmpfs            4096000       0   4096000   0% /dev/shm
/dev/sdb1       10240000  512000   9728000   5% /mnt/data
none                   0       0         0    - /proc/sys/fs/binfmt_misc
```

Perintah ini menampilkan seluruh sistem file, termasuk sistem file yang tidak memiliki kapasitas penyimpanan terpakai.

### Code Snippet 4: Show File System Type

Opsi `-T` digunakan untuk menampilkan jenis atau tipe sistem file yang digunakan.

**Kode:**

```bash
df -T
```

**Contoh output:**

```text
Filesystem     Type     1K-blocks    Used Available Use% Mounted on
/dev/sda1      ext4      20480000 1024000  19456000   5% /
tmpfs          tmpfs      4096000       0   4096000   0% /dev/shm
/dev/sdb1      ext4      10240000  512000   9728000   5% /mnt/data
```

Jenis sistem file menunjukkan format dan struktur yang digunakan untuk menyimpan serta mengatur data pada disk.

Beberapa jenis sistem file yang umum digunakan adalah `ext4`, `ntfs`, dan `vfat`. Setiap jenis sistem file memiliki fitur, keterbatasan, dan kompatibilitas yang berbeda dengan sistem operasi.

### Code Snippet 5: Show Inode Usage

Opsi `-i` digunakan untuk menampilkan penggunaan inode pada sistem file.

**Kode:**

```bash
df -i
```

**Contoh output:**

```text
Filesystem      Inodes IUsed   IFree IUse% Mounted on
/dev/sda1      1310720  2560 1308160    1% /
tmpfs          1048576     1 1048575    1% /dev/shm
/dev/sdb1       655360   100  655260    1% /mnt/data
```

Inode merupakan struktur data yang digunakan oleh banyak sistem file untuk menyimpan informasi mengenai file dan direktori, seperti ukuran, pemilik, izin akses, dan waktu.

Setiap file atau direktori memiliki inode yang unik. Perintah `df -i` menampilkan penggunaan inode yang penting terutama pada sistem dengan banyak file berukuran kecil.

### Code Snippet 6: Use POSIX Output Format

Opsi `-P` digunakan untuk menampilkan hasil keluaran dalam format POSIX (Portable Operating System Interface).

**Kode:**

```bash
df -P
```

**Contoh output:**

```text
Filesystem     1024-blocks    Used Available Capacity Mounted on
/dev/sda1       20480000 1024000  19456000       5% /
tmpfs            4096000       0   4096000       0% /dev/shm
/dev/sdb1       10240000  512000   9728000       5% /mnt/data
```

POSIX merupakan kumpulan standar yang ditetapkan oleh IEEE untuk menjaga kompatibilitas antar sistem operasi.

Opsi `-P` menghasilkan keluaran yang sesuai dengan format POSIX sehingga memberikan konsistensi pada berbagai lingkungan dan sistem.

### Code Snippet 7: Combining Options

Beberapa opsi dapat digabungkan untuk menghasilkan informasi yang lebih lengkap.

Contohnya, `-hT` digunakan untuk menampilkan ukuran penyimpanan dalam format yang mudah dibaca sekaligus menunjukkan jenis sistem file.

**Kode:**

```bash
df -hT
```

**Contoh output:**

```text
Filesystem     Type     Size  Used Avail Use% Mounted on
/dev/sda1      ext4      20G 1000M   19G   5% /
tmpfs          tmpfs    4.0G     0  4.0G   0% /dev/shm
/dev/sdb1      ext4     9.8G  500M  9.3G   5% /mnt/data
```

Dengan menggabungkan kedua opsi tersebut, pengguna dapat melihat ukuran penyimpanan sekaligus jenis sistem file dalam satu tampilan.

## Security and Privacy

Perintah `df` digunakan untuk menampilkan informasi kapasitas dan penggunaan ruang penyimpanan pada sistem file.

## Technical Summary

Perintah `df` digunakan untuk melaporkan penggunaan ruang penyimpanan pada sistem file.

Informasi yang ditampilkan meliputi nama sistem file, ukuran total, ruang yang digunakan, ruang yang tersedia, persentase penggunaan, dan lokasi pemasangan sistem file.

Perintah `df` menyediakan beberapa opsi, yaitu `-h`, `-a`, `-T`, `-i`, dan `-P`. Opsi tersebut dapat digunakan secara terpisah maupun digabungkan untuk menampilkan informasi penyimpanan secara lebih lengkap.

## Spesifications

| Perintah/Opsi | Fungsi |
|---|---|
| `df` | Menampilkan penggunaan ruang penyimpanan pada sistem file. |
| `-h` | Menampilkan ukuran dalam format yang mudah dibaca manusia. |
| `-a` | Menampilkan semua sistem file, termasuk yang kosong. |
| `-T` | Menampilkan jenis sistem file. |
| `-i` | Menampilkan penggunaan inode. |
| `-P` | Menggunakan format keluaran POSIX. |
| `-hT` | Menggabungkan tampilan ukuran yang mudah dibaca dengan jenis sistem file. |

## Compability

| Komponen | Keterangan |
|---|---|
| Sistem yang dibahas | Sistem file Linux |
| Perintah | `df` |
| Fungsi | Memeriksa penggunaan ruang penyimpanan |
| Format ukuran | Blok 1 KB dan format yang mudah dibaca manusia |
| Format keluaran | POSIX |
| Jenis sistem file yang dicontohkan | ext4, tmpfs |

## Reference

W3Schools. (n.d.). *Bash df command - File system disk space usage*. https://www.w3schools.com/bash/bash_df.php
