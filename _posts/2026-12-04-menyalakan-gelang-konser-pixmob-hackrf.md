---
title: "Menyalakan Gelang LED Konser dengan HackRF: Membongkar PixMob Tourmaline"
date: 2026-12-04 15:00:00 +07:00
categories:
- Radio
- Reverse Engineering
tags:
- HackRF
- SDR
- OOK
- 433 MHz
- PixMob
- YD2UFV
layout: post
toc: true
---

Gelang LED konser itu biasanya berakhir di laci. Baterainya masih ada, LED-nya masih bagus, tapi
begitu acara selesai tidak ada yang bisa menyalakannya lagi, karena yang mengendalikan bukan tombol
di gelang, melainkan pemancar di sisi panggung. Saya kebetulan punya satu gelang PixMob bertanda
`TOURMALINE v0.5.4` dan satu HackRF One yang menganggur, jadi saya coba cari tahu bagaimana cara
memerintahkannya menyala.

Yang membuat ini menarik: tidak ada dokumentasi apa pun dari pabriknya. Semua angka di tulisan ini
didapat dari membaca chip di dalam gelang, mengukur, lalu mencoba menembakkan sinyal sampai alatnya
bereaksi.

## Alat yang dipakai

- Gelang PixMob Tourmaline v0.5.4 (model `W-4-RGB-*`, seri Waveband 4)
- HackRF One, radio serba bisa yang bisa menerima dan memancarkan sinyal 1 MHz sampai 6 GHz
- Laptop Linux

HackRF itu ibarat sound card untuk gelombang radio. Kita bisa menghasilkan bentuk gelombang apa pun
lewat perangkat lunak, lalu memancarkannya. Alat ini bukan pemancar kuat, dan itu penting nanti.

## Langkah pertama: jangan menebak frekuensi, baca komponennya

Tebakan pertama saya salah. Saya kira gelang ini bekerja di 915 MHz, karena seri yang sama di Amerika
memang di sana. Ternyata tidak.

Di dalam gelang ada satu komponen logam kecil berbentuk kotak, kristal, dengan tulisan
**27,13827 MHz**. Kristal adalah detak jantung sebuah radio: dari angka itu, chip penerima menghitung
sendiri frekuensi kerja yang bisa dia dengar. Rumusnya sederhana:

```
frekuensi kerja = (kristal x 16) - 330 kHz
                = 434,2123 MHz - 0,33 MHz
                = 433,92 MHz
```

![Asal angka 433,92 MHz](/assets/img/pixmob-hackrf/01-frekuensi.png)

Angka 330 kHz itu bukan angka ajaib. Chip penerima di gelang (CMT2210LH) memakai arsitektur
superheterodyne, yaitu mencampur sinyal masuk dengan osilator internal, dan selisihnya selalu sekitar
angka itu. Yang penting untuk kita: **pemancar harus tepat di 433,92 MHz**, bukan 433,9 atau 434,0.
Selisih 100 kHz saja sudah di luar jendela dengar chip ini.

Karena kristalnya 27,13827 MHz, kelipatan lain tidak masuk akal. Dikali 32 jadi 868 MHz (itu versi
Eropa yang kristalnya berbeda), dikali 35 jadi 949 MHz yang bahkan di luar pita bebas. Hanya jalur
kali 16 yang menghasilkan frekuensi sah.

## Bentuk sinyalnya: hidup dan mati

Gelang ini tidak memakai modulasi rumit. Carrier-nya dinyalakan dan dimatikan mengikuti pola bit.
Namanya **OOK (on-off keying)**, cara paling tua dan paling murah untuk mengirim data lewat radio.

![Bentuk sinyal dan susunan pesan](/assets/img/pixmob-hackrf/02-sinyal.png)

Satu bit berdurasi **510 mikrodetik**. Bit dikirim dari yang paling kecil dulu (LSB first), tanpa
kode Manchester, tanpa sync word. Satu pesan terdiri dari 2 byte pembuka `0xAA` lalu 9 byte isi.

Isi pesan itu yang menarik:

| Byte | Arti |
|---|---|
| D0, D8 | kode pemeriksa, dua potong checksum |
| D1 | hampir selalu 0 |
| G, R, B | warna, masing-masing 6 bit |
| D5, D6 | gerakan: redup pelan, berkedip, menyala naik |
| 0 | kosong |

Warna disimpan 6 bit, bukan 8. Artinya nilai 255 di slider warna turun jadi 63, dan beberapa langkah
paling redup sebenarnya tidak menghasilkan cahaya sama sekali.

Yang merepotkan adalah D0 dan D8. Keduanya kode pemeriksa, dan polinomialnya belum ada yang berhasil
memecahkan. Kalau dua byte itu salah, gelang akan diam saja walaupun sinyalnya terlihat rapi di
layar. Jadi untuk percobaan ini saya memakai pesan yang sudah terbukti valid dari hasil pembongkaran
orang lain, bukan mengarang sendiri.

## Menembak dari laptop

Alurnya: pesan diubah jadi tabel simbol, simbol diubah jadi deretan bit, bit diubah jadi bentuk
gelombang, gelombang dikirim ke HackRF.

```bash
hackrf_transfer -t frame.iq8 -f 433920000 -s 4000000 -a 1 -x 47
```

Angkanya penting semua:

- `433920000` frekuensi
- `4000000` sample rate, cukup halus untuk bit 510 mikrodetik
- `-x 47` penguatan penguat di dalam HackRF, nilai sah maksimum 0 sampai 47
- `-a 1` penguat tambahan dinyalakan

## Tiga hal yang bikin gagal berkali-kali

Ini bagian yang paling banyak menghabiskan waktu, dan bukan soal frekuensi.

**1. Gelang lupa warna setelah 120 milidetik.** Kalau frame terakhir sudah lewat dari itu, LED mati.
Artinya perintah tidak bisa dikirim sekali lalu ditinggal. Harus dikirim terus-menerus. Kalau skrip
mengirim satu burst lalu keluar dan proses berikutnya baru jalan 200 milidetik kemudian, hasilnya
LED menyala sebentar, mati, menyala lagi. Kelihatan seperti frekuensi salah, padahal cuma ada celah
waktu. Solusinya menulis sampel ke FIFO supaya satu proses `hackrf_transfer` jalan terus tanpa jeda.

**2. Gelang tidur, dan tidurnya dalam.** Dua menit pertama setelah baterai dipasang, penerima hidup
penuh. Setelah itu gelang tidur dan hanya bangun 250 milidetik setiap 30 detik. Jadi kalau baterai
baru dipasang, itu kesempatan terbaik. Kalau sudah lama, kita harus memancar terus setidaknya 30
detik supaya kebetulan kena jendela bangunnya.

**3. Penguatan di luar batas ditolak diam-diam.** Saya sempat memakai `-x 62` karena itu angka
penguatan terbesar yang saya lihat di contoh. Ternyata library HackRF menolak nilai di atas 47:

```c
if (value > 47) { return HACKRF_ERROR_INVALID_PARAM; }
```

Nilainya tidak dipotong ke 47, tapi gagal, dan penguatan tetap nol. Yang membuat gelang menyala saat
itu sebenarnya hanya penguat tambahan. Baru setelah memakai `-x 47` yang sah, dayanya keluar penuh.

Satu lagi: tidak semua pesan yang valid bikin gelap terang. Pesan dengan parameter `fade` berakhir
hitam dan berhenti di situ, jadi kelihatan seperti alatnya mati padahal sedang menunggu perintah
berikutnya. Untuk keperluan "nyalakan dan biarkan", pakai parameter `blink`.

## Dayanya kecil, dan itu wajar

HackRF One bukan pemancar. Spesifikasinya: di rentang 10 MHz sampai 2 GHz, daya maksimumnya sekitar
5 sampai 15 dBm, dan makin tinggi frekuensi makin kecil. Di 433 MHz dengan penguatan penuh, keluar
sekitar 10 sampai 30 miliwatt. Antena bawaannya juga sederhana.

Akibatnya gelang harus dekat, dan antena keduanya sebaiknya sejajar. Untuk jarak lebih jauh perlu
penguat eksternal, dan kalau memakai penguat sebaiknya ditambah filter lolos bawah karena sinyal
persegi dari SDR kaya akan harmonisa.

Soal izin: 433,92 MHz masuk pita 70 cm, dan di Indonesia pita ini terbuka untuk radio amatir dengan
lisensi. Saya memancarkan di bawah nama YD2UFV, dengan daya yang jauh di bawah batas kelas lisensi.

## Hasil

Gelang menyala, dan bisa diganti-ganti warna serta pola kedip lewat perintah dari laptop. Yang tadinya
besi dan plastik mati sekarang jadi pixel kecil yang bisa diperintah.

## Yang masih terbuka

- **D0 dan D8 belum terpecahkan.** Selama rumus checksum-nya belum ketemu, kita hanya bisa memakai
  pesan yang sudah pernah tertangkap, tidak bisa mengarang warna dan gerakan baru. Ini pekerjaan
  berikutnya, dan sifatnya brute force.
- **Group ID.** Seri Waveband membagi penonton jadi beberapa grup supaya bagian stadion bisa
  menyala bergantian. Belum jelas di mana grup itu disimpan di pesan 9 byte ini, dan gelang yang
  saya punya menerima semua perintah, jadi kemungkinan grupnya ada di byte yang tidak saya sentuh.
- **Jangkauan.** Dengan penguat eksternal dan antena yang lebih baik, angka 30 miliwatt bisa naik
  dua digit. Itu proyek terpisah, dan butuh filter.
