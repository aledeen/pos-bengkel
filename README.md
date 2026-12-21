# POS Bengkel Maju Motor

Aplikasi kasir bengkel motor berbentuk PWA (HTML + manifest + service worker, tanpa build step).

- Antrean motor, jasa dan sparepart, bayar (tunai, transfer, QRIS, bon), struk WhatsApp
- Stok sederhana, ringkasan owner, role Owner dan Kasir
- Data dan login lewat Supabase (project `pos-bengkel`). Perlu internet.
- Tampilan HP dan laptop

## Akun
Akun dibuat dari dashboard Supabase (Authentication, Users, Add user). Akun pertama otomatis jadi Owner, akun berikutnya Kasir.
Matikan pendaftaran mandiri (Authentication, Sign In / Providers, Allow new users to sign up) setelah akun dibuat.

## Mengubah header struk
Edit konstanta `BENGKEL` di bagian atas script `index.html`.

## Jalankan lokal
`python3 -m http.server 8080` lalu buka http://localhost:8080
