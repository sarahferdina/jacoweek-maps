# Jacoweek 2026 Map

Peta wayfinding mobile (tidak resmi) untuk **Jakarta Coffee Week 2026** di ICE BSD Hall 9–10.

**Buka:** https://sarahferdina.github.io/jacoweek-maps/

## Fitur
- Peta seluruh hall dengan logo, nama, dan nomor booth, plus pintu masuk dan parkir
- Cari tenant atau kode booth
- **Arahkan**: pilih titik "Dari" dan "Ke", lalu ikuti petunjuk belokan
- Tandai tenant "Mau datang" dan "Sudah mampir", lalu buat **Rute keliling semua**
- Catatan bebas per tenant

Tanda, catatan, dan rencana disimpan **hanya di browser HP kamu** (localStorage). Tidak perlu login dan tidak ada data yang dikirim ke server.

## Struktur
- `index.html`: seluruh aplikasi dalam satu file, tanpa build step dan tanpa dependensi. Logo brand ditanam sebagai data URI.
- `netlify.toml`: konfigurasi Netlify (tanpa build, publish folder root, header keamanan, dan `index.html` selalu diambil versi terbaru).
- `vercel.json` + `.vercelignore`: konfigurasi yang sama untuk Vercel.

## Deploy
**Netlify**
- *Paling cepat:* buka https://app.netlify.com/drop lalu seret folder ini ke halaman itu.
- *Dari GitHub:* Add new site → Import an existing project → pilih repo ini. Biarkan **Build command** kosong dan isi **Publish directory** dengan `.` (ini sudah diatur di `netlify.toml`). Setiap push ke `main` akan otomatis di-deploy ulang.

**Vercel**
- *Dari GitHub:* https://vercel.com/new → Import repo ini. Framework Preset: **Other**. Build Command dan Install Command sudah diatur di `vercel.json`, jadi biarkan default. Setiap push ke `main` akan otomatis di-deploy ulang.
- *Lewat CLI:* jalankan `npx vercel` di folder ini (`npx vercel --prod` untuk produksi).

**GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`.

Catatan: data tersimpan per alamat situs. Catatan yang dibuat di Netlify tidak muncul di Vercel atau GitHub Pages, begitu pula sebaliknya.

## Catatan
- Panduan ini tidak resmi. Tata letak dan nama tenant mengikuti floor plan publik dan bisa berubah di lokasi.
- Logo adalah milik brand masing-masing dan hanya dipakai sebagai penanda di peta. Lisensi CC0 di repo ini berlaku untuk kode dan data peta, **tidak** untuk logo brand.
