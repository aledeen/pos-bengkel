# POS Bengkel Maju Motor

Aplikasi kasir bengkel motor, berbentuk PWA (HTML + manifest + service worker, tanpa build step).

- Antrean motor, jasa dan sparepart, bayar (tunai, transfer, QRIS, bon), struk WhatsApp
- Stok sederhana, ringkasan owner, role Owner dan Kasir
- Data saat ini tersimpan di localStorage perangkat. Backend Supabase menyusul.

Jalankan lokal: `python3 -m http.server 8080` lalu buka http://localhost:8080 (service worker butuh https atau localhost).
