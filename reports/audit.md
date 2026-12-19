# Audit Report — PO Bus Aurel Trans (W3 Auditor)

**Verdict: FAIL**

- **Auditor**: W3 (fresh session)
- **Target**: `/workspace/projects/aurel-trans` terhadap `plans/plan.md` (U1–U7)
- **Tanggal Audit**: 2026-12-19T12:57Z
- **Produk yang diedit**: Tidak ada (`index.html` tidak disentuh).
- **Dasar Vonis**: Berdasarkan aturan W3 Auditor, satu item checklist gagal = **FAIL**. Implementasi statis `index.html` untuk U1–U6 pada dasarnya lengkap dan rapi, tetapi terdapat **4 kegagalan checklist** (tanpa repo Git/diff/bukti append-only, tidak ada bukti validasi runtime JS/browser, file `README.md` di luar kontrak `location` U7, dan tidak ada spend report before/after) serta **2 temuan Medium** di kode (`innerHTML` XSS lokal pada input penumpang dan logika promo tidak memvalidasi kelas/rute).

---

## Ringkasan Checklist (Auditor + Permintaan User)

| # | Item Checklist | Status | Bukti Utama (`file:baris` / output) |
|---|---|---|---|
| 1 | U1 struktur+hero+nav | **PASS** (statis) | `index.html:1-5`, `index.html:904-924`, `index.html:927-979`; 1705 baris (55.917 byte); 0 duplicate ID, 0 missing anchor |
| 2 | U2 jadwal/rute search filter | **PASS** (statis) | `index.html:993-1022`, `index.html:1374-1388` (13 jadwal `AT01`–`AT13`), `index.html:1439-1494` |
| 3 | U3 booking+seat map+total+kode | **PASS** (statis; **catatan Medium**) | `index.html:1030-1088`, `index.html:1505-1605`; temuan XSS (`index.html:1595-1602`) & promo (`index.html:1510`) |
| 4 | U4 galeri armada | **PASS** (statis) | `index.html:1093-1155` (Ekonomi, Executive, Sleeper + chip fasilitas) |
| 5 | U5 tracking simulasi | **PASS** (statis; **catatan Low**) | `index.html:1158-1204`, `index.html:1608-1658` (`setInterval` 2500 ms, 3 marker `#simBus1`–`#simBus3`) |
| 6 | U6 promo/testimoni/FAQ/WA | **PASS** (statis) | `index.html:1208-1365`, link WA `index.html:1323`, copy promo `index.html:1661-1671`, carousel `index.html:1673-1692`, FAQ `index.html:1694-1699` |
| 7 | U7 shared memory (`MEMORY.md`, `knowledge/*.jsonl`, append-only) | **FAIL** (append-only tak terbukti) | File ada & JSONL valid (`knowledge/*.jsonl`), tetapi `git status` exit 128 (`fatal: not a git repository`) |
| 8 | Validasi tiap unit benar-benar jalan & lulus (output ditunjukkan) | **FAIL** | Tidak ada output uji runtime dari W2; host audit tidak memiliki `node`, `python3`, `chromium`, `google-chrome`, atau `playwright` |
| 9 | Tidak ada perubahan di luar `location`/kontrak unit | **FAIL** | `README.md` dibuat di luar `location` U7 (`plans/plan.md:14` hanya `MEMORY.md, knowledge/*.jsonl`) |
| 10 | Tidak ada secret / data pribadi | **PASS** | Hasil grep secret nihil; URL eksternal hanya `wa.me/6281234567890` (`index.html:1323`) & `http://localhost:8080` (`README.md:19`) |
| 11 | Data demo ditandai | **PASS** | `index.html:900-902`, `930`, `945`, `989`, `1099`, `1165`, `1221/1232/1243`, `1263`, `1317`, `1328`, `1354-1362` |
| 12 | `MEMORY.md`/knowledge cocok dengan hasil terverifikasi | **PASS** (catatan) | Klaim arsitektur, 13 jadwal, 3 promo, `try/catch` clipboard, `aria-live polite`, toast 3,4 dtk (`index.html:1410`) cocok; status "Selesai" belum punya bukti runtime |
| 13 | Responsive (mobile) | **PASS** (statis CSS) | Viewport meta `index.html:5`, `overflow-x: hidden` `index.html:40`, `clamp()` `index.html:173,344`, `@media (max-width: 960px)` `index.html:855`, `@media (max-width: 720px)` `index.html:871` |
| 14 | Spend report cocok dengan usage before/after | **FAIL** | Tidak ada spend report / baseline usage before di repo; `agy usage` saat audit: `95%` weekly limit remaining (reset `2026-12-26 12:54 UTC`) |

---

## Bukti Verifikasi Langsung (Observed Facts)

1. **Pemeriksaan Git**:
   - Command: `git status && git remote -v && git log --oneline --decorate -n 20`
   - Output: `fatal: not a git repository (or any parent up to mount point /)` (exit 128).
2. **Pemindaian Secret & URL Eksternal**:
   - Command: `grep -rnE "(https?://|src=|@import|url\(|api[_-]?key|secret|token|password|passwd|BEGIN [A-Z ]*PRIVATE KEY|AIza|sk-|ghp_|xoxb-|AKIA|@.*\.com)" .`
   - Output hanya 3 baris:
     - `./README.md:19`: `http://localhost:8080`
     - `./index.html:1323`: `https://wa.me/6281234567890?text=Halo%20Aurel%20Trans%2C%20saya%20ingin%20bertanya%20jadwal%20bus%20(contoh).`
     - `./plans/plan.md:15`: kata `secret` pada kriteria plan.
   - Kesimpulan: 0 secret, 0 CDN eksternal, 0 data pribadi asli.
3. **Validasi Struktur HTML, Anchor, ID, dan JS (`perl -MJSON::PP` + lexer delimiter)**:
   - `index.html`: 1705 baris (`wc -l`), 55.917 byte.
   - Duplicate IDs: `NONE`.
   - Anchors: `armada, beranda, faq, jadwal, promo, testimoni, tracking` — Missing anchor targets: `NONE`.
   - JS `getElementById`: 31 referensi — Missing targets: `NONE`.
   - Tag balance OK untuk `html`, `head`, `body`, `header`, `main`, `footer`, `nav`, `script`, `style`, `svg`, `form`, `section`, `div` (142), `article` (3), `button` (16), `ul` (2), `li` (11).
   - JS delimiter balance (`{}`, `()`, `[]`, string, template literal, komentar): `Unclosed delimiters: 0`, `Errors: 0`.
   - Jumlah jadwal `AT01`–`AT13`: `13` (`index.html:1375-1387`).
4. **Validasi `knowledge/*.jsonl`**:
   - `knowledge/decisions.jsonl`: 2 baris valid JSON, keys `[evidence,text,ts,worker]`.
   - `knowledge/facts.jsonl`: 2 baris valid JSON, keys `[evidence,text,ts,worker]`.
   - `knowledge/gotchas.jsonl`: 1 baris valid JSON, keys `[evidence,text,ts,worker]`.
   - `knowledge/patterns.jsonl`: 2 baris valid JSON, keys `[evidence,text,ts,worker]`.
5. **Ketersediaan Tool Runtime di Host Audit**:
   - `python3`, `node`, `bun`, `deno`, `chromium`, `google-chrome`, `playwright` tidak tersedia di `PATH` (`/usr/bin` hanya memiliki `perl`, `awk`, `sed`, `curl`, `git`).
6. **Quota Check (`agy usage`)**:
   - `Gemini Models  Weekly Limit Remaining  95%  2026-12-26 12:54 UTC`.

---

## Temuan (Diurutkan Berdasarkan Severity)

### High
1. **Tidak ada repositori Git / riwayat base diff tidak tersedia**
   - Bukti: `git status` exit 128 (`fatal: not a git repository`).
   - Dampak: Auditor tidak dapat memeriksa diff terhadap base, memverifikasi `plans/plan.md` tidak diubah secara historis, memverifikasi `knowledge/*.jsonl` benar-benar `append-only` (`plans/plan.md:14`), maupun melakukan `pull`/`push` sesuai aturan shared rules.
   - Tindak lanjut W2/ops: Inisialisasi repo Git (dan hubungkan remote jika diputuskan Richie) agar commit, diff, dan audit `append-only` dapat diverifikasi.

2. **Bukti validasi runtime browser/JS tidak ada**
   - Bukti: `reports/` kosong saat audit dimulai; tidak ada log uji runtime dari W2; host audit tidak memiliki `node`, `python3`, `chromium`, atau `playwright`.
   - Dampak: Checklist "Each unit's validation actually ran and passed (output shown)" tidak terpenuhi untuk perilaku dinamis U2 (filter), U3 (seat map, hitung total, kode booking), U5 (pergerakan SVG), U6 (copy promo, carousel, accordion), dan layout mobile aktual.
   - Tindak lanjut W2: Sertakan bukti uji runtime (mis. output script headless browser / Node DOM check atau screenshot multi-viewport) untuk U1–U6.

3. **Spend report before/after tidak tersedia**
   - Bukti: Tidak ada file catatan usage sebelum/sesudah run W2 di repo; `agy usage` hanya menunjukkan sisa saat ini `95%` (catatan: `plans/plan.md:2` menyebut `tanpa cap kuota`, namun baseline usage sebelum eksekusi tetap tidak tercatat).
   - Tindak lanjut: Catat output `agy usage` sebelum dan sesudah run pada laporan eksekusi/audit berikutnya.

### Medium
4. **Potensi XSS lokal melalui `innerHTML` pada ringkasan booking**
   - Bukti: `index.html:1583-1584` mengambil `name` dan `phone` dari input user, lalu `index.html:1595-1602` menyisipkannya mentah ke `ticketResult.innerHTML`:
     `<div><strong>Penumpang:</strong> ${name} (${phone})</div>`
   - Counterexample: Memasukkan `<img src=x onerror=alert(1)>` pada kolom nama akan dirender sebagai HTML aktif.
   - Saran perbaikan (W2): Gunakan `textContent` atau fungsi escape HTML untuk nilai input pengguna.

5. **Logika kode promo tidak sesuai syarat yang tertulis di UI**
   - Bukti: Deskripsi kartu promo menyatakan pembatasan kelas/rute (`AURELHEMAT`: Executive & Sleeper di `index.html:1221`; `SUMATERA35`: Jakarta – Palembang / Padang di `index.html:1232`; `SLEEPER40`: khusus kelas Sleeper rute Jawa di `index.html:1243`), namun `updateSummary()` di `index.html:1510` hanya mengecek keberadaan kode di `promoDiscounts` (`index.html:1390-1394`) tanpa mengecek `activeSchedule.cls` atau rute.
   - Counterexample: Memilih `AT01` (Jakarta → Bandung, kelas `Ekonomi`, harga `Rp 110.000`, `index.html:1375`) dengan kode `SLEEPER40` tetap memotong `Rp 40.000`.
   - Saran perbaikan (W2): Terapkan validasi kelas/rute sesuai teks kartu, atau sesuaikan teks kartu agar mencerminkan aturan demo yang sebenarnya.

6. **File di luar kontrak `location` unit U7 (`README.md`)**
   - Bukti: `plans/plan.md:14` menetapkan `U7 shared memory` dengan `location: MEMORY.md, knowledge/*.jsonl`. `README.md` ada di root proyek dan tidak tercantum di unit mana pun pada `plans/plan.md`.
   - Catatan: Isi `README.md` akurat dan berguna (tanpa secret), tetapi secara ketat melanggar checklist "No changes outside the unit `location`/contract". Perlu dikonfirmasi/dimasukkan ke kontrak plan jika memang diinginkan.

### Low
7. **Ketidaksesuaian geometri & pergerakan simulasi tracking SVG**
   - Bukti: Kurva dashed `<path d="M 55 80 Q 170 95 250 145 T 430 175 T 585 205">` (`index.html:1175`) tidak tepat melewati lingkaran `Palembang` `(175, 110)` (`index.html:1178`) dan `Jakarta` `(290, 155)` (`index.html:1180`), sedangkan `waypoints` JS (`index.html:1608-1614`) memakai interpolasi linear antar koordinat lingkaran.
   - Selain itu, `trackedBuses` (`index.html:1616-1620`) semuanya looping (`% 1`, `index.html:1634`) di seluruh koridor Medan→Surabaya terlepas dari label `route`/`status` statisnya (contoh: `AT-101 Executive` berlabel `Jakarta → Semarang • Tol Cipali KM 142` kembali ke titik Medan setelah melewati Surabaya).

8. **Detail UX kecil**
   - Semua 13 jadwal memakai `date: today` (`index.html:1371,1375-1387`), sehingga filter tanggal selain hari ini selalu menampilkan 0 jadwal.
   - Kode booking acak `Math.random().toString(36).substring(2, 8).toUpperCase()` (`index.html:1585`) kadang bisa lebih pendek dari 6 karakter bila representasi base-36 pendek.
   - Indikator `+` pada tombol FAQ (`index.html:1293,1297,1301,1305`) tidak berubah menjadi `−` saat item terbuka.
   - `MEMORY.md:19` dan `README.md:17` menyarankan `python3 -m http.server`, sedangkan `python3` tidak tersedia di host audit ini.

---

## Catatan Tindak Lanjut (Putaran 1 → W2)
1. Inisialisasi/hubungkan repositori Git (menunggu arahan Richie jika perlu remote) dan commit baseline agar `diff` & `append-only` bisa diaudit.
2. Perbaiki XSS `ticketResult.innerHTML` (`index.html:1595-1602`) dan selaraskan validasi promo (`index.html:1510`) dengan teks kartu (`index.html:1221-1243`).
3. Jalankan uji runtime browser/JS untuk U1–U6 dan sertakan output bukti + usage before/after.
4. Putuskan apakah `README.md` ditambahkan ke kontrak plan atau tetap dicatat sebagai pengecualian.
5. (Opsional, Low) Rapikan jalur SVG/pergerakan bus sesuai rute, indikator FAQ `+/−`, dan padding panjang kode booking.
