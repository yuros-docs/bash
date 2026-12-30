---
date: 2026-12-29T10:46:52+07:00
title: "Bash Exercise pada W3Schools (62 Topik, 193 Soal)"
group: "Shell Scripting"
sorts: 1
terms: "programing"
owner: Ahmad Aby Prasetyo
description: "Penjelasan lengkap 193 soal Bash Exercise W3Schools dari 62 topik, mulai dari perintah dasar file, pengolahan teks, proses dan jaringan, sampai script, variabel, perulangan, fungsi, array, dan penjadwalan cron."
---

## General
Bash Exercise adalah halaman latihan soal interaktif Bash di W3Schools yang berisi 193 soal yang dikelompokkan ke dalam 62 topik. Bentuk soalnya campuran pilihan ganda, drag-and-drop potongan perintah, dan isi titik-titik, jadi yang dilatih bukan cuma mengenali perintah yang benar, tetapi juga menyusun dan menulis sendiri bagian perintahnya. Materinya bergerak dari dasar seperti `ls`, `cd`, `pwd`, dan `echo`, naik ke pengolahan teks dengan `grep`, `awk`, dan `sed`, lalu ke proses, jaringan, izin file, dan akhirnya pemrograman Bash seperti variabel, kondisi, perulangan, fungsi, argumen script, array, string, heredoc, `trap`, dan `cron`. Di bawah ini penjelasan setiap soal dipertahankan lengkap per topik, sesuai urutan halamannya.


### Get Started

1. **Bash itu singkatan dari apa?** *(pilihan ganda)* Pilihan: Bourne Again Shell; Basic Access Shell; Binary Application Shell; Built-in Administrative Shell. Ini soal pemanasan buat kenal nama shell yang lagi dipelajari, bukan hafalan yang bakal sering kepakai, tapi enak buat tahu asal-usulnya.
2. **Aplikasi apa yang dipakai buat jalanin perintah Bash?** *(pilihan ganda)* Pilihan: Terminal; Text Editor; Web Browser; File Manager. — Ngelatih bedain tempat ngetik perintah sama aplikasi lain. Intinya Bash itu diajak ngobrol lewat terminal.
3. **Susun potongan perintah buat nampilin folder tempat kamu lagi berada.** *(drag-and-drop)* Potongan: `pwd`; Print Working Directory. — Mulai kenal perintah cek posisi, kebiasaan penting sebelum ngutak-atik file biar nggak salah folder.

### ls

1. **Perintah mana yang nampilin daftar file secara detail?** *(pilihan ganda)* Pilihan: `ls -l`; `ls -a`; `ls -h`; `ls -r`. — Ngelatih flag `ls`. Huruf di belakang tanda minus itu ngubah cara daftar file ditampilkan.
2. **Flag apa yang bikin file tersembunyi ikut kelihatan?** *(pilihan ganda)* Pilihan: `-a`; `-h`; `-l`. — File yang namanya diawali titik biasanya disembunyikan. Soal ini ngelatih cara nampilin semuanya.
3. **Susun perintah buat lihat semua file termasuk yang tersembunyi, format detail, di `/home/user`.** *(drag-and-drop)* Potongan: `ls`; `-la`; `/home/user`. — Latihan nggabungin dua flag sekaligus dan nentuin folder tujuan, bukan cuma folder yang lagi dibuka.

### cd

1. **Perintah mana yang naik satu tingkat folder?** *(pilihan ganda)* Pilihan: `cd ..`; `cd .`; `cd /`; `cd ~`. — Ngelatih bedain titik-titik buat folder atas, titik buat folder sekarang, garis miring buat akar, dan `~` buat home.
2. **Isi bagian kosong setelah `cd` supaya naik satu tingkat folder.** *(isi titik-titik)* — Sama kayak soal sebelumnya, tapi sekarang kamu yang nulis sendiri simbolnya, bukan milih.
3. **Susun perintah buat pindah ke `/home/user/documents`.** *(drag-and-drop)* Potongan: `cd`; `/home/user/documents`. — Latihan pindah pakai alamat folder lengkap, berguna kalau folder tujuan jauh dari posisi sekarang.

### pwd

1. **Perintah `pwd` itu gunanya apa?** *(pilihan ganda)* Pilihan: nampilin folder yang lagi aktif; ganti folder; lihat isi folder; bikin folder baru. — Ngecek kamu paham bedanya cek posisi sama pindah atau lihat isi folder.

### echo

1. **Perintah mana yang nampilin tulisan Hello, World! di terminal?** *(pilihan ganda)* Pilihan: `echo "Hello, World!"`; `print "Hello, World!"`; `display "Hello, World!"`; `show "Hello, World!"`. — Di Bash, buat nampilin teks pakainya `echo`, bukan kata-kata yang kedengaran masuk akal dari bahasa lain.
2. **Isi perintah yang hilang sebelum tulisan Hello, World! biar teksnya tampil.** *(isi titik-titik)* — Versi nulis sendiri dari soal sebelumnya, biar nama perintahnya nempel.

### cat

1. **Perintah mana yang nampilin isi `file.txt`?** *(pilihan ganda)* Pilihan: `cat file.txt`; `ls file.txt`; `echo file.txt`; `pwd file.txt`. — Ngelatih bedain lihat isi file sama lihat daftar file atau sekadar nampilin nama file sebagai teks.
2. **Perintah mana yang nampilin isi `file.txt` lengkap dengan nomor baris?** *(pilihan ganda)* Pilihan: `cat -n file.txt`; `cat -l file.txt`; `cat -a file.txt`; `cat -h file.txt`. — Flag nomor baris ini kepakai banget pas lagi nyari baris yang bermasalah di file panjang.
3. **Susun perintah buat gabungin isi `file1.txt` dan `file2.txt`, lalu tampilkan hasilnya.** *(drag-and-drop)* Potongan: `cat`; `file1.txt`; `file2.txt`. — Nama `cat` memang dari concatenate, alias menyambung. Soal ini ngelatih urutan file yang digabung.

### cp

1. **Perintah mana yang nyalin `file.txt` ke folder `/home/user/documents/`?** *(pilihan ganda)* Pilihan: `cp file.txt /home/user/documents/`; `mv file.txt /home/user/documents/`; `rm file.txt /home/user/documents/`; `ls file.txt /home/user/documents/`. — Pola dasarnya sumber dulu, tujuan belakangan. Bedain juga nyalin sama mindahin.
2. **Perintah mana yang nyalin `file.txt` jadi `backup.txt`?** *(pilihan ganda)* Pilihan: `cp file.txt backup.txt`; `mv file.txt backup.txt`; `rm file.txt backup.txt`; `ls file.txt backup.txt`. — Nyalin file sambil ganti nama hasil salinannya, cara paling sederhana bikin cadangan.
3. **Susun perintah buat nyalin folder `folder1` beserta isinya jadi `folder2`.** *(drag-and-drop)* Potongan: `cp`; `-r`; `folder1`; `folder2`. — Folder nggak bisa disalin kayak file biasa, perlu flag rekursif biar isinya ikut semua.

### mv

1. **Perintah mana yang mindahin `file.txt` ke `/home/user/documents/`?** *(pilihan ganda)* Pilihan: `mv file.txt /home/user/documents/`; `cp file.txt /home/user/documents/`; `rm file.txt /home/user/documents/`; `ls file.txt /home/user/documents/`. — Mirip `cp`, bedanya file aslinya nggak tinggal di tempat lama.
2. **Perintah mana yang ganti nama `oldname.txt` jadi `newname.txt`?** *(pilihan ganda)* Pilihan: `mv oldname.txt newname.txt`; `cp oldname.txt newname.txt`; `rm oldname.txt newname.txt`; `ls oldname.txt newname.txt`. — Di Bash ganti nama itu sebenarnya mindahin file ke nama baru di folder yang sama.
3. **Susun perintah buat mindahin `file.txt` ke `/home/user/documents/`.** *(drag-and-drop)* Potongan: `mv`; `file.txt`; `/home/user/documents/`. — Latihan urutan sumber dan tujuan sekali lagi, karena kebalik sedikit aja hasilnya bisa beda jauh.

### rm

1. **Perintah mana yang menghapus `file.txt`?** *(pilihan ganda)* Pilihan: `rm file.txt`; `mv file.txt`; `cp file.txt`; `ls file.txt`. — Dasar menghapus file. Ingat, di terminal nggak ada recycle bin, sekali hapus ya hilang.
2. **Perintah mana yang menghapus folder `folder` beserta semua isinya?** *(pilihan ganda)* Pilihan: `rm -r folder`; `rm folder`; `mv -r folder`; `cp -r folder`. — Flag rekursif di sini kuat banget, jadi soal ini sekalian ngajarin hati-hati sebelum Enter.
3. **Isi bagian kosong sebelum `file.txt` supaya file dihapus tapi ditanya dulu buat konfirmasi.** *(isi titik-titik)* — Ada flag yang bikin `rm` nanya dulu sebelum hapus. Berguna banget buat jaga-jaga.

### touch

1. **Perintah mana yang bikin file kosong bernama `newfile.txt`?** *(pilihan ganda)* Pilihan: `touch newfile.txt`; `mkdir newfile.txt`; `echo newfile.txt`; `cat newfile.txt`. — Bedain bikin file sama bikin folder, dua perintah ini sering ketukar di awal.
2. **Isi dua perintah: satu bikin `newfile.txt`, satu lagi memperbarui waktu modifikasi `existingfile.txt`.** *(isi titik-titik)* — `touch` punya dua kerjaan: bikin file kosong kalau belum ada, atau menyentuh waktu modifikasinya kalau sudah ada.
3. **Susun perintah buat bikin tiga file kosong sekaligus: `file1.txt`, `file2.txt`, dan `file3.txt`.** *(drag-and-drop)* Potongan: `touch`; `file1.txt`; `file2.txt`; `file3.txt`. — Satu perintah bisa nerima banyak nama file sekaligus, nggak perlu diulang tiga kali.

### mkdir

1. **Perintah mana yang bikin folder bernama `newfolder`?** *(pilihan ganda)* Pilihan: `mkdir newfolder`; `touch newfolder`; `echo newfolder`; `cat newfolder`. — Pasangan soal `touch` tadi, sekarang giliran folder.
2. **Perintah mana yang bikin folder bersarang `parent/child/grandchild` sekaligus, termasuk folder induk yang belum ada?** *(pilihan ganda)* Pilihan: `mkdir -p parent/child/grandchild`; `mkdir parent/child/grandchild`; `touch -p parent/child/grandchild`; `echo -p parent/child/grandchild`. — Flag `-p` ini penyelamat pas bikin struktur folder proyek yang dalam.
3. **Isi bagian kosong sebelum `parent/child/grandchild` supaya folder bersarang itu kebentuk.** *(isi titik-titik)* — Nulis sendiri perintah dan flag-nya, biar nggak cuma bisa milih.

### find

1. **Perintah mana yang nyari semua file `.txt` di `/home/user`?** *(pilihan ganda)* Pilihan: `find /home/user -name "*.txt"`; `ls /home/user -name "*.txt"`; `cat /home/user -name "*.txt"`; `echo /home/user -name "*.txt"`. — Pola `*.txt` artinya nama apa pun yang berakhiran `.txt`. Tanda kutipnya penting biar Bash nggak ngembangin polanya duluan.
2. **Perintah mana yang nyari file berukuran lebih dari 1 MB di folder sekarang?** *(pilihan ganda)* Pilihan: `find . -type f -size +1M`; `find . -type d -size +1M`; `ls . -type f -size +1M`; `cat . -type f -size +1M`. — Ngelatih nyaring berdasarkan tipe dan ukuran. Huruf `f` buat file, `d` buat folder.
3. **Isi bagian kosong di perintah `find` untuk `/home/user` dengan pola `"*.txt"` supaya file teksnya ketemu.** *(isi titik-titik)* — Fokus ke nama opsi pencariannya, bagian yang paling sering dipakai dari `find`.

### alias

1. **Perintah mana yang bikin jalan pintas bernama `ll` untuk `ls -la`?** *(pilihan ganda)* Pilihan: `alias ll='ls -la'`; `alias ll="ls -la"`; `set ll='ls -la'`; `let ll='ls -la'`. — Alias itu nama pendek buat perintah panjang yang sering kamu ketik.
2. **Perintah mana yang menghapus alias `ll`?** *(pilihan ganda)* Pilihan: `unalias ll`; `alias -r ll`; `remove ll`; `delete ll`. — Pasangan bikin dan hapus alias, biar jalan pintas yang nggak kepakai bisa dibersihin.
3. **Isi bagian kosong di `~/.bashrc` sebelum `='git status'` supaya alias `gs` jadi permanen, lalu muat ulang file-nya.** *(isi titik-titik)* — Alias yang cuma diketik di terminal hilang pas terminal ditutup. Disimpan di `.bashrc` baru awet.

### Redirection

1. **Perintah mana yang nulis Hello ke `file.txt` dan menimpa isi lamanya?** *(pilihan ganda)* Pilihan: `echo "Hello" > file.txt`; `echo "Hello" >> file.txt`; `echo "Hello" < file.txt`; `echo "Hello" | file.txt`. — Satu tanda `>` itu menimpa. Ini penting, salah pakai bisa ngapus isi file.
2. **Perintah mana yang nambahin Hello ke akhir `file.txt` tanpa menghapus isi lama?** *(pilihan ganda)* Pilihan: `echo "Hello" >> file.txt`; `echo "Hello" > file.txt`; `echo "Hello" < file.txt`; `echo "Hello" | file.txt`. — Dua tanda `>>` buat nambahin. Bedanya cuma satu karakter, efeknya jauh.
3. **Susun perintah buat nulis Hello ke `file.txt`.** *(drag-and-drop)* Potongan: `echo`; `"Hello"`; `>`; `file.txt`. — Latihan urutan: perintah, teks, tanda arah, file tujuan.

### Pipes

1. **Perintah mana yang lihat daftar file lalu nyaring yang mengandung `.txt`?** *(pilihan ganda)* Pilihan: `ls | grep ".txt"`; `ls > grep ".txt"`; `ls < grep ".txt"`; `ls >> grep ".txt"`. — Pipe itu nyambungin output perintah kiri jadi bahan perintah kanan. Ini jantungnya kerja di terminal.
2. **Perintah mana yang nampilin `file.txt` lalu nyaring baris yang mengandung search_term?** *(pilihan ganda)* Pilihan: `cat file.txt | grep "search_term"`; `cat file.txt > grep "search_term"`; `cat file.txt < grep "search_term"`; `cat file.txt >> grep "search_term"`. — Pola yang sama, sekarang sumbernya isi file.
3. **Susun perintah buat daftar file detail termasuk yang tersembunyi, lalu saring yang `.txt`.** *(drag-and-drop)* Potongan: `ls`; `-la`; `|`; `grep`; `".txt"`. — Nggabungin flag, pipe, dan penyaringan dalam satu baris.

### xargs

1. **Lengkapi `cat names.txt | xargs __ 1 echo` supaya `echo` jalan sekali untuk tiap item.** *(drag-and-drop)* Pilihan: `-n`; `-p`; `-0`. — Ngelatih ngatur berapa item yang dikasih ke perintah dalam sekali jalan.
2. **Sebenarnya `xargs` itu ngapain?** *(pilihan ganda)* Pilihan: baca item dari input lalu jalanin perintah dengan item itu sebagai argumen; ngurutin baris; ngitung kata; menghapus file dari input. — Konsep intinya: daftar teks diubah jadi bahan perintah.
3. **Lengkapi `cat names.txt | xargs __ {} touch {}.txt` supaya tiap nama menggantikan `{}`.** *(isi titik-titik)* — Tanda `{}` itu tempat kosong yang diisi satu-satu, enak buat bikin file dari daftar nama.

### grep

1. **Perintah mana yang nyari kata error di `log.txt`?** *(pilihan ganda)* Pilihan: `grep 'error' log.txt`; `searchtext 'error' log.txt`; `phrase 'error' log.txt`. — `grep` itu alat utama nyari baris yang mengandung pola tertentu.
2. **Lengkapi `__ 'warning' log.txt` supaya pencariannya nggak peduli huruf besar-kecil.** *(drag-and-drop)* Pilihan: `rename`; `mv`; `grep -i`. — Flag `-i` bikin Warning, WARNING, dan warning dianggap sama.
3. **Lengkapi `grep __ 'TODO' src/` supaya nyarinya masuk ke semua subfolder.** *(isi titik-titik)* — Pencarian rekursif ini kepakai banget buat nyari catatan TODO di proyek.

### awk

1. **Perintah mana yang nampilin kolom kedua dari `data.txt`?** *(pilihan ganda)* Pilihan: `awk '{print $2}' data.txt`; `awk '{print $1}' data.txt`; `awk '{print $3}' data.txt`; `awk '{print $4}' data.txt`. — Di `awk`, `$1`, `$2`, dan seterusnya itu nomor kolom.
2. **Lengkapi program `awk` yang menjumlahkan kolom pertama, isi bagian kosong di blok `END` yang nampilin totalnya.** *(isi titik-titik)* — Blok `END` jalan setelah semua baris selesai dibaca, cocok buat nampilin hasil akhir.
3. **Lengkapi `awk __ '{print $1}' /etc/passwd` supaya pemisah kolomnya tanda titik dua.** *(drag-and-drop)* Pilihan: `F:`; `field1`; `-F':'`. — File sistem sering pakai titik dua sebagai pemisah, bukan spasi.

### sed

1. **Lengkapi `sed 's/foo/bar/__' file.txt` supaya semua kemunculan di satu baris diganti.** *(drag-and-drop)* Pilihan: `g`; `i`; `n`. — Tanpa huruf terakhir itu, yang diganti cuma kemunculan pertama di tiap baris.
2. **Flag mana yang bikin `sed` langsung mengubah file aslinya?** *(pilihan ganda)* Pilihan: `-g`; `-i`; `-n`; `-e`. — Bedain nampilin hasil ubahan di layar sama beneran nulis ulang file-nya.
3. **Lengkapi perintah `sed` yang nambahin awalan Line: ke tiap baris.** *(isi titik-titik)* — Latihan pakai pola awal baris, bukan cuma ganti kata di tengah.

### cut

1. **Pilih angka buat ngambil kolom ketiga.** *(drag-and-drop)* Pilihan: `1`; `2`; `3`. — Soal kecil buat mastiin kamu ngitung kolom mulai dari satu, bukan nol.
2. **Lengkapi perintah `cut` yang pakai pilihan kolom terbalik, alias ngambil semua kolom kecuali yang disebut.** *(isi titik-titik, dua kosong)* — Kadang lebih gampang nyebut kolom yang mau dibuang daripada yang mau diambil.
3. **Flag mana yang nentuin karakter pemisah kolom?** *(pilihan ganda)* Pilihan: `-f`; `-d`; `--complement`; `-c`. — Bedain flag pemisah, flag nomor kolom, dan flag potong per karakter.

### sort

1. **Perintah mana yang ngurutin baris di `file.txt`?** *(pilihan ganda)* Pilihan: `order file.txt`; `sort file.txt`; `toptobot file.txt`; `number file.txt`. — Nama perintahnya memang sesederhana itu.
2. **Pilih huruf supaya urutannya berdasarkan angka, bukan abjad.** *(drag-and-drop)* Pilihan: `n`; `r`; `k`. — Tanpa ini, angka 10 bisa muncul sebelum 2 karena dibaca sebagai teks.
3. **Flag mana yang ngurutin berdasarkan kolom tertentu?** *(pilihan ganda)* Pilihan: `-r`; `-n`; `-k`; `--help`. — Berguna kalau data punya banyak kolom dan yang jadi patokan bukan kolom pertama.
4. **Lengkapi perintah buat ngurutin daftar secara terbalik.** *(isi titik-titik)* — Urutan turun, dari besar ke kecil atau Z ke A.

### tail

1. **Pilih huruf buat nampilin 10 baris terakhir.** *(drag-and-drop)* Pilihan: `n`; `f`; `c`. — `tail` itu ekor file, bagian paling akhir.
2. **Flag mana yang bikin `tail` terus ngikutin file pas isinya nambah?** *(pilihan ganda)* Pilihan: `-n`; `-f`; `-c`; `-l`. — Ini cara klasik mantau log yang lagi jalan.
3. **Lengkapi perintah buat nampilin 20 byte terakhir file.** *(isi titik-titik, dua kosong)* — Bedain ngitung baris sama ngitung byte.

### head

1. **Pilih huruf buat nampilin 10 baris pertama.** *(drag-and-drop)* Pilihan: `n`; `f`; `c`. — Kebalikan `tail`, buat intip awal file tanpa buka semuanya.
2. **Perintah mana yang nampilin 20 byte pertama?** *(pilihan ganda)* Pilihan: `-n 20`; `-f 20`; `-c 20`; `-l 20`. — Lagi-lagi beda baris dan byte, sekarang di `head`.
3. **Lengkapi perintah buat nampilin 5 baris pertama.** *(isi titik-titik)* — Nulis sendiri jumlah barisnya.

### wc

1. **Pilih flag buat ngitung jumlah baris.** *(drag-and-drop)* Pilihan: `-l`; `-w`; `-c`. — Tiga huruf ini pasangan tetap: baris, kata, byte/karakter.
2. **`wc -w` itu ngitung apa?** *(pilihan ganda)* Pilihan: baris; kata; byte; file. — Huruf `w` dari words.
3. **Lengkapi `ls | wc __` buat ngitung ada berapa item di daftar file.** *(isi titik-titik)* — Trik cepat ngitung isi folder pakai pipe.

### uniq

1. **Pilih flag buat ngitung berapa kali tiap baris muncul.** *(drag-and-drop)* Pilihan: `-c`; `-d`; `-u`. — Hasilnya daftar unik lengkap dengan jumlah kemunculannya.
2. **Kenapa data biasanya diurutin dulu sebelum masuk `uniq`?** *(pilihan ganda)* Pilihan intinya berkisar di: `uniq` cuma membuang baris dobel yang berurutan; pengecohnya soal wajib urut biar bisa jalan, biar lebih cepat, dan soal urutan hasil. — Ini jebakan klasik, baris sama yang kepisah jauh nggak akan dianggap dobel.
3. **Lengkapi `sort file.txt | uniq __` supaya yang tampil cuma baris yang berulang.** *(isi titik-titik)* — Kebalikan dari nampilin yang unik-unik saja.

### tr

1. **Pilih flag buat menghapus semua angka dari input.** *(drag-and-drop)* Pilihan: `-d`; `-s`; `-c`. — `tr` kerja per karakter, bukan per kata.
2. **Kalau huruf kecil diubah jadi huruf besar, tulisan abc jadi apa?** *(pilihan ganda)* Pilihan: `abc`; `ABC`; `Abc`; `a-z`. — Soal hasil akhir, buat mastiin kamu ngebayangin prosesnya dengan benar.
3. **Lengkapi perintah `tr` yang memadatkan spasi berulang jadi satu spasi.** *(isi titik-titik)* — Berguna buat bersihin teks yang spasinya berantakan.

### diff

1. **Pilih flag buat nampilin perbedaan dalam format unified.** *(drag-and-drop)* Pilihan: `-u`; `-q`; `-i`. — Format unified itu yang mirip tampilan perubahan kode, ada tanda plus dan minus.
2. **Baris yang diawali tanda `>` di hasil `diff` biasa artinya apa?** *(pilihan ganda)* Pilihan: cuma ada di file pertama; cuma ada di file kedua; ada di dua-duanya; baris kosong. — Ngelatih baca arah perbedaan, bukan cuma tahu filenya beda.
3. **Lengkapi perintah `diff` yang cuma ngasih tahu filenya beda atau nggak, tanpa rincian.** *(isi titik-titik)* — Mode ringkas buat cek cepat.

### ps

1. **Lengkapi `ps -__` supaya semua proses ditampilkan.** *(drag-and-drop)* Pilihan: `e`; `f`; `u`. — Tanpa flag, `ps` cuma nampilin proses di terminal itu saja.
2. **Flag mana yang nampilin daftar proses dalam format lengkap?** *(pilihan ganda)* Pilihan: `-e`; `-f`; `-u`; `--help`. — Format lengkap nunjukin hubungan proses induk dan anaknya.
3. **Lengkapi `ps __` buat daftar detail semua proses.** *(isi titik-titik)* — Gabungan flag yang paling sering dipakai buat lihat siapa jalanin apa.

### top

1. **Perintah mana yang nampilin proses yang lagi jalan secara langsung?** *(pilihan ganda)* Pilihan: `top`; `bottom`; `snapshot`; `processes`. — `top` itu layar pantau CPU dan RAM yang terus bergerak.
2. **Pilih huruf buat ngatur jeda pembaruan tampilannya.** *(drag-and-drop)* Pilihan: `d`; `p`; `u`. — Ngatur seberapa sering layar `top` diperbarui.
3. **Lengkapi `top __ username` supaya yang tampil cuma proses milik satu pengguna.** *(isi titik-titik)* — Enak buat nyari proses siapa yang makan CPU.
4. **Flag mana yang berhubungan dengan jeda pembaruan?** *(pilihan ganda)* Pilihan: `-d`; `-p`; `-u`; `--help`. — Pengulangan soal nomor dua dalam bentuk pilihan ganda.

### df

1. **Pilih perintah buat lihat pemakaian ruang disk sistem.** *(drag-and-drop)* Pilihan: `disk`; `sys`; `df`. — `df` lihat per partisi, bukan per folder.
2. **Pilih huruf supaya ukurannya tampil dalam format yang enak dibaca manusia.** *(drag-and-drop)* Pilihan: `h`; `a`; `T`. — Format manusia itu yang pakai KB, MB, GB, bukan deretan byte.
3. **Flag mana yang nampilin tipe filesystem?** *(pilihan ganda)* Pilihan: `-h`; `-a`; `-T`; `--help`. — Buat tahu partisi itu ext4, ntfs, atau jenis lain.
4. **Lengkapi `df __` supaya tipe filesystem ikut tampil.** *(isi titik-titik)* — Nulis sendiri flag yang barusan dipilih.

### du

1. **Pilih perintah buat memperkirakan pemakaian ruang file.** *(drag-and-drop)* Pilihan: `space`; `files`; `du`. — Kalau `df` per partisi, `du` per file dan folder.
2. **Pilih huruf di `du -?` supaya ukurannya enak dibaca.** *(drag-and-drop)* Pilihan: `h`; `s`; `a`. — Lagi-lagi format manusia, flag yang sama muncul di banyak perintah.
3. **Flag mana yang nampilin total ukuran tiap item?** *(pilihan ganda)* Pilihan: `-h`; `-s`; `-a`; `--help`. — Mode ringkasan, satu angka per folder, nggak dirinci isinya.
4. **Lengkapi `du ___` supaya semua file ditampilkan, bukan cuma folder.** *(isi titik-titik)* — Buat berburu file gede yang nyempil di dalam folder.

### free

1. **Pilih perintah buat lihat pemakaian memori.** *(drag-and-drop)* Pilihan: `mem`; `free`; `display`. — RAM kepakai berapa, sisa berapa, semua di sini.
2. **Pilih huruf di `free -?` supaya tampilannya enak dibaca.** *(drag-and-drop)* Pilihan: `h`; `b`; `k`. — Satuan otomatis menyesuaikan, nggak perlu ngitung sendiri.
3. **Lengkapi `free ___` supaya memori ditampilkan dalam gigabyte.** *(isi titik-titik)* — Milih satuan tampilannya secara manual.
4. **Flag mana yang nampilin memori dalam megabyte?** *(pilihan ganda)* Pilihan: `-h`; `-b`; `-m`; `-g`. — Pasangan soal sebelumnya, satuan yang beda.

### kill

1. **Pilih sinyal di `kill -? 1234` buat memaksa proses 1234 berhenti.** *(drag-and-drop)* Pilihan: `9`; `l`; `15`. — Sinyal paksa ini jalan terakhir kalau prosesnya bandel nggak mau mati baik-baik.
2. **Lengkapi `kill ___` buat lihat daftar semua nama sinyal.** *(isi titik-titik)* — Biar tahu pilihan sinyalnya apa saja, bukan cuma yang paling keras.

### uptime

1. **Pilih perintah buat cek sudah berapa lama sistem nyala.** *(drag-and-drop)* Pilihan: `uptime`; `time`; `date`. — Bedain lama nyala sama jam sekarang.
2. **Informasi apa saja yang dikasih `uptime`?** *(pilihan ganda)* Pilihan: jam dan tanggal sekarang; lama sistem jalan, jumlah pengguna, dan rata-rata beban; sisa ruang disk; status koneksi jaringan. — Tiga info sekaligus dalam satu baris pendek.

### ping

1. **Pilih perintah buat nge-ping google.com.** *(drag-and-drop)* Pilihan: `ping`; `trace`; `route`. — Cek alamat lain nyambung atau nggak.
2. **Flag mana yang ngatur berapa detik jeda antar paket?** *(pilihan ganda)* Pilihan: `-c`; `-i`; `-t`; `-h`. — Ngatur ritme kirim paketnya.
3. **Pilih huruf di `ping -? 4 google.com` supaya jumlah paketnya ditentukan.** *(drag-and-drop)* Pilihan: `c`; `i`; `t`. — Biar `ping` berhenti sendiri setelah sekian kali, nggak jalan terus.
4. **Lengkapi `ping ___ 64 ___ google.com` supaya TTL-nya 64.** *(isi titik-titik, dua kosong)* — TTL itu batas lompatan paket di jaringan.

### curl

1. **Perintah mana yang mengambil isi https://example.com?** *(pilihan ganda)* Pilihan: `getfile https://example.com`; `download https://example.com`; `retrive https://example.com`; `curl https://example.com`. — `curl` itu alat ambil data dari URL, andalan tes API.
2. **Pilih huruf di `curl -? https://example.com/file.txt` supaya file disimpan dengan nama yang sama.** *(drag-and-drop)* Pilihan: `O`; `L`; `I`. — Huruf besar dan kecil di flag itu beda arti, hati-hati.
3. **Lengkapi `curl ___ https://example.com` supaya yang diambil cuma header HTTP-nya.** *(isi titik-titik)* — Buat cek status dan info server tanpa download isinya.
4. **Flag mana yang bikin `curl` mengikuti pengalihan alamat?** *(pilihan ganda)* Pilihan: `-O`; `-L`; `-I`; `-h`. — Banyak alamat yang mengalihkan ke alamat lain, flag ini yang ngejar sampai tujuan akhir.

### wget

1. **Perintah mana yang download https://example.com/file.txt?** *(pilihan ganda)* Pilihan: `wurl https://example.com/file.txt`; `download https://example.com/file.txt`; `wget https://example.com/file.txt`. — Kalau `curl` buat ambil data, `wget` memang lahir buat download file.
2. **Pilih huruf di `wget -? https://example.com/file.txt` supaya download-nya diam-diam tanpa banyak tulisan.** *(drag-and-drop)* Pilihan: `q`; `b`; `r`. — Mode senyap, enak buat script.
3. **Perintah mana yang download secara rekursif masuk ke folder-folder?** *(pilihan ganda)* Pilihan: `wget -q https://example.com`; `wget -b https://example.com`; `wget -r https://example.com`. — Buat menyalin isi situs atau folder unduhan sekaligus.
4. **Lengkapi `wget ___ https://example.com/file.txt` supaya download jalan di latar belakang.** *(isi titik-titik)* — Terminal bebas dipakai lagi sementara file turun sendiri.

### ssh

1. **Pilih perintah buat nyambung ke user@example.com.** *(drag-and-drop)* Pilihan: `connect`; `ssh`; `host`. — Pintu masuk ke komputer lain dari jauh.
2. **Pilih bentuk di `ssh ___ user@example.com` supaya nyambung lewat port 2222.** *(drag-and-drop)* Pilihan: `-port 2222`; `2222`; `-p 2222`. — Server sering pakai port selain bawaan, jadi flag port ini wajib hafal.
3. **Flag mana yang nunjuk file kunci privat?** *(pilihan ganda)* Pilihan: `-p`; `-i`; `-v`; `-C`. — Login pakai kunci, bukan password.
4. **Lengkapi `ssh ___ user@example.com` supaya keluarannya rinci buat keperluan debug.** *(isi titik-titik)* — Mode cerewet yang nunjukin proses sambungannya langkah demi langkah.

### scp

1. **Perintah mana yang nyalin `file.txt` ke user@example.com:/path/?** *(pilihan ganda)* Pilihan: `cp file.txt user@example.com:/path/`; `scp file.txt user@example.com:/path/`; `ssh file.txt user@example.com:/path/`. — `scp` itu `cp` versi antar komputer lewat jalur ssh.
2. **Pilih flag di `scp -? dir user@example.com:/path/` supaya folder disalin beserta isinya.** *(drag-and-drop)* Pilihan: `-r`; `-P`; `-i`. — Sama kayak `cp`, folder butuh flag rekursif.
3. **Flag mana yang nentuin port?** *(pilihan ganda)* Pilihan: `-r`; `-P`; `-C`; `-v`. — Di `scp` port pakai huruf besar, beda sama `ssh` yang huruf kecil. Ini jebakan yang memang sengaja dites.
4. **Lengkapi `scp ___ file.txt user@example.com:/path/` supaya kirimannya dikompres.** *(isi titik-titik)* — Kompresi bikin transfer file teks lebih ringan.

### rsync

1. **Perintah mana yang menyinkronkan folder source/ ke destination/?** *(pilihan ganda)* Pilihan: `curl source/ destination/`; `rsync source/ destination/`; `zip source/ destination/`; `get source/ destination/`. — `rsync` cuma ngirim bagian yang berubah, makanya cepat buat cadangan rutin.
2. **Pilih huruf di `rsync -? source/ destination/` supaya kompresinya nyala.** *(drag-and-drop)* Pilihan: `a`; `z`; `v`. — Huruf `z` di banyak perintah memang urusan kompresi.
3. **Flag mana yang menghapus file di tujuan yang sudah nggak ada di sumber?** *(pilihan ganda)* Pilihan: `-a`; `-v`; `--delete`; `-r`. — Bikin tujuan benar-benar cerminan sumber, tapi hati-hati, ini menghapus beneran.
4. **Lengkapi `rsync ___ source/ destination/` supaya file yang lebih baru di penerima dilewati.** *(isi titik-titik)* — Jaga-jaga biar file tujuan yang lebih segar nggak ketimpa versi lama.

### zip

1. **Perintah mana yang bikin archive.zip berisi file.txt?** *(pilihan ganda)* Pilihan: `zip archive.zip file.txt`; `pack archive.zip file.txt`; `comp archive.zip file.txt`; `archive archive.zip file.txt`. — Nama arsip dulu, baru file yang dimasukkan.
2. **Pilih huruf di `zip -? archive.zip file.txt` supaya arsipnya dienkripsi.** *(drag-and-drop)* Pilihan: `r`; `e`; `u`. — Arsip dikunci pakai password.
3. **Flag mana yang mengecualikan file tertentu dari arsip?** *(pilihan ganda)* Pilihan: `-r`; `-x`; `-d`; `-e`. — Buat nggak ikut ngarsipkan file sampah atau folder berat.
4. **Lengkapi `zip ___ archive.zip file.txt` supaya yang diperbarui cuma file yang lebih baru.** *(isi titik-titik)* — Memperbarui arsip tanpa bikin ulang dari nol.

### unzip

1. **Perintah mana yang membuka archive.zip?** *(pilihan ganda)* Pilihan: `zip archive.zip`; `unzip archive.zip`; `archive archive.zip`; `decompress archive.zip`. — Pasangan `zip`, tinggal ditambah un.
2. **Pilih huruf di `unzip -? archive.zip` supaya file yang sudah ada langsung ditimpa tanpa ditanya.** *(drag-and-drop)* Pilihan: `l`; `o`; `t`. — Enak buat script, tapi pastikan memang mau menimpa.
3. **Lengkapi `unzip ___ archive.zip` buat menguji arsipnya rusak atau nggak.** *(isi titik-titik)* — Cek isi arsip tanpa benar-benar membukanya.
4. **Flag mana yang membuka arsip ke folder lain?** *(pilihan ganda)* Pilihan: `-l`; `-t`; `-d`; `-x`. — Biar hasil bukaan nggak berantakan di folder sekarang.

### tar

1. **Pilih huruf di `tar -? archive.tar file.txt` buat bikin arsip.** *(drag-and-drop)* Pilihan: `c`; `x`; `t`. — Tiga huruf inti `tar`: bikin, buka, lihat isi.
2. **Flag mana yang nampilin daftar isi arsip?** *(pilihan ganda)* Pilihan: `-c`; `-x`; `-t`; `-z`. — Intip isi dulu sebelum membuka, kebiasaan yang aman.

### Permissions

1. **Perintah mana yang mengganti grup pemilik file?** *(pilihan ganda)* Pilihan: `chmod`; `chown`; `chgrp`; `chperm`. — Tiga perintah mirip: izin, pemilik, grup. Soal ini mastiin nggak ketukar.
2. **Pilih mode di `chmod ___ file.txt` supaya pemilik boleh baca-tulis-jalan, grup dan orang lain boleh baca-jalan.** *(drag-and-drop)* Pilihan: `700`; `755`; `644`. — Angka izin itu jumlah dari baca 4, tulis 2, jalan 1, dihitung per kelompok.
3. **Lengkapi `___ john file.txt` dengan perintah buat mengganti pemilik file jadi john.** *(isi titik-titik)* — Nulis sendiri nama perintah ganti pemilik.

### chmod

1. **Pilih mode di `chmod ___ file.txt` supaya pemilik boleh baca-tulis-jalan, grup dan orang lain boleh baca-jalan.** *(drag-and-drop)* Pilihan: `700`; `655`; `644`. — Soal yang sama kayak di topik Permissions, penguat hitungan angka izin.
2. **Flag mana yang menerapkan izin secara rekursif ke folder dan isinya?** *(pilihan ganda)* Pilihan: `-v`; `-R`; `-f`; `-x`. — Huruf besar buat rekursif muncul di banyak perintah.
3. **Lengkapi `chmod ___ file.txt` supaya pemilik boleh baca-tulis, grup dan orang lain cuma boleh baca.** *(isi titik-titik)* — Pola izin file biasa yang paling umum.

### chown

1. **Lengkapi perintah mengganti pemilik `file.txt` jadi john: `__ john file.txt`.** *(drag-and-drop)* Pilihan: `chown`; `owner`; `new owner`. — Urutannya perintah, pemilik baru, file.
2. **Flag mana buat mengganti pemilik secara rekursif?** *(pilihan ganda)* Pilihan: `-v`; `-R`; `-f`; `-x`. — Buat folder beserta seluruh isinya sekaligus.
3. **Isi flag di `chown [ ] john file.txt` supaya tiap perubahan ditampilkan pesannya.** *(isi titik-titik)* — Mode cerewet, enak buat memastikan yang berubah sesuai harapan.

### chgrp

1. **Lengkapi perintah mengganti grup `file.txt` jadi staff: `__ staff file.txt`.** *(drag-and-drop)* Pilihan: `chgrp`; `owner`; `new owner`. — Sama kayak `chown`, tapi yang diganti grupnya.
2. **Flag mana buat mengganti grup secara rekursif?** *(pilihan ganda)* Pilihan: `-v`; `-R`; `-f`; `-x`. — Pola flag yang sama persis dengan `chown`.
3. **Isi flag di `chgrp [ ] staff file.txt` supaya perubahannya ditampilkan.** *(isi titik-titik)* — Konfirmasi visual tiap file yang grupnya berubah.

### Syntax

1. **Sisipkan simbol komentar Bash sebelum tulisan komentar.** *(drag-and-drop)* Pilihan: `#`; `//`; `<!--`. — Komentar itu catatan buat manusia, diabaikan pas script jalan.
2. **Lengkapi dua perintah `echo` buat Hello dan World yang dipisah dalam satu baris.** *(isi titik-titik, dua kosong)* — Ngelatih pemisah perintah dalam satu baris, yaitu titik koma.
3. **Kalau ada `echo First` lalu `echo Second`, urutan tampilannya gimana?** *(pilihan ganda)* Pilihan: First dulu baru Second; Second dulu baru First. — Script jalan dari atas ke bawah, sesederhana itu, tapi fondasi penting.

### Variables

1. **Susun potongan buat menyimpan dan menampilkan variabel sapaan.** *(drag-and-drop)* Potongannya antara lain: `$name`; `world`; `111`. — Bedain nama variabel pas diisi sama pas dipanggil pakai tanda dolar.
2. **Ada `greeting="Hello, World!"`, lengkapi `[ ] $[ ]` supaya isinya ditampilkan.** *(isi titik-titik, dua kosong)* — Pasangan perintah tampil dan tanda dolar sebelum nama variabel.
3. **Simbol komentar di Bash itu apa?** *(pilihan ganda)* Pilihan: `#`; `//`; `/* */`; `--`. — Pengulangan dari topik Syntax, biar nempel.

### Data Types

1. **Jenis data apa saja yang bisa disimpan variabel Bash?** *(pilihan ganda)* Pilihannya kombinasi teks, angka, dan array. — Bash itu longgar, variabel nggak dikunci satu jenis sejak awal.
2. **Gimana cara menyatakan variabel diperlakukan sebagai bilangan bulat?** *(pilihan ganda)* Pilihannya seputar cara deklarasi gaya `declare` dan `let`. — Buat hitungan angka yang rapi, bukan teks yang kebetulan berisi digit.
3. **Lengkapi `product=$((3*[ ]))` lalu `[ ] "The product is $product"` buat menghitung dan menampilkan hasil kali.** *(isi titik-titik, dua kosong)* — Kurung ganda itu tempat hitungan matematika di Bash.

### Conditions

1. **Lengkapi tes `if` yang membandingkan sebuah variabel, misalnya umur atau angka.** *(drag-and-drop)* Potongannya token-token kondisi. — Inti percabangan: kalau syaratnya terpenuhi, jalan ini, kalau nggak, jalan lain.
2. **Pilih struktur `if`/`then`/`fi` atau operator perbandingan yang benar.** *(pilihan ganda)* — Di Bash, `if` ditutup `fi`, kebalikan katanya. Detail kecil yang sering bikin script error.
3. **Isi kata kunci atau operator yang hilang di script `if...else` yang menampilkan pesan berdasarkan kondisi.** *(isi titik-titik)* — Nulis sendiri bagian penentu cabangnya.

### Case

1. **Lengkapi pernyataan `case` yang mencocokkan sebuah nilai, misalnya buah atau hari.** *(drag-and-drop)* Potongannya token pola. — `case` itu pilihan banyak cabang yang lebih rapi daripada `if` bertumpuk.
2. **Simbol apa yang mengakhiri satu cabang `case`, atau pola bawaan buat yang nggak cocok semua?** *(pilihan ganda)* Pilihannya antara lain `;;` dan `*`. — Dua tanda titik koma buat tutup cabang, bintang buat tampungan terakhir.
3. **Isi kata kunci yang hilang buat menutup pernyataan `case`.** *(isi titik-titik)* — Pasangan `case` adalah `esac`, lagi-lagi kata yang dibalik.

### Loops

1. **Lengkapi perulangan `for` yang mengitari daftar item atau angka.** *(drag-and-drop)* Potongannya token perulangan. — Kerja berulang yang sama buat banyak item, tanpa nulis ulang perintahnya.
2. **Pilih sintaks `while`/`for` yang benar, atau kata kunci buat mengakhiri perulangan.** *(pilihan ganda)* — Perulangan ditutup kata `done`.
3. **Isi kata kunci atau kondisi yang hilang supaya angka ditampilkan berulang-ulang.** *(isi titik-titik)* — Bagian yang menentukan perulangan lanjut atau berhenti.

### Functions

1. **Susun potongan buat mendefinisikan dan memanggil fungsi sapaan.** *(drag-and-drop)* Potongannya nama fungsi dan isi badannya. — Fungsi itu blok perintah yang dikasih nama, bisa dipanggil berkali-kali.
2. **Gimana cara memanggil fungsi atau mengasih argumen ke fungsi?** *(pilihan ganda)* — Di Bash, manggil fungsi itu kayak manggil perintah biasa, argumennya ditulis setelah nama.
3. **Lengkapi definisi fungsi dan panggilannya supaya sapaan tampil.** *(isi titik-titik)* — Bagian yang hilang seputar nama dan kata kuncinya.

### Script Arguments

1. **Tampilkan argumen pertama script pakai token parameter posisi.** *(drag-and-drop)* Potongannya antara lain `$1`. — Argumen itu masukan yang diketik setelah nama script pas dijalankan.
2. **Parameter khusus kayak `$#`, `$@`, atau `$0` itu artinya apa?** *(pilihan ganda)* — Jumlah argumen, semua argumen, dan nama script sendiri, tiga yang paling sering dipakai.
3. **Isi bagian kosong buat menampilkan nama script, jumlah argumen, atau argumen yang dikasih.** *(isi titik-titik)* — Nulis sendiri simbol-simbol khususnya.

### read

1. **Baca masukan pengguna ke variabel nama, lalu tampilkan, susun token `read` dan variabelnya.** *(drag-and-drop)* — Script yang bisa nanya balik ke orang yang menjalankannya.
2. **Flag `read` mana yang menampilkan tulisan petunjuk sebelum pengguna mengetik?** *(pilihan ganda)* Pilihannya antara lain `-p`. — Biar pengguna tahu dia disuruh ngisi apa.
3. **Lengkapi `read [ ] "prompt" var` dan baris `echo`-nya buat meminta lalu menampilkan masukan.** *(isi titik-titik)* — Rangkaian tanya-jawab paling dasar di script.

### Exit Codes

1. **Tampilkan status keluar perintah sebelumnya pakai token `$?`.** *(drag-and-drop)* — Setiap perintah selesai ninggalin kode, dan `$?` cara bacanya.
2. **Kode keluar berapa yang artinya sukses?** *(pilihan ganda)* Pilihannya angka-angka, termasuk `0`. — Di dunia terminal, nol itu kabar baik, angka lain tanda ada yang salah.
3. **Isi bagian kosong buat keluar dengan kode tertentu atau menampilkan `$?` setelah perintah.** *(isi titik-titik)* — Script juga bisa menentukan sendiri kode keluarnya.

### Arrays

1. **Bikin array berisi item, misalnya buah, lalu tampilkan satu elemennya, susun token array dan indeksnya.** *(drag-and-drop)* — Array itu satu variabel yang isinya banyak nilai berurutan.
2. **Sintaks mana buat menampilkan semua elemen atau panjang array?** *(pilihan ganda)* Pilihannya gaya `${arr[@]}` dan `${#arr[@]}`. — Bintang-bintang kecil di sintaks ini memang harus dihafal polanya.
3. **Isi bagian kosong buat mengakses elemen array tertentu berdasarkan indeksnya.** *(isi titik-titik)* — Indeks array Bash mulai dari nol.

### Strings

1. **Susun potongan buat membangun dan menampilkan variabel teks sapaan atau nama.** *(drag-and-drop)* — Ngolah teks itu separuh kerjaan script sehari-hari.
2. **Pilih sintaks panjang teks atau potongan teks yang benar.** *(pilihan ganda)* Pilihannya gaya `${#str}`. — Ngitung panjang dan memotong teks tanpa perintah tambahan.
3. **Isi bagian kosong buat menampilkan panjang teks atau potongan dari teks tertentu.** *(isi titik-titik)* — Nulis sendiri sintaks kurung kurawalnya.

### Here Documents

1. **Mulai heredoc yang ngasih teks banyak baris ke `cat`, susun token `<<` dan penandanya.** *(drag-and-drop)* — Cara nulis teks panjang langsung di dalam script, tanpa file terpisah.
2. **Pilih penanda dan operator heredoc yang benar.** *(pilihan ganda)* Pilihannya gaya `<<EOF`. — Penanda awal dan akhir harus sama persis.
3. **Isi operator dan penanda heredoc buat menampilkan beberapa baris.** *(isi titik-titik)* — Bagian yang menentukan di mana teksnya mulai dan berhenti.

### trap

1. **Pasang `trap` buat sinyal, misalnya INT atau EXIT, yang menjalankan perintah bersih-bersih atau `echo`, susun tokennya.** *(drag-and-drop)* — Script bisa bereaksi pas dihentikan, bukan mati begitu saja ninggalin sampah.
2. **Sinyal apa yang ditangani `trap`, atau sintaks mana yang benar?** *(pilihan ganda)* Pilihannya gaya INT, TERM, EXIT. — Beda sinyal beda kejadian: ditekan Ctrl+C, diminta berhenti, atau script selesai.
3. **Isi bagian kosong di `trap '...' SIGNAL` supaya pesan jalan pas script keluar atau diinterupsi.** *(isi titik-titik)* — Perintah di dalam tanda kutip yang akan dijalankan pas sinyal datang.

### cron

1. **Lengkapi baris crontab yang menjadwalkan sebuah script, susun kolom waktunya dan perintahnya.** *(drag-and-drop)* — Penjadwalan otomatis, script jalan sendiri tiap waktu yang ditentukan.
2. **Urutan kolom crontab itu gimana, atau satu kolom jadwal artinya apa?** *(pilihan ganda)* — Lima kolom waktu: menit, jam, tanggal, bulan, hari. Urutannya wajib hafal.
3. **Isi jadwal cron, misalnya tiap hari jam tertentu, buat perintah cadangan atau script.** *(isi titik-titik)* — Contoh paling umum: backup jalan sendiri tengah malam.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi ini:
- **Topik:** Latihan Soal Interaktif Bash (Exercise)
- **Kategori:** Manajemen File, Pengolahan Teks, Proses, Jaringan, dan Pemrograman Bash
- **Sumber Latihan:** W3Schools Bash Tutorial (https://www.w3schools.com/bash/bash_exercises.php)
- **Mata Kuliah:** Algoritma dan Struktur Data
- **Nama:** Ahmad Aby Prasetyo
- **NIM:** 1251170102
- **Pemilik Dokumen:** Ahmad Aby Prasetyo
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 10:46:52 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) Bash sederhana yang berbeda untuk mempraktikkan materi pada halaman ini:

### code snipet 1
Melihat isi folder secara detail, termasuk file tersembunyi, lalu mengecek posisi folder saat ini.

```bash
#!/bin/bash
# Pindah ke folder home, lalu tampilkan isi folder secara detail
cd ~
pwd
ls -la
```

### code snipet 2
Membuat folder dan file, menyalin, mengganti nama, lalu menampilkan isinya.

```bash
#!/bin/bash
# Membuat folder proyek dan file catatan di dalamnya
mkdir -p proyek
echo "Catatan belajar Bash" > proyek/catatan.txt
cp proyek/catatan.txt proyek/catatan_backup.txt
mv proyek/catatan.txt proyek/catatan_final.txt
cat proyek/catatan_final.txt
```

### code snipet 3
Menyaring baris dengan grep lewat pipe, lalu mengurutkan dan menghitung hasilnya.

```bash
#!/bin/bash
# Membuat file log contoh, lalu menyaring baris yang mengandung kata error
printf "info: mulai\nerror: gagal membaca file\ninfo: selesai\nerror: koneksi putus\n" > log.txt
grep -i "error" log.txt | sort
grep -ci "error" log.txt
```

### code snipet 4
Mengolah kolom data dengan awk dan mengganti teks dengan sed.

```bash
#!/bin/bash
# Membuat data berkolom, menampilkan kolom kedua, lalu mengganti kata di file
printf "Andi 80\nBudi 90\nCitra 85\n" > nilai.txt
awk '{print $2}' nilai.txt
sed 's/Budi/Bambang/' nilai.txt
```

### code snipet 5
Variabel, kondisi, dan perulangan sederhana di dalam script Bash.

```bash
#!/bin/bash
# Menyimpan nama ke variabel, mengecek kondisi, lalu mengulang angka
nama="Zio"
if [ "$nama" = "Zio" ]; then
  echo "Halo, $nama"
fi
for i in 1 2 3; do
  echo "Hitungan ke-$i"
done
```

## Security and Privacy
Saat mengerjakan soal-soal Bash Exercise, penting untuk memperhatikan beberapa hal terkait keamanan dan integritas data:
- **Perintah penghapus dan penimpa bersifat permanen:** Perintah seperti `rm`, `mv` yang menimpa file tujuan, dan redirection `>` yang menimpa isi file tidak menyediakan recycle bin di terminal. Biasakan mengecek dulu nama file dan folder tujuan sebelum menekan Enter, dan pakai opsi konfirmasi seperti `rm -i` atau `mv -i` untuk file penting.
- **Berhati-hati dengan hak akses `sudo`:** Menjalankan perintah soal latihan dengan `sudo`, apalagi yang mengubah izin atau pemilik file sistem dengan `chmod` dan `chown`, dapat membuat sistem operasi atau aplikasi gagal berjalan jika salah sasaran.
- **Jangan asal menjalankan script dari internet:** Soal-soal di halaman ini aman karena hanya latihan, tetapi kebiasaan menyalin perintah dari sumber tidak jelas ke terminal asli berisiko, terutama perintah yang mengunduh lalu langsung menjalankan file seperti pola `curl ... | bash`.

## Technical Summary
Secara teknis, Bash (Bourne Again Shell) adalah shell sekaligus bahasa pemrograman script yang menjadi antarmuka baris perintah bawaan di banyak distribusi Linux. Setiap perintah yang diketik di terminal dibaca oleh Bash, lalu dijalankan sebagai perintah bawaan shell (*builtin*, seperti `cd`, `echo`, dan `pwd`) atau sebagai program eksternal dari paket utilitas seperti GNU Coreutils (seperti `ls`, `cp`, `mv`, dan `rm`). Soal-soal exercise melatih tiga lapis kemampuan sekaligus: mengenali perintah dan flag-nya, menyusun urutan perintah beserta argumennya, dan memahami konsep di baliknya seperti pipe yang menyambungkan output satu perintah menjadi input perintah berikutnya, redirection yang mengarahkan output ke file, serta struktur script seperti variabel, kondisi, perulangan, dan fungsi. Karena Bash bekerja di atas sistem file dan proses Unix, konsep izin file, exit code, dan sinyal juga ikut dilatih di topik-topik akhir.

## Spesifications
Berikut adalah spesifikasi dan cakupan materi Bash Exercise:
- **Jumlah Soal:** 193 soal yang dikelompokkan ke dalam 62 topik.
- **Bentuk Soal:** Pilihan ganda, drag-and-drop potongan perintah, dan isi titik-titik.
- **Kelompok Materi Awal:** Perintah dasar dan file, seperti Get Started, `ls`, `cd`, `pwd`, `echo`, `cat`, `cp`, `mv`, `rm`, `touch`, `mkdir`, dan `find`.
- **Kelompok Materi Tengah:** Pengolahan teks dan sistem, seperti redirection, pipe, `xargs`, `grep`, `awk`, `sed`, `cut`, `sort`, `tail`, `head`, `wc`, `uniq`, `tr`, `diff`, `ps`, `top`, `df`, `du`, `free`, dan `kill`.
- **Kelompok Materi Lanjutan:** Jaringan, arsip, dan izin file, seperti `ping`, `curl`, `wget`, `ssh`, `scp`, `rsync`, `zip`, `unzip`, `tar`, permissions, `chmod`, `chown`, dan `chgrp`.
- **Kelompok Materi Script:** Sintaks, variabel, tipe data, kondisi, `case`, perulangan, fungsi, argumen script, `read`, exit code, array, string, heredoc, `trap`, dan `cron`.

## Compability
Berikut adalah tabel kompatibilitas Bash dan perintah-perintah pada halaman ini di berbagai sistem operasi dan lingkungan:

| Sistem Operasi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux (Ubuntu, Debian, Fedora, dll.)** | Penuh (Bawaan) | Bash umumnya sudah terpasang sebagai shell bawaan, lengkap dengan utilitas GNU Coreutils yang dipakai di soal-soal ini. |
| **macOS** | Didukung | Bash tersedia, tetapi versi bawaannya lebih lama dan shell bawaannya sekarang zsh; sebagian opsi panjang ala GNU tidak tersedia. |
| **Windows (via WSL)** | Penuh | Berjalan secara native menggunakan Bash dan utilitas Linux di dalam lingkungan WSL. |
| **Windows (via Git Bash)** | Penuh | Menyediakan Bash dari lingkungan MSYS2/GNU yang sangat mirip dengan Linux untuk perintah-perintah dasar. |
| **Unix / BSD Lainnya** | Didukung | Perintah dasar mengikuti standar POSIX, walaupun sebagian flag khas GNU bisa berbeda. |

## Reference
- W3Schools. (n.d.). *Bash Exercises*. https://www.w3schools.com/bash/bash_exercises.php
- Free Software Foundation. (2024). *GNU Bash reference manual*. https://www.gnu.org/software/bash/manual/
