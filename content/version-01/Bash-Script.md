---
date: 2026-12-24T09:00:00+07:00
title: Bash Script
group: bash
sorts: 53
terms: programing
owner: Inesa Aryani
description: A guide to creating, setting permissions for, and executing Bash scripts, complete with customized code examples and a compatibility table
---

## General
Skrip Bash adalah file yang berisi perintah-perintah yang dijalankan di terminal. Skrip ini berfungsi untuk mengotomatiskan tugas dan membuat pekerjaan Anda menjadi lebih efisien.

## Attribute
Shebang (#!/bin/bash): Untuk membuat skrip, awali file dengan shebang #! diikuti oleh lokasi (path) ke Bash, biasanya /bin/bash.

Izin Eksekusi (chmod +x): Sebelum dijalankan langsung, skrip harus memiliki izin eksekusi menggunakan perintah chmod +x nama_file.sh. Anda hanya perlu melakukan perintah ini satu kali untuk setiap skrip.

Menjalankan Skrip: Skrip dapat dijalankan dengan ./nama_file.sh (jika sudah diberi izin eksekusi), atau dengan bash nama_file.sh tanpa perlu izin eksekusi terlebih dahulu.

Variabel: Variabel digunakan untuk menyimpan data yang dapat dipakai oleh skrip. Nilai diberikan menggunakan tanda = tanpa spasi (contoh: name="World").

## Example

###  code snipet 1
```#!/bin/bash
direktori_aktif=$(pwd)
echo "Direktori aktif : $direktori_aktif"
penggunaan_root=$(df -h / | awk 'NR==2 {print $5}')
echo "Penggunaan root : $penggunaan_root"
```

###  code snipet 2
```#!/bin/bash
sumber_dir="${1:-./data}"
tujuan_dir="${2:-./backup}"
stem=$(date "+%Y%m%d_%H%M%S")
echo "Cadangan: $sumber_dir -> $tujuan_dir/arsip_$stem.tar.gz"
```

###  code snipet 3
```#!/bin/bash
cfg_file="${1:-app.conf}"
[ -f "$cfg_file" ] && echo "Konfigurasi ditemukan: $cfg_file" && exit 0
echo "Peringatan: $cfg_file tidak tersedia." >&2
exit 1
```

###  code snipet 4
```#!/bin/bash
layanan=("nginx" "postgresql" "redis")
for unit in "${layanan[@]}"; do
  echo "Memeriksa profil layanan: $unit"
done
```

###  code snipet 5
```#!/bin/bash
tmp_log=$(mktemp)
trap 'rm -f "$tmp_log"' EXIT
echo "Status awal: OK" > "$tmp_log"
cat "$tmp_log"
```

## Security and Privacy
Prinsip Hak Akses Minimal: Gunakan chmod +x hanya pada file skrip yang memang Anda percaya dan perlu dieksekusi untuk menghindari eksekusi kode berbahaya secara tidak sengaja.

Keamanan Data Variabel: Hindari menyimpan informasi sensitif (seperti kata sandi atau token akses) secara langsung (hardcoded) di dalam variabel skrip.

## Technical Summary
Baris pertama #! (shebang) memberi tahu sistem operasi interpreter mana yang harus digunakan untuk mengeksekusi isi file tersebut. Setelah file disimpan dengan ekstensi .sh, utilitas chmod +x mengubah bit izin file agar dapat dieksekusi langsung melalui jalur relatif ./. Pada saat penugasan variabel, Bash mewajibkan tidak adanya spasi di sekitar tanda =, karena spasi akan membuat Bash menganggap nama variabel sebagai sebuah perintah.

## Spesifications
Bahasa/Shell: Bash (Bourne-Again SHell)

Ekstensi File Umum: .`sh`

Baris Pembuka (Shebang): `#!/bin/bash`

Perintah Izin Eksekusi: `chmod +x <nama_file>`

Sintaks Penugasan Variabel: `nama_variabel="nilai"` (tanpa spasi di sekitar =)

## Compability
| Teknologi / Sistem | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux** | Didukung penuh | *Shebang* `#!/bin/bash`, `chmod +x`, `mktemp`, dan `trap` berjalan standar. |
| **macOS** | Didukung | Berjalan normal di Bash maupun `zsh`; beberapa opsi utilitas BSD dapat berbeda dari GNU. |
| **Windows (WSL / Git Bash)** | Didukung | Eksekusi skrip `.sh` berjalan baik di lingkungan Bash. |
| **POSIX `sh`** | Sebagian kompatibel | *Shebang* `#!/bin/sh`, `trap`, dan `exit` standar POSIX; *array* `("${layanan[@]}")` khusus Bash. |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- Free Software Foundation. (2024). Bash reference manual. GNU Project. https://www.gnu.org/software/bash/manual/
- W3Schools. (n.d.). Bash syntax. https://www.w3schools.com/bash/
