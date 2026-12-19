# MEMORY.md — PO Bus Aurel Trans

## Keputusan Project
- **Arsitektur**: Satu file statis mandiri (`index.html`) dengan HTML, CSS, dan JavaScript inline (tanpa build tool dan tanpa CDN wajib).
- **Bahasa & UI**: Bahasa Indonesia penuh, desain modern responsif (gradien navy-amber, kartu, animasi halus, toast interaktif).
- **Data Demo**: Menggunakan 13 jadwal contoh rute Jawa & Sumatera, kode promo contoh (`AURELHEMAT`, `SUMATERA35`, `SLEEPER40`), tracking simulasi SVG, dan nomor WhatsApp contoh (`6281234567890`), semuanya ditandai sebagai data demo/contoh.
- **Plan**: `plans/plan.md` dipertahankan tanpa perubahan sesuai instruksi.

## Status Unit
- **U1 (struktur+hero+nav)**: Selesai di `index.html`
- **U2 (jadwal/rute search filter)**: Selesai di `index.html`
- **U3 (booking+seat map)**: Selesai di `index.html`
- **U4 (galeri armada)**: Selesai di `index.html`
- **U5 (tracking simulasi)**: Selesai di `index.html`
- **U6 (promo/testimoni/FAQ/WA)**: Selesai di `index.html`
- **U7 (shared memory & docs)**: Selesai di `MEMORY.md`, `README.md`, `knowledge/*.jsonl`
- **Audit W3 Fixes (XSS & Promo)**: Selesai di `index.html`; bukti validasi tersimpan di `reports/validation.txt`
  - XSS ringkasan booking (`ticketResult`): input nama/HP penumpang dirender aman menggunakan `textContent` dan `replaceChildren` (tanpa `innerHTML` mentah), dilengkapi helper `escapeHtml`.
  - Validasi promo (`promoRules` + `validatePromo`): `AURELHEMAT` (Executive/Sleeper), `SUMATERA35` (Jakarta ↔ Palembang/Padang), `SLEEPER40` (Sleeper rute Jawa); syarat ditampilkan di kartu promo & `#promoFeedback`, serta ditolak saat submit jika tidak memenuhi.

## Cara Menjalankan
- Buka `index.html` langsung di browser, atau jalankan `python3 -m http.server` di `/workspace/projects/aurel-trans`.
