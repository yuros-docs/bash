---
date: 2026-12-28T17:00:00+07:00
title: Bash Ownership (chown)
group: Bash
sorts: 9
terms: programing
owner: Hilwa Rachma Nurfauzi
description: Penjelasan Bash Ownership (chown)
---

## General

Perintah chown merupakan perintah dalam sistem operasi berbasis Unix/Linux yang digunakan untuk mengubah kepemilikan suatu file atau direktori. Perubahan tersebut dapat dilakukan terhadap pemilik file, kelompok pengguna, maupun keduanya secara bersamaan.
Pengaturan kepemilikan membantu administrator sistem dalam mengelola hak kepemilikan file serta menentukan pengguna atau kelompok yang bertanggung jawab terhadap file tersebut.
Contoh sintaks dasar:
```bash
chown [options] user[:group] file1 [file2 ...]
```

## Attribute

| Atribut | Fungsi |
|---|---|
| `-R` | Mengubah file dan folder secara rekursif |
| `-v` | Menampilkan pesan untuk setiap file yang diproses |

## Example

###  code snipet 1 - Sintaks



```bash
chown [options] user[:group] file1 [file2 ...]
```

###  code snipet 2 - Opsi -R

Mengubah pemilik folder beserta seluruh file dan subfolder di dalamnya. Berguna jika ingin menerapkan pemilik yang sama ke semuanya. Jika dipakai sendiri, -R tidak menampilkan apa-apa, jadi tambahkan -v untuk melihat tiap perubahan.

```bash
chown -Rv kai:developers project
changed ownership of 'project' from root:root to kai:developers
changed ownership of 'project/file2' from root:root to kai:developers
changed ownership of 'project/file1' from root:root to kai:developers
```

###  code snipet 3 - Opsi -v

Menampilkan pesan rinci untuk setiap file yang diproses.

```bash
chown -v kai file.txt
changed ownership of 'file.txt' from root to kai
```

###  code snipet 4 - Mengganti pemilik dan grup

Mengganti pemilik sekaligus grup dalam satu perintah.

```bash
sudo chown kai:developers file.txt
```

###  code snipet 5 - Mengganti berdasarkan pemilik lama

Hanya mengganti pemilik jika file saat ini dimiliki oleh root.

```bash
sudo chown --from=root kai file.txt
```

## Security and Privacy

Perintah chown memiliki peran dalam pengelolaan keamanan sistem karena memungkinkan administrator mengatur kepemilikan file dan direktori. Pengaturan ini berkaitan dengan pembatasan akses pengguna terhadap informasi yang tersimpan dalam sistem.

Perubahan kepemilikan yang tidak tepat dapat menyebabkan pengguna yang tidak seharusnya memiliki kendali atas suatu file justru memperoleh kepemilikan tersebut. Hal ini berpotensi menimbulkan risiko terhadap kerahasiaan maupun integritas data.

Penggunaan opsi -R juga perlu diperhatikan karena perubahan kepemilikan akan diterapkan pada seluruh isi direktori. Kesalahan dalam menentukan lokasi direktori dapat memengaruhi banyak file sekaligus.

## Technical Summary
Perintah Bash chown merupakan utilitas yang digunakan untuk mengubah kepemilikan file dan direktori pada sistem operasi berbasis Unix/Linux. Perintah ini memungkinkan pengguna mengganti pemilik, kelompok kepemilikan, maupun keduanya secara bersamaan.

`chown` menyediakan beberapa opsi tambahan, seperti `-R` untuk perubahan secara rekursif, `-v` untuk menampilkan informasi proses, serta `-c` untuk menampilkan perubahan yang berhasil dilakukan.

Penggunaan perintah ini membantu administrator mengelola kepemilikan file dan mengatur pengendalian akses dalam sistem.

## Spesifications
- Nama perintah: `chown`
- Fungsi: Mengubah kepemilikan file dan direktori.
- Sintaks: `chown [options] user[:group] file1 [file2 ...]`
- Parameter utama: `options, group, file, dan user`
- Jenis pengaturan: user ownership dan group ownership
- Opsi yang dijelaskan: `-R`   dan `-V`
- Lingkungan penggunaan: Sistem operasi Unix-like melalui terminal

## Compability

| Teknologi | Keterangan |
|---|---|
| Sistem mirip Unix dan Linux yang ada `chown` | Digunakan pada sistem operasi mirip Unix dan Linux |

## Reference

- W3Schools. (n.d.). *Bash Ownership (chown)*. Retrieved December 28, 2026, from https://www.w3schools.com/bash/bash_chown.php
