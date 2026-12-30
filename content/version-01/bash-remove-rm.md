---
date: 2026-12-28T15:13:00+07:00
title: Bash Remove (rm)
group: Bash
sorts: 1
terms: Programing
owner: Nur Fitriana Agustin
description: Panduan dasar menggunakan perintah rm di Bash untuk menghapus file dan direktori.
---

## General

Perintah `rm` digunakan untuk menghapus file maupun direktori langsung dari terminal. Hal yang paling penting untuk diingat adalah berhati-hati saat menggunakannya, karena file yang sudah dihapus lewat `rm` tidak mudah untuk dikembalikan lagi.

Untuk penggunaan paling sederhana, cukup ketik `rm` diikuti nama file yang ingin dihapus (`rm filename`).

## Attribute

Ada beberapa opsi yang bisa ditambahkan agar perintah `rm` bekerja sesuai kebutuhan:

* `-r`: Menghapus folder beserta seluruh file dan subfolder di dalamnya.
* `-i`: Meminta konfirmasi dulu sebelum setiap file benar-benar dihapus.
* `-f`: Memaksa penghapusan berjalan tanpa bertanya atau menampilkan peringatan.
* `-v`: Mode *verbose*, yaitu menampilkan daftar file yang sedang dihapus di layar terminal agar prosesnya lebih mudah dipantau.

## Example

Berikut beberapa contoh penggunaan perintah `rm`:

### code snipet 1
Menghapus satu file:
```bash
[user@localhost] $ rm my_file.txt
```

### code snipet 2
Menghapus file sambil menampilkan prosesnya (`-v`):
```bash
[user@localhost] $ rm -v my_new_file.txt
removed 'my_new_file.txt'
```

### code snipet 3
Menghapus folder beserta seluruh isinya (`-r`):
```bash
[user@localhost] $ rm -r directory
```

### code snipet 4
Meminta konfirmasi sebelum menghapus file (`-i`):
```bash
[user@localhost] $ rm -i my_file.txt
rm: remove regular file 'my_file.txt'?
```

### code snipet 5
Memaksa penghapusan file tanpa konfirmasi (`-f`):
```bash
[user@localhost] $ rm -f file.txt
```

## Security and Privacy

* File yang dihapus dengan perintah `rm` sulit dipulihkan karena tidak dipindahkan ke tempat sampah sementara (*Recycle Bin* / *Trash*).
* Selalu periksa kembali nama file atau folder sebelum menekan Enter, terutama saat memakai opsi `-r` dan `-f`.
* Untuk menghapus folder dengan lebih aman, gabungkan opsi `-i` dan `-r` (`rm -i -r images`) supaya sistem meminta konfirmasi dulu sebelum masuk dan menghapus isinya.

## Technical Summary

Secara teknis, `rm` menghapus tautan (*unlink*) file dari direktori sistem file. Ketika dijalankan dengan opsi `-r`, perintah ini akan menelusuri isi folder terlebih dahulu sebelum menghapus folder induknya. Opsi `-i` menambahkan jeda konfirmasi dari pengguna, sementara opsi `-f` langsung melewati konfirmasi tersebut.

## Spesifications

* **Nama Perintah:** `rm` (*remove*)
* **Sintaks Dasar:** `rm [opsi] nama_file`
* **Kategori:** Manajemen File dan Direktori (*Bash Commands*)
* **Opsi Utama:** `-r`, `-i`, `-f`, `-v`
* **Keluaran Terminal:** Kosong secara bawaan saat berhasil, kecuali memakai opsi `-v` atau `-i`.

## Compability

| Lingkungan / OS | Status Dukungan | Catatan |
| :--- | :--- | :--- |
| Linux (GNU Bash) | Didukung Penuh | Perintah bawaan di semua distribusi Linux. |
| macOS (Terminal) | Didukung Penuh | Mendukung opsi `-r`, `-i`, `-f`, dan `-v`. |
| Windows (Git Bash / WSL) | Didukung Penuh | Berjalan di lingkungan emulasi Unix/Linux. |
| Windows (PowerShell) | Alias | Tersedia sebagai alias dari `Remove-Item`. |

## Reference

* W3Schools. (n.d.). *Bash rm Command - Remove Files or Directories*. [https://www.w3schools.com/bash/](https://www.w3schools.com/bash/)
