# WHYA PLAY — starter multiplayer

## Jalankan lokal
1. Install Node.js.
2. `npm install`
3. Salin `.env.example` menjadi `.env` dan isi URL serta anon key Supabase.
4. `npm run dev`

## Supabase
1. Buat project Supabase.
2. Buka SQL Editor, jalankan isi `supabase-schema.sql`.
3. Ambil Project URL dan anon/public key dari Project Settings → API.
4. Isi `.env`.

## Deploy Vercel
1. Upload repository ke GitHub.
2. Import repository di Vercel.
3. Framework: Vite; Build command `npm run build`; Output directory `dist`.
4. Tambahkan `VITE_SUPABASE_URL` dan `VITE_SUPABASE_ANON_KEY` pada Environment Variables.
5. Deploy.

## Status implementasi
Starter ini sudah menyediakan katalog 28 game, guest identity lokal, pembuatan/join room, link undangan, realtime room/player updates, chat realtime, serta prototipe Tic Tac Toe. Modul gameplay khusus untuk 27 game lainnya belum diimplementasikan. Tic Tac Toe saat ini memakai kontrol host untuk menguji sinkronisasi state, bukan sistem giliran dua perangkat lengkap.
Security: SQL policies permisif untuk prototipe guest. Jangan gunakan untuk room publik skala besar tanpa validasi server, rate limit, pembatasan host, pembersihan room, dan kebijakan keamanan lebih ketat.
