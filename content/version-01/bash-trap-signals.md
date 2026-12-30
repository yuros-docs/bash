---
date: 2026-12-28 19:33:00 +0700
title: "Bash Trap Signals (trap)"
group: Bash
sorts: 6
terms: programing
owner: Cahya Amanda
description: "Menangani sinyal dengan trap"
---

## General

`trap` menjalankan perintah ketika script menerima sinyal atau saat script berakhir. Biasanya dipakai untuk membersihkan file sementara.

## Attribute

| Atribut | Keterangan |
|---|---|
| `EXIT` | Saat script selesai |
| `INT` | Saat pengguna menekan Ctrl+C |
| `TERM` | Sinyal bawaan perintah kill |
| `ERR` | Saat sebuah perintah gagal |

## Example

### Code Snippet 1: Trap saat keluar

```bash
trap 'echo "Sampai jumpa!"' EXIT
echo "Sedang bekerja..."
```

Output:

```text
Sedang bekerja...
Sampai jumpa!
```

### Code Snippet 2: Membersihkan file sementara

```bash
filesementara=$(mktemp)
bersihkan() {
  rm -f "$filesementara"
  echo "File sementara dihapus"
}
trap bersihkan EXIT
echo "data" > "$filesementara"
echo "Sedang bekerja..."
```

Output:

```text
Sedang bekerja...
File sementara dihapus
```

### Code Snippet 3: Menangkap Ctrl+C

```bash
trap 'echo " Dihentikan pengguna"; exit 130' INT
echo "Tekan Ctrl+C untuk berhenti"
sleep 60
```

### Code Snippet 4: Menangkap sinyal TERM

```bash
trap 'echo "Menerima TERM, berhenti"; exit 1' TERM
echo "Berjalan"
kill -TERM $$
echo "Tidak pernah dicetak"
```

Output:

```text
Berjalan
Menerima TERM, berhenti
```

### Code Snippet 5: Melaporkan error

```bash
trap 'echo "Error di baris $LINENO"' ERR
ls file_tidak_ada 2> /dev/null
echo "Selesai"
```

Output:

```text
Error di baris 2
Selesai
```

## Security and Privacy

Pakai trap untuk menghapus file sementara yang mungkin berisi data sensitif.

## Technical Summary

Sintaks: `trap 'perintah' SINYAL`. `trap '' INT` mengabaikan Ctrl+C dan `trap - INT` mengembalikan perilaku normal.

## Spesifications

Sinyal KILL (`kill -9`) tidak bisa ditangkap.

## Compability

| Teknologi | Didukung | Catatan |
|---|---|---|
| Linux | Ya | Bash umumnya sudah terpasang |
| macOS | Sebagian | Shell bawaannya zsh; jalankan dengan bash (bawaan versi 3.2) |
| Windows | Ya | Lewat WSL atau Git Bash |

## Reference

- W3Schools. (n.d.). *Bash Trap Signals (trap)*. https://www.w3schools.com/bash/bash_trap.php
