# WHYA PLAY

## Fitur yang tersedia pada versi ini
- Dark iOS-inspired interface and responsive layout.
- 28 game catalogue cards.
- Tapping a game opens a room setup dialog (2/3/4 players where supported).
- Creates a Supabase room, then shows a share-link dialog with Copy and Enter Lobby actions.
- Guest join through `/room/CODE`; host waits in lobby and can start only after at least one other player joins.
- Supabase Realtime refreshes player list, room state and chat.
- Tic Tac Toe has alternating X/O turns for two guests.
- Chess-themed animated knight on the Catur catalogue card and subtle floating knight brand artwork.

## Setup
1. Run `supabase-schema.sql` in the Supabase SQL Editor.
2. `.env` is configured for the Supabase project provided in the chat. Keep the anon key in frontend environment only; never add a service-role key.
3. `npm install`
4. `npm run dev`

## Deploy to Vercel
- Import the repository into Vercel.
- Framework preset: Vite.
- Build command: `npm run build`.
- Output directory: `dist`.
- The project includes `vercel.json` for SPA route rewrites.
- If deploying via GitHub, add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Vercel Environment Variables (values are in the local `.env` file).

## Important implementation status
The catalogue contains 28 games, but only Tic Tac Toe currently has a playable game module. The other 27 entries can create and join rooms and use chat/lobby, but their game rules and synchronized gameplay still need implementation. The chess piece motion on the catalogue is a visual animation, not a playable chess engine.

Guest mode uses permissive anon RLS policies in the supplied SQL. This is suitable only for a prototype. Before public launch, add server-side room capacity enforcement, host authorization, rate limits, room expiry/cleanup, and stricter RLS or Edge Functions. The frontend checks room capacity, but simultaneous joins can still race without server-side enforcement.


## Wajib setelah update join system

1. Buka Supabase Dashboard → SQL Editor.
2. Jalankan seluruh isi `supabase-schema.sql` versi ZIP ini.
3. Pastikan Project URL dan anon/publishable key tersedia di Vercel Environment Variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
4. Deploy ulang Vercel (Redeploy dengan cache build dibersihkan bila perlu).
5. Tes dengan membuat room BARU. Link room lama yang dibuat sebelum update mungkin tidak berlaku.

Pembuatan room dan join sekarang memakai fungsi SQL `create_room` dan `join_room`
agar penyimpanan host + room atomik dan pengecekan kapasitas berjalan di database.
Jika SQL baru belum dijalankan, RPC akan gagal dan room tidak dapat dibuat/diikuti.

Catatan: ini masih prototipe guest tanpa autentikasi. Sebelum dipublikasikan luas,
tambahkan validasi identitas/otorisasi server-side, pembatasan spam, dan pembersihan room.
