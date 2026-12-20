# Undangan Pernikahan Online — Wahyu & Layla

Website undangan pernikahan digital untuk acara pernikahan **Wahyu Ramadlani, S.Pd** & **Layla Qoriatul Masfirah, S.Pd**. Dibangun menggunakan HTML, CSS, dan JavaScript statis serta di-hosting melalui GitHub Pages.

## Tautan Undangan
- **Halaman utama:** https://hasan72-claude.github.io/Undangan-online/
- **Mode nama tamu otomatis:** `https://hasan72-claude.github.io/Undangan-online/?to=Nama+Tamu`

## Informasi Acara
- **Hari & Tanggal:** Ahad, 27 Desember 2026
- **Waktu:** 10.00 WIB – selesai
- **Lokasi:** Rumah Bpk. KH. Syamsuddin, RT/RW 01/01, Sambirejo, Kec. Geger, Kab. Madiun

## Fitur
- **Halaman Sampul:** Menampilkan nama mempelai, tanggal acara, nama tamu dinamis, dan tombol *Buka Undangan*.
- **Personalisasi Nama Tamu:** Mendukung parameter URL `?to=` (contoh: `?to=Bpk.+Ahmad`).
- **Profil Mempelai:** Menampilkan QS. Ar-Rum: 21 serta informasi kedua mempelai dan orang tua.
- **Detail Lokasi:** Terhubung langsung ke titik lokasi Google Maps.
- **Hitung Mundur:** Timer otomatis menuju hari dan waktu acara.
- **Amplop Digital:** Kartu rekening Bank BRI lengkap dengan tombol salin nomor rekening.
- **RSVP WhatsApp:** Form konfirmasi kehadiran yang langsung mengarahkan pesan ke WhatsApp.
- **Musik Latar:** Pemutaran audio latar saat undangan dibuka.
- **Pratinjau Link WhatsApp:** Metadata Open Graph agar tampil dengan judul, deskripsi, dan gambar *thumbnail* ketika dibagikan.

## Struktur File
- `index.html` — Kode utama halaman undangan (HTML, CSS, dan JavaScript).
- `bg.png` — Gambar latar tema daun pakis gelap.
- `og-image.jpg` — Gambar pratinjau link WhatsApp dan media sosial (ukuran ideal 1200×630 px, di bawah 300 KB).
- `musik.mp3` — File audio musik latar.

*(Tambahkan nama file gambar profil mempelai di daftar ini kalau sudah diunggah ke repository.)*

## Cara Membagikan ke Tamu
1. Salin tautan utama undangan.
2. Tambahkan `?to=` diikuti nama tamu di belakang URL. Gunakan tanda `+` untuk spasi (contoh: `?to=Bpk.+Ahmad+dan+Keluarga`).
3. Tempel tautan di WhatsApp dan tunggu beberapa detik sampai pratinjau muncul sebelum dikirim.

## Catatan
- Setelah ada perubahan file di GitHub, tunggu 1–2 menit hingga proses *deploy* GitHub Pages selesai.
- Untuk melewati simpanan pratinjau lama di WhatsApp saat pengujian, tambahkan akhiran baru seperti `?v=2` di belakang tautan.
