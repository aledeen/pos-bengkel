# POS Bengkel Maju Motor

Aplikasi kasir bengkel motor berbentuk PWA (HTML + manifest + service worker, tanpa build step).

- Antrean motor, jasa dan sparepart, bayar (tunai, transfer, QRIS, bon), struk WhatsApp
- Stok sederhana, ringkasan owner, role Owner dan Kasir
- Data dan login lewat Supabase (project `pos-bengkel`). Perlu internet.
- Tampilan HP dan laptop

## Akun
Owner daftar sendiri di aplikasi (tab Daftar). Pendaftaran hanya berhasil sekali, selama belum ada owner.
Owner lalu membuat akun kasir di menu Kasir. Pendaftaran umum ditutup di database, jadi tidak ada langkah di dashboard Supabase.

## Mengubah header struk
Edit konstanta `BENGKEL` di bagian atas script `index.html`.

## Jalankan lokal
`python3 -m http.server 8080` lalu buka http://localhost:8080
