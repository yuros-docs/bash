---
date: 2026-12-28T19:00:00+07:00
title: Bash Group (chgrp)
group: Bash
sorts: 10
terms: programing
owner: Hilwa Rachma Nurfauzi
description: Penjelasan Bash Group (chgrp)
---

## General

Perintah `chgrp` digunakan untuk mengubah grup pemilik file dan folder di sistem Unix-like, yaitu mengatur grup mana yang memiliki file atau direktori.

Setiap file atau direktori dalam sistem Unix/Linux memiliki informasi kelompok kepemilikan yang menunjukkan kelompok pengguna yang terkait dengan objek tersebut. Melalui perintah `chgrp` , pengguna dapat mengganti kelompok kepemilikan sesuai dengan kebutuhan pengelolaan sistem.

```bash
chgrp [options] group file1 [file2 ...]
```

## Attribute

| Atribut | Fungsi |
|---|---|
| `-R` | Mengubah file dan folder secara rekursif |
| `-v` | Menampilkan pesan untuk setiap file yang diproses |

## Example

###  code snipet 1 - Sintaks



```bash
chgrp [options] group file1 [file2 ...]
```

###  code snipet 2 - Opsi -R

Mengubah grup pemilik folder beserta seluruh file dan subfolder di dalamnya. Berguna jika ingin menerapkan grup yang sama ke semuanya. Jika dipakai sendiri, -R tidak menampilkan apa-apa, jadi tambahkan -v untuk melihat tiap perubahan.

```bash
chgrp -Rv developers project
changed group of 'project' from staff to developers
changed group of 'project/file1' from staff to developers
changed group of 'project/file2' from staff to developers
```

###  code snipet 3 - Opsi -v

Menampilkan pesan rinci untuk setiap file yang diproses.

```bash
chgrp -v developers file.txt
changed group of 'file.txt' from staff to developers
```

###  code snipet 4 - Mengganti grup beberapa file

Mengganti grup pada beberapa file sekaligus.

```bash
chgrp developers file1.txt file2.txt
```

###  code snipet 5 - Mengikuti grup file lain

Menyamakan grup suatu file dengan grup file acuan.

```bash
chgrp --reference=file1.txt file2.txt
```

## Security and Privacy

Perubahan kelompok kepemilikan yang tidak tepat dapat menyebabkan pengaturan akses menjadi tidak sesuai. Hal ini berpotensi memberikan kesempatan kepada kelompok pengguna yang tidak semestinya untuk mengakses file.

Penggunaan opsi -R perlu dilakukan dengan hati-hati karena perubahan akan diterapkan pada seluruh isi direktori. 

## Technical Summary
Perintah Bash `chgrp` menyediakan beberapa opsi tambahan, seperti `-R` untuk mengubah kelompok kepemilikan secara rekursif, `-v` untuk menampilkan informasi proses, dan `-c` untuk menampilkan perubahan yang terjadi.

Penggunaan `chgrp` membantu administrator dalam mengelola kelompok kepemilikan file sehingga pengaturan sistem dapat disesuaikan dengan kebutuhan pengguna.

## Specifications
Informasi umum yang dicantumkan:
- Jenis perintah: Command-line utility.
- Lingkungan penggunaan: Sistem operasi berbasis Unix/Linux.
- Antarmuka: Command-line interface (CLI).
- Objek pengelolaan: File dan direktori.
- Informasi yang diubah: Kelompok kepemilikan file.
- Opsi tambahan: -R, -v, -c, -f, dan -h.

## Compability

| Teknologi | Keterangan |
|---|---|
| Sistem mirip Unix dan Linux dengan adanya `chgrp` | Digunakan pada sistem operasi mirip Unix dan juga Linux |

## Reference

- W3Schools. (n.d.). *Bash Group (chgrp)*. Retrieved December 28, 2026, from https://www.w3schools.com/bash/bash_chgrp.php
