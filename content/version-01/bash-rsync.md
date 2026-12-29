---
date: 2026-12-28T12:30:00+07:00
title: Bash File Sync (rsync)
group: Bash
sorts: 3
terms: programing
owner: Hilwa Rachma Nurfauzi
description: Penjelasan bahasa Bash File Sync (rsync)
---

## General

Perintah rsync digunakan untuk mentransfer dan menyinkronkan file antar sistem komputer secara efisien, dengan memeriksa waktu (timestamp) dan ukuran file.

Untuk menyinkronkan folder ke host jarak jauh, gunakan rsync -avz sumber user@hostname:/path.

```bash
rsync -avz /local/dir/ user@example.com:/remote/dir/
```

## Attribute

| Atribut | Fungsi |
|---|---|
| `-a` | Mode arsip |
| `-v` | Memperbanyak informasi keluaran |
| `-z` | Mengompres data file |
| `--delete` | Menghapus file berlebih di tujuan |
| `-r` | Masuk ke subfolder secara rekursif |
| `-u` | Melewati file yang lebih baru di penerima |
| `--progress` | Menampilkan progres transfer |

## Example

###  code snipet 1 - Opsi -a (Mode Arsip)

Mempertahankan izin, waktu, tautan simbolik, dan lainnya. Ini gabungan dari beberapa opsi.

```bash
rsync -a /local/dir/ user@example.com:/remote/dir/
```

###  code snipet 2 - Opsi -v (Verbose)

Menampilkan keluaran rinci tentang proses rsync.

```bash
rsync -av /local/dir/ user@example.com:/remote/dir/
```

###  code snipet 3 - Opsi -z (Kompresi)

Mengompres data saat transfer sehingga bisa mempercepat prosesnya.

```bash
rsync -az /local/dir/ user@example.com:/remote/dir/
```

###  code snipet 4 - Opsi --delete

Menghapus file di tujuan yang tidak ada di sumber.

```bash
rsync -avz --delete /local/dir/ user@example.com:/remote/dir/
```

###  code snipet 5 - Opsi -r (Rekursif)

Menyalin semua file dan subfolder.

```bash
rsync -r /local/dir/ user@example.com:/remote/dir/
```

###  code snipet 6 - Opsi -u (Update)

Melewati file yang lebih baru di penerima, sehingga file baru tidak tertimpa.

```bash
rsync -avu /local/dir/ user@example.com:/remote/dir/
```

###  code snipet 7 - Opsi --progress

Menampilkan informasi rinci tentang status transfer selama proses berjalan.

```bash
rsync -av --progress /local/dir/ user@example.com:/remote/dir/
```

## Security and Privacy

- Opsi --delete bisa menghapus file di tujuan, jadi uji dulu dengan --dry-run. 
- Periksa izin folder dan akses kunci SSH.

## Technical Summary

- Jenis: perintah rsync
- Membandingkan waktu dan ukuran file untuk menyinkronkan data.

## Spesifications
- Jenis: perintah untuk mentransfer dan menyinkronkan file
- Format: `rsync -avz source user@hostname:/path`
- Metode pemeriksaan: waktu (timestamp) dan ukuran file
- Kompresi: opsional lewat `-z`
- Simulasi: opsi `--dry-run` atau `-n`

## Compability

| Teknologi | Keterangan |
|---|---|
| SSH | Berjalan di komputer lokal maupun ke server lewat SSH. |

## Reference

- W3Schools. (n.d.). *Bash File Sync (rsync)*. Retrieved December 28, 2026, from https://www.w3schools.com/bash/bash_rsync.php
