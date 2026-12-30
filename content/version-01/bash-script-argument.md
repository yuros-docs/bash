---
date: 2026-12-29T22:40:00+07:00
title: Bash Script Arguments
group: bash
sorts: 61
terms: programing
owner: Inesa Aryani
description: A guide to reading and managing Bash script arguments using special variables ($0, $1, $#, $@), argument count validation, default values, loops, and shift.
---
## General
Argumen adalah nilai yang diberikan ke skrip Bash saat dijalankan, ditulis setelah nama skrip. Di dalam skrip, nilai tersebut dibaca melalui parameter posisi ($1, $2, dan seterusnya) serta variabel khusus bawaan shell.

## Attribute
Variabel Khusus: $0 (nama skrip), $1, $2, ... (argumen ke-1, ke-2, dst.), $# (jumlah argumen), dan $@ (seluruh argumen sebagai kata terpisah saat dikutip).

Iterasi Argumen: Menggunakan for item in "$@" agar argumen yang mengandung spasi tetap utuh.

Validasi Jumlah Argumen: Memeriksa $# sebelum memproses data dan menampilkan panduan usage bila kurang.

Nilai Default: Menggunakan ${1:-nilai_default} ketika argumen tidak diberikan.

Pergeseran Argumen (shift): Menghapus argumen pertama sehingga $2 bergeser menjadi $1 dan $# berkurang.

## Example

###  code snipet 1
```#!/bin/bash
operator=${1:-"Operator"}
lingkungan=${2:-"staging"}
echo "Halo, $operator! Target deployment: $lingkungan."
```
###  code snipet 2
```Bash
#!/bin/bash
echo "Nama skrip : $0"
echo "Jumlah arg   : $#"
echo "Daftar arg   : $@"
[ "$#" -eq 0 ] && echo "Catatan: tidak ada argumen yang dikirim."
```
###  code snipet 3
```Bash
#!/bin/bash
indeks=1
for target in "$@"; do
  echo "Target #$indeks: $target"
  ((indeks++))
done
```
###  code snipet 4

```#!/bin/bash
if [ "$#" -lt 1 ]; then
  echo "Usage: $0 <nama_proyek> [branch]"
  exit 1
fi
proyek=$1
branch=${2:-main}
echo "Menyiapkan proyek $proyek pada branch $branch..."
```
###  code snipet 5
```Bash
#!/bin/bash
if [ "$#" -lt 2 ]; then
  echo "Usage: $0 <aksi> <item1> [item2...]"
  exit 1
fi
aksi=$1
shift
echo "Aksi aktif : $aksi"
echo "Sisa item  : $#"
echo "Item pertama setelah shift: $1"
```

## Security and Privacy

Quoting pada "$@" dan Argumen: Selalu bungkus "$@" dan variabel argumen dengan tanda kutip ganda agar argumen berisi spasi atau karakter khusus tidak dipecah menjadi beberapa token tak terduga.

Validasi Batas & Keluar Bersih: Periksa $# sebelum mengakses $1 atau menjalankan shift, lalu hentikan eksekusi dengan exit 1 bila input tidak memenuhi syarat.
## Technical Summary

Parameter posisi (`$1`–`$9`, `${10}` dst.) dan variabel khusus dikelola langsung oleh *shell* saat eksekusi skrip. Penggunaan `"$@"` mempertahankan batas tiap argumen secara akurat, sedangkan perintah `shift [n]` menggeser parameter posisi ke kiri sebanyak `n` langkah (bawaan `1`) dan memperbarui nilai `$#`.

## Technical Summary
Parameter posisi (`$1`–`$9`, `${10}` dst.) dan variabel khusus dikelola langsung oleh *shell* saat eksekusi skrip. Penggunaan `"$@"` mempertahankan batas tiap argumen secara akurat, sedangkan perintah `shift [n]` menggeser parameter posisi ke kiri sebanyak `n` langkah (bawaan `1`) dan memperbarui nilai `$#`.

## Spesifications

- **Bahasa/Shell:** Bash (Bourne-Again SHell)
- **Variabel Khusus:** `$0`, `$1`, `$2`, ..., `$#`, `"$@"`
- **Ekspansi Default:** `${1:-default}`
- **Kontrol Pergeseran:** `shift` (mendukung jumlah langkah opsional)
- **Status Keluar Gagal:** `exit 1`

## Compability

| Teknologi / Sistem | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux** | Didukung penuh | Parameter posisi, `$#`, `"$@"`, `${1:-...}`, dan `shift` berjalan standar pada Bash. |
| **macOS** | Didukung | Kompatibel dengan Bash maupun `zsh` untuk pembacaan argumen dasar dan `shift`. |
| **Windows (WSL / Git Bash)** | Didukung | Berjalan normal di lingkungan Bash. |
| **POSIX `sh`** | Didukung penuh | Seluruh fitur pada spesifikasi di atas merupakan bagian standar POSIX shell. |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- Free Software Foundation. (2024). Bash reference manual. GNU Project. https://www.gnu.org/software/bash/manual/
- W3Schools. (n.d.). Bash syntax. https://www.w3schools.com/bash/
