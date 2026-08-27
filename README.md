# HUT RI ke-81 — SMK Negeri 1 Adiwerna

Website statis bertema HUT Republik Indonesia ke-81 dengan desain modern dan elegan.

## Fitur
- Hero section interaktif
- Navigasi responsif
- Destinasi Indonesia
- Budaya Nusantara
- 🗺️ Peta Interaktif Indonesia — klik penanda wilayah untuk melihat budaya, makanan khas, dan rumah adat
- 🕰️ Timeline Kemerdekaan — sejarah interaktif (klik untuk buka detail)
- Countdown menuju HUT RI ke-82 (17 Agustus 2027)
- Quiz interaktif + simpan skor ke Leaderboard
- 🎮 Mini Game Kemerdekaan: Tangkap Bendera
- 🏆 Leaderboard (Quiz & Mini Game)
- 📸 Twibbon Generator HUT RI ke-81 — unggah foto, bingkai crimson **meriah** (bunting bendera, bintang emas, laurel, siluet Monas) otomatis, unduh sebagai **JPG**
- ✍️ Wall of Wishes — tuliskan harapan untuk Indonesia
- 🎵 Musik latar ambient (tombol play/pause, default OFF, volume sudah dinaikkan + anti-pecah)
- Animasi scroll
- Tombol kembali ke atas
- Mobile responsive
- Python development server tanpa dependensi eksternal

## Catatan teknis
- Fitur baru ada di `features.js` (terpisah dari `script.js` lama supaya rapi).
- Wall of Wishes dan Leaderboard memakai `localStorage` browser (per perangkat), karena situs ini statis tanpa database/backend. Kalau butuh data tergabung untuk semua pengunjung, perlu backend tambahan (mis. Firebase/Supabase).
- Peta Interaktif berbentuk ilustrasi jalur nusantara (SVG buatan sendiri), bukan peta geografis presisi, supaya ringan dan tidak bergantung pada aset eksternal.
- Musik latar dibuat dengan Web Audio API (nada ambient pentatonik + drone bass + limiter), bukan file audio eksternal, supaya tidak ada risiko link putus dan volume tetap jernih walau dinaikkan.
- Palet warna memakai crimson (`#a4133c`) dengan aksen emas tipis (`#c9a227`) untuk kesan elegan.
- Foto destinasi (Bali, Borobudur, Nusa Tenggara, Raja Ampat) memakai koleksi Wikimedia Commons yang sudah dicocokkan dengan lokasi aslinya.

## Menjalankan lokal
```bash
python server.py
```
Lalu buka `http://localhost:8000`.

## Deploy GitHub Pages
Repository ini dapat di-deploy sebagai static website. File utama adalah `index.html`.


## Catatan musik
Lagu komersial berhak cipta tidak disertakan langsung di ZIP ini. Tombol musik tetap memakai audio perayaan buatan browser agar website tetap bisa berjalan tanpa file eksternal/error.
