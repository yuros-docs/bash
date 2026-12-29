---
date: 2026-12-29T09:00:00+07:00
title: Bash Ping 
group: Bash
sorts: 8
terms: Programing
owner: Naila Islamiyati
description: Perintah ping untuk memeriksa konektivitas jaringan dan mendiagnosis masalah jaringan.
---

## General

Perintah `ping` digunakan untuk mengirimkan ICMP ECHO_REQUEST ke host jaringan. Perintah ini berguna untuk memeriksa konektivitas jaringan dan mendiagnosis masalah yang terjadi pada jaringan.

Penggunaan dasar perintah ping adalah:

```bash
ping hostname
```

Contoh:

```bash
ping google.com
```

Pada sistem Linux, perintah `ping` akan terus mengirimkan paket selama belum dihentikan dengan menekan `Ctrl+C`. Setelah dihentikan, perintah ini akan menampilkan statistik hasil pengiriman paket.

## Attribute

Perintah `ping` memiliki beberapa opsi untuk mengatur cara kerjanya:

- `-c`: Mengirimkan ping dengan jumlah permintaan tertentu.
- `-i`: Mengatur jeda dalam satuan detik antara pengiriman setiap paket.
- `-t`: Mengatur nilai IP Time to Live (TTL).
- `-q`: Menampilkan output secara ringkas dan hanya menunjukkan hasil akhirnya.
- `-s`: Menentukan jumlah byte data yang akan dikirimkan.

Hasil dari perintah `ping` memberikan beberapa informasi penting:

- **Bytes:** Ukuran paket ICMP yang dikirimkan.
- **Time:** Waktu perjalanan paket menuju host dan kembali, diukur dalam milidetik.
- **TTL (Time to Live):** Sisa masa berlaku paket yang berkurang satu pada setiap hop.
- **Packet Loss:** Persentase paket yang hilang selama pengiriman.
- **Round-Trip Time Statistics:** Statistik waktu perjalanan paket yang meliputi nilai minimum, rata-rata, maksimum, dan mean deviation (mdev).

## Example

### Code Snippet 1: Memeriksa Koneksi Jaringan

```bash
ping google.com
```

Output:

```text
PING google.com (172.217.14.206) 56(84) bytes of data.
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=1 ttl=118 time=14.5 ms
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=2 ttl=118 time=14.2 ms
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=3 ttl=118 time=14.3 ms
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=4 ttl=118 time=14.4 ms
^C
--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 14.200/14.350/14.500/0.112 ms
```

Perintah tersebut digunakan untuk memeriksa koneksi jaringan ke Google. Pada contoh ini, terdapat 4 paket yang dikirim dan diterima tanpa kehilangan paket atau 0% packet loss.

### Code Snippet 2: Mengirimkan Jumlah Ping Tertentu

```bash
ping -c 4 google.com
```

Output:

```text
PING google.com (172.217.14.206) 56(84) bytes of data.
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=1 ttl=118 time=14.5 ms
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=2 ttl=118 time=14.2 ms
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=3 ttl=118 time=14.3 ms
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=4 ttl=118 time=14.4 ms

--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 14.200/14.350/14.500/0.112 ms
```

Opsi `-c 4` digunakan untuk membatasi jumlah permintaan ping menjadi 4 kali pengiriman.

### Code Snippet 3: Mengatur Jeda Pengiriman Paket

```bash
ping -c 2 -i 2 google.com
```

Output:

```text
PING google.com (172.217.14.206) 56(84) bytes of data.
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=1 ttl=118 time=14.5 ms
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=2 ttl=118 time=14.2 ms

--- google.com ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 2002ms
rtt min/avg/max/mdev = 14.200/14.350/14.500/0.150 ms
```

Opsi `-i 2` digunakan untuk memberikan jeda 2 detik antara pengiriman setiap paket. Sementara itu, `-c 2` membatasi pengiriman menjadi 2 paket.

### Code Snippet 4: Mengatur Nilai TTL

```bash
ping -c 1 -t 64 google.com
```

Output:

```text
PING google.com (172.217.14.206) 56(84) bytes of data.
64 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=1 ttl=118 time=14.5 ms

--- google.com ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 14.500/14.500/14.500/0.000 ms
```

Opsi `-t 64` digunakan untuk menetapkan TTL paket yang dikirim sebesar 64. Nilai `ttl=118` pada balasan merupakan nilai TTL yang ditampilkan oleh host tujuan, sehingga tidak harus sama dengan nilai TTL yang ditetapkan.

### Code Snippet 5: Menampilkan Output Secara Ringkas

```bash
ping -c 4 -q google.com
```

Output:

```text
PING google.com (172.217.14.206) 56(84) bytes of data.

--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 14.200/14.350/14.500/0.112 ms
```

Opsi `-q` digunakan untuk menampilkan hasil ping secara ringkas. Output hanya memperlihatkan ringkasan statistik tanpa menampilkan setiap balasan paket.

### Code Snippet 6: Menentukan Ukuran Data Paket

```bash
ping -c 1 -s 128 google.com
```

Output:

```text
PING google.com (172.217.14.206) 128(156) bytes of data.
136 bytes from sea30s01-in-f14.1e100.net (172.217.14.206): icmp_seq=1 ttl=118 time=14.5 ms

--- google.com ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 14.500/14.500/14.500/0.000 ms
```

Opsi `-s 128` digunakan untuk menentukan ukuran data yang dikirimkan sebanyak 128 byte. Perintah ini dapat digunakan untuk menguji kinerja jaringan dengan ukuran paket yang berbeda.

## Security and Privacy

Perintah `ping` dapat menampilkan informasi mengenai alamat IP dan kondisi koneksi suatu host. Oleh karena itu, gunakan perintah ini hanya untuk memeriksa jaringan yang memang boleh diuji. Hindari melakukan pengiriman ping secara berlebihan karena dapat menambah beban jaringan.

## Technical Summary

Perintah `ping` digunakan untuk menguji konektivitas antara perangkat dan host jaringan dengan mengirimkan paket ICMP ECHO_REQUEST. Hasilnya dapat digunakan untuk mengetahui waktu respons, TTL, packet loss, dan statistik perjalanan paket. Perintah ini juga memiliki beberapa opsi untuk mengatur jumlah paket, jeda pengiriman, TTL, tampilan output, dan ukuran data.

## Spesifications

- **Nama Perintah:** `ping`
- **Fungsi:** Memeriksa konektivitas jaringan.
- **Protokol:** ICMP.
- **Sintaks Dasar:** `ping hostname`
- **Opsi:** `-c`, `-i`, `-t`, `-q`, dan `-s`.
- **Informasi Output:** Bytes, Time, TTL, Packet Loss, dan Round-Trip Time Statistics.


## Compability

| Komponen | Keterangan |
|---|---|
| Lingkungan | Sistem operasi berbasis Unix-like, seperti Linux. |
| Perintah | `ping` |
| Kegunaan | Memeriksa konektivitas jaringan dengan mengirimkan paket ICMP. |
| Opsi | `-c`, `-i`, `-t`, `-q`, `-s` |

## Reference

W3Schools. (n.d.). *Bash ping command - Send request to network host. https://www.w3schools.com/bash/bash_ping.php
