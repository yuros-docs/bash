---
date: 2026-12-28 19:33:00 +0700
title: "Bash Exit Codes"
group: Bash
sorts: 2
terms: programing
owner: Cahya Amanda
description: "Command result status code"
---

## General

Setiap perintah mengembalikan angka saat selesai, disebut exit code. Angka 0 berarti berhasil, sedangkan 1 sampai 255 berarti ada masalah.

## Attribute

| Atribut | Keterangan |
|---|---|
| `$?` | Exit code perintah terakhir |
| `exit N` | Mengakhiri script dengan kode N |
| `&&` | Jalankan jika perintah sebelumnya berhasil |
| `\|\|` | Jalankan jika perintah sebelumnya gagal |

## Example

### Code Snippet 1: Membaca exit code

```bash
ls file_tidak_ada 2> /dev/null
status=$?
echo "Exit code: $status"
```

Output:

```text
Exit code: 2
```

### Code Snippet 2: Keluar dengan error

```bash
if [ ! -f config.txt ]; then
  echo "config.txt tidak ditemukan"
  exit 1
fi
echo "Config ditemukan"
```

Output:

```text
config.txt tidak ditemukan
```

### Code Snippet 3: Jalankan hanya jika gagal

```bash
cat hilang.txt 2> /dev/null || echo "File tidak ditemukan"
```

Output:

```text
File tidak ditemukan
```

### Code Snippet 4: Exit code di dalam if

```bash
echo "Dewi" > daftar.txt
if grep -q "Dewi" daftar.txt; then
  echo "Dewi ada di daftar"
else
  echo "Dewi tidak ada di daftar"
fi
```

Output:

```text
Dewi ada di daftar
```

### Code Snippet 5: Berhenti saat error

```bash
set -e   # hentikan script jika ada perintah gagal
echo "Langkah 1"
ls file_tidak_ada 2> /dev/null
echo "Langkah 2"   # tidak akan dijalankan
```

Output:

```text
Langkah 1
```

## Security and Privacy

Jangan abaikan exit code pada operasi penting seperti menyalin atau menghapus file.

## Technical Summary

Simpan `$?` segera karena nilainya berubah setiap ada perintah baru.

## Spesifications

Rentang 0-255. Umum: 0 berhasil, 1 error umum, 126 tidak bisa dieksekusi, 127 perintah tidak ditemukan, 130 dihentikan Ctrl+C.

## Compability

| Teknologi | Didukung | Catatan |
|---|---|---|
| Linux | Ya | Bash umumnya sudah terpasang |
| macOS | Sebagian | Shell bawaannya zsh; jalankan dengan bash (bawaan versi 3.2) |
| Windows | Ya | Lewat WSL atau Git Bash |

## Reference

- W3Schools. (n.d.). *Bash Exit Codes*. https://www.w3schools.com/bash/bash_exit_codes.php
