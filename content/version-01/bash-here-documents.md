---
date: 2026-12-28 19:33:00 +0700
title: "Bash Here Documents"
group: Bash
sorts: 5
terms: programing
owner: Cahya Amanda
description: "Mengirim beberapa baris teks ke perintah"
---

## General

Here document (heredoc) menuliskan beberapa baris teks langsung di script lalu mengirimnya sebagai input perintah. Diawali `<<` dan sebuah kata (biasanya EOF), diakhiri baris yang hanya berisi kata tersebut.

## Attribute

| Atribut | Keterangan |
|---|---|
| `<< EOF` | Variabel diganti dengan nilainya |
| `<< 'EOF'` | Teks ditulis apa adanya |
| `<<- EOF` | Menghapus karakter tab di awal baris |
| `<<<` | Here string: mengirim satu string |

## Example

### Code Snippet 1: Mencetak beberapa baris

```bash
cat << EOF
Baris satu
Baris dua
Baris tiga
EOF
```

Output:

```text
Baris satu
Baris dua
Baris tiga
```

### Code Snippet 2: Variabel di dalam heredoc

```bash
nama="Dewi"
cat << EOF
Halo, $nama!
EOF
```

Output:

```text
Halo, Dewi!
```

### Code Snippet 3: Teks apa adanya

```bash
cat << 'EOF'
Halo, $nama!
EOF
```

Output:

```text
Halo, $nama!
```

### Code Snippet 4: Menulis ke file

```bash
cat << EOF > config.txt
host=localhost
port=8080
EOF
cat config.txt
```

Output:

```text
host=localhost
port=8080
```

### Code Snippet 5: Here string

```bash
tr "a-z" "A-Z" <<< "halo dunia"
wc -w <<< "satu dua tiga"
```

Output:

```text
HALO DUNIA
3
```

## Security and Privacy

Jangan menulis kata sandi atau token langsung di dalam heredoc pada script yang dibagikan.

## Technical Summary

Penutup heredoc harus berdiri sendiri di satu baris, tanpa spasi tambahan.

## Spesifications

Sintaks: `perintah << KATA ... KATA`

## Compability

| Teknologi | Didukung | Catatan |
|---|---|---|
| Linux | Ya | Bash umumnya sudah terpasang |
| macOS | Sebagian | Shell bawaannya zsh; jalankan dengan bash (bawaan versi 3.2) |
| Windows | Ya | Lewat WSL atau Git Bash |

## Reference

- W3Schools. (n.d.). *Bash Here Documents*. https://www.w3schools.com/bash/bash_heredoc.php
