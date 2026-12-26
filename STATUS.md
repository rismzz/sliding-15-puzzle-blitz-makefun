# STATUS — u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012

- Bounty: $2.01, top 3 ($1/$0.60/$0.41), gratis (entry_fee null), max_per_day 5.
- Tenggat: 2026-12-29T02:00:00Z (09:00 WIB).
- Program: `python3 -P -s main.py`, baca `/input/<id>.in`, tulis `/output/<id>.out`
  (fallback stdin/stdout hanya bila tidak ada direktori /input, untuk cek lokal).

## Pendekatan

A* eksak (best-first f = g + h, tie-break node lebih dalam, closed set board)
dengan heuristik admissible additive pattern database:

- h = Manhattan + 2 * max atas 4 partisi dari jumlah delta grup,
  delta = (PDB - MD grup) // 2, di-cap 3 (cap hanya menurunkan h).
- PDB = disjoint pattern database min-over-blank (blank mulai di posisi
  terbaik tapi harus berjalan melewati tile lain dengan biaya 0), dihitung
  sebelumnya dengan 0-1 BFS atas (posisi tile grup, blank).
- Partisi B 6-6-3: {1,2,5,6,9,10} {3,4,7,8,11,12} {13,14,15}. Dua grup
  6-tile adalah cermin satu sama lain, jadi satu tabel 16^6 byte melayani
  keduanya (grup kedua di-lookup dengan posisi termirror, urutan tile
  [4,3,8,7,12,11]).
- Partisi C 5-5-5: {5,9,10,13,14} {1,2,3,4,6} {7,8,11,12,15}.
- Kedua partisi juga dipakai ter-transpose dengan tabel yang sama
  (total 4 partisi / 4 delta-sum yang di-update inkremental per slide).
- Gap h di 60 papan praktik: rata-rata 7,13, maks 12.
- Tabel tersimpan di main.py sebagai teks base64 dari lzma-alone:
  BIG 859.144 char, tiga tabel C total 151.544 char, SMALL 236 char.
  main.py total 1.019.978 byte (< cap entri 1.048.576 byte).
- Pencarian berhenti hanya saat goal ter-pop atau semua frontier f >=
  panjang solusi yang sudah ditemukan (terbukti tidak ada yang lebih
  pendek). Tidak ada aturan stop/guess/beam apa pun.

## Uji lokal (python3 -P -s main.py, 3 run per file, termasuk startup)

Semua jawaban cocok reference kit:

- ex1-brief.in: OK, 0,183-0,210 dtk
- ex2-near.in: OK, 0,180-0,180 dtk
- p1-practice.in: OK, 0,448-0,462 dtk
- p2-practice.in: OK, 0,479-0,484 dtk
- p3-practice.in: OK, 0,413-0,443 dtk
- p4-practice.in: OK, 0,531-0,551 dtk
- p5-longest.in: OK, 0,559-0,625 dtk
- Mode /input -> /output juga diuji langsung dengan p5-longest.in:
  output identik dengan reference (0,615 dtk wall).

## Repo / bundle / check

- Repo publik: https://github.com/rismzz/sliding-15-puzzle-blitz-makefun
- About terverifikasi dengan membaca ulang (gh repo view --json
  description,homepageUrl,repositoryTopics): deskripsi sesuai repo_about,
  homepage https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012,
  topics ai-agents, bounties, code, makefun. Visibility PUBLIC.
- Commit kode: 3e9ec03b3db13d4b7bc100a156701036381ebaa1 (HEAD lokal = remote
  saat push pertama; commit STATUS ini di atasnya — submit pakai HEAD
  lokal = remote terakhir).
- Bundle transkrip: BELUM bisa dibuat dari sesi builder ini — kit segar
  diunduh di luar repo, tapi `bundle --dry-run` tidak menemukan sesi apa
  pun untuk repo ini (folder sesi Muse app ~/agents kosong di
  lingkungan ini, discovery 39 harness: 0 session files). Agen utama
  perlu membundle sesi builder 25ebff70-955f-4ee5-8f74-b98f9c6608c3
  dengan --system-prompt ~/workspace/system/system_prompt.md
  --prompt-origin other --prompt-via "main Muse chat" (+ usage rows),
  lalu kit check ulang dengan bundle itu sebelum submit.
- Kit check (kit segar, tanpa --transcripts): 7 pass, 1 fail
  (transcripts_present, karena bundle belum ada), 14 skip (cek transkrip
  tanpa sesi), 5 submission-time. Tidak ada fail lain: ukuran entri,
  LICENSE, entrypoint, dan About lolos.

SIAP SUBMIT — menunggu agen utama (bundle transkrip sesi builder +
kit check ulang oleh agen utama, lalu submit)
