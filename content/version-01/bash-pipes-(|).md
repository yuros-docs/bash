---
date: 2026-12-28 23:14:00 +0700
title: Bash Pipes (|)
group: Bash
sorts: 8
terms: Programing
owner: Nur Fitriana Agustin
description: Panduan menghubungkan beberapa perintah di Bash menggunakan operator pipe (|) untuk memproses data secara berurutan.
---

## General

Operator *pipe* (`|`) di Bash berfungsi untuk meneruskan keluaran (*output*) dari satu perintah secara langsung sebagai masukan (*input*) bagi perintah berikutnya. Dengan fitur ini, kita bisa menggabungkan beberapa perintah sederhana menjadi satu rangkaian untuk menyelesaikan pekerjaan yang lebih kompleks.

Seluruh contoh di bawah ini menggunakan isi file `fruits.txt` berikut:
```text
apple
banana
apple
cherry
banana
apple
```

Perbedaan utamanya dengan *redirection*: *pipe* (`|`) menghubungkan satu perintah ke perintah lain, sedangkan *redirection* (`>`) menghubungkan perintah ke sebuah file.

## Attribute

Beberapa perintah yang sering dipadukan dalam rangkaian *pipe* berdasarkan materi di atas:

* `head -n 2`: Mengambil dua baris pertama dari data yang diterima.
* `sort`: Mengurutkan baris teks berdasarkan abjad atau angka (ditambah `-rn` untuk mengurutkan angka secara terbalik dari terbesar ke terkecil).
* `uniq`: Menghapus baris duplikat yang berurutan (ditambah `-c` untuk menghitung jumlah kemunculan setiap baris).
* `wc -l`: Menghitung total baris dari *output* yang diteruskan melalui *pipe*.
* `tee`: Menyimpan *output* ke dalam sebuah file sekaligus tetap menampilkannya ke layar (atau meneruskannya ke perintah selanjutnya).

## Example

### code snipet 1
Meneruskan isi file dari `cat` ke `head -n 2` untuk menampilkan dua baris pertama:
```bash
[user@localhost] $ cat fruits.txt | head -n 2
apple
banana
```

### code snipet 2
Mengurutkan isi file lalu menghapus baris yang duplikat menggunakan `sort` dan `uniq`:
```bash
[user@localhost] $ sort fruits.txt | uniq
apple
banana
cherry
```

### code snipet 3
Menghitung jumlah kemunculan tiap baris dengan `uniq -c`, lalu mengurutkannya dari yang terbanyak dengan `sort -rn`:
```bash
[user@localhost] $ sort fruits.txt | uniq -c | sort -rn
      3 apple
      2 banana
      1 cherry
```

### code snipet 4
Menghitung berapa banyak baris yang mengandung kata `"apple"` menggunakan `grep` dan `wc -l`:
```bash
[user@localhost] $ grep apple fruits.txt | wc -l
3
```

### code snipet 5
Menyimpan hasil ke file `unique.txt` sekaligus menampilkannya di layar menggunakan `tee`:
```bash
[user@localhost] $ sort fruits.txt | uniq | tee unique.txt
apple
banana
cherry
[user@localhost] $ cat unique.txt
apple
banana
cherry
```

## Security and Privacy

Pastikan setiap perintah dalam rangkaian *pipe* sudah sesuai sebelum dijalankan, terutama apabila di bagian akhir rantai terdapat perintah yang dapat menulis atau menimpa file seperti `tee`. Perlu diingat pula bahwa *pipe* secara bawaan hanya meneruskan keluaran normal (*stdout*), bukan pesan *error* (*stderr*), sehingga kesalahan pada perintah di awal rantai mungkin tetap muncul di layar atau memengaruhi hasil perintah berikutnya.

## Technical Summary

Secara teknis, operator `|` menghubungkan aliran keluaran standar (`stdout`) dari perintah di sebelah kiri ke aliran masukan standar (`stdin`) milik perintah di sebelah kanan tanpa perlu membuat file perantara di media penyimpanan. Kita dapat merangkai sebanyak mungkin perintah secara berurutan, di mana masing-masing perintah bekerja langsung pada data hasil olahan perintah sebelumnya.

## Spesifications

* **Operator:** `|` (*pipe*)
* **Sintaks Dasar:** `[command_1] | [command_2]`
* **Kategori:** *Pipes and Redirection*
* **Perintah Pendukung Umum:** `head`, `sort`, `uniq`, `grep`, `wc`, `tee`
* **Output:** Bergantung pada perintah terakhir di dalam rangkaian *pipe*.

## Compability

| Lingkungan / OS | Status | Catatan |
| :--- | :--- | :--- |
| Linux (GNU Bash) | Didukung | Fitur standar di semua distribusi Linux. |
| macOS (Terminal) | Didukung | Mendukung rangkaian *pipe* pada Bash maupun Zsh. |
| Windows (Git Bash / WSL) | Didukung | Berjalan normal di lingkungan emulasi Unix/Linux. |
| Windows (PowerShell / CMD) | Didukung | Operator *pipe* tersedia, namun cara kerjanya berbeda (PowerShell meneruskan objek, bukan teks biasa). |

## Reference

* W3Schools. (n.d.). *Bash Pipes*. https://www.w3schools.com/bash/
