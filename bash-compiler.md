---
date: 2026-12-28 19:33:00 +0700
title: "Bash Compiler"
group: Bash
sorts: 10
terms: programing
owner: Cahya Amanda
description: "Editor Bash online"
---

## General

Bash Compiler (editor online) W3Schools memungkinkan kita mengubah perintah dan script Bash lalu melihat hasilnya di browser. Bash sebenarnya diterjemahkan baris demi baris (interpreter), bukan dikompilasi. Editor Try it Yourself tidak menerima input keyboard, jadi input dikirim dengan echo.

## Attribute

| Atribut | Keterangan |
|---|---|
| `Try it Yourself` | Membuka editor |
| `Editor` | Tempat menulis script |
| `Result` | Menampilkan output |

## Example

### Code Snippet 1: Hello World

```bash
echo "Halo, Dunia!"
```

Output:

```text
Halo, Dunia!
```

### Code Snippet 2: Berhitung

```bash
a=5
b=3
echo "Jumlah: $((a + b))"
```

Output:

```text
Jumlah: 8
```

### Code Snippet 3: Mengirim input dengan echo

```bash
echo "Budi" | { read -r nama; echo "Halo, $nama"; }
```

Output:

```text
Halo, Budi
```

### Code Snippet 4: Perulangan

```bash
for i in {1..3}; do
  echo "Langkah $i"
done
```

Output:

```text
Langkah 1
Langkah 2
Langkah 3
```

### Code Snippet 5: Melihat versi Bash

```bash
bash --version | head -n 1
```

Output (versi bisa berbeda, tergantung sistem):

```text
GNU bash, version 5.2.21(1)-release (x86_64-pc-linux-gnu)
```

## Security and Privacy

Jangan memasukkan kata sandi atau data pribadi ke editor online.

## Technical Summary

Cocok untuk latihan cepat; fitur sistem seperti jaringan atau cron bisa terbatas.

## Spesifications

Kebutuhan: browser dan koneksi internet.

## Compability

| Teknologi | Didukung | Catatan |
|---|---|---|
| Browser desktop | Ya | Paling nyaman |
| Browser HP | Ya | Layar lebih kecil |

## Reference

- W3Schools. (n.d.). *Bash Online Compiler*. https://www.w3schools.com/bash/bash_compiler.php
