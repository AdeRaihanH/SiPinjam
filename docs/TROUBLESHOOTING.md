# Troubleshooting SiPinjam

## API lambat saat pertama dibuka (cold-start)

Backend di Vercel + database Neon free-tier akan sleep saat idle.

- Tunggu 10-20 detik lalu refresh.
- Cek health: `GET /health` di https://sipinjam-api.vercel.app/health harus balas `ok`.
- Jika tetap 500, cek env `DATABASE_URL` di Vercel.

## APK tidak bisa login

- Pastikan base URL API menunjuk ke produksi, bukan localhost.
- Cek jam device (OTP/jwt sensitif terhadap jam).

## Web PWA tidak update

- Hard refresh (Ctrl+Shift+R), lalu Install ulang dari Chrome/Edge.
