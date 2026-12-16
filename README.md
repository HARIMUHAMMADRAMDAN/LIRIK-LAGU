# Nada Kata
Website pencari lirik. HTML statis, tanpa build. Data dari API lrclib.net.

## Hosting di Vercel

Lewat GitHub:
1. Buat repositori baru di github.com, unggah semua file ini (index.html harus di paling luar).
2. Di vercel.com pilih Add New > Project, lalu Import repositori tersebut.
3. Framework Preset: Other. Build Command dan Output Directory dikosongkan.
4. Klik Deploy.

Lewat terminal (perlu Node.js):
    npm i -g vercel
    vercel login
    vercel --prod      (jalankan di dalam folder ini)

## Catatan
- "Lagu saya" tersimpan di browser masing-masing, tidak terlihat oleh pengunjung lain.
- Lirik lagu umumnya dilindungi hak cipta. Untuk penggunaan publik atau komersial, pastikan izinnya.
