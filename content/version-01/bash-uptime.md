---
date: 2026-12-29 T09:00:00+07:00
title: Bash Uptime
group: Bash
sorts: 7
terms: Programing
owner: Naila Islamiyati
description: Perintah uptime untuk mengetahui lama sistem berjalan dan melihat kondisi beban sistem.
---

## General

Perintah `uptime` digunakan untuk mengetahui berapa lama sistem telah berjalan sejak terakhir kali dinyalakan atau melakukan reboot.

Perintah ini memberikan gambaran singkat mengenai kinerja sistem, meliputi:

- Waktu saat ini.
- Lama sistem telah berjalan.
- Jumlah pengguna yang sedang login.
- Rata-rata beban sistem selama 1, 5, dan 15 menit terakhir.

Sintaks dasar:

```bash
uptime
```

Perintah tersebut menampilkan informasi waktu saat ini, durasi sistem berjalan, jumlah pengguna, dan rata-rata beban sistem.

## Attribute

Output dari perintah `uptime` memiliki beberapa bagian informasi:

- **Current Time:** Waktu ketika perintah dijalankan.
- **Uptime Duration:** Lama sistem berjalan sejak terakhir kali melakukan reboot.
- **Number of Users:** Jumlah pengguna yang sedang login ke sistem.
- **Load Averages:** Rata-rata beban sistem selama 1, 5, dan 15 menit terakhir.

Rata-rata beban sistem dapat diartikan sebagai berikut:

- Load average yang lebih rendah menunjukkan sistem tidak terlalu sibuk.
- Load average yang lebih tinggi menunjukkan sistem sedang memiliki beban lebih besar.
- Load average di atas 1,0 per inti prosesor dapat menunjukkan bahwa sistem mengalami beban berlebih.

## Example

### Code Snippet 1: Menampilkan Informasi Uptime

```bash
uptime
```

Output:

```text
14:36:01 up 10 days, 3:45, 4 users, load average: 0.75, 0.60, 0.50
```

Perintah tersebut menampilkan waktu saat ini, lama sistem berjalan, jumlah pengguna yang login, dan rata-rata beban sistem.

### Code Snippet 2: Melihat Waktu Saat Ini

```bash
uptime
```

Output:

```text
14:36:01 up 10 days, 3:45, 4 users, load average: 0.75, 0.60, 0.50
```

Bagian `14:36:01` menunjukkan waktu ketika perintah `uptime` dijalankan.

### Code Snippet 3: Mengetahui Lama Sistem Berjalan

```bash
uptime
```

Output:

```text
14:36:01 up 10 days, 3:45, 4 users, load average: 0.75, 0.60, 0.50
```

Bagian `up 10 days, 3:45` menunjukkan bahwa sistem telah berjalan selama 10 hari, 3 jam, dan 45 menit sejak terakhir kali melakukan reboot.

### Code Snippet 4: Mengetahui Jumlah Pengguna yang Login

```bash
uptime
```

Output:

```text
14:36:01 up 10 days, 3:45, 4 users, load average: 0.75, 0.60, 0.50
```

Bagian `4 users` menunjukkan bahwa terdapat 4 pengguna yang sedang login ke sistem.

### Code Snippet 5: Melihat dan Memahami Load Average

```bash
uptime
```

Output:

```text
14:36:01 up 10 days, 3:45, 4 users, load average: 0.75, 0.60, 0.50
```

Bagian `load average: 0.75, 0.60, 0.50` menunjukkan rata-rata beban sistem selama:

- `0.75`: 1 menit terakhir.
- `0.60`: 5 menit terakhir.
- `0.50`: 15 menit terakhir.

Pada contoh tersebut, nilai 1 menit terakhir lebih tinggi daripada nilai 15 menit terakhir. Hal ini menunjukkan bahwa beban sistem sedang meningkat dan sistem menjadi lebih sibuk.

## Security and Privacy

Perintah `uptime` hanya menampilkan informasi umum mengenai kondisi sistem, seperti lama sistem berjalan, jumlah pengguna yang login, dan rata-rata beban sistem. Informasi ini dapat membantu pemantauan sistem, tetapi jumlah pengguna yang login termasuk informasi aktivitas sistem yang sebaiknya tidak dibagikan sembarangan.

## Technical Summary

Perintah `uptime` digunakan untuk memantau lama sistem berjalan dan melihat gambaran kondisi sistem. Informasi yang ditampilkan meliputi waktu saat ini, durasi sistem berjalan, jumlah pengguna yang login, serta rata-rata beban sistem selama 1, 5, dan 15 menit terakhir.

## Spesifications

- **Nama Perintah:** `uptime`
- **Fungsi:** Menampilkan informasi lama sistem berjalan dan beban sistem.
- **Sintaks:** `uptime`
- **Informasi Output:** Current Time, Uptime Duration, Number of Users, dan Load Averages.

## Compability

| Komponen | Keterangan |
|---|---|
| Lingkungan | Sistem operasi berbasis Unix-like, seperti Linux. |
| Perintah | `uptime` |
| Kegunaan | Menampilkan lama sistem berjalan, jumlah pengguna yang login, dan rata-rata beban sistem. |

## Reference

W3Schools. (n.d.). *Bash uptime command - System runtime*. https://www.w3schools.com/bash/bash_uptime.php
