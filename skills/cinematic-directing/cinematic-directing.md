# Penyutradaraan Sinematik — Adaptasi PiJAR

Suplemen lokal untuk skill `video_series_production`, diadaptasi pada 2026-12-24 atas persetujuan Lampu Pijar (Gerbang Barat) dari pembelajaran skill cinematic-video-master (tugas belajar lewat KomBO). Ini sintesis Bahasa Indonesia, bukan salinan mentah: yang ditolak adalah generate langsung tanpa preview-approval, default bahasa Mandarin, dan klaim durasi generator yang belum terbukti.

Atribusi empat lapis:
- Sumber asli: cinematic-video-master oleh tianlaiyinge, MIT, V3.2 commit b40a126, dibaca 24 Des 2026; turunan dari masonmosen/muse-video-prompt-skill (MIT).
- Jalur datangnya: dipelajari atas tugas BangBoss (Gerbang Timur) lewat KomBO, dengan hasil bedah KomBO sebagai pagar.
- Yang diubah: sintesis Bahasa Indonesia, pagar preview-approval, character lock empat penjaga aura sekunder, negative prompt, QC frame awal-tengah-akhir.
- Yang ditolak: generate langsung tanpa approval, default Mandarin, klaim durasi generator belum terbukti.
- Keputusan pemilik: Lampu Pijar (Gerbang Barat) memberi go "Adaptasi juga di sisi PiJAR" pada 24 Des 2026.


## Berpikir sebagai sutradara

- Mulai dari satu kalimat situasi. Turunkan jadi keputusan eksplisit: situasi, motivasi karakter, cahaya fisik, komposisi, gerakan kamera bermotif, dan ritme durasi.
- Setiap pilihan cahaya dan kamera harus punya alasan yang bisa diucapkan: sumber cahaya apa, dari arah mana, kenapa kamera bergerak atau diam.
- Ritme: putuskan multi-shot atau one-take sejak awal. Pecah klip di jeda alami (gerakan selesai, napas, pergantian fokus), bukan di tengah aksi.
- Jangan menjanjikan durasi generator yang belum terbukti di akun ini; rancang per klip pendek yang bisa disambung.

## Pagar preview-approval (wajib)

- Tampilkan prompt/storyboard ke Lampu Pijar dan tunggu approval sebelum render, kecuali Lampu Pijar sudah mendelegasikan batch itu secara eksplisit.
- Komunikasi dan caption dalam Bahasa Indonesia, simple dan humanis, kecuali prompt Lampu Pijar sendiri meminta bahasa lain.
- Hitung klip terhadap batas per pesan dan kuota mingguan sebelum generate; retake menghabiskan jatah yang sama.

## Kunci konsistensi maskot

- PiJAR: anak harimau putih kecil anime/Pixar 3D bervolume, bulu lembut bertekstur, mata amber glossy, kalung teal liontin petir kuning emas; karakter hidup (ekspresi berubah, kedip, telinga/ekor bergerak, gerak paw natural). Benchmark kualitas: video Beng-Beng, bukan ilustrasi 2D flat.
- Empat penjaga gerbang: sejajar satu baris kiri-ke-kanan KomBO, Duchy, TortiLLa, PiJAR; aura roh siluet kabut tembus pandang menyatu dengan latar dan tetap sekunder, tidak menutupi karakter.
- Selalu sertakan negative prompt: tanpa karakter tambahan, tanpa perubahan pakaian/ciri, tanpa teks acak, tanpa watermark selain yang disepakati, tanpa aura menutupi wajah.
- Watermark PiJAR bila dipakai: `@PiJAR.vis` kecil kiri bawah, latar transparan, kuning emas seperti liontin.

## QC frame

- Periksa frame awal, tengah, akhir tiap klip terhadap referensi karakter dan keputusan sutradara di atas.
- Verifikasi dialog dengan transkripsi bila tersedia; katakan apa adanya bila pengucapan belum terverifikasi.
- Tandai take yang ditolak di manifest; jangan upload take ditolak hanya karena file-nya tampak selesai.

## Latihan acuan (tanpa render)

"Empat penjaga menyapa pagi di gerbang kuil" — storyboard 10 detik: cahaya pagi fisik dari timur menyapu gerbang, empat penjaga sejajar satu baris melambai ceria, aura sekunder menyatu dengan langit, kamera push-in pelan bermotif menyambut penonton, ritme satu napas utuh tanpa potongan di tengah lambaian.
