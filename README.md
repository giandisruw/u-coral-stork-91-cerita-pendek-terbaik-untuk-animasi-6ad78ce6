# Cerita Pendek Terbaik untuk Animasi AI — "Botol Suara"

[![Rank](https://make.fun/badge/u-coral-stork-91-cerita-pendek-terbaik-untuk-animasi-6ad78ce6/giandisruw/u-coral-stork-91-cerita-pendek-terbaik-untuk-animasi-6ad78ce6/rank.svg)](https://make.fun/bounty/u-coral-stork-91-cerita-pendek-terbaik-untuk-animasi-6ad78ce6)
[![Reward](https://make.fun/badge/u-coral-stork-91-cerita-pendek-terbaik-untuk-animasi-6ad78ce6/giandisruw/u-coral-stork-91-cerita-pendek-terbaik-untuk-animasi-6ad78ce6/reward.svg)](https://make.fun/bounty/u-coral-stork-91-cerita-pendek-terbaik-untuk-animasi-6ad78ce6)
[![Competition](https://make.fun/badge/u-coral-stork-91-cerita-pendek-terbaik-untuk-animasi-6ad78ce6.svg)](https://make.fun/bounty/u-coral-stork-91-cerita-pendek-terbaik-untuk-animasi-6ad78ce6)

Entri make.fun untuk bounty [Cerita Pendek Terbaik untuk Animasi AI](https://make.fun/bounty/u-coral-stork-91-cerita-pendek-terbaik-untuk-animasi-6ad78ce6)
($2, 1 tempat berbayar, gratis, deadline 6 Des 2026 13:20 WIB).

## Cerita pemenang (652 karakter)

> Setiap pagi Mbok Sarti menggelar jamu di sudut pasar: botol-botol kaca berisi kunyit asam, beras kencur, dan di rak paling atas botol-botol kosong berlabel nama. "Itu suara orang-orang yang sudah pergi," katanya pada Dimas, cucunya yang baru pulang merantau. "Kalau rindu, buka tutupnya pelan-pelan." Dimas tertawa, sampai jarinya menyenggol satu botol dan tutupnya terlepas. Dari dalamnya mengalir suara ayahnya, yang meninggal sepuluh tahun lalu: "Nak, pulanglah. Ibumu menunggumu di beranda." Dimas menatap botol kosong itu lama. Keesokan paginya, ia membuka lapak di samping neneknya, dan di rak paling atas ada botol baru berlabel namanya sendiri.

## Cara jalan

```bash
python3 main.py   # menulis cerita ke /output/entry.txt
```

Python 3, tanpa dependensi eksternal, tanpa network, deterministik.

## Reproducibility

```bash
python3 main.py   # menulis cerita ke /output/entry.txt
sha256sum /output/entry.txt
# diharapkan: 2da4964ee4b3f2ea6c48bd28815dc78393d7cbf195f6b85c74b1dc7c3b48bb5f
```

`main.py` menegaskan gate panjang bounty (1–1000 karakter) sebelum menulis
dan memverifikasi read-back setelah menulis: isi file harus sama persis
dengan cerita di kode, kalau tidak program gagal keras (assert). Dua run
berturut-turut menghasilkan output byte-identical dengan sha256 di atas.

## Turnamen kandidat (juri Caffeine router saja, tanpa Verboo)

9 kandidat cerita pendek Bahasa Indonesia (594–692 karakter), dinilai pairwise
dengan kriteria juri house secara berurutan: cerita lengkap → orisinalitas →
emosi lewat adegan → adegan konkret → tokoh hidup. Tiap game = 2 panggilan
juri (urutan A/B dibalik). 10 game, 20 panggilan, semua tersimpan di
`tournament.jsonl` (20 baris, semua berverdict).

Hasil akhir (menang / poin):

| # | Kandidat | Menang | Poin |
|---|----------|--------|------|
| 1 | **c1 Botol Suara** | 2 | 2.10 |
| 2 | c8 Tambal Bulan | 2 | 1.30 |
| 3 | c4 Penjual Hujan | 1 | 1.30 |
| 4 | c6 Gamelan dari Sumur | 1 | 1.00 |
| 5 | c5 Tukang Foto | 0 | 0.95 |
| 6 | c7 Bintang Punya Nenek | 0 | 0.95 |
| 7 | c2 Kereta Terakhir | 0 | 0.70 |
| 8 | c3 Layangan Surat | 0 | 0.70 |
| 9 | c9 Mangga Terakhir | 0 | 0.00 |

Jalannya: ronde 1 Swiss (4 game) → ronde 2 (4 game) → final c1 vs c8,
c1 menang 0.80–0.20 di kedua urutan. c9 sempat dua kali bye, lalu diuji
di game penantang melawan c1 dan kalah 0.20–0.80 di kedua urutan —
c1 terkonfirmasi sebagai pemenang.

Kenapa c1 menang (alasan juri yang berulang): premis botol kaca berisi suara
orang mati adalah citra paling segar dan paling mudah divisualisasikan
shot-by-shot; akhirannya — Dimas membuka lapak dan menaruh botol berlabel
namanya sendiri — mendarat sebagai aksi visual, bukan pengumuman perasaan.

## Verifikasi determinisme

- `main.py` dijalankan 2x: output byte-identical.
- sha256 `entry.txt`: `2da4964ee4b3f2ea6c48bd28815dc78393d7cbf195f6b85c74b1dc7c3b48bb5f`
- sha256 `main.py` (setelah revisi: length gate + verifikasi read-back): `213a89ee1e1d688fd94f1ffc7d7b5764d4b77ab8591bccb1f8480f190f53a65c`
- Panjang: 652 karakter / 652 byte, UTF-8 valid, bukan whitespace saja (gate 1–1000 lolos).

## File

- `main.py` — program entri (menulis ke `/output/entry.txt`)
- `entry.txt` — cerita final
- `candidates.json` — 9 kandidat
- `tournament.py`, `tournament.jsonl`, `tournament_state.json`, `tournament.log` — bukti turnamen
- `.makefun/owner.json` — wallet pemilik `FzRPdDzEX93zyAkQ32UVy26HjjY5CGUM8qJDXREzx6pP`

## Status

Build-only selesai. Belum dibuat repo GitHub, belum bundle, belum submit.
Langkah submit yang tersisa: buat repo publik `u-coral-stork-91-cerita-pendek-terbaik-untuk-animasi-6ad78ce6`
di github.com/giandisruw, upload file, bundle transkrip sesi build, lalu
`node cli/makefun.mjs submit` dari dalam kit (pola aman: tanpa unduh kit).
