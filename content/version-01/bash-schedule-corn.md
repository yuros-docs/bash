---
date: 2026-12-28 19:33:00 +0700
title: "Bash Schedule (cron)"
group: Bash
sorts: 7
terms: programing
owner: Cahya Amanda
description: "Menjadwalkan perintah otomatis"
---

## General

cron adalah layanan penjadwal pada sistem mirip Unix. Jadwalnya diatur dengan perintah `crontab`. Format tiap baris: menit, jam, tanggal, bulan, hari, lalu perintah.

## Attribute

| Atribut | Keterangan |
|---|---|
| `Menit` | 0-59 |
| `Jam` | 0-23 |
| `Tanggal` | 1-31 |
| `Bulan` | 1-12 |
| `Hari` | 0-7 (0 dan 7 = Minggu) |
| `crontab -e / -l / -r` | Ubah / lihat / hapus semua jadwal |

## Example

### Code Snippet 1: Membuka dan melihat jadwal

```bash
crontab -e   # mengubah jadwal
crontab -l   # melihat jadwal
```

### Code Snippet 2: Setiap hari tengah malam

```text
0 0 * * * /path/ke/backup.sh
```

### Code Snippet 3: Setiap Senin pukul 08.30

```text
# Menjalankan laporan mingguan
30 8 * * 1 /path/ke/laporan.sh
```

### Code Snippet 4: Setiap 5 menit

```text
*/5 * * * * /path/ke/cek.sh
```

### Code Snippet 5: Menyimpan hasil ke file log

```text
0 1 * * * /path/ke/backup.sh >> /path/ke/backup.log 2>&1
```

## Security and Privacy

`crontab -r` menghapus seluruh jadwal tanpa konfirmasi. Gunakan path lengkap dan batasi hak akses script.

## Technical Summary

Lingkungan cron terbatas (PATH pendek), jadi tulis path lengkap dan beri script izin eksekusi (`chmod +x`).

## Spesifications

Ketelitian terkecil cron adalah 1 menit.

## Compability

| Teknologi | Didukung | Catatan |
|---|---|---|
| Linux | Ya | Paket cron/cronie mungkin perlu dipasang |
| macOS | Ya | Tersedia, launchd lebih disarankan |
| Windows | Sebagian | WSL bisa; layanan cron perlu dijalankan |

## Reference

- W3Schools. (n.d.). *Bash crontab Command - Schedule Tasks*. https://www.w3schools.com/bash/bash_cron.php
