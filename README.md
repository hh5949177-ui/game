# WHYA PLAY — Stable Room Links

## Perubahan utama
- Routing diperbaiki memakai React Router `useLocation`, jadi perpindahan halaman tidak lagi bergantung pada `window.location` yang tidak reaktif.
- Link undangan tetap stabil di `/room/KODE` selama pemain berada di lobby.
- Saat host menekan START GAME, semua pemain berpindah ke `/game/KODE` melalui update realtime.
- Halaman utama sekarang memiliki kolom untuk memasukkan kode room secara langsung.
- Pemain yang sudah bergabung tetap dapat membuka ulang link room setelah permainan dimulai; pemain baru tetap ditolak setelah game dimulai.
- Popup pemain menampilkan slot diri sendiri dan slot pemain lain berdasarkan data Supabase.

## Setup Supabase — wajib
1. Buka Supabase Dashboard → SQL Editor.
2. Jalankan seluruh isi `supabase-schema.sql` dari ZIP ini. Script menggunakan `CREATE OR REPLACE FUNCTION` untuk memperbarui fungsi join yang mengizinkan anggota lama membuka ulang room.
3. Pastikan tabel `rooms`, `room_players`, `room_messages` dan publikasi Realtime dibuat tanpa error.

## Environment Variables Vercel
Tambahkan di Project → Settings → Environment Variables:
- `VITE_SUPABASE_URL` = Project URL Supabase
- `VITE_SUPABASE_ANON_KEY` = anon/publishable key Supabase

Jangan gunakan `service_role` key di browser.

## Deploy
- Framework: Vite
- Build command: `npm run build`
- Output directory: `dist`
- Setelah mengganti file di GitHub, lakukan redeploy di Vercel.

## Tes
1. Buka halaman utama. Isi kode room untuk bergabung, atau pilih game untuk membuat room.
2. Salin undangan `/room/KODE` dan buka di browser/perangkat lain.
3. Pastikan kedua nama tampil di popup dan daftar pemain lobby.
4. Host menekan START GAME. URL berpindah menjadi `/game/KODE` pada semua pemain.

Catatan: game Tic Tac Toe memiliki gameplay dasar. Katalog lainnya masih berupa lobby/chat, belum semua memiliki mesin permainan. Ini prototipe guest-mode; sebelum penggunaan publik, perlu autentikasi/otorisasi server-side, anti-spam, dan pembersihan room lama.
