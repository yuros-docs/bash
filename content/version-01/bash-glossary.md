---
date: 2026-12-28 19:33:00 +0700
title: "Bash Glossary"
group: Bash
sorts: 9
terms: programing
owner: Cahya Amanda
description: "Daftar istilah Bash"
---

## General

Glossary adalah daftar istilah dan perintah Bash beserta artinya.

## Attribute

| Atribut | Keterangan |
|---|---|
| `Shell` | Program yang membaca dan menjalankan perintah |
| `Script` | File berisi perintah yang dijalankan dari atas ke bawah |
| `Shebang` | Baris #!/bin/bash yang menentukan penerjemah script |
| `Executable` | File dengan izin x sehingga bisa dijalankan |
| `Background Job` | Perintah yang berjalan sementara terminal tetap bisa dipakai |
| `Process / PID` | Program yang berjalan / nomor identitasnya |
| `trap` | Menjalankan perintah saat ada sinyal atau keluar |
| `cron` | Penjadwal perintah otomatis |

## Example

### Code Snippet 1: Shebang

```bash
#!/bin/bash
echo "Script ini dijalankan oleh Bash"
```

Output:

```text
Script ini dijalankan oleh Bash
```

### Code Snippet 2: Executable

```bash
printf '#!/bin/bash\necho "Halo"\n' > halo.sh
chmod +x halo.sh
./halo.sh
```

Output:

```text
Halo
```

### Code Snippet 3: Background job

```bash
sleep 1 &
echo "Terminal tetap bisa dipakai"
wait
echo "Job selesai"
```

Output:

```text
Terminal tetap bisa dipakai
Job selesai
```

### Code Snippet 4: Process ID

```bash
echo "PID script ini: $$"
```

Output:

```text
PID script ini: 4427
```

### Code Snippet 5: Variabel

```bash
kota="Bandung"
echo "Kota: $kota"
```

Output:

```text
Kota: Bandung
```

## Security and Privacy

Pahami arti perintah sebelum menjalankannya, terutama yang menghapus atau mengubah izin file.

## Technical Summary

Istilah di atas menjadi dasar untuk membaca dokumentasi Bash.

## Spesifications

Cakupan: istilah dari Bash Tutorial.

## Compability

| Teknologi | Didukung | Catatan |
|---|---|---|
| Linux | Ya | Bash umumnya sudah terpasang |
| macOS | Sebagian | Shell bawaannya zsh; jalankan dengan bash (bawaan versi 3.2) |
| Windows | Ya | Lewat WSL atau Git Bash |

## Reference

- W3Schools. (n.d.). *Bash Glossary*. https://www.w3schools.com/bash/bash_glossary.php
