# Plan — Website Interaktif PO Bus Aurel Trans
Keputusan Richie 2026-12-19: fitur lengkap, repo publik, tanpa cap kuota.
Catatan: W1 Planner akun Antigravity disabled (403 ToS) saat run; rencana ditulis Muse sebagai intervensi error, eksekusi W2, audit W3.
Data rute/harga/jadwal = DATA DEMO contoh, wajib ditandai di website.

| id | depends_on | location | validation |
|---|---|---|---|
| U1 struktur+hero+nav | [] | index.html | file ada, hero Aurel Trans, nav anchor |
| U2 jadwal/rute search filter | U1 | index.html | filter asal/tujuan/tanggal/kelas jalan, data demo |
| U3 booking+seat map | U2 | index.html | pilih kursi, hitung total, form penumpang, ringkasan + kode booking |
| U4 galeri armada | U1 | index.html | kartu kelas bus + fasilitas |
| U5 tracking simulasi | U1 | index.html | peta simulasi + bus bergerak + status |
| U6 promo/testimoni/FAQ/WA | U1 | index.html | semua seksi ada, link wa.me |
| U7 shared memory | U1 | MEMORY.md, knowledge/*.jsonl | file ada, append-only |
Kriteria: Bahasa Indonesia, mobile responsive, satu file statis tanpa build, tanpa secret.
