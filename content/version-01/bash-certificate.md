---
date: 2026-12-28 19:33:00 +0700
title: "Bash Certificate"
group: Bash
sorts: 8
terms: programing
owner: Cahya Amanda
description: "Sertifikat Bash dari W3Schools"
---

## General

W3Schools menyediakan ujian sertifikasi Bash beserta materi belajar (study kit) dari tingkat pemula sampai siap ujian. Biaya dan syarat terbaru perlu dicek di situs resminya. Contoh di bawah adalah latihan persiapan.

## Attribute

| Atribut | Keterangan |
|---|---|
| `Materi` | Perintah dasar, teks, izin file, scripting |
| `Latihan` | Bash Exercises, Challenges, dan Quiz |
| `Quiz` | 25 soal tanpa batas waktu (quiz latihan, bukan ujian sertifikat) |

## Example

### Code Snippet 1: Latihan perintah dasar

```bash
mkdir -p latihan
cd latihan
touch catatan.txt
ls
```

Output:

```text
catatan.txt
```

### Code Snippet 2: Latihan variabel

```bash
nama="Budi"
echo "Halo, $nama"
```

Output:

```text
Halo, Budi
```

### Code Snippet 3: Latihan kondisi

```bash
nilai=80
if [ "$nilai" -ge 75 ]; then
  echo "Lulus"
else
  echo "Belum lulus"
fi
```

Output:

```text
Lulus
```

### Code Snippet 4: Latihan perulangan

```bash
for i in 1 2 3; do
  echo "Soal ke-$i"
done
```

Output:

```text
Soal ke-1
Soal ke-2
Soal ke-3
```

### Code Snippet 5: Latihan fungsi

```bash
sapa() {
  echo "Halo, $1"
}
sapa "Dewi"
```

Output:

```text
Halo, Dewi
```

## Security and Privacy

Gunakan hanya situs resmi saat membuat akun atau membayar, dan jangan bagikan data akun.

## Technical Summary

Sertifikat diperoleh dengan mengikuti ujian Bash di W3Schools.

## Spesifications

Persiapan: selesaikan tutorial, latihan, dan quiz.

## Compability

| Teknologi | Didukung | Catatan |
|---|---|---|
| Browser | Ya | Materi dan latihan diakses secara online |

## Reference

- W3Schools. (n.d.). *Bash Tutorial*. https://www.w3schools.com/bash/
- W3Schools. (n.d.). *Bash Quiz*. https://www.w3schools.com/bash/bash_quiz.php
