# Bot Trading pacific-grace (sesi 07–08/11/2026)

## Tujuan
- Bot spot Binance langsung (Railway)
- Kurangi rugi besar per deal
- Keputusan berbasis backtest, bukan tebakan

## Strategi & indikator
### LIVE
- TrenKonfirmasi-4h (v2 sejak 10/11)
  - Tembus Keltner 4h, RSI 4h < 65, RVol < 3, Supertrend 1D koin & BTC naik, tolak Ekstrem
  - $8 per deal, tanpa add fund, tanpa AI; trailing 6x, tahan maks 20 candle 4h
  - Versi lama (s/d 09/11): 203 deal, 155W/48L, +130%; uji 1 menit -0,14%/deal
- KeltnerBreak-12h
  - Tembus Keltner (EMA20 + 2×ATR10), intrabar 5–75%
  - Gerbang BTC 1D hijau + volume 3D
  - #85 (62W/23L, -11,6%)
- brkX2-4h
### Paper-test
- RVolTrend-1d (target 15)
- Decouple-4h, Jeda-konfirmasi
### Fitur baru
- Add Fund bersyarat (MACD 4h + Stoch, 30m×5)
- Heartbeat 3 blok + #n (W/L, %)
- Rem Binance: 429-brake, weight-guard, cache

## Sumber data
- Binance data-api.binance.vision (1m, 1h, 4h, 1D, 3D)
- Cache 1h 244 coin, 2022–11/2026
- trades_forwardtest.csv (Drive)
- Log Railway

## Hasil utama
### R2/R3 (kasus SUPER)
- Backtest 5 thn, 58.118 deal
- R3 tolak entry: untung -$208 → ditolak
- R2 CLOSE: -$482, CANCEL tidak lebih baik → ditolak
- Jadi: uji bayangan AI
### KeltnerBreak-12h, 14 calon aturan
- Bagus di 45 deal asli (contoh +10,4%)
- Semua gagal backtest 5 thn → tidak dipasang
### Rumus lama vs Keltner (simulasi, exit sama)
- 5 thn: Keltner +1,29%/deal vs lama +1,00%
- Keltner unggul di 4/5 tahun, TRAIN & TEST
- Era live: BTC +30,4% (lama) vs -10,2% (Keltner)
- Keputusan: tidak kembali ke rumus lama
### Audit 45 deal Keltner
- Asli -51,7% | simulasi 1 menit -16,7%
- Simulasi 1 jam terlalu optimis (+95%)
- DUSK 17/10: Edit Deal reset trailing → -12,4% (bisa +2,9%)
- BAT 16/10: dijual di luar bot → -10,6% (bisa +3,0%)
- Untung kecil (~+3%) vs rugi besar (-10 s/d -12%)

### Add fund saat saldo kurang (uji 08/11)
- Pakai sisa USDT: untung naik di semua tahun (kecuali 1/4 modal di 2025)
- Makin besar tambahan, makin baik: +0,14% / +0,30% / +0,41% per $
- Coin orphan setelah hard stop: 30 hari median -8,1%, 47% turun >10%
- Jual orphan utk add fund: layak
- Catatan: modal baru utk deal baru +1,86% per $ (lebih besar)

### Uji ulang 1 menit KeltnerBreak-12h (4.079 deal, 2022-2026)
- Candle 1 jam: +1,16%/deal → candle 1 menit: +0,01%/deal (impas)
- Untung rata2 +2,56% vs rugi -5,81% → butuh menang 69,5%, nyatanya 69,6%
- TRAIN +0,008 / TEST +0,009; per tahun -0,24 s/d +0,14
- 14 calon aturan: tetap tidak ada yg konsisten
- Akar masalah: exit (trailing makin rapat) memotong untung
### Tahap 1: pantau sesaat setelah open (KB12h, 1 menit)
- Terbaik: 5-10 menit, cek tiap 1-5 menit, keluar bila turun ≥2%
- Efek kecil +0,05%/deal, positif TRAIN & TEST, 4/5 tahun
- Turun 1% → merugikan (terlalu sensitif)
- Setelah add fund: diuji bersama TrenKonfirmasi-4h
- Keputusan: (c) tunggu TrenKonfirmasi-4h; diuji ulang dgn exit baru
### Riset exit KeltnerBreak-12h (1 menit, 4.079 deal, 08/11)
- Bentuk trailing hampir tidak berpengaruh
- Kuncinya: trailing mulai aktif (arm) lebih tinggi
- Arm 4x (Volatil 2,75% → 11%): +0,01% → +0,36%/deal
  - Lebih baik di SEMUA 5 tahun, TRAIN +0,50 / TEST +0,17
  - Menang 70% → 41%; untung rata2 +2,6% → +8,3%
  - Tanpa 1% deal terbaik tetap +0,20%
- Arm 5–8x: angka lebih tinggi tapi 2022 lebih jelek
- Kunci impas setelah sentuh arm lama: merusak hasil → ditolak
- Tanpa trailing sama sekali: lebih jelek
- Status: usulan, belum di-patch (menyangkut uang)
### Cara lain perbesar PnL KB12h (di atas arm 4x, 1 menit)
- Tier Aktif (ATR 2-4%) bintangnya: +0,92%/deal
- Tier Ekstrem (ATR ≥7%) rugi di hampir semua setelan → skip: +0,36 → +0,51
  - Catatan: gerbang ATR dulu ditolak (sim 1 jam, exit lama); data 1 menit beda
- + pantau 10 menit (cek 5 mnt, turun ≥2% keluar): → +0,54, TRAIN +0,59 / TEST +0,47
- Arm beda per tier: 2022 jadi jelek (-0,94) → tidak dipakai
- 14 aturan entry dgn exit baru: hanya "Ekstrem + Supertrend 1D turun" konsisten
- Ide a-d di atas patch live (+0,47 per $):
  - a hold 120 jam: +0,49 | b BTC-dump -4%: +0,60 (naik terutama TRAIN) | c add fund saat untung: DITOLAK (per $ turun)
  - d modal 2x tier Aktif: +0,56, TRAIN = TEST, 5/5 tahun positif (paling kokoh)
  - Gabungan b+a+d: +0,78 per $, TRAIN +0,84 / TEST +0,68; 2022 -0,06, 2025 0,00
  - Status: usulan, tunggu Mas Budi
  - Koreksi: modal 2x Aktif naik hampir hanya di TEST (TRAIN +0,58→+0,56); per tahun 4/5 lebih baik
  - A+ (Aktif 3x $24 + tahan 120 jam): +0,69 per $, 5/5 tahun, TRAIN +0,59 / TEST +0,83
  - Kecilkan modal Ekstrem tidak bisa: $8×½ = $4 < minimal Binance $6
- Pilihan Mas Budi (arm 4x + tolak Ekstrem&ST1D turun + pantau 10m): +0,47%/deal, TRAIN +0,58 / TEST +0,32, 4/5 thn, total +1.841 (> skip semua Ekstrem +1.751)

### Uji ulang 1 menit TrenKonfirmasi-4h (6.000 deal, 09/11)
- Sim 4 jam +1,28 per $ → sim 1 menit -0,15 per $ (menang 67%, 2/5 tahun positif)
- Live: semua +0,38 per $; sejak smallstart 25/10 -0,41; November -1,09
- 120 varian: tidak ada yg konsisten TRAIN & TEST (arm 4x terbaik ~0, TEST tetap negatif)
- Hard stop lebih ketat: lebih jelek; pantau 10 menit (open/add fund): tidak berpengaruh; tolak Ekstrem: efek kecil
- Add fund: total rugi $ -111 → -67 kalau dimatikan (per $ sama); live: rugi besar = deal yg di-add (SUPER, ONE, MARSCOIN, ZAMA)
- Add fund reclaim TC4h DIMATIKAN (70f5b57, 09/11)
- Riset (c): 28 saringan entry (termasuk gerbang BTC live): tidak ada yg positif; gerbang BTC malah -0,19
- Exit (target untung, potong cepat, timeout pendek, arm tinggi): terbaik +0,03 tapi TEST negatif
- Add fund saat untung (pyramid): tidak membantu, rugi $ bertambah
- Kesimpulan: sinyal entry TC4h tidak punya keunggulan di simulasi realistis

### Riset strategi pengganti TC4h (09/11)
- Saringan 14 calon (exit model KB12h baru, sim 1 jam; kontrol Keltner 12h +0,36 = sama dgn uji 1 menit)
- Juara: Keltner 1D. Tanpa Ekstrem + BTC Supertrend 1D naik: arm 4x/10 hari +1,30, arm 6x/10 hari +1,90 (5/5 thn)
- Calon 4h/8h: sekitar 0 atau rugi
- Konfirmasi 1 menit 1.694 deal: arm4/10 hari 1 jam +1,30 → 1 menit +1,20 (hampir sama)
- Terbaik & paling rata: arm 6x / tahan 5 hari: +1,36%/deal, TRAIN +1,50 / TEST +1,21, 5/5 tahun (≥ +0,77)
- Pantau 10 menit: tidak membantu
- Status: usulan strategi baru "KeltnerBreak-1D", tunggu izin Mas Budi

## Riwayat Patch

- 02/01/2027 `tg-btcdrop-exit`: TG-CalmOverbought-4h menjual deal yang sedang rugi bila BTC turun 3,5% atau lebih dalam 12 jam (candle 1 jam tertutup, dihitung dari jam open, trailing belum aktif, kotak Hold tetap menahan). Uji 339 deal: 11 kena (7 lebih ringan, 4 lebih berat), total untung turun dari 1424,8 ke 1392,3, total rugi turun dari 859,7 ke 834,4, net turun dari 565,1 ke 557,9. Lencana FIXED di DASH dan ZEC 31/12. Matikan: variabel TG_BTCDROP_EXIT=0. Rollback: tag PRE-tg-btcdrop-exit. Commit: a848dfd

- 02/01/2027 `strategies-fixed-label`: label FIXED pada nama TrenKonfirmasi-4h (tutup) di tab Strategies (dropdown, tombol, judul). Hanya tampilan. Commit: ca86246

- 02/01/2027 `tc4h-btcdown-block`: TrenKonfirmasi-4h Live tidak open saat Supertrend 1D BTC turun, kecuali BTC naik 1,5% atau lebih dalam 3 candle harian tertutup (modal penuh). Menggantikan probe. Uji 725 deal: net 189,7 (sebelumnya 28,7), total rugi turun 19%, total untung turun 5%. Lencana FIXED di MON. Rollback: tag PRE-tc4h-btcdown-block. Commit: ef6b75a

- 02/01/2027 `tc4h-probe-6usd`: probe TrenKonfirmasi-4h saat Supertrend 1D BTC turun dari 6,60 USD menjadi 6 USD (minimal Binance 5 USDT; 6 masih bisa dijual di hard stop 10,8%). Commit: 8186afe

- **revert-robot-dashboard (01/01/2027)**: show-all-deals (3723315), show-all-perf (fed2eef) dan rincian-page (fedebb9) DIBATALKAN atas perintah Mas Budi. Permintaannya untuk Robot Trading App, bukan pacific-grace. Kode kembali sama dengan sebelum 3723315.
- **rincian-page (01/01/2027, dashboard):** halaman baru /rincian (tombol RINCIAN) atas permintaan Mas Budi: coin menang serta kalah per kartu, semua deal dengan indikator saat open dan close (dihitung ulang di browser dari candle 4 jam Binance), syarat tiap kartu strategi dan arti indikator. Bagian dapat dibuka serta ditutup. File rincian.html; di balik login dashboard. Tidak menyentuh trading. Rollback tag PRE-rincian-page. Commit: fedebb9

- **show-all-perf (01/01/2027, kartu Performance):** lanjutan show-all-deals, Mas Budi setuju: hitungan menang/kalah di Performance dihitung dari semua deal yang tersimpan, tanpa tanggal mulai hitung (reset latihan, REAL_COUNT_SINCE_WIB, fase lama KeltnerBreak-12h). Hanya tampilan; counter fase, heartbeat dan aturan trading tidak berubah. Rollback tag PRE-show-all-perf. Commit: fed2eef

- **show-all-deals (01/01/2027, dashboard):** atas perintah Mas Budi ("jangan ada yang disembunyikan, pada semua kartu"; Gerry sedang review) kartu History, ringkasan dan Performance sekarang menampilkan SEMUA deal: hard stop, manual reconcile, baris bertanda patch, strategi yang di-pause, fase lama KeltnerBreak-12h dan Hunting-4h serta deal latihan sebelum reset. Hanya tampilan; aturan trading dan counter fase tidak berubah. Saklar SHOW_ALL_DEALS. Rollback tag PRE-show-all-deals. Commit: 3723315

- **tc4h-close-labels (01/01/2027):** sisa label lama di menu Tahap 2, Tools, Proof, dan pilihan aturan diganti 'TrenKonfirmasi-4h (tutup)'. Ambang BB%b yang dicatat tab Proof dan pemeriksaan closecheck kini mengikuti batas live (0,95 mode candle tutup, sebelumnya tercatat 0,90). Rollback tag PRE-tc4h-close-labels. Commit: b123b63

- **tc4h-close-live (01/01/2027, TrenKonfirmasi-4h):** pertukaran cara masuk atas permintaan Mas Budi. LIVE sekarang memindai SESUDAH candle 4 jam tutup (menit ke-2 dan seterusnya, sekali per candle) dan membaca candle yang sudah tutup dengan batas BB%b 0,95 (uji 141 koin 2022-2026: untung hilang 5,1% dibanding intrabar, rugi turun 8,7%, net minus 11,6 menjadi 525,6, PF 1,00 menjadi 1,04, belum terbukti statistik P 0,15, TEST tetap negatif). Cara INTRABAR lama (batas BB%b 0,90, scan tiap 10 menit, tanpa AI) berjalan sebagai PT dengan key tc4h_intr (maks 10 posisi, aturan keluar sama dengan Live TrenKonfirmasi-4h lewat PT_EXIT_KEY). Semua label menu (Strategies, Monitor, History, Analisis, Control, Proof, Kandidat Terdekat, blocker scan, heartbeat) dan Telegram tampil sebagai 'TrenKonfirmasi-4h (tutup)' dan 'TrenKonfirmasi-4h (intrabar)'; identitas internal (nama kunci data) TIDAK diubah supaya riwayat tetap utuh. Env TC4H_CLOSE_MODE=0 mengembalikan cara intrabar lama sebagai Live dan mematikan PT-nya; TC4H_BBP_MAX_CLOSE mengatur batas BB%b candle tutup. Rollback tag PRE-tc4h-close-live. Commit: 43ce2db

- **wk-ltf-1h-red (01/01/2027, Wyckoff-Spring-4h):** sebelum open, bot membaca candle 1 jam yang tutup tepat saat candle 4 jam sinyal tutup. Bila candle itu MERAH dengan badan 0,3 persen atau lebih (buka dikurangi tutup dibagi buka) maka koin ditolak dengan log '[T_WK] ... DITOLAK candle 1 jam terakhir merah'. Candle merah kecil atau hijau tetap boleh. Backtest 484 deal 2022-2026: net 1,3 menjadi 270,6, PF 1,00 menjadi 1,42, untung hilang 19,3 persen, rugi turun 43 persen, TRAIN dan TEST sama-sama naik. Data 1 jam gagal dibaca = tidak memblokir. Env WK_LTF_RED_BLOCK_PCT (0 = mati). Rollback tag PRE-wk-ltf-1h-red. Commit: 4cba2fd


### 31/12/2026 loss-debt-reset
Utang rugi (loss_debt.json, sebelumnya 13,86 USD) direset ke 0 satu kali atas permintaan Mas Budi ("direset saja, tidak ada hutang rugi"). Akibatnya untung deal yang tertutup kembali dikirim penuh ke akun Master sampai ada rugi baru yang menambah utang. Untung yang sudah ditahan di Sub tidak diambil kembali. Rugi baru tetap dibulatkan ke atas dan dicatat seperti biasa. Rollback: tag PRE-loss-debt-reset (atau isi ulang utang lewat berkas data). Commit: 4c4273e


### 31/12/2026 bankroll-150-optionC
Saldo bot diperkecil dari sekitar USDT 400 menjadi sekitar USDT 150 (Rp 2,5 juta) atas permintaan Mas Budi, pilihan C (condong ke strategi yang terbaik di backtest). Migrasi sekali jalan: PanicBounce-4h base 30 jadi 20 (slot 3), TG-Calm base 40 jadi 25 dan slot 5 jadi 2, Wyckoff-Spring base 30 jadi 10 dan slot 4 jadi 2, TrenKonfirmasi-4h base 20 jadi 10 dan slot 4 jadi 1. Total terburuk bila semua slot penuh: USDT 140. Deal yang sedang berjalan tidak diubah (ZEC TG-Calm 40 tetap). Perubahan dashboard sesudahnya dipertahankan. Rollback: tag PRE-bankroll-150-optionC atau ubah angka di panel Control. Commit: 08be05d


### 31/12/2026 proof-result-wording
Kartu hasil simulasi PROOF dan kartu Tren 4 jam ke AI memakai kata untung atau rugi (bukan turun) untuk hasil deal. Hanya tampilan. Rollback: tag PRE-proof-result-wording. Commit: 1471853


### 30/12/2026 numgate-sideways
Status sideways (ADX 14 Wilder di bawah 25, nilai cocok dengan hitungan uji) ditambahkan ke informasi tren 4 jam untuk AI TrenKonfirmasi-4h (tahap 1 dan 2). Atas permintaan Mas Budi AI diberi PENEGASAN bahwa pemilik tidak mengizinkan open long pada koin yang masih sideways kecuali jelas sudah keluar dari sideways. Bukan gerbang keras: AI memutuskan, keputusannya dicatat di PROOF panel 5 (kartu Sideways dan keputusan AI, kolom Sideways). Uji historis (30/12) belum membuktikan aturan ini menguntungkan (ADX di bawah 25: net minus 40,2 menjadi minus 7,4, belum terbukti). Saklar: NUMGATE_SIDEWAYS_STRICT=0 (info saja tanpa penegasan), NUMGATE_SIDEWAYS_ADX (ambang), NUMGATE_AI_INFO=0 (matikan semua). Rollback: tag PRE-numgate-sideways. Commit: f8709f6


### 30/12/2026 proof-sim-result
Kolom "Hasil simulasi" di tabel koin diblokir (PROOF) kini terisi otomatis: bot menghitung hasil deal penuh seandainya deal dibuka di harga kejadian dengan aturan keluar live (hard stop tier ATR kali 1,5 batas 10,8 persen, QuickBear 1 persen, batas 60 jam, biaya 0,2 persen) dari kline 1 menit publik, tiap kejadian berumur 1 jam atau lebih, 2 kejadian per siklus 5 menit, disimpan di event.sim. Kartu "Hasil simulasi deal penuh" dan kartu Vonis hari ke-3 menampilkan ringkasannya. Dicocokkan dengan 15 hasil agen 28/12: 15 dari 15 sama. Hanya tampilan dan catatan, tanpa order. Rollback: tag PRE-proof-sim-result. Commit: c261392


### 30/12/2026 proof-chart-btn-after-coin
Kolom Grafik (tombol Open Chart dan Chart Deal) di semua tabel tab PROOF (blokir, lolos, percobaan performa, B6, FlushRebound, Tren 4 jam ke AI) dipindah tepat sesudah kolom Koin. Hanya tampilan. Rollback: tag PRE-proof-chart-btn-after-coin. Commit: dbda51d


### 30/12/2026 numgate-ai-info
Keadaan tren 4 jam (harga di atas EMA20 dan EMA50, Supertrend naik, jatuh 60 hari, dasar naik; varian V5 dan V3 dari uji 30/12) diberikan ke AI sebagai INFORMASI saja pada TrenKonfirmasi-4h (tahap 1 dan tahap 2), tanpa gerbang keras. Tiap deal baru dicatat sampai 15 deal dan tiap keputusan AI (OPEN atau SKIP) dicatat; tampil di PROOF panel 5 "Tren 4 jam ke AI". Saklar: Railway NUMGATE_AI_INFO=0, jumlah deal NUMGATE_EXP_TARGET. Berkas data: numgate_experiment.json. Wyckoff sengaja tidak dipakai. Rollback: tag PRE-numgate-ai-info. Commit: 1d7029f


### 30/12/2026 proof-chart-buttons-all
Panel 2, 3 dan 4 di tab PROOF (percobaan performa, B6 bayangan, FlushRebound-4h bayangan) kini punya kolom Grafik dengan tombol Open Chart dan Chart Deal seperti panel 1. Chart Deal memakai /api/deal_chart (candle 4h). Baris B6 membawa harga masuk (entry). Hanya tampilan, tanpa order. Rollback: tag PRE-proof-chart-buttons-all. Commit: a1dc399


### 30/12/2026 flush-shadow (pengamatan bayangan strategi baru FlushRebound-4h, TANPA order)
- Strategi calon baru FlushRebound-4h (bukan Front Liners, masuk dan keluar satu paket) diamati sebagai bayangan: candle 4 jam tutup dengan Stoch %K(14 mentah) di bawah 20, 35 < RSI14 < 55, RVOL di atas 1,5, badan turun 4% atau lebih; beli bayangan di harga buka menit ke-3; keluar bayangan target 10%, hard stop live TrenKonfirmasi-4h (tier ATR x 1,5, batas 10,8%), atau 24 jam; biaya 0,2%. Dicatat juga hasil bila beli di ask saat cek dan dengan slippage 0,1% per sisi.
- Batas: 20 deal atau 14 hari, paling banyak 5 sinyal per candle; sesudah semua selesai, laporan lengkap Telegram dan email sekali. Tab PROOF panel 4 menampilkan tabelnya. Saklar FLUSH_SHADOW=0. Berkas: flush_shadow.json di DATA_DIR. Dipanggil dari check_auto_sell_crossing (flush_shadow_tick).
- Uji: sinyal cocok dengan grafik PUMP (28/12 15:00: Stoch 10,37, RSI 48,9; 25/11 dan 18/10 tidak lolos), simulasi siklus penuh (target, hard stop, batas, laporan sekali, simpanan terbaca ulang), urutan modul 0, parse Jinja, node renderer panel.
- PRE tag: PRE-flush-shadow. AFTER snapshot: AFTER_flush-shadow_20261230. Commit: b3361b3

### 29/12/2026 autosell-delete-after-sale (BUG fix, Mas Budi)
- Sesudah Auto Sell Asset menjual dan tidak ada sisa yang bisa dijual (sisa dikonversi ke BNB, atau di bawah minimum qty/notional Binance = dust), barisnya DIHAPUS OTOMATIS dari daftar (remove_auto_sell_asset). Bila masih ada sisa yang bisa dijual (jual sebagian dari saldo besar), baris tetap aktif. Menggantikan catatan 08/09/2026 "entry tidak dihapus lagi". Telegram menyebut baris dihapus. Saklar AUTOSELL_DELETE_AFTER_SALE=0 = perilaku lama. Teks penjelasan panel diperbarui.
- Penyebab laporan: PUMP terjual 29/12 03:49 WIB tetapi barisnya tetap tampil lalu menonaktifkan diri sesudah 5x gagal jual dust.
- PRE tag: PRE-autosell-delete-after-sale. AFTER snapshot: AFTER_autosell-delete-after-sale_20261229. Commit: 5ad8d95

### 29/12/2026 autosell-intro-text (display text only)
- Teks penjelasan di atas panel Auto Sell Asset diperbaiki: baris TIDAK dihapus otomatis sesudah menjual dan tetap aktif untuk saldo koin yang sama berikutnya (hapus lewat tombol Hapus); baris menonaktifkan diri hanya bila sisa pecahan gagal dijual 5x di bawah minimum Binance. Sebelumnya teks menyebut asset "dijual dan nonaktif" (tidak sesuai kode).
- Tidak ada perubahan logika. PRE tag: PRE-autosell-intro-text. AFTER snapshot: AFTER_autosell-intro-text_20261229. Commit: 343991b

- **proof-verdict-bbp (28/12/2026)** — kartu Vonis hari ke-3 gerbang BB%b di tab PROOF diisi teks hasil simulasi deal penuh 15 kejadian (diblokir rata-rata minus 4,87% per deal, lolos minus 0,74%, peluang kebetulan 7,6%, arah mendukung gerbang tetapi belum bukti). Hanya teks tampilan. Rollback: git revert commit ini.

- **proof-b6-panel (28/12/2026, commit 2517a72)** — Mas Budi: "pengamatan bayangan itu bisa gak dimasukkan ke menu proof". Tab PROOF kini punya panel 3 "Pengamatan B6 bayangan": latar belakang, yang diamati (B6, C7, D7, D3), batas 10 deal Aktif dan 3 pemotongan (maks 20), cara membaca, kartu kemajuan dan jumlah hasil per varian, serta tabel per deal (dibuka, koin, tingkat, BTC turun saat masuk, pemotongan bayangan, hasil Live, B6, C7, D7, D3). Payload /api/proof punya kunci b6_shadow (b6_shadow_build). Hanya tampilan, tidak ada order. Rollback: tag PRE-proof-b6-panel.

- **b6-shadow-tc4h (28/12/2026, commit 294b0e2)** — Mas Budi memilih "A. Pengamatan bayangan di deal live" untuk menguji B6 (potong 50% saat pola QuickBear muncul pada untung 0,5% sampai di bawah 1,0%, hasil backtest putaran 2: untung bersih 10,6 menjadi 20,9 pada 353 deal Aktif, belum terbukti). `b6_shadow_tick()` (dipanggil dari `check_auto_sell_crossing`, tiap 20 detik) mencatat di b6_shadow_tc4h.json tiap deal live trend_confirm_4h, dan saat pola muncul mencatat potongan bayangan (log dan Telegram "B6 BAYANGAN, bukan order"); saat deal tertutup menghitung hasil seandainya B6 dipakai dari baris CSV (`b6_shadow_result`). Batas pengamatan: 10 deal Aktif selesai dengan sedikitnya 3 pemotongan, maksimum 20 deal. TIDAK ada order dan cara keluar live tidak berubah. Tiap deal juga mencatat arah Supertrend 1D BTC saat masuk supaya varian C7 (B6 hanya bila BTC turun, kandidat terbaik putaran 3) ikut dihitung. Putaran 4 (28/12): pengamatan juga menghitung D7 (C7 tutup penuh, 100 persen) dan D3 (C7 potong 75 persen dengan ambang 0,3 persen, cut03) dari catatan yang sama. Saat batas tercapai (sekali, penanda b6_shadow_tc4h.json.limit_notified) bot mengirim Telegram DAN email berisi laporan lengkap yang ditulis ulang dari awal (b6_shadow_limit_report). Saklar: B6_SHADOW=0. Rollback: tag PRE-b6-shadow-tc4h, PRE-b6-shadow-variants dan PRE-b6-shadow-report.

- **near-miss-persist (28/12/2026, commit 613b693)** — Mas Budi: setelah deploy menu Strategies kosong ("kok tidak ada kandidat sama sekali"). Penyebab: daftar Kandidat Terdekat (`_dashboard_state["near_miss"]`) dan waktu scan terakhir hanya di memori, sehingga tiap restart menghapusnya dan strategi per candle 4h (TG-Calm, Wyckoff dan lain-lain) baru terisi lagi saat candle tutup berikutnya (sampai 4 jam). Perbaikan: `save_dashboard_near_miss()` (paling sering tiap 60 detik, dipanggil dari siklus Auto Sell, tidak menimpa dengan keadaan kosong) menulis dashboard_near_miss.json; `load_dashboard_near_miss()` memuatnya saat start bila umur di bawah 8 jam dan menandai waktu scan "(sebelum restart)". Hanya tampilan. Rollback: tag PRE-near-miss-persist.

- **overlay-persistent-fix (28/12/2026, commit 6db6a3f)** — Mas Budi: di menu Strategies, setelah Refresh, jendela "Diskusi" dan "Fase" muncul sendiri menutupi layar. Penyebab (terbukti di Chrome): `selectDashTab()` menyapu semua elemen saudara setelah penanda tab dan menyetel `style.display=''` pada tab aktif; tiga lapisan (`dealchat-overlay`, `dealphase-overlay`, `dealphase-tip`) berada di antara saudara itu (penanda terdekat = strategies) sehingga `display:none`-nya terhapus saat tab Strategies aktif. Perbaikan: ketiganya diberi class `dash-tab-persistent` (dilewati penyapu, sama seperti bubble Conditional Rules). Hanya tampilan. Rollback: tag PRE-overlay-persistent-fix.

- **held-autosell-breakeven + rename Hold/Cancel (28/12/2026, commit ad8c34a)** — permintaan Mas Budi (margin 0,5 USDT, koin Hold DAN Cancel, PUMP ikut, pengecualian Add Fund disetujui). (1) Istilah: kotak Hold menjadi "Tahan koin (jgn jual)", tombol Cancel menjadi "Lepas deal", Telegram "LEPAS DARI DEAL"; koin yang masih di wallet tanpa deal aktif disebut "koin tertahan" (asal Hold atau Cancel, hasilnya sama: belum jadi USDT). (2) `auto_sell_setup_held_coins()` (dipanggil dari `check_auto_sell_crossing`, paling sering tiap 5 menit): tiap koin tertahan senilai minimal 5 USD yang belum punya entry Auto Sell otomatis dipasangi target = harga impas (fee beli dan jual 0,1%) ditambah margin 0,5 USDT atas 95% saldo (`auto_sell_target_with_margin`), tahan 30 menit, jual 95%, sisa ke BNB, Telegram saat dipasang. Entry yang sudah ada (aktif atau nonaktif) tidak pernah ditimpa; entry yang dihapus Mas tidak dipasang ulang untuk catatan asal yang sama (auto_sell_held_done.json). Saklar: AUTOSELL_HELD=0. (3) `get_idle_wallet_assets(exclude_auto_sell=True)` dipakai jalur pendanaan (auto-convert Add Fund, tombol "+ Fund dari Aset Lain", daftar sumbernya): koin ber-Auto Sell aktif dilewati. Dust sweep tidak berubah. (4) Target PUMP diubah manual lewat dashboard. Rollback: tag PRE-held-autosell-rename.
### remove-pnl-since (9dd2cc2)
- 28/12: permintaan Mas Budi ("hilangkan saja"). Tulisan "Hasil sejak 15/12: ..." di Strategy Control dihapus (elemen HTML dll-pnl-since, kode JavaScript-nya, dan kunci pnl_since di payload daily_loss, sehingga tidak ada lagi pembacaan saldo wallet tambahan tiap penyegaran). Fungsi get_pnl_since_summary dibiarkan tak terpakai di kode. Utang rugi tidak berubah. Tag PRE-remove-pnl-since.
### fixed-badge-bmt (bdf0f1b)
- 28/12: permintaan Mas Budi ("agar ditambahkan Fixed pada strategi terkait"). Lencana "FIXED" di kolom Strategi Closed Trades ditambahkan untuk BMT/USDT TrenKonfirmasi-4h (tutup 27/12 09:24) dengan tooltip jujur "SEBAGIAN": tier Ekstrem kini separuh base dan base 20 USD, rugi hard stop sekitar 1,1 USD bukan 3,83, open tetap terjadi. IOTX, EDEN, HOME, RESOLV, PUMP sudah berlencana; VIRTUAL tetap catatan "tidak tercakup"; ARB tidak diberi lencana karena penutupannya akibat pemulihan, bukan cacat strategi. Hanya tampilan. Tag PRE-fixed-badge-bmt.
### slippage-cap-risky-all4 (c8f59ac)
- 28/12: perintah Mas Budi ("terap agar juga pada TrenKonfirmasi-4h dan PanicBounce-4h" dan "tetap terap slippage 1% tapi ... loloskan" WLFI 1,56% dan SAHARA 2,25%). (1) Batas slippage 1% kini berlaku untuk empat Front Liner: TG-Calm, Wyckoff-Spring, TrenKonfirmasi-4h (sebelum open_deal_with_sizing di jalur Babak 2), PanicBounce-4h; jalur TC4H V2 yang tidak aktif tidak disentuh. (2) Penyempurnaan: batas hanya MENOLAK koin BERISIKO (ATR14 candle 4h 6% ke atas ATAU naik 7 hari 60% ke atas, definisi sama dengan aturan koin berisiko TG-Calm: TG_RISK_ATR_MIN, TG_RISK_R7_MIN; kenaikan 7 hari dari 42 candle 4h tertutup, dibaca hanya bila slippage di atas batas). Koin TENANG dengan slippage di atas 1% tetap boleh open (log "TETAP boleh open"). Gagal baca = tidak menolak. Sakelar SLIPPAGE_CAP=0 tetap. Efek pada lima deal uji: IOTX dan EDEN tetap ditolak (ATR 9 sampai 11, naik 7 hari 85 sampai 209%), WLFI (ATR 4,59, naik 3%) dan SAHARA (ATR 5,71, naik 19%) lolos, RESOLV (ATR 5,41, naik 14%) lolos dari batas ini tetapi ditolak aturan support Wyckoff. Tag PRE-slippage-cap-risky-all4.
### slippage-cap-1pct (8b976c8)
- 28/12: keputusan Mas Budi ("setuju terapkan 1% slippage"), walau saran saya sebelumnya tidak dipasang (bukti tipis: 5 deal, 3 rugi dan 2 untung; aturan koin berisiko 24/12 dan aturan support Wyckoff 21/12 sudah menangani IOTX, EDEN, HOME, RESOLV). TG-CalmOverbought-4h dan Wyckoff-Spring-4h TIDAK membeli bila, tepat sebelum order, harga sekarang lebih dari 1% di atas harga sinyal (slippage_cap_skip; TG-Calm di _tg_open_deal sebelum open_deal_with_sizing, Wyckoff sesudah penjaga entry-exit-guard memakai harga yang sudah dibaca). Log "[SLIPPAGE] ... DITOLAK". TrenKonfirmasi-4h tidak dimasukkan (slippage tertinggi 0,97% pada 226 deal). Gagal baca harga = tidak menolak. Sakelar: variabel Railway SLIPPAGE_CAP=0. Dampak yang sudah diketahui: WLFI (1,56%, untung 13,65%) dan SAHARA (2,25%, untung 2,88%) akan ikut terblokir. Tag PRE-slippage-cap-1pct.
### pnl-since-and-af35 (679ce47)
- 28/12: dua keputusan Mas Budi ("MAU"). (1) Add-fund reclaim TrenKonfirmasi-4h angka tetap 5,25 -> 3,5 USD (RECLAIM_AF_LIVE_EXTRA; base kini 20 USD sehingga tambahan tetap sekitar 17% dari base); strategi lain tidak berubah. (2) Strategy Control menampilkan "Hasil sejak 15/12: untung/rugi $X (nyata $A, mengambang $B)" di samping "Utang rugi" (fungsi get_pnl_since_summary, cache 90 detik, di payload /api daily_loss sebagai pnl_since): NYATA = baris CSV status CLOSED sejak 15/12 yang benar-benar dijual (baris dengan "[HOLD:" tidak dihitung; baris DIGANTIKAN tidak terbaca); MENGAMBANG = deal aktif pada harga terakhir ditambah koin tertahan (hold_no_sell_price sejak 15/12, jumlah dari wallet, minimal 5 USD) pada harga sekarang. Utang rugi tidak berubah (mulai 21/12, dibulatkan ke atas, tidak menghitung untung sebelumnya). Tag PRE-pnl-since-and-af35.
### tc4h-ekstrem-cut50 (b1e9211)
- 28/12: keputusan Mas Budi ("MAU"). TrenKonfirmasi-4h tier Ekstrem (ATR 4h 7% ke atas) dibuka dengan SEPARUH base (base 20 -> 10 USD) lewat entri 'trend_confirm_4h': (None, 0.5, None, 'na') di EKSTREM_SUPERTREND_SIZING (mekanisme size-cut yang sudah ada; log "[SIZING] ... modal dikecilkan 50%", tercatat di pie chart size-cut). Volatil dan Supertrend tidak dipotong. Pengecualian lama "AI putuskan FULL bila BTC HTF kuat" dimatikan untuk strategi ini (TC4H_EKSTREM_AI_FULL_ALLOWED False). Batas maks 1 deal Ekstrem tetap. Sebelumnya TrenKonfirmasi-4h TIDAK punya pemotongan Ekstrem (BMT ATR 7,32 dibuka penuh).
- Dasar: 1.365 sinyal V4 dengan cara keluar live: Ekstrem 58 sinyal (35 setelah gerbang BB%b), kena hard stop 28 sampai 34% (tier lain 8 sampai 19%), rata-rata per deal belum terbukti beda (p 0,96 dan 0,57). Catatan: add-fund reclaim TrenKonfirmasi-4h tetap angka tetap 5,25 USD (RECLAIM_AF_LIVE_EXTRA), tidak ikut mengecil. Tag PRE-tc4h-ekstrem-cut50.
### tc4h-base-20 (30c55dd)
- 28/12: keputusan Mas Budi sesudah review Front Liners ("SETUJU KURANGI BASE ORDER SIZE NYA", dipilih 20 USD): base order TrenKonfirmasi-4h 30 -> 20 USD lewat migrasi sekali jalan tc4h_base_usd_20_20261228 (apply_one_time_config_migrations; ubahan dashboard sesudahnya dipertahankan). Slot tetap 4, add-fund dan probe 25% ikut mengecil menurut rumus yang ada. Alasan: backtest TrenKonfirmasi-4h tidak pernah positif per dolar (minus 0,15% per deal, profit factor 0,93), live 7 deal rata-rata minus 1,88%, 2 hard stop. TG-Calm tetap USDT 40 (disepakati Mas Budi; rekamannya tadinya hilang, kini di memori). Tag PRE-tc4h-base-20.
### arb-row-superseded (ca10579)
- 28/12: permintaan Mas Budi ("MAU"). Riwayat ARB/USDT TrenKonfirmasi-4h punya dua baris closed: baris Hold lama (28/12 13:10, koin tidak dijual, minus 3,81) dan penjualan nyata (28/12 14:50, minus 4,58), sehingga rugi terhitung dua kali. Migrasi sekali jalan (migrate_arb_hold_row_superseded_once, penanda arb_hold_row_superseded_20261228 di config_migrations_done.json, jalan hanya bila baris penjualan nyata sudah ada): status baris Hold lama diubah CLOSED menjadi DIGANTIKAN dan catatan ditambah di exit_reason. Semua pembaca P&L, menang/kalah, statistik, dan tabel Closed Trades hanya membaca status CLOSED, jadi baris itu tidak dihitung lagi tetapi tetap ada di berkas (dan di Drive). Tag PRE-arb-row-superseded.
### hold-keeps-deal-active (172e5d4)
- 28/12: perintah Mas Budi ("saya pokoknya ingin close karena hard stop volatilitas jangan tereksekusi kalau tombol itu statusnya CHECKED", lalu "BENAR ITU MAU SAYA" untuk aturan lengkap). Akar masalah: Hold lama = koin tidak dijual TETAPI deal dicatat closed, hilang dari Active Deals, rugi masuk CSV dan P&L, cooldown 96j (kasus ARB 28/12 13:10: baris CSV memuat "[HOLD: koin tidak dijual, cooldown 96j]").
- Aturan baru (thread2_monitor, fungsi hold_keep_decide): kotak "Hold, jgn jual" dicentang DAN hard stop volatilitas (atau timeout dengan posisi rugi) menyala -> close DILEWATI: deal tetap aktif di Active Deals (slot tetap terpakai), tanpa catatan closed, tanpa cooldown, tanpa penjualan. Pemicu pertama menyimpan hold_mark_price (harga saat itu) di deal dan mengirim satu Telegram; log 1 baris per 30 menit. Pagar darurat 5% (HOLD_NO_SELL_SAFETY_FLOOR_PCT, permintaan Mas Budi 06/11): bila harga turun 5% lagi dari hold_mark_price, deal ditutup dan dijual normal (alasan memuat "PAGAR DARURAT HOLD", rugi masuk utang). Exit lain (QuickBear, trailing, untung) tidak berubah. Sakelar: variabel Railway HOLD_KEEPS_ACTIVE=0 kembali ke perilaku lama.
- Pemulihan ARB sekali jalan (restore_held_arb_deal_once, penanda held_restore_arb_20261228.json, dipanggil saat startup sesudah load_hold_no_sell_price): ARB/USDT TrenKonfirmasi-4h kembali jadi deal aktif (entry rata-rata 0,10977 = 35,206 / 320,7283, qty dari wallet, hold_mark_price 0,0981, af_done True agar tidak ada add-fund baru); entri pagar lama ARB di hold_no_sell_price dihapus agar tidak dobel. Baris CSV closed lama (minus 3,81) TIDAK dihapus; saat ARB benar-benar ditutup akan ada baris baru (rugi terhitung dua kali di riwayat).
- Uji: kasus buatan hold_keep_decide (pemicu pertama, turun 2,2% / 4,9% / 5,01%, pulih, kesalahan -> perilaku lama), restore (pulih, putaran kedua tidak melakukan apa-apa, wallet kecil dilewati, saldo tak terbaca tanpa penanda). Tag PRE-hold-keeps-deal-active.
### perf-7levels-5tiers (0209a73)
- 28/12: keputusan Mas Budi. Info performa untuk AI (TrenKonfirmasi-4h, tanpa gerbang) kini memakai TUJUH level (4h, 1D, 1W, 1M, 3M, 1Y, All Time) dengan bobot tidak sama rata: 4h 10, 1D 20, 1W 20, 1M 20, 3M 10, 1Y 10, All Time 10 (persen); suara naik/turun/nol, All Time dilewati bila acuannya sama dengan 1Y; level lain (1h, 6h, 12h, 6M, YTD, 5Y, 10Y) tetap tampil di tabel AI tetapi tidak masuk skor. LIMA tingkat: 5/5 Sangat kuat (skor 0,6 ke atas), 4/5 Kuat (0,2), 3/5 Netral (minus 0,2), 2/5 Lemah (minus 0,6), 1/5 Sangat lemah; warna hijau tua sampai merah di PROOF, tabel percobaan 15 deal, log [PERF-INFO] dan teks AI. Fungsi perf_score_from, perf_tier_of, proof_regrade_v2_once (sekali jalan, penanda proof_regrade_v2_done.json, menghitung ulang tingkat semua kejadian lama dari data harga saat dicatat). Kalimat teks AI "performa jangka pendek yang menguat mendukung OPEN" dinetralkan karena tidak didukung uji.
- Uji: pola 1D/1W/1M berat setara sama rata (korelasi 48 jam 0,068 vs 0,070, lolos gerbang 0,036 vs 0,039); pola 4h/1D/1W berat terukur lebih buruk (0,038); pola 1W/1M/3M berat paling tinggi (0,086). Skor level hanya sampai 1W berkorelasi negatif; menambah 1M dan 3M membuatnya positif. Bukan uji untung rugi. Tag PRE-perf-7levels-5tiers.
### proof-grade-backfill (719f6cb)
- 28/12: permintaan Mas Budi ("MAU", hitung ulang grade baris lama). Fungsi baru perf_state_at(symbol, at_ms, price): grade performa seperti perf_state() tetapi pada waktu lampau (candle 1 jam, harian, mingguan, bulanan sampai waktu itu, bobot dan batas grade sama dengan bot live). proof_backfill_grades_once() (sekali, penanda proof_grade_backfill_done.json, dijalankan di awal thread T-ProofOutcomes) mengisi grade untuk kejadian PROOF lama yang masih kosong; ditandai perf_grade_backfilled (tooltip: dihitung ulang dari data harga saat koin tercatat). Gagal = tetap '-'. Jalur live perf_state() tidak diubah. Uji: perf_state_at(sekarang) sama persis dengan perf_state() pada SOL dan LINK. Tag PRE-proof-grade-backfill.
### proof-hide-empty-digests (b963215)
- 28/12: permintaan Mas Budi (banyak baris kosong di Catatan 2 jam). Periode 2 jam yang tidak punya koin diblokir, tidak punya kandidat lolos, dan tidak membuka deal tidak ditampilkan; satu baris keterangan di bawah menyebut berapa periode kosong disembunyikan. Periode dengan kandidat lolos tetap tampil walau tanpa koin diblokir. Data tidak dihapus (hanya tampilan). Tag PRE-proof-hide-empty-digests.
### proof-grade-column (bf22ce8)
- 28/12: permintaan Mas Budi ("berikan nilai grade antara koin dan strategi pada koin yang diblokir"). Tabel "Koin yang diblokir (detail)" di tab PROOF punya kolom Grade (A sampai D, warna hijau sampai merah, tooltip skor) di antara Koin dan Strategi. Grade = grade performa harga yang dilihat AI (perf_state), diisi oleh T-ProofOutcomes (fungsi proof_fill_grades, maks 6 panggilan per siklus 5 menit, bukan dari jalur pemindaian) hanya untuk event baru (maks 20 menit sejak blokir) karena dihitung dari harga sekarang; event lama dan yang gagal tampil '-'. Tabel pembanding (kandidat yang LOLOS gerbang) juga punya kolom Grade di antara Koin dan BB%b (permintaan lanjutan Mas Budi). Kolom Strategi di tabel koin diblokir dihapus (permintaan Mas Budi: semuanya TrenKonfirmasi-4h). Tanpa pengaruh pada trading. Tag PRE-proof-grade-column.
### proof-descriptions (acae52f)
- 28/12: permintaan Mas Budi (deskripsi rinci tiap tab PROOF seperti yang saya tulis di chat). Tab 1 (Filter BB%b) dan tab 2 (Percobaan info performa AI) kini punya teks Latar belakang, Yang dibuktikan, Cara membacanya (tab 2 juga Setelah 15 deal, termasuk PERF_AI_INFO_ENABLED=0 dan PERF_EXP_TARGET). Teks saja. Tag PRE-proof-descriptions.
### proof-verdict-date (eec42f9)
- 28/12: permintaan Mas Budi ("tulis hari ketiganya kapan"). Kartu Vonis di tab PROOF kini menyebut tanggal hari ke-3: Senin 28/12/2026 malam (WIB), simulasi dimulai Jumat 25/12/2026 sore (WIB); kolom vonis di tabel koin diblokir ikut. Teks saja. Tag PRE-proof-verdict-date.
### proof-panels-split (0f36738)
- 28/12: permintaan Mas Budi (bagian filter BB%b dan bagian percobaan performa AI tercampur di tab PROOF dan membingungkan). Tab PROOF kini punya dua tombol pemisah: "1. Filter BB%b" (kartu, catatan 2 jam, koin diblokir, pembanding lolos) dan "2. Percobaan info performa AI" (kartu dan tabel deal percobaan), masing-masing dengan penjelasan sendiri; hanya satu panel tampil sekali waktu. Tampilan saja, tanpa perubahan data atau trading. Penyegaran otomatis 60 detik tetap jalan di kedua panel. Tag PRE-proof-panels-split.
### perf-experiment-proof (871cb27)
- 28/12: perintah Mas Budi ("tetap live tapi percobaan sampai 15 deal, dimasukkan ke menu PROOF", dan "setelah 15 harus bisa balik tanpa percobaan ATAU ditindaklanjuti"). Info performa untuk AI (perf-ai-info) tetap menyala di TrenKonfirmasi-4h. Tiap deal TrenKonfirmasi-4h yang dibuka dicatat satu kali (grade, skor, 12 jam, 1 hari, 1 minggu, 1 bulan, fungsi perf_exp_register) sampai PERF_EXP_TARGET (15) deal; hasil deal dibaca dari trades_forwardtest.csv saat tertutup; tab PROOF menampilkan kartu ringkasan, rata-rata menurut grade dan tabel per deal (API /api/proof kunci perf_exp). Hanya pencatatan: tanpa gerbang, tanpa notifikasi. Setelah 15: tidak ada yang berubah sendiri. Balik tanpa percobaan = variabel Railway PERF_AI_INFO_ENABLED=0. Tindak lanjut = biarkan menyala dan/atau naikkan PERF_EXP_TARGET (misal 30). Berkas data perf_experiment.json di DATA_DIR. Tag PRE-perf-experiment-proof.
### tc4h-btcdown-probe (8624710)
- 27/12: keputusan Mas Budi (setelah uji agen, 725 deal V4 dengan gerbang BB%b 0,90): TrenKonfirmasi-4h dibuka sebagai PROBE 25% modal (7,5 dari 30 USDT) bila Supertrend BTC 1 hari (candle 1D tutup terakhir, fungsi kb12h_ekstrem_st1d_down) turun; sisa 75% ditambah SEKALI lewat execute_add_fund bila dalam 240 menit harga sempat turun minimal 1,0% dari harga masuk probe lalu candle 1 menit TUTUP di atas harga masuk; tidak pulih = tetap kecil sampai keluar sendiri. Supertrend BTC naik atau tidak terbaca = modal penuh seperti sebelumnya (fail-open). QuickBull dimatikan untuk deal probe (add-fund tetap satu kali per deal). Hard stop dihitung ulang dari harga rata-rata, batas 15 candle dari masuk pertama. Sakelar TC4H_BTCDOWN_PROBE_ENABLED, TC4H_BTCDOWN_PROBE_FRAC, TC4H_BTCDOWN_DIP_PCT, TC4H_BTCDOWN_WINDOW_MIN. Field deal probe*, tanda "Probe 25%" di Active Deals, Telegram OPEN memuat baris PROBE. Backtest lengan R1 D1.0 jendela 240 menit probe 25%: total untung 125,3 lawan blokir keras 148,9 lawan tanpa filter rugi 40,2; pemenang yang terbuang 144,5 lawan 310,8; lolos 8 dari 8. Uji 44 dari 44 dengan modul sungguhan. Snapshot PRE_tc4h-btcdown-probe, AFTER_tc4h-btcdown-probe_20261227, tag PRE-tc4h-btcdown-probe.
### tc4h-closecheck (89b4ca8)
- 26/12: perintah Mas Budi ("mau", nomor 1): catatan bayangan di log. Tiap deal TrenKonfirmasi-4h yang dibuka masuk antrean; setelah candle 4h-nya tutup (+75 detik) bot menghitung ulang ATR, jarak EMA20, RVOL, RSI, BB%b dan gerbang BB%b pada candle tutup lalu mencatat satu baris "[TC4H-CLOSECHECK] ... MASIH LOLOS / GUGUR (alasan)" ke log dan tc4h_closecheck.jsonl. Thread baru T-TC4HCloseCheck (jumlah thread 24 jadi 25). Data susulan 4 deal 25/12 (PUMP, NIGHT, BMT, ARB) sekali jalan, tidak kena batas kedaluwarsa 12 jam. Hanya pencatatan, tidak mengubah keputusan buka atau tutup. Sakelar TC4H_CLOSECHECK_ENABLED. Snapshot PRE_tc4h-closecheck, AFTER_tc4h-closecheck_20261226, tag PRE-tc4h-closecheck.
### perf-ai-info (da42027)
- 26/12: permintaan Mas Budi ("aplikasikan script Performance itu tapi pembobotannya mesti diperbaiki" + "informasi ke AI tahap 1 dan 2, tanpa gerbang"): tabel performa ala indikator TradingView Performance (1h, 4h, 6h, 12h, 1D, 1W, 1M, 3M, 6M, YTD, 1Y, 5Y/10Y bila koin seusia itu, All Time) dihitung dari kline publik (perf_state, cache 5 menit) dan dikirim ke AI TrenKonfirmasi-4h: blok lengkap di AI tahap 1 (ai_decision_open) dan kolom ringkas "Perf 12h/1D/1W/1M + grade" per kandidat di AI tahap 2 (ai_decision_batch_rank). BOBOT DIPERBAIKI (penilaian Claude, belum diuji): 1h 1, 4h 1,5, 6h 1, 12h 2, 1D 2,5, 1W 2,5, 1M 1,5, 3M 1, 6M 0,5, YTD 0,5, 1Y 0,5, 5Y 0,25, 10Y 0,25, All Time 0,5 (satu entri, tidak tiga kali); skor dari minus 1 sampai 1 dinormalkan bobot yang ada; grade A mulai 0,6, B mulai 0,2, C mulai minus 0,2, selain itu D. Hanya informasi (tanpa gerbang); AI diberi petunjuk membaca arah 12h/1D/1W dan jangka panjang minus hal umum. Hanya TrenKonfirmasi-4h (TG-Calm, Wyckoff-Spring, PanicBounce tidak memanggil AI saat open; PanicBounce dan Wyckoff dirancang membuka deal saat performa turun jadi tidak cocok). Sakelar PERF_AI_INFO_ENABLED, PERF_AI_LABELS. Diuji: pemeriksa urutan nama, modul bot sungguhan dengan kline tiruan (koin muda, tua, naik, gagal; prompt tahap 1 dan 2 memuat blok, strategi lain tidak), Jinja, kompilasi
- Snapshot: PRE_perf-ai-info_20261226 (tag PRE-perf-ai-info), AFTER_perf-ai-info_20261226
### hold-open-always (da42027)
- 26/12: "A. Cara 1 soal Hold" (Mas Budi): kotak "Hold, jgn jual" di Active Deals SELALU aktif sejak deal dibuka (dulu hanya mendekati hard stop atau 1 candle sebelum batas waktu sambil rugi); keadaan "dekat" hanya dipakai untuk teks tooltip (hold_no_sell_near). Centangan hold_no_sell dibuang otomatis saat deal ditutup (tp_tier_clear), supaya deal berikutnya pada koin yang sama tidak ikut tertahan. Logika jual tidak diubah
### deal-phase-outside-close (4220f65)
- 26/12: permintaan Mas Budi: tombol "Tutup" di jendela Fase dihapus. Jendela menutup dengan klik atau ketuk di luar jendela (atau tombol Esc di komputer). Pengaman: penutupan hanya jika tekanan mouse atau jari juga dimulai di luar jendela, jadi menggeser jendela dengan judul lalu melepas di luar tidak menutupnya. Keterangan di judul jendela diperbarui. Tampilan saja. Diuji: kompilasi, pemeriksa urutan nama modul, Jinja penuh, JavaScript di node dengan DOM tiruan (klik di dalam tetap terbuka, geser lalu lepas di luar tetap terbuka, klik luar menutup, Enter tidak menutup, Esc menutup, ketuk luar menutup).
- Snapshot: PRE_deal-phase-outside-close_20261226 (tag PRE-deal-phase-outside-close)
### deal-phase-drag (c4d2146)
- 26/12: permintaan Mas Budi: jendela "Fase" bisa dipindah dengan menahan klik kiri pada bagian atas (judul) lalu menggeser mouse. Hanya di komputer (pointer halus dengan hover). Tombol Tutup tidak memicu geser. Jendela tidak bisa keluar dari layar (batas kiri, atas, bawah), tinggi maksimal menyesuaikan posisi, dan posisi kembali ke bawah-tengah setiap jendela dibuka lagi. Di HP tidak berubah. Tampilan saja. Diuji: kompilasi, pemeriksa urutan nama modul, Jinja penuh, JavaScript di node dengan DOM tiruan (mousedown, geser, batas layar, mouseup, tombol, buka ulang).
- Snapshot: PRE_deal-phase-drag_20261226 (tag PRE-deal-phase-drag)
### deal-phase-font-small (3bb418a)
- 26/12: permintaan Mas Budi (dilihat dari smartphone): huruf jendela dan kotak hover "Fase" masih terlalu besar. Isi jendela 12 px menjadi 10,5 px, judul fase 13 px menjadi 11,5 px, judul jendela 13 px menjadi 12 px, label kecil 10 px menjadi 9 px, kotak hover 11 px menjadi 10 px. Tampilan saja. Diuji: kompilasi, pemeriksa urutan nama modul, JavaScript di node dengan DOM tiruan.
- Snapshot: PRE_deal-phase-font-small_20261226 (tag PRE-deal-phase-font-small)
### deal-phase-tip-fit (5e2dbbc)
- 26/12: laporan Mas Budi (tangkapan layar): kotak hover "Fase" di komputer terpotong di tepi bawah layar tanpa batang gulir (tidak bisa dibaca sampai habis). Perbaikan tampilan saja: kotak hover diposisikan ulang setelah isi dimuat supaya muat di layar, tinggi maksimal sama dengan layar, bisa digulir, dan tetap terbuka selama mouse berada di atas kotak (tutup 300 ms setelah mouse meninggalkan tombol dan kotak). Jendela penuh (klik tombol Fase) tidak berubah. Diuji: kompilasi, pemeriksa urutan nama modul, JavaScript di node dengan DOM tiruan.
- Snapshot: PRE_deal-phase-tip-fit_20261226 (tag PRE-deal-phase-tip-fit)
### deal-phase (99bd257)
- 26/12: permintaan Mas Budi ("YA"): tombol "Fase" di tiap Active Deal (ketuk di HP membuka jendela, hover di komputer membuka kotak kecil setelah 450 ms) lewat GET /api/deal_phase (login dashboard yang sama). Isi: fase trading koin pada TF 4 jam dan harian (Tren naik, Rehat dalam tren naik, Tren naik melemah, Pemulihan awal atau di bawah EMA200, Koreksi dalam, Memantul di dalam tren turun, Tren turun, Akumulasi, Distribusi, Mendatar) dengan alasan yang terlihat, keadaan teknis (harga terhadap EMA20/50/200, RSI, ATR, BB%b, volume relatif, Supertrend, jarak dari puncak dan dasar 30 candle) dihitung dengan compute_indicators_4h yang sama dengan bot, plus posisi deal (untung rugi, jarak ke hard stop, level QuickBear, sisa waktu atau status diperpanjang). Aturan fase baku: mendatar = rentang 20 candle <= 3,5 x ATR; akumulasi = mendatar + posisi <= 35% dari rentang 120 candle + gerakan 60 candle sebelumnya <= minus 4 x ATR; distribusi = kebalikannya; selain itu urutan Supertrend/EMA20/EMA50/EMA200. Candle klines publik, simpanan 5 menit. HANYA TAMPILAN. Nilai negatif ditulis "minus" sesuai aturan tulisan Mas.
- Perubahan kotak perpanjangan (deal-extend-timeout) di patch yang sama (permintaan Mas Budi): kotak hanya bisa DICENTANG pada EXTEND_TIMEOUT_OPEN_CANDLES = 3 candle (12 jam) terakhir sebelum batas waktu asli habis (atau kalau sudah dicentang atau batas sudah lewat); melepas selalu boleh; server menolak centang di luar jendela (extend_timeout_window dan extend_timeout_set); tampilan redup dan terkunci dengan keterangan sisa jam di luar jendela.
- Diuji: pemeriksa urutan nama modul; modul bot sungguhan di folder percobaan dengan data buatan (tren naik, turun, akumulasi, distribusi), data publik sungguhan PUMP/BMT/ARB, jendela perpanjangan (10, 40, 47, 49, 70 jam, dicentang, strategi lain), render templat 4 skenario, JavaScript dijalankan di node dengan DOM tiruan (modal, hover, tutup), kompilasi
- Snapshot: PRE_deal-phase_20261226 (tag PRE-deal-phase), AFTER_deal-phase_20261226
### deal-extend-timeout (e86af27)
- 26/12: permintaan Mas Budi (pilihan B: centang sampai dilepas, tanpa batas atas): kotak "Perpanjang batas waktu" per deal FrontLiner (trend_confirm_4h, tg_calm_4h, wyckoff_spring_4h, panic_bounce_4h) di Active Deals, selalu bisa dicentang (konfirmasi dulu). Selama dicentang timeout deal itu dimatikan di thread2_monitor (_ext_on) dan pertanyaan AI near-timeout dilewati; hard stop, QuickBear, trailing, AI close tetap aktif. Dilepas: kalau batas asli sudah lewat deal dijual pada siklus monitor berikutnya. Bendera disimpan di active_deals[sym]['extend_timeout'] (hilang saat deal tutup), via POST /toggle key extend_timeout -> extend_timeout_set(); urgensi deal menampilkan "batas waktu diperpanjang (manual)". Tiap centang/lepas dicatat di log "[EXTEND]" dan DATA_DIR/extend_timeout_events.jsonl untuk penilaian nanti. Dasar: backtest 26/12 (1.365 sinyal V4) perpanjangan OTOMATIS untuk deal rugi tidak punya keunggulan kokoh (lolos maks 6 dari 8, ~34% peluang kebetulan; deal terkena rugi 3,91% jika ditutup di 60 jam, dengan perpanjangan 20-42% berakhir hard stop sekitar rugi 10%), jadi ini alat manual. Batas 60 jam dihitung dari AWAL candle sinyal (opened_candle_ts). Diuji: pemeriksa urutan nama modul, modul sungguhan di folder percobaan (ON/OFF, strategi tak didukung, label urgensi, jsonl), render templat 3 skenario, kompilasi
- Snapshot: PRE_deal-extend-timeout_20261226 (tag PRE-deal-extend-timeout), AFTER_deal-extend-timeout_20261226
### proof-chart-buttons (b13ab15)
- 26/12: permintaan Mas Budi ("pada PROOF ini tolong tambahkan 2 tombol; open chart dan chart deal"): kolom "Grafik" di tabel koin diblokir dan tabel kandidat lolos ppada tab PROOF, berisi tombol Open Chart (TradingView biasa, lewat openTradingViewChart) dan Chart Deal (modal candle 4h yang sama dengan Chart Deal di Active Deals via /api/deal_chart, dengan garis harga saat blokir/lolos dan harga sekarang, legenda naik/turun dengan kata). Diuji: pemeriksa urutan nama, modul bot sungguhan dimuat, JavaScript dijalankan di node dengan DOM tiruan (14 sel di tabel diblokir, 12 di tabel lolos, 2 tombol per baris, panggilan chart benar), Jinja, kompilasi. Hanya tampilan
- Snapshot: PRE_proof-chart-buttons_20261226 (tag PRE-proof-chart-buttons), AFTER_proof-chart-buttons_20261226
### deal-chat-clear (0bcbce9)
- 25/12: permintaan Mas Budi ("adakan tombol clear chat"): tombol "Hapus chat" di header panel Diskusi (konfirmasi dulu); POST /api/deal_chat dengan action "clear" memanggil deal_chat_clear() yang menghapus berkas riwayat chat SATU deal aktif (deal_chats/<SYMBOL>__<opened_at>.json) dan mengosongkan batas laju pesan; layar dikosongkan dengan salam baru. Tidak menyentuh deal/order. Diuji dengan modul bot sungguhan di folder percobaan (hapus, hapus ulang, simbol tidak dikenal, simbol aneh) dan pemeriksa urutan nama
- Snapshot: PRE_deal-chat-clear_20261225 (tag PRE-deal-chat-clear), AFTER_deal-chat-clear_20261225
### proof-backfill (daf3078)
- 25/12: permintaan Mas Budi ("tampilkan semua coins itu di menu tsb"): 8 kejadian blokir BB%b sebelum tab PROOF merekam (17:22-19:13 WIB: REDUSDT 0,91, SUPERUSDT 1,14, NIGHTUSDT 0,93, AEROUSDT 1,17, DASHUSDT 0,94, BATUSDT 1,20 dan 1,00, HOMEUSDT 0,92; data dari log Railway) dimasukkan SEKALI ke proof_events.json lewat proof_backfill_history() (dipanggil di awal thread pelacak; penanda proof_backfill_done.json; harga saat blokir dari kline 1 menit publik; indikator lain kosong; event ditandai backfill). Baris catatan 2 jam lama dihapus dan dibuat ulang (jendela 15:30-17:30 berisi 1 koin, 17:30-19:30 berisi 7). Diuji dengan modul bot sungguhan di folder percobaan: kegagalan sebagian lalu ulang, tanpa duplikat, idempoten, payload JSON, digest ulang. Tidak menyentuh trading
- Snapshot: PRE_proof-backfill_20261225 (tag PRE-proof-backfill), AFTER_proof-backfill_20261225
### proof-tab-v2 (ff55159)
- 25/12: pasang ulang tab PROOF setelah crash 19:46 (lihat rollback-proof-tab). Perbaikan: seluruh blok PROOF (konstanta, fungsi catat/pelacak/catatan 2 jam) DIPINDAH ke SESUDAH baris DATA_DIR, jadi tidak ada lagi NameError tingkat modul. Isi fungsional sama dengan proof-tab (tab PROOF, /api/proof dilindungi login, catatan tiap 2 jam, pelacak harga 1/4/24/48 jam, gerbang BB%b dicek setelah semua syarat wajib lain). Pemeriksaan baru sebelum push: (1) pemeriksa urutan nama tingkat modul (order_check.py; terbukti menandai baris 937-938 DATA_DIR pada versi yang crash, 0 masalah pada versi sehat dan versi baru), (2) modul bot SUNGGUHAN dimuat di folder percobaan (kunci palsu, internet diputus) dan fungsi PROOF dijalankan: IMPORT_OK, dedup, payload, serialisasi JSON
- Snapshot: PRE_proof-tab-v2_20261225 (tag PRE-proof-tab-v2), AFTER_proof-tab-v2_20261225
### rollback-proof-tab (HASH)
- 25/12 19:47 WIB: deploy proof-tab (7294276) CRASH-LOOP di Railway: NameError 'DATA_DIR' is not defined di baris 937 (konstanta PROOF_EVENTS_FILE memakai DATA_DIR di tingkat modul, padahal DATA_DIR baru didefinisikan lebih bawah di berkas). Bot mati beberapa menit. Rollback darurat: binance_screener.py dikembalikan ke c4f3457 (kondisi sebelum tab PROOF, gerbang BB%b tetap aktif). Tab PROOF akan dipasang ulang setelah diperbaiki dan DIUJI dengan memuat modul sungguhan (bukan hanya py_compile). Pelajaran: py_compile tidak menangkap NameError tingkat modul
- Snapshot: PRE_rollback-proof-tab_20261225
### proof-tab (7294276)
- 25/12 (revisi saat deploy): gerbang BB%b dipindah ke SETELAH semua syarat wajib lain (termasuk EMA200 1D) supaya koin yang tercatat diblokir BB%b benar-benar hanya gagal karena BB%b; perilaku live sama (keduanya memblokir). Catatan: kejadian blokir sebelum tab PROOF terpasang (17:22 sampai 19:13 WIB, sekitar 8 koin) hanya ada di log Railway, belum masuk tab
- 25/12: permintaan Mas Budi: tab baru PROOF di dashboard sebagai catatan bukti filter BB%b sama atau di bawah 0,90 TrenKonfirmasi-4h selama 3 hari. Hanya mencatat (tanpa Telegram/email, tidak mengubah keputusan trading): setiap koin yang DIBLOKIR gerbang dicatat (koin, strategi, filter, nilai BB%b, harga saat blokir, indikator) ke proof_events.json, begitu juga kandidat yang LOLOS (pembanding, plus penanda deal benar-benar dibuka). Thread T-ProofOutcomes (tiap 5 menit, maks 10 koin per siklus, kline 15m publik) mengisi harga sesudah 1/4/24/48 jam serta puncak dan lembah. Thread T-ProofDigest menulis baris "Catatan 2 jam" ke proof_digests.json jam 01:30, 03:30, ... 23:30 WIB (12 baris per hari, baris kosong tetap ditulis, catch-up setelah restart tanpa duplikat) dan satu baris log "[PROOF] Catatan 2 jam" per baris. Endpoint GET /api/proof (login dashboard). Kolom Hasil simulasi dan kartu Vonis diisi hari ke-3.
- Snapshot: PRE_proof-tab_20261225_194052 (tag PRE-proof-tab), AFTER_proof-tab_20261225
### tc4h-bbp-max-090 (8f4919d)
- 25/12: permintaan Mas Budi ("ok, kondisi BB %B <= 0.90"): TrenKonfirmasi-4h (Real/Live) hanya boleh open kalau BB%b candle 4h berjalan <= 0,90 (TC4H_BBP_MAX_ENABLED/TC4H_BBP_MAX); koin yang lolos syarat wajib tetapi BB%b di atas 0,90 dicatat satu kali per candle di log ("DIBLOKIR BB%b") dan masuk hitungan penghalang scan. Pemicu: PUMP open 08:41 dengan BB%b 1,00 lalu turun; NIGHT (0,70) dan BMT (0,72) lolos. Backtest 1.365 sinyal V4: rata-rata per deal rugi 0,133% -> rugi 0,055%, 47% deal terbuang, peluang kebetulan sekitar 29% (petunjuk, bukan bukti kuat). Deal PUMP 25/12 08:41 ditandai "Fixed" di kolom Strategi (dicocokkan lewat jam open, _known_fixed_strat_open). Jalur re-entry impas TrenKonfirmasi-4h tidak diubah
- Snapshot: PRE_tc4h-bbp-max-090_20261225 (tag PRE-tc4h-bbp-max-090), AFTER_tc4h-bbp-max-090_20261225
### deal-entry-base-display (e8b60ca)
- 25/12: permintaan Mas Budi: pada deal yang sudah kena add-fund, tabel Active Deals menampilkan harga Entry awal di atas harga Average. Dulu entry awal tertimpa oleh rata-rata dan tidak disimpan; sekarang send_add_funds() menyimpan field entry_base (add-fund pertama saja) sebelum menimpa. PUMP yang sudah add-fund sebelum patch diisi sekali saat load dari log pembukaan (0,003200). Deal tanpa entry_base tampil seperti biasa. Logika add-fund/trailing/order tidak diubah
- Snapshot: PRE_deal-entry-base-display_20261225 (tag PRE-deal-entry-base-display), AFTER_deal-entry-base-display_20261225
### deal-chat-scroll-lock (7fd4af1)
- 25/12: permintaan Mas Budi: saat panel Diskusi terbuka halaman dashboard di belakangnya dikunci (tidak bisa scroll, tanpa batang scroll luar), hanya isi chat yang bisa digulir; gulir chat tidak menembus ke halaman belakang (overscroll-behavior). Dibuka lagi saat panel ditutup. Hanya tampilan chat
- Snapshot: PRE_deal-chat-scroll-lock_20261225 (tag PRE-deal-chat-scroll-lock), AFTER_deal-chat-scroll-lock_20261225
### deal-chat-enter-key (05003f5)
- 25/12: permintaan Mas Budi: tombol Enter di keyboard komputer sama dengan tombol Kirim di chat Diskusi; Shift+Enter = baris baru. Di HP layar sentuh Enter tetap baris baru (ada tombol Kirim). Hanya tampilan chat
- Snapshot: PRE_deal-chat-enter-key_20261225 (tag PRE-deal-chat-enter-key), AFTER_deal-chat-enter-key_20261225
### deal-chat-time-on-top (15f4648)
- 25/12: permintaan Mas Budi: pada jawaban AI di chat Diskusi, tanggal-jam ditaruh di ATAS isi jawaban, bukan di bawah (pesan Mas sendiri tetap di bawah). Hanya tampilan chat
- Snapshot: PRE_deal-chat-time-on-top_20261225 (tag PRE-deal-chat-time-on-top), AFTER_deal-chat-time-on-top_20261225
### deal-chat-timestamps (b711886)
- 25/12: permintaan Mas Budi: chat Diskusi menampilkan tanggal dan jam (WIB) di bawah tiap pesan Mas dan tiap jawaban AI (jawaban baru membawa field ts dari server, pesan baru Mas memakai jam browser zona Jakarta); huruf diperkecil (jawaban 11px, kotak ketik 13px; layar 480px ke bawah 12px/14px). Hanya fitur chat
- Snapshot: PRE_deal-chat-timestamps_20261225 (tag PRE-deal-chat-timestamps), AFTER_deal-chat-timestamps_20261225
### deal-chat-strip-markdown (47c4660)
- 25/12: Mas Budi melihat tanda ** tetap tampil di chat Diskusi walau AI sudah dilarang memakainya. Tanda markdown (**, # judul, tanda kutip terbalik) sekarang dibuang otomatis di server (jawaban baru) dan di layar (jawaban lama di riwayat). Pesan gagal memuat riwayat (biasanya karena server sedang restart saat deploy) diganti penjelasan yang lebih jelas. Hanya fitur chat
- Snapshot: PRE_deal-chat-strip-markdown_20261225 (tag PRE-deal-chat-strip-markdown), AFTER_deal-chat-strip-markdown_20261225
### deal-chat-font-size (b0b01e1)
- 25/12: Mas Budi menilai huruf chat Diskusi terlalu besar di komputer. Ukuran dibuat responsif lewat CSS: HP jawaban 13px dan kotak ketik 14px (14px ke atas mencegah perbesaran otomatis di iPhone), layar lebar (768px ke atas) jawaban 12px dan kotak ketik 13px. Hanya tampilan chat
- Snapshot: PRE_deal-chat-font-size_20261225 (tag PRE-deal-chat-font-size), AFTER_deal-chat-font-size_20261225
### deal-chat-truncation-fix (bc48e4f)
- 25/12: Mas Budi melihat jawaban chat Diskusi berhenti dengan huruf "d" di akhir: batas jawaban 900 token terlampaui. DEAL_CHAT_MAX_TOKENS dinaikkan ke 2000, prompt diminta menjawab ringkas (di bawah 200 kata) dan tanpa tabel/tanda markdown (layar menampilkan teks polos), dan kalau tetap terpotong (stop_reason max_tokens) ditambahkan catatan "Ketik 'lanjutkan'". Hanya fitur chat, tidak menyentuh trading
- Snapshot: PRE_deal-chat-truncation-fix_20261225 (tag PRE-deal-chat-truncation-fix), AFTER_deal-chat-truncation-fix_20261225
### deal-chat (f9839e3)
- 25/12: permintaan Mas Budi: tombol "Diskusi" per deal aktif (tab MONITOR > Active Deals) membuka panel chat (cocok HP) dengan asisten AI yang jalan penuh di server, jadi tetap bisa dipakai walau notebook mati. Endpoint baru GET/POST /api/deal_chat (dilindungi login dashboard yang sama), model DEAL_CHAT_MODEL (claude-sonnet-5-6, cadangan Haiku), konteks = data deal + keputusan AI dari ai_decisions_log.txt, riwayat per deal di DATA_DIR/deal_chats/. Batas 30 pesan/jam per deal, 2000 karakter/pesan. Hanya membaca, tidak menyentuh trading/order/exchange
- Snapshot: PRE_deal-chat_* (tag PRE-deal-chat), AFTER_deal-chat_*
### tc4h-log-candidate-detail (50d1b71)
- 25/12: permintaan Mas Budi (angka tiap syarat PUMP dan alasan AI tidak ada di log Railway): (1) TrenKonfirmasi-4h mencatat per kandidat teratas angka tepat 4 syarat wajib (ATR% vs median, gap EMA20, RVOL, RSI, BB%b, akselerasi); (2) alasan lengkap AI (keputusan OPEN individual dan AI batch rank) ikut ditulis ke log runtime satu baris (maks 2000 karakter), sebelumnya hanya di ai_decisions_log.txt. Hanya logging, perilaku tidak berubah
- Snapshot: PRE_tc4h-log-candidate-detail_20261225 (tag PRE-tc4h-log-candidate-detail), AFTER_tc4h-log-candidate-detail_20261225
### htf3d-log-text-fix (8dda1bf)
- 25/12: perintah Mas Budi ("BERSIHKAN"): teks log lama "DITOLAK HTF 3D filter (price<EMA50 atau MACD<0)" di jalur T1 dan T1c KeltnerBreak-12h diganti "(volume 3D < 0.7x MA20)" supaya sesuai kode yang berjalan (htf_filter_ok hanya cek volume 3D). Hanya teks log, perilaku tidak berubah
- Snapshot: PRE_htf3d-log-text-fix_20261225 (tag PRE-htf3d-log-text-fix), AFTER_htf3d-log-text-fix_20261225
### tg-late-noaf-ekstrem (37651ff)
- 24/12: perintah Mas Budi ("deal terburuk sedapat mungkin sama dengan -3,7, harus bisa"), konfigurasi B (tg-risk-late-entry) tetap
- Penyebab deal terburuk -$4,33 di B: 3 deal Ekstrem yang masuk terlambat (ATR 7,75/8,8/9,51; 2023-2024) kena add-fund QuickBull lalu hard stop (rugi di 1,175x modal)
- Perbaikan: deal TG-Calm yang masuk jam ke-2 dengan ATR >= 7 (batas Ekstrem yang sudah ada) TIDAK dapat add-fund QuickBull (konstanta TG_RISK_LATE_NOAF_ATR, field deal tg_noaf). Backtest: deal terburuk -$3,69; total $227,4 (B $229,7); koin TRAIN $121,4 / TEST $106,1; 2022-24 $105,3 / 2025-26 $122,1; tahun terlemah $25,15; rentetan rugi 4; lolos 8 dari 8 pemeriksaan terhadap aturan separuh modal
- Varian yang dicoba dan kalah: tanpa QuickBull di semua deal terlambat (total $212,8, TRAIN/TEST turun), ATR>=6 ($216,8), ATR>=8 (deal terburuk tetap -$4,33), QuickBull kecil 0,08 (deal terburuk -$3,98)
- Snapshot: PRE_tg-late-noaf-ekstrem_20261224 (tag PRE-tg-late-noaf-ekstrem), AFTER_tg-late-noaf-ekstrem_20261224
- Status: dikerjakan 24/12
### tg-risk-late-entry (1c0cf8c)
- 24/12: perintah Mas Budi ("B") setelah uji 4 usulan (#1 mulai nol/masuk jam ke-2, #2 jarak ke puncak, #3 seperempat Ekstrem, #4 BTC turun). #3 tidak ada manfaat, #4 tidak bisa diuji (hanya 2 dari 439 deal BTC 7 hari <= -8%), gabungan keempatnya lebih buruk ($164,1 vs $192,8)
- Mengganti half-risk-trend-add (TG_RISK_HALF_ENABLED=False, kode dibiarkan). TG-Calm koin berisiko (naik 7 hari >= 60% ATAU ATR >= 6%): (a) dilewati bila <= -92% di bawah puncak harian sepanjang masa; (b) selain itu TIDAK open saat sinyal; 2 jam setelah candle sinyal tutup, open modal penuh ($30, QuickBull seperti biasa) hanya bila harga >= harga saat sinyal (+0,0%), kalau tidak sinyal dibuang
- Backtest 1 menit 439 deal, modal $30: total $229,7 (aturan separuh $192,8; modal penuh lama $205,7); tahun terlemah $25,1 vs $15,2; deal terburuk -$4,3 vs -$3,7 (SATU pemeriksaan yang gagal); koin TRAIN $121,8 vs $120,1, TEST $107,9 vs $72,7. Angka -92 dan aturan 2 jam/0% dipilih dari banyak varian: bukan bukti keunggulan pasti
- File antrean tg_pending_late.json di volume data; fungsi tg_risky_defer / tg_pending_check / tg_ath_distance_pct; konstanta TG_RISK_LATE_*, TG_RISK_ATH_SKIP_PCT. Terlambat > 30 menit dari jam ke-2 (restart) = sinyal dibuang
- Badge "Fixed" di kolom Strategi untuk HOME, VIRTUAL (tooltip jujur: tidak tercakup), EDEN x2, INIT, IOTX
- Snapshot: PRE_tg-risk-late-entry_20261224 (tag PRE-tg-risk-late-entry), AFTER_tg-risk-late-entry_20261224
- Status: dikerjakan 24/12
### half-risk-trend-add (dfa9518)
- 23/12: perintah Mas Budi ("0,5%") setelah analisis 83 deal TG-Calm rugi >10% (semuanya hard stop; ciri: koin sudah naik tinggi dan liar SEBELUM sinyal)
- TG-CalmOverbought-4h: koin berisiko (naik 7 hari >= 60% ATAU ATR14 4h >= 6%) dibuka dengan modal separuh ($15 dari $30). Jam ke-2 setelah open, kalau harga >= +0,5% di atas harga entry, ditambah separuh kedua ($15) satu kali; kalau tidak, tetap separuh. QuickBull add-fund MATI untuk deal ini
- Backtest 1 menit 2022-2026, 439 deal, 167 berisiko: total modal penuh $205,7 (rugi terburuk -$4,3); separuh + tambah jam ke-2 >= +0,5% total $192,8 (35 dari 167 ditambah; rugi terburuk -$3,7). Ini PENGAMAN, bukan peningkatan keuntungan; tidak ada varian yang mengalahkan modal penuh pada ukuran akhir sama. Ambang -0,5..2,0% diuji: 0..1,0% dataran rata (3,7-4,0% untung per $1 tambahan), 0,5% di tengah
- Konstanta: TG_RISK_HALF_ENABLED, TG_RISK_R7_MIN (60), TG_RISK_ATR_MIN (6), TG_RISK_SIZE_MULT (0.5), TG_RISK_ADD_AFTER_SEC (2 jam), TG_RISK_ADD_GRACE_SEC (30 menit, restart terlambat = lewati), TG_RISK_ADD_MIN_UP_PCT (0.5). Field deal: tg_half, tg_half_done, tg_half_result, tg_entry0, tg_half_add_usd
- Snapshot: PRE_half-risk-trend-add_20261223 (tag PRE-half-risk-trend-add), AFTER_half-risk-trend-add_20261223
- Status: dikerjakan 23/12
### loss-debt-hold (67c1a71)
- 21/12: perintah Mas Budi, untung deal ditahan di akun deal (Sub) untuk menutup kerugian dulu, baru setelah lunas untung ditransfer ke Master lagi
- Utang awal $5,85 (VIRTUAL -2,80 + RESOLV -3,05); untung yang sudah terkirim sebelumnya tidak ditarik. Semua strategi Real/Live: tiap close rugi menambah utang, dibulatkan KE ATAS ke dolar penuh (-0,05 -> +$1); tiap close untung melunasi utang dulu (bagian itu tetap di Sub), sisanya ke Master
- File utang: loss_debt.json di volume data; konstanta LOSS_DEBT_SEED_USD, LOSS_DEBT_ROUND_UP_USD (1.0; 0.01 = per sen); berlaku juga saat checkbox transfer OFF
- Dashboard: teks "Utang rugi" di Strategy Control, Telegram close menampilkan untung ditahan / sisa utang
- Snapshot: PRE_loss-debt-hold_20261221 (tag PRE-loss-debt-hold), AFTER_loss-debt-hold_20261221
- Status: dikerjakan 21/12
### entry-exit-guard (68439f5)
- 21/12: atas perintah Mas Budi setelah RESOLV (Wyckoff, hard stop -10,15% dalam 12 menit) dan VIRTUAL (TG-Calm, hard stop -7,96% setelah 40 jam)
- Dipasang (disetujui "SETUJU"): Wyckoff-Spring-4h tolak open kalau harga > 1,25x support spring. RESOLV masuk di 1,49x. Backtest 325 deal: maks historis 1,183x, membuang 0 deal (tanpa biaya terukur, tanpa manfaat terukur). **RESOLV: Fixed**
- TIDAK dipasang (Mas Budi: "tanpa time stop di TG-Calm"): time-stop TG-Calm 24 jam/+2% (-0,05/deal, t -0,75, 34 deal berubah 18 baik 16 buruk, deret kalah 5 -> 8). VIRTUAL tetap tanpa pengaman baru
- Ditolak backtest: filter 24 jam/RSI TG-Calm, exit EMA20 4h, turunkan X QuickBear, QuickBear sisi rugi, break-even
- Snapshot: PRE_entry-exit-guard_20261221 (tag PRE-entry-exit-guard), AFTER_entry-exit-guard_20261221
- Status: dikerjakan 21/12
### rule-watch-log-only (d8cea61)
- 07/11: catat R2/R3, tidak mengubah keputusan
- Status: berjalan
### rule-watch-email (90a0985)
- 07/11: kabar review juga lewat email
- Status: berjalan
### rule-watch-ai-shadow (2d912c6)
- 08/11: AI ditanya saat R2/R3, jawaban hanya dicatat
- Alasan: backtest tolak R2/R3 sbg aturan
- Status: berjalan, tunggu 20 kejadian
### rule-watch-ai-display (37e52fe)
- 08/11: uji bayangan tampil di heartbeat + kartu web
- Status: berjalan (deploy 09:03 WIB)
### edit-deal-keep-trailing (37e52fe)
- 08/11: koreksi entry tidak matikan trailing aktif bila masih untung
- Alasan: kasus DUSK -12,37% (bisa +3,00%)
- Status: berjalan (deploy 09:03 WIB)
### addfund-shortfall-combine-and-partial (5e8384a)
- 08/11: saldo kurang → gabung coin orphan/nganggur → pakai sisa USDT (min $6), tanpa ditunda AI
- Alasan: uji add fund sebagian > TUNDA; orphan cenderung turun
- Status: berjalan (deploy 09:33 WIB)
### deal-chart-strategy-tf (09/11)
- Chart Deal (deal aktif & closed) pakai timeframe strategi: TC4h 4h, KB12h 12h, KB1D 1d; 60 candle sebelum open
- Alasan: dulu interval otomatis (deal baru → candle 1 menit), beda jauh dgn TradingView
- Status: deploy 09/11 malam
### auto-sync-manual-fallback (16fcf27, tag patch-auto-sync-manual-fallback)
- 09/11: add manual via Convert ikut tersinkron (harga dari riwayat Convert; cadangan harga pasar saat terdeteksi)
- Sisa koin lama saat deal dibuka tidak digabung (wallet_base_diff)
- Alasan: kasus MET (wallet 47,24 vs bot 23,98) -- dulu ditolak karena Convert tidak ada di myTrades
- Status: deploy 09/11 malam
### kb12h-quality-filters (0c7442b, tag patch-kb12h-quality-filters)
- 09/11: KB12h tolak SEMUA Ekstrem, BTC ST1D naik, RSI 12h < 65, harga < 3% di atas Keltner 12h, trailing 6x
- Alasan: uji 1 menit +0,47 → +1,29%/deal, 5/5 tahun (arm 4x/5x/8x juga +1,03..+1,20)
- Status: deploy 17:57 WIB
### TC4h: resep KB12h digabung (09/11)
- Hasil: TRAIN positif tapi TEST negatif di hampir semua gabungan; 2022 & 2025 rugi besar → TIDAK dipasang
- TC4h tetap live $8 (keputusan Mas Budi: jangan dihapus)
### Rombak TC4h (09/11)
- 8 desain 4h; terbaik: Keltner 4h + tren 1D naik (ST1D & >EMA50 1D) + RSI<65 + tembus<3% + tolak Ekstrem + BTC ST1D naik
- Uji 1 menit 783 deal, trailing 4x / tahan 15 candle: +0,46%/deal (vs -0,14 sekarang), TRAIN/TEST per coin +0,37 / +0,57, 4/5 tahun (2025 -1,37)
- Status: usulan ganti isi TC4h, tunggu izin → Mas Budi minta cari lebih besar
- Ronde 2 (16.698 breakout, 27 saringan, kombinasi 1-3, TRAIN/TEST per coin, sim 1 jam): RSI<65 + RVol<3 + coin ST1D naik, trailing 6x/15 candle: +1,14%, +1,08/+1,21, 5/5 tahun
- Konfirmasi 1 menit (10/11): RSI<65 + RVol<3 + coin ST1D naik, trailing 6x, tahan 20 candle: +1,35%/deal (1 jam +1,32), TRAIN/TEST per coin +1,28 / +1,42, 5/5 tahun
- Semua varian inti (RSI<65 + coin ST1D naik) positif 5/5 tahun di uji 1 menit
- Status: DISETUJUI 10/11 ("boleh") → dipasang sbg patch tc4h-v2
### idle-usdt-earn (14/11, Mas Budi: "MAU", centang Permits Universal Transfer di railway-binance)
- USDT Sub di atas cadangan (maks($30, 25% saldo)) -> pindah ke Master -> Earn Flexible USDT; cadangan < separuh / open kurang dana -> redeem + transfer Master->Sub
- Hanya uang milik bot yang ditarik (catatan idle_earn.json); Earn pribadi Mas Budi di Master tidak disentuh
- Jalur lama ensure_spot_usdt (redeem Earn Master yg tidak pernah sampai ke Sub) dicabut
- Tahap A: cek izin dulu (IDLE_EARN_ENABLED False)
- 14/11 pagi: 2 Sub Account di Master -> BINANCE_SUB_EMAIL diisi (Sub bot), cek saldo tujuan harus cocok; DINYALAKAN ("SAYA PERBOLEHKAN"); APR USDT 3,06%
### pb4h-pantulan-panik (14/11, Mas Budi: "ya" live $6)
- Strategi BARU PantulanPanik-4h (key panic_bounce_4h): jalan HANYA saat BTC Supertrend 1D turun
- Entry tutup candle 4h: BTC turun >=10% 7 hari, koin turun >=10% 24 jam, RSI 4h sebelumnya <25, candle hijau tutup kembali di atas BB bawah, ATR<7
- Exit: hard stop x1,1, trailing 4x, tahan maks 15 candle 4h, tanpa AI; $6, maks 3 deal
- Uji 1 menit 385 deal: +4,69%/deal, WR 74%, TRAIN +4,28 / TEST +5,14, 5/5 tahun; breakout saat BTC turun semua rugi
- Sim dompet (+3 strategi, 1,5%/max20): +10,5%/thn turun 10,7% -> +13,5%/thn turun 7,8%
- Status: deploy 14/11
### pb4h-coin24h-8 (d443a98, 14/11, Mas Budi: "≤ −8%")
- Syarat koin turun 24 jam PantulanPanik-4h: −10% -> −8% (deal lebih sering)
- Uji 1 menit: 553 deal +3,95%/deal WR 72%, TRAIN +3,59 / TEST +4,35, 5/5 tahun (−10%: 385 deal +4,69%)
- Koin turun hanya −5..−8% rata-rata −0,14% -> jangan dilonggarkan lagi tanpa data baru
- Status: deploy 14/11
### scan-dryrun-on-start (912aa6d, 14/11, Mas Budi: "pastikan script bekerja")
- Tiap bot restart: scan ASLI PantulanPanik-4h (candle 4h tutup terakhir) & KeltnerBreak-1D (candle 1D 07:00) dijalankan sekali dlm mode UJI
- Mengisi Kandidat Terdekat/Scan Blockers + log "[T_PB4H] UJI ..." / "[T_KB1D] UJI ..."; berhenti SEBELUM order, candle tidak ditandai selesai
- Status: deploy 14/11
### ai-skip-outcome-log (8842971, 28/11, Mas Budi: "MAU, SETUJU") -- PENCATATAN MURNI, tidak mengubah keputusan buka/jual
- Tiap keputusan AI untuk pembukaan deal (SKIP dan OPEN, semua strategi yg memakai ai_decision_open) dicatat sekali per (koin, strategi, keputusan) per 12 jam bersama harga saat itu -> file ai_skip_outcomes.json di volume data. 48 jam kemudian harga diukur dari candle 5 menit: harga +6/12/24/48 jam, tertinggi/terendah, dan untuk KeltnerBreak-12h simulasi exit bot (fungsi hard_stop_pct/get_arm_pct/trailing_dist_progressive milik bot sendiri, fee 0,2%)
- Log: "[AI-SKIP-LOG] dicatat ..." saat dicatat, "[AI-SKIP-OUTCOME] ..." saat hasil selesai; endpoint baca-saja /api/ai_skip_outcomes (ringkasan SKIP vs OPEN + 200 catatan terbaru). Pelacak jalan dari thread2_monitor tiap 10 menit, maks 6 koin per putaran (1 panggilan klines per koin); catatan disimpan 90 hari
- Alasan: tinjauan 28/11 atas 8 penolakan AI (5 tepat, 2 salah INIT/HAEDAL, 1 ambigu PORTAL; simulasi rata2 -4,8%/koin kalau semua dibuka) terlalu kecil utk menilai AI; uji ciri "koin vs EMA50 1D" di 14.804 entri sejarah TIDAK menunjukkan keunggulan, jadi tidak ada patch pelonggaran AI
- Belum dicatat: penolakan babak-2 (ai_decision_batch_rank) dan keputusan AI selain pembukaan
- Uji: harness dgn kasus nyata MOVE (26/11 07:36) cocok dgn hitungan manual (stop -12,3%), dedupe, tick, file rusak
### ai-anthropic-recheck (e4b0ad1, 29/11, Mas Budi: "TENTU SAJA MAU") -- cek ulang otomatis Anthropic saat berstatus DOWN, tidak menyentuh keputusan trading
- Masalah: status DOWN Anthropic di panel hanya pulih bila ada keputusan AI yg memanggil Anthropic; setelah kredit diisi (29/11) panel tetap merah "sejak 25/09" krn tidak ada calon deal sejak 28/11 04:00 WIB
- Perilaku: thread T-AI-RECHECK (tunda 90 dtk setelah start, lalu tiap 30 menit), HANYA bila mode memuat Anthropic (anthropic_alibaba_gemini / anthropic_only), key ada, dan status Anthropic DOWN: 1 panggilan uji Haiku 4.5 ("Balas satu kata: OK"); berhasil -> _mark_ai_provider_ok + log [AI-RECHECK]; gagal -> tetap DOWN (tanggal "sejak" tidak berubah)
- Notif Telegram "sudah normal kembali" tetap dari _anthropic_ai_call (tidak ada notif baru); biaya ~sepersekian sen/panggilan
- Uji: simulasi gagal/berhasil/sudah-OK -> down/ok/skip, py_compile OK
- Status: deploy 29/11 (commit e4b0ad1)
### live-to-paper (64514db, 05/12, Mas Budi: "agar alihkan jadi papertest") -- 4 strategi dari LIVE ke PAPER: PantulanPanik-4h, Hammer-Kapitulasi-4h, Wyckoff-Spring-4h, TG-CalmOverbought-4h
- Scanner live tetap jalan; open_deal_with_sizing mencatat posisi paper (slot = max_deals, 1 per koin, cooldown paper 8 jam) dan TIDAK membeli. Exit paper meniru live: stop tier x K, impas (Wyckoff), arm + trailing progresif, batas candle (PB 15, Hammer 6, Wyckoff 15, Calm 15), EMA20 PantulanPanik, QuickBear bila dicentang; hasil neto fee; add fund TIDAK disimulasikan dan add fund deal live PB/Wyckoff dimatikan. Cek exit tiap 60 detik (live 15-20 detik)
- Deal live yang sudah terbuka (BNB Wyckoff) tetap dikelola monitor live. Balik ke live: hapus key dari LIVE_TO_PAPER
- Alasan (live per 05/12): PB 5 deal -1,38%/deal; Hammer 1 deal -13,82%; Wyckoff 6 deal -2,03%; TG-Calm 1 deal +5,43%
- Tambahan (404d888): open manual dimatikan utk 4 strategi ini -- sebelumnya nama tsb tidak punya cabang di /manual_open sehingga jatuh ke default dan membuka deal ASLI tercatat KeltnerBreak-12h. CATATAN: nama manual lain tanpa cabang (mis. KeltnerBreak-1D, TG-Surge, TrenKonfirmasi) masih jatuh ke default yang sama
- Status: deploy 05/12 (commit 64514db + 404d888), py_compile OK (dijalankan Mas Budi)
### notional-guard (453feb7, 05/12, Mas Budi: "SETUJU") -- posisi kecil tidak lagi tersangkut di bawah minimum order Binance
- Beli: modal dipastikan cukup utk dijual walau harga turun 20% (dinaikkan s/d maks $12, di atas itu koin dilewati)
- Jual: nilai < minimum -> order tidak diulang tiap 15 detik, 1x Telegram, otomatis dijual saat nilai cukup (harga naik / add fund)
- Asal: BNB (Wyckoff, beli ~$6) ditolak -1013 NOTIONAL sejak 05/12 03:17
- Status: deploy 05/12 (453feb7), log 11:50 menunjukkan [NOTIONAL] BNBUSDT 1x lalu diam; py_compile OK (Mas Budi). Rollback: tag PRE-notional-guard
### tc-paper + manual-open-all (7843488, 05/12, Mas Budi: "TrenKonfirmasi ke paper" + "strategi apapun yang saya enable mesti diaccommodate")
- TrenKonfirmasi-4h masuk LIVE_TO_PAPER (entry v2 tetap, tidak ada order asli, tahan maks 20 candle 4h). Alasan: 01-09/11 -0,29%/deal; sejak v2 2 deal hard stop
- Tombol TOOLS > Manual Scan > Open Sekarang: KeltnerBreak-12h (kini key brkX2_12h_closed, bukan key lama brkX2), KeltnerBreak-1D, TG-BTCSurge = beli asli atas key sendiri (cek centang + slot); 5 strategi paper = posisi paper saja; strategi dijeda = ditolak
- Menunggu keputusan: isi paper TC dipakai versi 31/10 atau tetap v2
- Status: deploy 05/12 (7843488), py_compile OK (Mas Budi). Rollback: tag PRE-tc-paper-manual-open
### notional-rescue + email-ke-env (05/12, Mas Budi: "ya" + "mau")
- Posisi yg sudah waktunya dijual tapi nilainya < minimum Binance: tunggu 20 dtk, add fund $6 lalu jual semua (execute_add_fund + execute_close_now). Add fund maks 1x per deal; USDT bebas kurang = Telegram 1x, dicoba lagi tiap 5 menit; jual gagal 3x = Telegram minta Close manual
- Alamat email dikeluarkan dari kode -> Railway variable GMAIL_ADDRESS (pagar privasi tidak lagi memblokir py_compile). Riwayat git lama masih memuat alamat tsb
- Status: deploy 05/12 (c588908) SUCCESS, log 12:28-12:31 bersih, py_compile OK. Rollback: tag PRE-notional-rescue
### perf-panel-fix (05/12, Mas Budi: "MAU") -- tampilan saja, tidak menyentuh trading
- Judul kolom panel Performance per Strategy diluruskan; kolom baru "Hasil $"; strategi paper ditandai "(kini paper)"; sub-baris "sebelum ada cek HTF" (PB/Wyckoff); baris kosong strategi mati disembunyikan; KeltnerBreak-12h dua baris (semua riwayat + aturan sekarang)
- Status: deploy 05/12. Rollback: tag PRE-perf-panel
### tc-tgcalm-kembali-live (05/12, Mas Budi: "SETUJU")
- TrenKonfirmasi-4h (aturan v2, beli hanya saat BTC Supertrend 1D naik) dan TG-CalmOverbought-4h dikeluarkan dari LIVE_TO_PAPER -> uang asli lagi. PB, Hammer, Wyckoff tetap paper
- Status: deploy 05/12 (01bd60f) SUCCESS. Rollback: tag PRE-tc-tgcalm-live
### paper-badge-menu (05/12, Mas Budi: "kamu gak sync ... dengan settingan di menu-menu") -- tampilan saja
- Strategy Control dan dropdown Manual Scan menandai strategi paper ("PAPER: latihan, tanpa uang"). Centang Izinkan Open Long pada strategi paper = boleh membuka deal latihan, bukan order asli
- Status: deploy 05/12. Rollback: tag PRE-paper-badge
### paper-badge-fix (05/12, Mas Budi: "Periksa") -- tampilan saja
- Koreksi: BBSnap-4h, Decouple-4h, MomentumBreak-1h salah ditandai "PAPER tanpa uang". Latihan lamanya jalan terpisah; centang Izinkan Open Long menyalakan order ASLI. Kini bertanda merah "AWAS: dicentang = UANG ASLI". Tanda paper hanya untuk LIVE_TO_PAPER
- Status: deploy 05/12. Rollback: tag PRE-paper-badge-fix
### perf-rating (05/12, Mas Budi: "buat rating yang fair ... perbaiki tampilan") -- tampilan saja
- Panel Performance per Strategy (MONITOR): kolom Rating 0-100 (hasil $ 25, total% 15, rasio menang diperkecil bila sampel sedikit 20, jumlah deal 15, kecepatan closing profit 10, profit terakhir 15; rugi $ = x0,6), urutan default rating, tanda "sampel kecil"/"rugi", sub-baris menempel di bawah induk, badge PAPER, kolom nama diperlebar
- Status: deploy 05/12. Rollback: tag PRE-perf-rating
### notional-email (05/12, Mas Budi: "email saja") -- pemberitahuan saja
- 4 pemberitahuan posisi kecil (tersangkut / penyelamatan gagal / saldo kurang) pindah dari Telegram ke email GMAIL_ADDRESS; 1 email uji sekali saat start
- Rencana: usulan pertukaran live/paper mingguan juga lewat email, SETELAH uji data lama (belum dibangun)
- Status: deploy 05/12. Rollback: tag PRE-notional-email
### paper-tiga-lama + brkx2-4h-$6 (05/12, Mas Budi setuju)
- MomentumBreak-1h, BBSnap-4h, Decouple-4h: centang Izinkan Open Long kini = deal paper (PAPER_ONLY_OLD), order asli ditolak di send_open_long. Tanda merah AWAS diganti tanda PAPER
- brkX2-4h tetap live: modal $6, maks 1 deal (Strategy Control), conviction $100 -> $6 (kode)
- Pertukaran live/paper otomatis menurut rating: DIBATALKAN (uji data lama: tidak lebih baik dari acak)
- Status: deploy 05/12 (d2b5898) SUCCESS; Strategy Control disimpan 13:45: brkX2-4h $6/maks 1, tiga strategi paper dicentang. Rollback: tag PRE-paper-three-brkx2-6 (dan setelan brkX2-4h $50/3)
### status-badge-control (05/12, Mas Budi: "kasih kotak warna ... yang enak dilihat") -- tampilan saja
- Strategy Control: kotak status di atas nama (UANG ASLI hijau, LATIHAN biru, DARI ATURAN ungu, MATI abu), garis warna di kiri, dan ringkasan jumlah di atas tabel
- Status: deploy 05/12 (ebbf1e7), dicek di dashboard. Rollback: tag PRE-status-badge
### status-filter-control (05/12, Mas Budi: "agar bisa di-filter") -- tampilan saja
- Strategy Control: tombol dropdown "Tampilkan" berisi checkbox UANG ASLI / LATIHAN / DARI ATURAN / MATI untuk menyaring baris; pilihan diingat di browser (localStorage sc_hidden_kinds)
- Status: deploy 05/12 (a500457), diuji di dashboard (15 baris, tanpa LATIHAN 9 baris). Rollback: tag PRE-status-filter
### extra-rows-control (05/12, Mas Budi: tampilkan uji latihan di luar Strategy Control "YANG MATI JUGA") -- tampilan saja
- Strategy Control: baris info (tanpa tombol): LATIHAN Conf3 StochRSI+BB, Dip-Buy Bluechip, uji exit konfirmasi hard-stop; MATI RVolTrend-1d, Akuma all3, Reversal-8h, CrossEMA-4h, Akumulasi A/B, Hunting-4h, RVOLBreak-1h, QScalp-3m. Top Gainers-4h dan TG-BearQuiet TIDAK ditampilkan (permintaan lama: hilangkan dari semua menu)
- Status: deploy 05/12 (f91cacd), dicek: 6 UANG ASLI semua dicentang; ringkasan 6/9/1/11. Rollback: tag PRE-extra-rows
### indikator-sepintas (05/12, Mas Budi: "MAU") -- tampilan saja
- Strategy Control: di bawah nama tiap strategi: jumlah, W/L, WR, PF, hasil ($ utk uang asli, % utk latihan), posisi berjalan, profit terakhir (endpoint baca-saja /api/strategy_indicators)
- Telegram bagian PERCOBAAN: tambah PF; MomentumBreak-1h, BBSnap-4h, Decouple-4h ikut tampil
- [web robot] kartu strategi menampilkan PF (d4023a3)
- Status: deploy 05/12 (a6f325c + perbaikan modal ONDO). Daftar strategi web robot yg perform bagus di CONTROL: BELUM (butuh akses data web robot). Dua Claude Docs robot belum diperbarui (tidak bisa diakses dari percakapan ini). Rollback: tag PRE-indicators
### webrobot-list-control (05/12, Mas Budi login sendiri) -- tampilan saja
- Strategy Control: daftar di bawah tabel: strategi web robot yang bagus (potret manual 05/12 ~14:20): Decouple-4h, TrenKonfirmasi-4h, brkX2-4h; deal masih sedikit: RVolBreak-8h, Dip-Buy Universe, KeltnerBreak-12h. Tidak otomatis
- Status: deploy 05/12 (5f24f22), dicek di dashboard. Rollback: tag PRE-webrobot-list
### brkx2-4h-ke-paper + target-web-40 (05/12, Mas Budi: "BAIK")
- [pacific-grace] brkX2-4h masuk LIVE_TO_PAPER (hold 15 candle, K0,30, impas +1%, exit BTC-dump ditiru). Alasan: sejak rumus 03/10 hanya 4W dari 10 deal, -$19,77
- [web robot] target kartu brkx2_4h dan trend_confirm_4h 10 -> 40 supaya membuka posisi lagi
- Keputusan: TrenKonfirmasi pacific-grace v2 tetap uang asli; rumus web robot hanya pembanding; brkX2 web TIDAK disalin ke CONTROL
- Status: deploy 05/12 SUCCESS (bot 11a34de, web f90efe1); web TC membuka ALGO paper 14:44. Rollback: tag PRE-brkx2-paper (bot), PRE-target40 (web)
### menu-dedup (05/12, Mas Budi: "MAU", ikuti saran) -- tampilan saja
- CONTROL = mengatur: di bawah nama cuma satu baris (rating, hasil, posisi berjalan), klik -> MONITOR
- MONITOR = menilai: kolom PF dan Jalan; strategi latihan baris utama angka latihan sekarang (badge LATIHAN), riwayat uang asli lama jadi sub-baris; daftar web robot pindah ke bawah panel ini
- Status: deploy 05/12 (31b308d), dicek di dashboard. Rollback: tag PRE-menu-dedup
### paper-counter (05/12, Mas Budi: "tulis counter nya") -- tampilan saja
- Strategi latihan menampilkan "counter #n/15" di CONTROL (baris ringkas) dan MONITOR (di bawah nama)
- Status: deploy 05/12 (3be96ce). Rollback: tag PRE-paper-counter
### paper15-email (05/12, Mas Budi: "kamu harus lakukan itu") -- pemberitahuan saja
- Email sekali per strategi latihan saat deal latihan tertutup >= 15 (W/L, WR, PF, total & rata-rata persen); yang sudah lewat 15 dikirim sekaligus dalam satu email pertama. File penanda paper_review_email_sent.json
- Status: deploy 05/12 (dd4f7d9) SUCCESS; email pertama terkirim 16:30 (mombreak, bbsnap, decouple, rvoltrend). Rollback: tag PRE-paper15-email
### sc-sort-nama (05/12, Mas Budi: "defaultkan ke alfabetik A to Z") -- tampilan saja
- Strategy Control: judul STRATEGI dengan panah atas/bawah, default A-Z (tanpa beda huruf besar/kecil), klik untuk Z-A; baris info LATIHAN/MATI ikut diurutkan; pilihan diingat (localStorage sc_sort_dir)
- Status: deploy 05/12 (e32bd7a) SUCCESS 22:13, log bersih. Rollback: tag PRE-sc-sort
### purge-akuma-all3 (05/12, Mas Budi: "delete semua data" + "ya, hapus permanen") -- HAPUS PERMANEN
- Data latihan akuma_all3 (4 closed + arsip 21) dan akum2_trades.json dihapus saat start (purge_akuma_all3_once); kode scanner latihan, slot live "all_three" (T-Akum2), baris di CONTROL/MONITOR dihapus. Akumulasi-4h Entry A/B tidak disentuh. Data tidak bisa dikembalikan
- Status: deploy 05/12 (f859962) SUCCESS; log 22:27 [PURGE] 4 closed + 21 arsip dihapus. Rollback kode: tag PRE-purge-akuma-all3
### quickbear-default-on (06/12, Mas Budi: "default kan status jadi TRUE di semua strategi")
- QuickBear nyala default di semua strategi (kode + centang CONTROL); setelan lama 'mati' dibersihkan sekali (migrasi). Mematikan manual lewat centang + SAVE tetap berlaku. Catatan uji lama: KB12h 12h kurang baik dgn QuickBear (avg +2,26 -> -0,70)
- Status: deploy 06/12 (83668de) SUCCESS; log 09:27 migrasi membersihkan 3 setelan mati. Rollback: tag PRE-quickbear-default
### quickbear-off-kb (06/12, Mas Budi: "boleh matikan + tooltip")
- QuickBear default OFF khusus KeltnerBreak-12h dan KeltnerBreak-1D (tooltip alasan uji lama pada kotak centangnya); strategi lain tetap default ON
- Status: deploy 06/12 (643bec2) SUCCESS 09:30. Rollback: tag PRE-qb-off-kb
### hammer-reset + catat-badan-hijau (06/12, Mas Budi: "hapus destroy, mulai dari 0W/0L target 15")
- Semua baris TERTUTUP Hammer-Kapitulasi-4h dihapus permanen dari CSV + latihan direset 0/15 (migrasi sekali jalan); deal yg masih terbuka tidak disentuh
- Pencatatan saja: badan hijau candle sinyal Hammer dicatat di log [T_HC-GREEN] dan di deal (hc_green); tidak mengubah beli/jual. Uji 06/12: ambang usulan 1,2% (lihat riwayat uji), baru dipakai saat Hammer kembali live bila latihan 15 deal sejalan
- Tooltip pada counter (CONTROL dan MONITOR) menampilkan waktu reset (dari penanda migrasi)
- Sub-baris 'riwayat uang asli dulu' yang kosong (0 deal) disembunyikan di MONITOR
- Status: deploy 06/12 (482c955, b069409, 3eef8bd) SUCCESS; reset berjalan 06/12 10:16 WIB, 3 baris dihapus. Rollback kode: tag PRE-hammer-purge
### badge-singkat (06/12, Mas Budi: "SETUJU sambil dibedakan X dan XP") -- tampilan saja
- Kotak status disingkat: R (hijau, uang asli), PT (biru, paper test), AT (ungu, aturan), X (abu, mati sementara = baris strategi tidak dicentang), XP (merah bata redup, mati permanen = baris info kode dimatikan); tooltip berisi arti lengkap; ringkasan dan filter ikut. Badge MONITOR LATIHAN -> PT
- Status: deploy 06/12 (6a99808) SUCCESS 10:25, log bersih. Rollback: tag PRE-badge-short
### paper-since-revisi (06/12, Mas Budi: "MAU" hitungan sejak perubahan terakhir, data tidak dihapus)
- MomentumBreak-1h sejak 26/10, Decouple-4h 31/10, BBSnap-4h 25/10, RVolTrend-1d 07/11 (PAPER_COUNT_SINCE_WIB): counter, MONITOR, CONTROL, Telegram dan email 15 deal hanya memakai deal tertutup sesudah tanggal itu; email dikirim ulang sekali (kunci ':sejak-revisi'); ringkasan SEMUA vs SEJAK di log [PAPER-SINCE] saat start
- Hasil 06/12 10:40 (sejak revisi): MomentumBreak 15 deal W6/L9 PF0,39; Decouple 53 deal W10/L43 PF0,29; BBSnap 20 deal W4/L16 PF0,23; RVolTrend 18 deal W1/L17 PF0,01 -> semua jelek. Email 15 deal terkirim ulang 10:40
- Status: deploy 06/12 (8551306) SUCCESS. Rollback: tag PRE-paper-since
### purge-prerevisi (06/12, Mas Budi: "sebelum keempat waktu itu, destroy hapus") -- HAPUS PERMANEN
- MomentumBreak-1h, Decouple-4h, BBSnap-4h, RVolTrend-1d: semua deal tertutup SEBELUM 26/10, 31/10, 25/10, 07/11 dihapus (latihan + baris tertutup di CSV termasuk riwayat uang asli lama). Migrasi sekali jalan purge_paper_prerevisi_20261206 (berjalan 10:40: 17 baris CSV + 62 latihan Decouple dihapus). Rollback kode: tag PRE-purge-prerevisi (data tidak kembali)
### terminate-4-paper (06/12, Mas Budi: "Hentikan keempatnya, XP")
- MomentumBreak-1h, Decouple-4h, BBSnap-4h, RVolTrend-1d dihentikan permanen: pemindai latihan dimatikan, is_strategy_enabled selalu False, masuk get_terminated_strategies (hilang dari tabel Strategy Control), jadi baris info XP dengan hasil akhir; keluar dari email/Telegram latihan dan dari dropdown Manual Scan. Data sesudah revisi masih tersimpan. Posisi paper terbuka tetap ditutup
- Status: deploy 06/12 (c4e16f7) SUCCESS 10:46, log bersih. Rollback: tag PRE-terminate-four
### destroy-four-xp (06/12, Mas Budi: "XP agar hapus permanen semua data") -- HAPUS PERMANEN
- Semua data MomentumBreak-1h, Decouple-4h, BBSnap-4h, RVolTrend-1d (CSV trades + deal_log, paper_test, shadow_fwdtest, setelan, penanda email) dihapus; migrasi sekali jalan destroy_four_paper_20261206. Berjalan 06/12 10:53 (f042aff): 5 baris trades CSV + 16 baris deal_log dihapus, paper/shadow/setelan/penanda email dibersihkan. Rollback kode: tag PRE-destroy-four (data tidak kembali)
- Semua baris info XP lain juga dihapus dari CONTROL (Mas Budi: "YA", tag PRE-hide-all-xp). Hanya baris LATIHAN info (Conf3, Dip-Buy Bluechip, uji exit hard-stop) yang tersisa
- Baris info XP keempat strategi ini juga dihapus dari CONTROL (tag PRE-hide-four-xp)
### pt-selalu-buka (06/12, Mas Budi: "strategi PT pastikan tetap open deal supaya counter naik")
- Strategi PT (PantulanPanik, Wyckoff, Hammer, brkX2-4h): batas rugi harian tidak lagi menghentikan pemindai latihan; brkX2-4h latihan tanpa AI individual/batch (murni aturan); slot latihan 5 posisi bersamaan per strategi (diubah dari 'minimal 3' atas permintaan Mas Budi, tag PRE-paper-slot5); cooldown 8 jam per koin dan satu posisi per koin tetap
- Status: deploy 06/12 (c46fea9) SUCCESS 11:06, log bersih; belum ada sinyal PT baru sejak deploy (slot 5 menyusul 66862bb). Rollback: tag PRE-pt-always-open
### restore-kite-hammer (06/12, f6b4cae, Mas Budi: "lancang alasan apa kamu hapus, kembalikan")
- Purge Hammer 10:16 ikut menghapus deal UANG ASLI KITE/USDT (buka 05/12 11:02, tutup 06/12 10:09 via QuickBear, +3,15%, modal $5,99). Migrasi sekali jalan restore_kite_hammer_20261206 menambah baris itu kembali ke trades_forwardtest.csv (History). Latihan Hammer tetap 0/15. Rollback: commit 0c3637b
### qb-retrace DIBATALKAN (06/12, Mas Budi: "BATALKAN commit 54ada5b")
- Commit 54ada5b (X 2% + turun dari puncak 1,5%) di-revert karena tidak menyelamatkan PLUME. QuickBear kembali X=1% tanpa syarat retrace. Hasil uji 1.364 deal 4h ada di newstrat/qb_var_run.py (tidak dipakai)
### qb-x-per-strategi (06/12, Mas Budi: "MAU" + "kasih tool tip masing-masing")
- X% QuickBear default per strategi dari backtest 1 menit: Hammer 2, Wyckoff 3, PantulanPanik 3, brkX2-4h 1 (QuickBear hampir tidak menyala di sana); lainnya 1. Tiap baris kolom X% di Control punya tooltip berisi alasan + angka uji. Migrasi sekali jalan quickbear_x_per_strategy_20261206 menimpa angka tersimpan keempat strategi. Rollback: tag PRE-qb-x-per-strategy
### qb-x-tg (06/12, Mas Budi: "Mau") -- X% TG-Calm 3, TG-Surge 4
- Dari uji 1 menit TG-Calm (439 deal) dan TG-Surge (347 deal); tooltip per baris. Migrasi sekali jalan quickbear_x_per_strategy_20261206b menimpa angka tersimpan keenam strategi (Hammer 2, Wyckoff 3, PantulanPanik 3, brkX2-4h 1, TG-Calm 3, TG-Surge 4). Rollback: tag PRE-qb-x-tg
### arm5-combo (06/12, Mas Budi: "SETUJU INI" atas tabel kombinasi terbaik)
- Arm x dan X QuickBear: Hammer arm 2->5, X 4; PantulanPanik arm 4->5, X 5; TG-Calm arm 4->5, X 3; TG-Surge arm 4->5, X 3. Wyckoff TIDAK berubah (arm live sudah 5,5x, X 3; uji memakai arm 4x sebagai pembanding). Hitungan latihan Hammer dan PantulanPanik mulai 0 sejak 06/12 16:45. Rollback: tag PRE-arm5-combo
### wk-reset-kb1d-qb (06/12, Mas Budi)
- Hitungan Wyckoff-Spring-4h dimulai dari 0 sejak 2026-12-06 16:37:00 WIB (X QuickBear diubah 1->3, hitungan lama #2/15 tidak dihitung). KeltnerBreak-1D QuickBear ON dengan X=5% + tooltip alasan (uji 1.694 deal: untung-lalu-rugi 41%->34%, rata-rata -0,52 poin); migrasi quickbear_x_per_strategy_20261206d. Rollback: tag PRE-wk-reset-kb1d-qb
### destroy-xp-six (06/12, Mas Budi: "kalau yang XP masih listed di sini, agar musnahkan") -- HAPUS PERMANEN
- Closed Trades masih menampilkan strategi XP (mode tersembunyi): Akumulasi Entry A/B, CrossEMA-4h, Hunting-4h, Reversal-8h, Top Gainers-4h. Migrasi sekali jalan destroy_xp_six_20261206 menghapus baris trades CSV + deal_log + data latihan/penanda email mereka. 'brkX2' (histori lama KeltnerBreak-12h) TIDAK disentuh. qscalp_3m tidak termasuk (bukan strategi XP). Rollback kode: tag PRE-destroy-xp-six (data tidak kembali)
### ct-sort-rating (06/12, Mas Budi: "urutkan sesuai rating terbaik ada di urutan pertama") -- tampilan saja
- Pemetaan rating diperbaiki setelah dicek di halaman asli: kartu pakai rating baris "_asli" (riwayat uang asli) dan baris "_all" untuk KeltnerBreak-12h; qscalp_3m tidak ada di panel Performance (tanpa rating, urutan akhir). Tag PRE-ct-rating-map
- Kartu ringkasan Closed Trades diurutkan menurut Rating (dari /api/strategy_performance); tanpa rating di urutan terakhir; rating muncul di tooltip tiap kartu. Rollback: tag PRE-ct-sort-rating
### destroy-qscalp (06/12, Mas Budi: "qscalp ... musnahkan, deals juga") -- HAPUS PERMANEN
- qscalp_3m sudah tidak ada di Control (kode dicabut lebih dulu) tapi 82 baris deal-nya masih tampil di Closed Trades/History/Performance. Migrasi sekali jalan destroy_qscalp_20261206 menghapus baris trades CSV + deal_log + sisa setelan/data latihan. Rollback kode: tag PRE-destroy-qscalp (data tidak kembali)
### reset-kb12h (06/12, Mas Budi: "MAU") -- HAPUS PERMANEN
- Semua 83 deal tertutup KeltnerBreak-12h (62W/21L, -$21,92; semuanya sebelum patch kualitas 09/11) dihapus dari trades CSV + deal_log; hitungan mulai dari 0 di bawah aturan 09/11. Baris OPEN tidak disentuh. Migrasi sekali jalan reset_kb12h_20261206. Rollback kode: tag PRE-reset-kb12h (data tidak kembali)
### xp-bbsnap8-dipbuy (06/12, Mas Budi) -- HAPUS PERMANEN
- BBSnap-8h dan Dip-Buy Universe dijadikan XP: flag scan dimatikan permanen (BBSNAP_8H_ENABLED/DIPBUY_UNIVERSE_ENABLED=False), masuk daftar terminated + tersembunyi, dan data (trades CSV, deal_log, latihan/shadow, setelan, penanda email) dihapus lewat migrasi destroy_bbsnap8_dipbuy_20261206. Dip-Buy Bluechip tidak disentuh. Rollback kode: tag PRE-xp-bbsnap8-dipbuy (data tidak kembali). Hammer: arm 5x + X=4% dipastikan Mas (06/12)
### surge-b7-5 (06/12, Mas Budi: "ini saja +5%")
- TG-BTCSurge-4h: ambang BTC naik 7 hari diturunkan dari >=10% ke >=5% (belum pernah ada deal; BTC 7 hari tertinggi sejak 29/11 hanya +2,5%, sekarang -24%). Backtest 2022-2026 (data 1 jam): >=5% = 916 sinyal / 80 minggu / +0,92% per deal (TRAIN +1,11, TEST +0,68), versus >=10% 347 / 41 / +1,99%. Strategi live, tidak ada hitungan latihan yang direset. Rollback: tag PRE-surge-b7-5
### reclaim-addfund (08/12, Mas Budi: "hammer dan wyckoff itu keputusan saya") -- UANG (sekarang hanya jalur latihan, kedua strategi PT)
- Deal Hammer-Kapitulasi-4h / Wyckoff-Spring-4h yang sempat turun >= 3% di bawah harga beli awal lalu naik lagi ke >= harga beli awal: add fund 1x base, sekali per deal, tanpa konfirmasi indikator. Latihan: rata-rata dihitung ulang, hasil % dicatat terhadap 1x base (x2). Live: execute_add_fund base_usd strategi. Backtest scratchpad reclaim/bt.py. Rollback: tag PRE-reclaim-addfund
### active-atr (11/12, Mas Budi: "Mau") -- tampilan saja
- Tabel Active Deals: di kolom Strategi, bawah tanggal buka, tampil "ATR x% (Tier)" berwarna (Ekstrem merah, Volatil kuning), tier sama dengan Closed Deals. Rollback: tag PRE-active-atr
### block-terminated-buy (11/12) -- INSIDEN UANG ASLI
- Hunting-4h (diterminate 03/10, data dimusnahkan 06/12) membeli AAPLB ($19,96, 10/12 21:34) dan DRAMB (10/12 23:42). Sebab: blok Hunting di dalam thread1d_scan_4h tidak memeriksa HUNTING_ENABLED, dan send_open_long hanya memeriksa checkbox. Fix: send_open_long + is_strategy_enabled menolak semua strategi di get_terminated_strategies(); blok Hunting dilewati. Dua posisi terbuka tidak disentuh (tetap dikelola T2). Rollback: tag PRE-block-terminated-buy
### reset-brkx2-4h-paper (12/12, Mas Budi) -- HAPUS PERMANEN
- brkX2-4h latihan (#166/15, 51W/115L, -40,72%): posisi latihan yang dibuka sebelum revisi terakhir (06/12 11:11 WIB, latihan tanpa AI + slot 5) dihapus permanen lewat migrasi reset_brkx2_4h_paper_20261212; hitungan mulai dari 0 sejak 2026-12-12 17:02:00 WIB. Rollback kode: tag PRE-brkx2-4h-reset (data tidak kembali)
### hammer-quickbull-af (12/12, Mas Budi: "MAU ... patch dan reset counter jadi 0 dan hilangkan semua deals") -- jalur latihan
- Hammer: pemicu add-fund diganti QuickBull (3m, 3 candle tutup hijau + candle ke-4 berjalan hijau) setelah harga sempat turun >= 3% di bawah harga beli; tambah 1x base sekali per deal. Wyckoff tetap aturan lama (kembali ke harga beli). Semua posisi latihan Hammer dihapus dan hitungan 0/15 sejak 12/12 18:29 WIB (migrasi reset_hammer_paper_quickbull_20261212). Riwayat uang asli Hammer tidak disentuh. Rollback: tag PRE-hammer-quickbull-af
### kb12h-ekstrem-max1 (12/12, Mas Budi: "OK INI SAJA") -- UANG, KeltnerBreak-12h
- Tier Ekstrem (ATR >= 7%) tidak lagi diblokir total sejak 09/11: boleh, tetapi maksimal 1 deal Ekstrem KeltnerBreak-12h terbuka bersamaan (KB12H_EKSTREM_MAX_CONCURRENT=1). Saringan RSI/Keltner/BTC tetap. Backtest lama (954 vs 784 deal): -0,03% vs -0,10% per deal; selisih kecil. Rollback: tag PRE-kb12h-extreme-max1
### tc4h-v1-restore (13/12, Mas Budi: "SAYA INGIN PAKAI SCRIPT YANG HASILKAN PF DI ATAS 0; JADI YANG 3.25 DAN YANG 1.24 DIGABUNG") -- UANG, TrenKonfirmasi-4h
- TC4H_V2_ENABLED = False (script TrenKonfirmasi-4h sebelum v2 kembali: scan lama, exit lama dengan arm tier biasa dan HTF grace, batas tahan 15 candle 4h, AI open/close sesuai config, modal tier $8) dan hard stop K 1.1 -> 1.5 (cap 10,8% tetap). Reclaim add-fund tetap mati (09/11, TRENDCONFIRM_RECLAIM_ADDFUND_MAX_ADDS = 0). QuickBear TrenKonfirmasi-4h tetap mati (13/12)
- Dasar: deal sungguhan sebelum v2 (dibuka sebelum 10/11 14:15): 216 deal, 164W/52L, +108,7%, +$31,43, PF 1,34 (PF 3,25 sebelum 20/09 dan 1,24 20/09-09/11 digabung). v2 sejak deploy 10/11 14:15 tidak menghasilkan satu deal pun. KOREKSI: baris "Sejak v2 (10/11) 2 deal 0W/2L" yang saya tampilkan sebelumnya salah (2 deal itu dibuka 10/11 pagi, sebelum v2)
- Catatan risiko: November (48 deal) -36,5%, PF 0,75, 8 hard stop
- Commit e375e22. Rollback: git tag PRE-tc4h-v1-restore
### dealchart-label-stagger (18/12, Mas Budi: tulisan OPEN dan SEKARANG di Chart Deal saling menimpa) -- tampilan saja
- renderDealCandleSVG: bila garis OPEN dan CLOSE/SEKARANG berdekatan (< 160 px), label OPEN di baris pertama dan CLOSE/SEKARANG di baris kedua; label dekat tepi kanan/kiri diratakan ke dalam supaya tidak terpotong. Ruang bawah chart 26 -> 38 px.
- Commit 512e8de. Rollback: git tag PRE-dealchart-label-stagger

### ct-kind-filter (19/12/2026, Mas Budi: "mau")
- HISTORY > Closed Trades: dropdown baru "Jenis deal": Real/Live + PT (default, tampilan sama seperti sebelumnya), Real/Live saja, PT saja. Pilihan diingat di cookie ct_kind; tombol Reset mengembalikan ke Real/Live + PT.
- Hanya sisi dashboard (JS): baris tabel, kartu ringkasan per strategi, dan kurva equity ikut pilihan. Baris statistik Total/W/L/WR/PnL$ dari server tetap Real/Live (diberi label "Real/Live"); pada "PT saja" diganti hitungan PT (Total, W, L, WR, PnL%, tanpa $) dan kurva equity PT.
- Backend /api/closed_trades tidak berubah. Tidak menyentuh deal, order, atau uang.
- Dibuat dari chat Excel KPI (bukan chat Pacific Grace); chat Pacific Grace diberi tahu.
- Commit: aeff91b

### candidate-chart-buttons (19/12/2026, Mas Budi: "tiap kandidat ... dua tombol tampilkan Chart", semua strategi)
- STRATEGIES > Kandidat Terdekat per Strategi: every candidate row (all strategies in the dropdown, not Akumulasi tables) has a Chart column with 2 buttons: "TradingView" (interval from the strategy name) and "Chart Kandidat" (own candlestick in the deal-chart modal: TF from the name, 60 candles back, one line at the current price, no deal markers).
- Backend: /api/deal_chart accepts optional `tf`; renderDealCandleSVG gets a `plain` mode.
- Commit: 5457c77

### ct-summary-fold (19/12/2026, Mas Budi: "INGIN")
- HISTORY > Closed Trades: per-strategy summary chips (same numbers as Monitor > Performance) are folded by default behind a "Ringkasan per strategi" link; one click opens/closes, remembered in localStorage ct_summary_open. Deal table and equity curve unchanged.
- Commit: 25835f7

### pt-in-history (19/12/2026, Mas Budi: "gimana caranya biar gak salah paham begini?" -> "mau")
- Trigger: Performance row QuickBull-4h showed -11.51% with "Terakhir profit KITEUSDT", while HISTORY showed only a profitable KITE (Hammer). The loss was FF (-12.46% hard stop); paper deals were never listed in HISTORY.
- /api/closed_trades now also returns `paper_trades` (closed paper-test deals since each reset, same set as Performance), tagged PT, no dollars; NOT counted in Total/W/L/PnL$ nor the equity curve; own dashed summary chip "<strategy> PT ... (latihan, tanpa $)".
- /api/strategy_performance rows get `last_win_pct`; the "Terakhir profit" column shows e.g. "KITE +0.95%".
- Commit: d449e8c

### tphold-fraction (18/12/2026, Mas Budi: "dibikin dong bisa pecahan")
- Monitor > Active Deals, Auto TP "Tahan (menit)": input step 1 -> 0.1, jadi bisa isi pecahan (mis. 0,5 = 30 detik). Backend /set_tp_hold sudah float.
- Log/Telegram "TP ARMED ... menunggu konfirmasi X menit" pakai format :g (dulu :.0f -> 0,5 tampil "0").
- Ketelitian: dicek tiap siklus monitor (T2 15 detik).
- Commit: 55485f3

### pb4h-band-x6 (20/12/2026, Mas Budi: "MAU" ganti X dari 4,5% menjadi 6,0% setelah hitung ulang 9 pengecekan) -- UANG
- ATR_BAND_CAP_BY_STRAT panic_bounce_4h: (4.5, 1) -> (6.0, 1): maks 1 deal PanicBounce terbuka dengan ATR 6% sampai 7% (strategi sendiri menolak ATR >= 7%); ATR di bawah 6% tidak dibatasi (tetap maks 3 deal total). Menu TAHAP 2 diperbarui.
- Dasar: 9 pengecekan (scratchpad newstrat/pb_check9.py): 4,5% menang di 3 benih, urutan RSI, 2 dan 3 slot, tanpa 2 kejadian terbesar, tetapi kalah di 4 slot (6,0% +$51,7 vs +$45,7) dan di koin uji (+$32,9 vs tanpa batas +$46,8; 6-6,5% +$51,5); bootstrap 21 kejadian: 4,5% terbaik hanya 58%, batas apa pun lebih baik dari tanpa batas 97%. X 5,5-6,5% dataran mulus ~$30-32.
- Diuji: 5 skenario logika batas pita, py_compile, Jinja parse. Commit: 827d9df. Rollback: git tag PRE-pb4h-band-x6

### pb4h-live-stage2 + pb4h-atr-band-cap (20/12/2026, Mas Budi: "pindahkan [PanicBounce-4h ke LIVE], batasi hanya satu deal berjalan bila ATR% antara X% s/d 7%") -- UANG
- PanicBounce-4h keluar dari LIVE_TO_PAPER dan masuk PAPER_EXIT_ONLY (posisi latihan yang masih terbuka hanya ditutup, tidak dibeli; riwayat latihan 4W/0L tetap dihitung di baris Real/Live). Migrasi config: base_usd 6 -> 30, max_deals 3, strategy_enabled True. STAGE2_FIXED_SLOTS + panic_bounce_4h 3. PB4H_HTF_SIZE_ENABLED False (modal x2 mati), PB4H_SWING_ADD_ENABLED False (tanpa add-fund; uji riset tidak memakainya). REAL_COUNT_SINCE_WIB = 2026-12-20 20:15. Batas rugi harian kini juga menahan scan PanicBounce. Menu TAHAP 2 diperbarui.
- ATR_BAND_CAP_BY_STRAT = {panic_bounce_4h: (4.5, 1)}: maksimal 1 deal PanicBounce terbuka dengan ATR >= 4,5% (strategi sendiri menolak ATR >= 7%); ATR lebih rendah tidak dibatasi. Dicek di ekstrem_supertrend_size_mult() (satu titik untuk semua strategi). Uji 1 menit 385 deal 2022-2026 (scratchpad newstrat/pb_exit.py, pb_band.py), 3 slot, lama tahan nyata (rata-rata 34,7 jam), 300 urutan acak: tanpa batas +$22 (+1,10%/deal, bulan terburuk -$11,3); X 4,5% +$35,3 (+2,26%/deal, latih +2,21 / uji +2,32, 5 dari 5 tahun positif, bulan terburuk -$6,5); X 4,0 +$21,5; 5,0 +$24,9; 5,5 +$29,7; 6,0 +$31,8; 6,5 +$31,1. Hasil antar-X tidak monoton, pengurangan risiko bulan terburuk berlaku di semua X. ATR 4 deal latihan: GRAM 5,72, XRP 4,57, POL 4,00, FET 5,19.
- Diuji: 8 skenario logika batas pita (stub), py_compile, Jinja parse. Commit: 8f615ee. Rollback: git tag PRE-pb4h-live-stage2

### shadow-wl-count (20/12/2026, Mas Budi: "adakan informasi xW/yL berapa Win, berapa Lost")
- Panel Shadow/Paper Test (dan ringkasan strategi): setiap baris kini menampilkan jumlah menang dan kalah, mis. "#10/15 (4W/6L, WR 40%, PF 0.79)". Server mengirim n_win dan n_loss (menang = hasil >0, kalah = hasil <=0, sama dengan dasar WR). Hanya tampilan; hitungan tidak berubah.
- Commit: 4219877. Rollback: git tag PRE-shadow-wl-count

### pf-infinity-label (20/12/2026, Mas Budi: "panic bounce kenapa PF kosong" lalu "MAU")
- Panel Shadow/Paper Test dan ringkasan strategi: PF yang sebelumnya tampil "-" bila strategi punya deal tutup tetapi belum ada deal rugi (total rugi nol, PF tak terhingga; server mengirim null) kini tampil "PF ∞ (belum ada rugi)". "-" tetap dipakai hanya bila belum ada deal tutup. Hanya tampilan; hitungan PF tidak berubah.
- Commit: e6ac80a. Rollback: git tag PRE-pf-infinity-label

### tp-rule-row-sync (20/12/2026, Mas Budi: "pilihnya indikator tapi di baris bawah ada isian angka 1.0, tidak sinkron")
- Active Deals, Auto Take Profit: saat mode "Indikator" tersimpan, kolom angka target ($/%/harga) kini disembunyikan juga saat tabel dirender server (sebelumnya hanya tersembunyi bila dropdown diganti manual, jadi muncul lagi 1.0 setelah refresh). Tombol Susun dan Cek (class tp-rule-only) kini tampil HANYA di mode Indikator; di mode $, % dan Harga disembunyikan. Pengendali onchange dropdown ikut menampilkan/menyembunyikannya.
- Diuji: render Jinja untuk mode rule, usd, pct (kolom angka, kolom aturan, tombol), py_compile, Jinja parse. Commit: 880e079
- Rollback: git tag PRE-tp-rule-row-sync

### activedeals-edit-guard (20/12/2026, Mas Budi: "refresh global mengganggu, saya lagi configure auto take profit jadi hilang")
- Auto-refresh 3 menit tabel Active Deals (setInterval 180000 di _DASH_JS) sekarang DILEWATI selama Mas sedang mengedit: jendela "Susun" terbuka, kursor ada di input/pilihan/textarea dalam #active-deals-content, atau ada perubahan isian di tabel dalam 5 menit terakhir (activeDealsEditingNow()). Angka tetap hidup tanpa menghapus isian. Tombol Refresh manual (per koin dan global) tidak terpengaruh. Tombol "Pakai aturan ini" di Susun kini memakai elemen terkini dan memicu event input.
- Diuji: 10 skenario logika penjaga lolos (node), py_compile, Jinja parse, node --check. Commit: 9771680
- Rollback: git tag PRE-activedeals-edit-guard

### ind-rule-builder (20/12/2026, Mas Budi: "bisa gak kamu buatkan drop down list untuk indicators ... operator ... setuju >= dan <=")
- Tombol "Susun" di sebelah "Cek" (Auto Take Profit pilihan Indikator di tabel Active Deals, dan Auto Sell Asset): membuka jendela dropdown untuk menyusun aturan indikator (sisi kiri, operator, sisi kanan). Hasilnya HANYA mengisi teks aturan yang sudah ada; Cek, Save, dan mesin aturan tidak berubah. Indikator: HARGA, EMA, SMA, BB Atas/Basis/Bawah, BB %B (0.00), RSI, Stoch %K/%D, CCI, Williams %R, MACD histogram, Supertrend, Keltner Atas/Bawah, Resistance.
- ind_rules.py: operator baru >= dan <= (EQ tidak dipasang karena nilai indikator berkoma hampir tidak pernah persis sama), indikator baru RES(N,tf) = high tertinggi N candle tertutup sebelumnya (candle berjalan tidak dihitung; maks 299 candle). Aturan tetap hanya menembak saat MENYILANG baru.
- Diuji: parse operator dan RES (batas sama dengan >=/<= benar), JS dicek node --check, Jinja parse OK. Commit: fb40c84
- Rollback: git tag PRE-ind-rule-builder

### autotp-label (18/12/2026, Mas Budi: "agar ganti tulisannya jadi Auto Take Profit")
- Monitor > Active Deals, kolom AUTO TP: label checkbox "Auto TP aktif" diganti "Auto Take Profit aktif" (revisi Mas Budi, awalnya "Auto Take Profit"). Hanya teks, logika TP tidak berubah.
- Commit: 4a811d8, 245adbe

### destroy-turnpoint (17/12, Mas Budi: "destroy saja strategi itu closed deals nya TurningPoint-4h") -- data dihapus permanen
- TurningPoint-4h dijadikan XP: TP_ENABLED False (scanner berhenti), masuk get_terminated_strategies dan PAUSED_HIDDEN_STRATEGIES, keluar dari LIVE_TO_PAPER; baris di menu TAHAP 2 (Latihan) dihapus. Migrasi sekali jalan destroy_turnpoint_20261217 menghapus permanen semua posisi latihan (terbuka dan tertutup, 9 tutup: 8W/1L, sekitar +0,37%) dari paper_test.json, setelan di strategy_config.json, penanda email, dan baris CSV bila ada.
- Dasar: uji 1 menit 798 deal 2022-2024 (scratchpad osc4/tp_af_sim.py) dengan exit bot (QuickBear X=3%): tanpa add-fund -0,43%/deal PF 0,77; semua varian QuickBull add-fund tetap negatif dan rugi terburuk -24,6%.
- Commit f494374. Rollback kode: git tag PRE-destroy-turnpoint (data yang sudah dihapus tidak kembali)

### wk-live-incl-pt (17/12, Mas Budi: "saya lebih suka LIVE nya tetap pakai 4W/0L") -- tampilan saja
- Baris Real/Live Wyckoff-Spring-4h di Performance kini MELANJUTKAN catatan latihan: deal latihan (dihitung sejak reset terakhirnya, dolar pada base $6) + deal Real/Live yang dibuka sejak 17/12 17:46 (REAL_COUNT_SINCE_WIB). Sub-baris terpisah "riwayat latihan PT" dihapus karena sudah digabung. 3 deal Real/Live lama (2W/1L) tetap tidak dihitung dan tetap ada di CSV.
- Commit 76c692d. Rollback: git tag PRE-wk-live-incl-pt

### wk-live-count-reset (17/12, Mas Budi: "di LIVE ini reset aja deh ke 0W/0L") -- tampilan saja
- REAL_COUNT_SINCE_WIB = {wyckoff_spring_4h: 2026-12-17 17:46:00}: csv_progress() untuk Wyckoff hanya menghitung deal Real/Live yang DIBUKA sejak Wyckoff masuk Tahap 2, jadi baris Real/Live mulai 0W/0L. 3 deal Real/Live lama (2W/1L) TIDAK dihapus dari CSV: tetap ada di History dan PAJAK, hanya tidak dihitung. Sub-baris "riwayat latihan PT" tetap tampil.
- Commit 7503f46. Rollback: git tag PRE-wk-live-count-reset

### wk-pt-history-row (17/12, Mas Budi: "tadi Wyckoff 4W/0L, begitu diubah ke LIVE jadi 2W/1L") -- tampilan saja
- Setelah Wyckoff-Spring-4h jadi Real/Live, baris utamanya di Performance menghitung riwayat Real/Live di CSV (3 deal lama: 2W/1L), bukan lagi data latihan. Data latihan tidak hilang (paper_test.json); kini ditampilkan sebagai sub-baris "(riwayat latihan PT)" di bawah baris Real/Live untuk strategi di PAPER_EXIT_ONLY.
- Commit 0eaf010. Rollback: git tag PRE-wk-pt-history-row

### wyckoff-live-stage2 + wk-af-green-only (17/12, Mas Budi: "wyckoff masukkan LIVE dan re-addjust settingan tahap 2" + "MAU" untuk add-fund hijau +2% saja) -- UANG
- Wyckoff-Spring-4h keluar dari LIVE_TO_PAPER -> Real/Live Tahap 2: migrasi base_usd 6 -> 30, max_deals 3, strategy_enabled True; WK_HTF_SIZE_ENABLED False (modal x2 HTF dimatikan); EKSTREM_MAX_CONCURRENT_BY_STRAT['wyckoff_spring_4h'] = 1; STAGE2_FIXED_SLOTS + wyckoff 3 (batas deal gabungan 4+3+3+10 = 20, eksposur = saldo). Posisi latihan yang masih terbuka saat dialihkan (ONDO, IMX, WBTC) tetap ditutup oleh pengecek exit latihan (PAPER_EXIT_ONLY), tidak pernah dibeli. Batas rugi harian kini juga menahan scan Wyckoff.
- Add-fund Wyckoff: jalur "turun 3% lalu kembali ke harga beli" dibuang (keluar dari RECLAIM_AF_STRATS); hanya wk_addfund_check (candle 4h hijau tutup >= +2% di atas harga beli dalam 24 jam, 1x base = $30 sekali). Latihan mendapat salinan aturan yang sama. Uji 1 menit 325 deal (scratchpad newstrat/wyck_af_vs_qbull.py): hijau +2% saja +2,60%/deal, +1,73% per $, PF 1,90, latih +2,21 / uji +3,03, terburuk -15,8%, 5/5 tahun; dua jalur +1,66% per $, terburuk -20,2%; QuickBull maksimal +1,42% per $, 4/5 tahun.
- Exit tidak berubah: hard stop tier x1,1, arm 5,5x, impas setelah +5% (keluar +0,5%), QuickBear X=3%, tahan 15 candle 4h, tanpa AI. Menu TAHAP 2 diperbarui.
- Commit 58aae28. Rollback: git tag PRE-wk-af-green-only (sebelum kedua perubahan)

### wording-real-live (17/12, Mas Budi: "jangan pernah pakai kata 'uang asli', pakainya 'Real/Live'" lalu "saya minta") -- tampilan saja
- Semua tulisan "uang asli" di binance_screener.py (teks dashboard, menu TAHAP 2, label Performance "riwayat ... dulu", tooltip lencana R/AT, pesan log, dan komentar) diganti "Real/Live" ("tanpa/bukan uang asli" -> "bukan Real/Live", "membeli dengan uang asli" -> "membeli secara Real/Live"). Tidak ada aturan atau angka yang berubah.
- Commit da1a069. Rollback: git tag PRE-wording-real-live

### nearmiss-dropdown-count (16/12, Mas Budi: "kasih clue ... ada kandidat sejumlah berapa") -- tampilan saja
- Tiap pilihan di dropdown Kandidat Terdekat menampilkan jumlah kandidat di belakang nama strategi ("🟡 N kandidat"), ditambah "✅ N lolos penuh" bila ada koin yang memenuhi semua syarat. Strategi tanpa kandidat hanya menampilkan namanya. Angka ikut diperbarui saat tombol Refresh ditekan.
- Commit 42b0b86. Rollback: git tag PRE-nearmiss-dropdown-count

### nearmiss-dropdown (16/12, Mas Budi: "jangan berupa kolom memanjang, ganti jadi drop down list") -- tampilan saja
- Menu STRATEGIES, "Kandidat Terdekat per Strategi": deretan tombol strategi yang memanjang (scroll ke samping) diganti dropdown "Strategi:". Tombol lama tetap ada tapi disembunyikan (logika pilih/refresh/ingat pilihan memakai tombol itu); dropdown dan tombol selalu sinkron.
- Commit d6a111a. Rollback: git tag PRE-nearmiss-dropdown

### idle-earn-off (16/12, Mas Budi: "disable earn kamu saja") -- UANG (tempat parkir USDT bot)
- IDLE_EARN_ENABLED = False: bot berhenti menyapu USDT Spot sub akun ke Simple Earn (APR 1,26%, sekitar $4/thn pada ~$330). USDT yang sudah ada di Earn sub akun (330,06 saat dicek 16/12) tetap di sana sampai dibutuhkan: ensure_spot_usdt() tetap menarik otomatis sebelum order/add-fund, dan saldo bot (wallet_equity_usd) tetap menghitungnya. Penarikan sisa Earn ke Spot menunggu persetujuan Mas Budi.
- Commit a920153. Rollback: git tag PRE-idle-earn-off

### equity-incl-sub-earn (16/12, Mas Budi: Monitor "Sisa USDT $30,01" padahal sub akun $446 -> "bereskan ini") -- UANG (batas eksposur dan buffer kas)
- Penyebab: fitur idle-earn bot (IDLE_EARN_ON_SUB, sejak 20/11) memindahkan USDT Spot sub akun di atas buffer kas ke Simple Earn sub akun tiap 5 menit; 400,54 USDT setoran 16/12 tersapu ke Earn. Bot tetap bisa memakai uang itu (ensure_spot_usdt() menarik dari Earn sebelum order), tetapi wallet_equity_usd() hanya menghitung Spot + deal, sehingga buffer (25% ekuitas) turun ke $30 dan batas eksposur Tahap 2 (= ekuitas) jatuh ke batas lama (~$140).
- Perbaikan: wallet_equity_usd() menambahkan USDT bot di Earn sub akun (sub_earn_usdt_total(), cache 60 detik). Monitor "Sisa USDT (blm terpakai)" kini menampilkan total + rincian Spot dan Earn (dengan tooltip). Efek: buffer kas di Spot naik ke sekitar 25% ekuitas (~$110) lewat refill otomatis dari Earn; batas eksposur kembali sebesar saldo.
- Commit b5c5d11. Rollback: git tag PRE-equity-incl-sub-earn

### tc4h-qbull-af (16/12, Mas Budi: "saya gak mau Tanpa add-fund" -> pilih "turun 1,5% SETUJU, terapkan") -- UANG
- TrenKonfirmasi-4h (V4, $30) mendapat add-fund QuickBull: setelah harga turun >= 1,5% di bawah harga beli awal, begitu 3 candle 3 menit hijau berturut-turut + candle berjalan hijau (semua setelah deal dibuka) -> +$5,25 sekali (RECLAIM_AF_BULL['trend_confirm_4h'] = (3, 3), RECLAIM_AF_LIVE_EXTRA['trend_confirm_4h'] = (1.5, 5.25)). Setelah add-fund harga rata-rata baru, hard stop dan QuickBear X=1% dihitung dari rata-rata itu.
- Dasar: uji 1 menit 1.365 sinyal V4 2022-2026 tanpa AI, exit QuickBear X=1% tanpa trailing (scratchpad reclaim3/tc4h_qbull_step05.py), turun 1..5% kelipatan 0,5%: 1,5% terbaik di antara varian add-fund (-0,15%/deal, PF 0,93, menang 74%, latih +0,06 / uji -0,38, terburuk -13,1%); tanpa add-fund -0,13%/deal, terburuk -11,0%. Menu TAHAP 2 bagian 2 dan 6 diperbarui.
- Commit f1333b5. Rollback: git tag PRE-tc4h-qbull-af

### tc4h-qb-only (16/12, Mas Budi: "Mau saya ganti exit TrenKonfirmasi-4h menjadi QuickBear X=1% tanpa trailing" -> "MAU") -- UANG
- TrenKonfirmasi-4h (V4, uang asli $30) tidak lagi meng-arm trailing (termasuk arm dini BB-Upper): flag TC4H_QB_ONLY menahan blok arm di thread2_monitor. Exit = QuickBear X=1% (3 candle 3 menit turun berturut-turut + candle berjalan turun, cek harga akhir >= entry + fee + 0,3%), hard stop K1,5 maks 10,8%, batas 15 candle 4h; AI close tetap. Migrasi sekali jalan: quickbear ON, quickbear_x_pct 1.0. Deal yang sudah armed sebelum patch (bila ada) tetap memakai trailing-nya.
- Dasar: uji 1 menit 1.365 sinyal V4 2022-2026 tanpa AI (scratchpad reclaim3/tc4h_qb_vs_trail.py): trailing -0,25%/deal PF 0,80 menang 60% vs QuickBear saja X=1% -0,13% PF 0,93 menang 73%; latih +0,05 vs -0,11, uji -0,34 vs -0,40; 4 dari 5 tahun lebih baik (2022 -0,90 vs -0,09); hard stop 7% -> 13%. Tetap negatif per dolar tanpa AI. Menu TAHAP 2 bagian 3 dan 5 diperbarui.
- Commit c236811. Rollback: git tag PRE-tc4h-qb-only (TC4H_QB_ONLY=False, quickbear tc4h False di Control)

### tgcalm-stage2 (16/12, Mas Budi: '"calm tidak" ini saya salah beri keputusan' lalu "MAU") -- UANG
- TG-CalmOverbought-4h masuk Tahap 2: base_usd 6 -> 30, max_deals 3 (migrasi sekali jalan tgcalm_*_20261216); STAGE2_FIXED_SLOTS = {trend_confirm_4h: 4, tg_calm_4h: 3} (batas gabungan = 7 + 10, eksposur = saldo). Aturan lain tidak berubah: batas 1 Ekstrem, QuickBear X=3% (3 menit), add-fund QuickBull (turun >= 1%, 3 candle 10 menit) $5,25 sekali, arm 5x tier, hard stop K1,1, tahan 15 candle 4h, tanpa AI, tanpa gerbang BTC.
- Dasar: live 10 deal (6W/4L, -5,55% / +$0,79); bila batas 1 Ekstrem diterapkan +16,3..+19,8% (7-8 deal); backtest 439 deal +1,35%/deal, +2,88% dengan add-fund QuickBull, 5/5 tahun positif. Batas Ekstrem belum teruji live. Menu TAHAP 2 diperbarui (baris TG-Calm di tabel Open deal).
- Commit 36bca73. Rollback: git tag PRE-tgcalm-stage2 (nilai lama di config: base 6)

### three-to-pt (16/12, Mas Budi: "saya gak mau deh yang Real tapi sama sekali belum ada performance Win masuk Tahap 2, malah biarkan ... main dulu di PT") -- UANG (mengurangi risiko)
- KeltnerBreak-12h (brkX2_12h_closed), KeltnerBreak-1D (kb1d) dan TG-BTCSurge-4h (tg_surge_4h) dialihkan dari uang asli ke latihan (PT): masuk LIVE_TO_PAPER, scanner tetap jalan, open_deal_with_sizing() mencatat posisi latihan (maks 5 bersamaan, 1 per koin, cooldown 8 jam). Hitungan latihan mulai 0/15. Tidak ada deal uang asli yang sedang berjalan untuk ketiganya (0 berjalan saat dialihkan).
- Gerbang masuk yang biasanya berjalan belakangan di open_deal_with_sizing() (saringan kualitas KeltnerBreak-12h termasuk BTC Supertrend 1D, batas 1 deal Ekstrem) kini dijalankan dulu sebelum posisi latihan dicatat; batas Ekstrem juga menghitung posisi latihan. Exit latihan: hard stop tier, trailing, BTC-dump, QuickBear (sesuai centang), batas tahan (KeltnerBreak-12h 120 jam, KeltnerBreak-1D 120 jam, TG-BTCSurge-4h 60 jam). TIDAK disimulasikan di latihan: add-fund, potong 48 jam dan pantau menit 5/10 KeltnerBreak-12h, AI close.
- Migrasi sekali jalan: base_usd 30 -> 6 (ketiganya), max_deals KeltnerBreak-12h 4 -> 2, KeltnerBreak-1D 4 -> 3 (TG-BTCSurge-4h tetap 3). STAGE2_FIXED_SLOTS tinggal TrenKonfirmasi-4h (4). Tahap 2 uang asli = TrenKonfirmasi-4h V4 saja (base $30). TG-CalmOverbought-4h tetap uang asli $6 di luar Tahap 2.
- Alasan: ketiganya belum punya satu pun deal uang asli (basis hanya simulasi; TG-BTCSurge-4h simulasi live ambang +5% hanya +0,92%/deal dengan tahun negatif). Menu TAHAP 2 diperbarui; Performance menampilkan baris latihan KeltnerBreak-12h menggantikan baris "semua riwayat" yang kosong.
- Commit a228cab. Rollback: git tag PRE-three-to-pt (nilai lama di config: base 30, slot 4/4/3 — hapus kunci migrasi *_20261216 bila perlu mengulang)

### rename-panicbounce (16/12, Mas Budi: "ganti saja deh jadi PanicBounce") -- tampilan saja
- Nama tampilan strategi key panic_bounce_4h diganti dari "PantulanPanik-4h" menjadi "PanicBounce-4h" di seluruh kode (label Control/Performance/Monitor/Closed Trades, kandidat terdekat, scan blockers, heartbeat, dropdown Manual Scan, pesan Telegram dan log, menu TAHAP 2). Key internal panic_bounce_4h, data deal latihan, dan semua aturan TIDAK berubah. Catatan lama di mindmap ini yang menyebut "PantulanPanik" tetap sebagai riwayat. Snapshot scan_blockers.json lama berlabel PantulanPanik-4h tidak ditampilkan lagi (whitelist), yang baru muncul setelah scan berikutnya.
- Commit c37f765. Rollback: git tag PRE-rename-panicbounce

### stage2-base30 (15/12, Mas Budi: "saya tidak mau gunakan 1.5% dari saldo ... base order antara usdt 30-50" lalu "mau" untuk $30 / maks 4) -- UANG, langsung berlaku setelah deploy
- Tahap 2 diganti: base TETAP $30 per deal (bukan 1,5% saldo; PCT_SIZING_ENABLED tetap False) untuk 4 strategi uang asli, slot (max_deals) KeltnerBreak-12h 4, KeltnerBreak-1D 4, TrenKonfirmasi-4h 4, TG-BTCSurge-4h 3. Lewat migrasi sekali jalan di apply_one_time_config_migrations() (base_usd 6->30; max_deals 2/3/3/3 -> 4/4/4/3), jadi Mas masih bebas mengubahnya di Strategy Control. KeltnerBreak-12h tier Aktif x3 = $90. Add-fund KeltnerBreak-1D dan TG-BTCSurge-4h tetap $5,25; add-fund KeltnerBreak-12h (isi sampai total $24) tidak menyala lagi karena modal sudah di atas $24 (log "tidak ada yg perlu ditambah"). Batas rugi harian ($17,5) dan mingguan tidak diubah.
- Batas gabungan dilonggarkan lewat STAGE2_FIXED_ENABLED: eksposur gabungan = saldo, jumlah deal gabungan = 4+4+4+3+10 = 25. Menu TAHAP 2 diperbarui.
- Dasar: simulasi 15/12 (scratchpad portfolio/base3050.py, 3 strategi, saldo $400, tanpa add-fund dan TG-BTCSurge-4h): $30 x 4 = +11,7%/thn, penurunan realisasi 18,5%, terburuk 23,1%, 2025 -15,5%. Menggantikan opsi B (slot 20) yang sempat dipasang tetapi saklarnya tidak pernah dinyalakan.
- Commit 52e2cd3. Rollback: git tag PRE-stage2-base30 (nilai lama di config: base 6, max_deals 2/3/3/3; hapus kunci migrasi *_20261215 di config_migrations_done.json bila perlu menjalankan ulang)

### perf-status-badge (15/12, Mas Budi: "kenapa 3 strategi ini tidak ada statusnya apakah PT, Real, AT, X atau XP") -- tampilan saja
- Panel Performance (Monitor) dulu hanya memberi tanda "PT" pada strategi latihan; strategi uang asli tidak punya tanda apa pun. Sekarang SETIAP baris strategi utama punya lencana status yang sama dengan panel Control: R (aktif uang asli), PT (latihan), AT (aturan), X (mati sementara), XP (mati permanen). Server mengirim field "kind" per baris di /api/strategy_performance (XP dari get_terminated_strategies, X dari is_strategy_enabled, PT dari LIVE_TO_PAPER/PAPER_ONLY_OLD/paper, AT rule_triggered, selain itu R). Sub-baris (aturan sekarang, riwayat uang asli dulu) tidak diberi lencana.
- Commit 32e2266. Rollback: git tag PRE-perf-status-badge

### stage2-option-b (15/12, Mas Budi: "B") -- UANG (hanya bila saklar tahap 2 dinyalakan; saklar masih MATI)
- Tahap 2 bertahap per strategi: slot 20 hanya untuk KeltnerBreak-12h dan KeltnerBreak-1D; TrenKonfirmasi-4h (V4) dan TG-BTCSurge-4h tetap nilai Control (3). Latihan PantulanPanik/Wyckoff tetap 20 seperti sebelumnya (tanpa uang). Dict baru PCT_SIZING_MAX_DEALS_BY_STRAT + fungsi pct_slot_cap(); semua tempat yang dulu memakai PCT_SIZING_MAX_DEALS (KB12h/TC4h/KB1D/TG/PB/Wyckoff/manual open) memakainya. Batas gabungan = jumlah slot per strategi + 10 (= 96), eksposur tetap sebesar saldo.
- Base tetap max($6, 1,5% saldo) = $6 pada saldo $400. PCT_SIZING_ENABLED TETAP False: dengan saklar mati semua strategi tetap 3 slot (diuji: OFF 3/3/3/3, ON 20/20/3/3). Menu TAHAP 2 diperbarui. Saklar dinyalakan hanya setelah Mas Budi bilang.
- Commit 6bcdf06. Rollback: git tag PRE-stage2-b-slots

### paper-chart-buttons (14/12, Mas Budi: "memungkinkan dong paper test ... diadakan tombol chart seperti pada LIVE" lalu "Mau") -- tampilan saja
- Panel Monitor "Shadow / Paper Test": tiap strategi latihan yang punya deal dapat tautan "lihat deal" yang membuka daftar deal berjalan + tutup (50 terakhir) dengan kolom Chart berisi tombol TradingView dan Chart Deal (modal yang sama dengan Closed/Active Deals: candle timeframe strategi, marker Base/Average/Close atau Entry/SEKARANG). Deal berjalan memakai harga sekarang (last_price, cache 20 detik di /api/shadow_fwdtest_status), deal tutup memakai harga keluar dan jam tutup yang tersimpan.
- Server: /api/shadow_fwdtest_status mengirim "paper": true, open + last_price, closed 50 terakhir (sebelumnya 10). Tidak menyentuh aturan strategi atau uang.
- Commit e50518e. Rollback: git tag PRE-paper-chart-buttons
### turnpoint-4h (14/12, Mas Budi: "pt DULU", nama TitikBalik-4h dalam bahasa Inggris, "add fund gunakan QuickBull dan exit gunakan QuickBear", "maksimal slot deal ... 20") -- strategi latihan baru (PT, tanpa uang)
- Strategi baru 'turnpoint_4h' "TurningPoint-4h" (PT, counter 0/15): tiap candle 4h tertutup (+2 menit) buka posisi latihan untuk koin yang lima kondisinya BARU terpenuhi (candle sebelumnya belum): Stoch(14,3,3) K<D<20; RSI14<RSI-MA(14) dan RSI<30; CCI14<CCI-MA(14) dan CCI<-100; Williams %R(14)<-80; BB %B(20,2)>-0,1; volume 24 jam >= $2 juta. Tanpa daftar pantau, tanpa AI, tanpa gerbang BTC (indikator BTC hanya dicatat).
- Add-fund: QuickBull sekali per deal (turun >= 1% lalu 3 candle 3 menit hijau + candle ke-4 hijau), lewat RECLAIM_AF_STRATS/RECLAIM_AF_BULL (3,3) dan RECLAIM_AF_PAPER_DIP (1%). Exit: QuickBear X=3% (default QuickBear menyala untuk strategi baru) di samping hard stop tier standar, trailing standar, tahan maks 15 candle 4h. Maks 20 posisi latihan bersamaan (LIVE_TO_PAPER_MAX_DEALS, strategi latihan lain tetap 5).
- Uji lama (scratchpad osc4/osc_strat.py, simulasi 4h 244 koin 2017-2026, exit tier standar, fee 0,2%, tanpa QuickBull/QuickBear): 11.095 deal, +0,42%/deal, PF 1,22, menang 72,4%, latih +0,47 / uji +0,36, positif tiap tahun; masuk di candle acak dengan exit sama +0,63%, jadi syarat masuknya BELUM terbukti lebih baik dari acak. Uji ketepatan masuk (naik 1xATR dulu dalam 48 jam) 48,2% vs acak 48,8%.
- Semua peta label/panel (Control, Performance, Monitor, Closed Trades, heartbeat, kandidat terdekat, menu TAHAP 2 bagian Latihan) diperbarui mengikuti pola QuickBull-4h. Thread T-TP.
- Commit 904eeee. Rollback: git tag PRE-turnpoint-4h
### tahap2-menu (13/12, Mas Budi: "jadikan sebuah menu deh di web") -- tampilan saja
- Menu baru "TAHAP 2" di baris tab dashboard (data-tab="tahap2"): ringkasan peserta tahap 2, tabel open deal, add-fund, armed trailing/hard stop/batas tahan, early exit, QuickBear, QuickBull, performa (deal, W, L, PF, profit), daftar latihan, ditambah tabel "Status konfigurasi sekarang" yang diambil langsung dari /api/strategy_config. Isi tabel statis per 13/12/2026 (perlu diperbarui manual bila aturan berubah); tidak ada data atau perilaku trading yang diubah
- Commit e0ff549. Rollback: git tag PRE-tahap2-menu
### tc4h-v4-live-and-v2-paper (13/12, Mas Budi: "Mulai dua-duanya") -- UANG (V4 live) + strategi latihan baru (v2 PT)
- TrenKonfirmasi-4h live = versi V4 (20-26/09; TC4H_V4_MODE = True, TC4H_V2_ENABLED tetap False): gerbang BTC 12H+1D hijau dipakai lagi, gerbang ATR>2,4 tidak dipakai, arm tier Ekstrem 3,5% (bukan 1,75%), modal flat = base (tahap 2: 1,5% saldo, tanpa tambahan $2), tanpa add-fund/impas/QuickBear; AI open/close menyala; hard stop K1,5 batas 10,8%; tahan 15 candle 4h. Live V4 dulu: 37 deal, 29W/8L, PF 2,14, +37,5%, +$13,66; uji ulang 1 menit aturan saja -0,25%/$ PF 0,80 (keyakinan sedang-rendah)
- Strategi baru latihan 'tc4h_v2' "TrenKonfirmasi-4h v2" (PT, counter 0/15, tanpa uang): aturan v2 (BTC Supertrend 1D naik, tembus Keltner 4h dari candle tertutup, ATR<7%, RSI<65, RVol<3, Supertrend 1D koin naik; satu scan tiap candle 4h tertutup), exit latihan: hard stop tier x1,1, trailing arm 6x tier, tahan 20 candle 4h, tanpa AI/add-fund/QuickBear; maks 5 posisi latihan; thread T-TC4HV2P. Backtest 1 menit v2: 842 deal, +1,35%/deal, 5/5 tahun positif, belum pernah ada deal live
- Semua peta label/panel (Control, Performance, Monitor, Closed Trades, heartbeat, gerbang BTC, kandidat terdekat) diperbarui mengikuti pola QuickBull-4h
- Commit 36e6aa1. Rollback: git tag PRE-tc4h-v4-and-v2-paper
### tgcalm-out-stage2 (13/12, Mas Budi: "IYA DEH, KELUARKAN") -- UANG (hanya ukuran/slot), TG-CalmOverbought-4h
- TG-CalmOverbought-4h dikeluarkan lagi dari daftar tahap 2 (PCT_SIZING_STRATS): tetap $6 flat dan maks 3 deal (config) saat tahap 2 dinyalakan; alasan: hasil live 6W/4L -22,4% PF 0,55. Tahap 2 awal = KeltnerBreak-12h, KeltnerBreak-1D, TrenKonfirmasi-4h, TG-BTCSurge-4h (+ PantulanPanik-4h dan Wyckoff-Spring-4h bila kelak live)
- Commit 82579b9. Rollback: git tag PRE-tgcalm-out-stage2
### perf-rank-by-history (13/12, Mas Budi: "uabh" = ubah) -- tampilan saja, panel Performance
- Baris utama yang belum punya rating (counter latihan 0/15) kini diurutkan memakai rating sub-baris "riwayat uang asli dulu"-nya (brkX2-4h 65, Wyckoff 25, Hammer 22). Angka rating yang tampil tidak berubah, hanya posisi urutan. Tidak ada data diubah
- Commit a765444. Rollback: git tag PRE-perf-rank-by-history
### perf-htf-dup-hide (13/12, Mas Budi: "kalau emang rangkap agar hilangkan salah satunya") -- tampilan saja
- Wyckoff-Spring-4h: baris "riwayat uang asli dulu" dan "lolos cek HTF 1D, modal x2" menampilkan 3 deal yang sama (+0,57%, -$1,41). Sekarang sub-baris HTF disembunyikan kalau semua deal uang asli jatuh di satu mode HTF (angkanya persis sama dengan baris riwayat). Tidak ada data dihapus
- Commit db18a57. Rollback: git tag PRE-perf-htf-dup-hide
### bx4h-old-formula-wyckoff-purge (13/12, Mas Budi: pilih "Rumus lama sebelum 03/10" + "wyckoff yang -19.67% dan yang -20.24% juga hilangkan hapus destroy datanya") -- brkX2-4h latihan (PT) dan Wyckoff-Spring-4h
- brkX2-4h: rumus entry lama sebelum 03/10 dikembalikan (revert commit 0c40979 untuk fungsi entry): 8 syarat (Supertrend, MACD, ATR 2-7%, Volume, Stoch, RSI 40-70, perubahan dari open, jarak >= +5% ke EMA20) + HTF 12h + scan hanya menit 5-60 candle 4h. Riwayat uang asli: sebelum 03/10 34W/5L +66,5%, sejak 03/10 5W/6L -13,2% (total 39W/11L +53,3%). Tetap latihan (PT), tanpa uang. Exit tidak diubah (hard stop K0,30, BTC-dump, dst.). Gerbang AI di latihan tetap mati (PT murni aturan, 06/12). Gerbang "breakout telat >= 75% candle" (15/10) ikut hilang karena bagian rumus Keltner. Cek harga sebelum beli diganti jarak ke EMA20 >= 5% (bukan level Keltner). Semua posisi latihan sudah dihapus, hitungan dari 0
- Wyckoff-Spring-4h: 4 deal uang asli "tidak lolos cek HTF" (BEAMX +3,68, ETH -8,45, BNB -7,46, LTC -8,01; 1W/3L, -20,24%) dihapus permanen dari CSV; baris "riwayat uang asli dulu" (-19,67%, 7 deal) kini hanya 3 deal lolos HTF (+0,57%). Data latihan tidak disentuh
- Commit 657c18f. Rollback kode: git tag PRE-bx4h-old-formula
### kb12h-add24-qb-ai-bx4h-reset (13/12, Mas Budi: "ke usdt 24" + "OK BAIK" + "OK" + "hapus hilangkan destroy") -- UANG, KeltnerBreak-12h dan TrenKonfirmasi-4h; brkX2-4h latihan
- KeltnerBreak-12h add-fund: total target modal $60 -> $24 dan maksimal 3 kali tambah -> 1 kali (SMALLSTART_FULL_TARGET_USD['brkX2_12h_closed'] = 24, KB12H_RECLAIM_ADDFUND_MAX_ADDS = 1). Pemicu (reclaim EMA20 1 jam) tidak berubah. Uji dompet $410 tahap 2 (pemicu pendekatan): target $60 turun terdalam -21,1% / rugi satu deal -$12,81; $24: -17,3% / -$5,25; tanpa add-fund -13,1%; untung/thn +14,4..15,2% (selisih dalam kebisingan)
- QuickBear TrenKonfirmasi-4h dimatikan (uji 1 menit: menutup 1-5% deal, -0,08 poin per deal); QuickBear KeltnerBreak-12h tetap mati (menyalakannya -1,0..-3,0 poin per deal)
- AI open KeltnerBreak-12h dimatikan (sejak 30/11: disetujui AI n=32 rata-rata -5,20%, ditolak n=15 -0,97%); AI close tetap. Catatan: AI TrenKonfirmasi-4h memang sudah dipaksa mati di kode (v2 aturan murni) walau centang dashboard terlihat ON
- brkX2-4h latihan: semua posisi latihan (2W/15L) dihapus permanen, hitungan mulai dari 0 (migrasi reset_brkx2_4h_paper_all_20261213); riwayat uang asli 39W/11L tidak disentuh
- Commit cfe629b. Rollback kode: git tag PRE-kb12h-add24-qb-ai-bx4h
### pb4h-realmoney-purge (13/12, Mas Budi: "yang di-KEEP hanya 21.46% dari 100% 4W/0L, data lainnya hilangkan dari text atau file apapun") -- PantulanPanik-4h
- Hapus permanen 9 baris deal uang asli PantulanPanik-4h dari trades_forwardtest.csv (sekali jalan lewat migrasi purge_pb4h_realmoney_20261213; Drive ikut tersinkron di siklus berikutnya): UNI, WIF, HOME, SKY, APT, BONK, ASTER, LUNC, DASH (6W/3L). Sub-baris Performance "riwayat uang asli dulu", "sebelum ada cek HTF", "lolos cek HTF 1D, modal x2", "tidak lolos HTF, modal biasa" otomatis hilang (baris kosong disembunyikan)
- Data latihan (paper_test.json, counter #4/15, 4W/0L, +21,46%) TIDAK disentuh
- Commit 2c976be. Rollback kode: git tag PRE-pb4h-realmoney-purge (data CSV yang sudah dihapus tidak kembali)
### tg-quickbull-af-stage2 (13/12, Mas Budi: "SETUJU" + "masukkan TG-CalmOverbought-4h dan TG-BTCSurge-4h ke daftar tahap 2") -- UANG, TG-CalmOverbought-4h dan TG-BTCSurge-4h
- Pemicu add-fund ($5,25, sekali, setelah turun >= 1%) diganti dari "kembali ke harga beli" ke QuickBull (RECLAIM_AF_BULL): TG-Calm 10 menit x 3 candle hijau + candle berjalan, TG-Surge 3 menit x 3 candle. KeltnerBreak-1D tetap "kembali ke harga beli"; KeltnerBreak-12h dan TrenKonfirmasi-4h tidak berubah
- Variasi diuji 1 menit 2022-2026 (LTF 1/3/5/10/15 menit x 2/3/4 candle x turun 1/2/3%): kembali ke harga beli +0,77 (Calm) / +1,04 (Surge) per deal; QuickBull turun 1% hampir semua variasi lebih baik (Calm +0,58..+1,54, Surge +1,07..+1,49). Pilihan Calm 10m x 3 (+1,54, Latih +1,88 / Uji +1,10, semua tahun positif); Surge 3m x 3 (+1,48, Latih +1,67 / Uji +1,21)
- Tahap 2 (masih MATI sampai PCT_SIZING_ENABLED = True): PCT_SIZING_STRATS ditambah tg_calm_4h dan tg_surge_4h -> base 1,5% saldo (min $6), maks 20 deal per strategi (thread_tg_scan dan buka manual ikut). Simulasi $410: +13,6% -> +14,8%/thn, turun terdalam -11,7% -> -12,3%
- Rollback: git tag PRE-tg-qbull-af-stage2. Status: commit 39f1650.
### ekstrem-cap-live4 (13/12, Mas Budi: "MAU TAMBAHKAN INI") -- UANG (hanya membatasi open), KeltnerBreak-1D, TG-CalmOverbought-4h, TG-BTCSurge-4h, TrenKonfirmasi-4h
- Maksimal 1 deal tier Ekstrem (ATR >= 7%) terbuka bersamaan per strategi (EKSTREM_MAX_CONCURRENT_BY_STRAT, dicek di ekstrem_supertrend_size_mult sebelum order beli; alasan blokir tercatat di log [SIZING]). KeltnerBreak-12h tetap pakai aturan sendiri (kb12h-ekstrem-max1)
- Uji 1 menit 2022-2026 (tahap 2, dompet $410, 5 strategi): hanya TG-Calm punya deal Ekstrem (71 dari 439, rata-rata +0,58%, hard stop 55%); batas maks 1 menolak 4 deal (rata-rata -5,2%), untung +13,9% -> +14,0%/thn, turun terdalam sama (-11,6%). Batas tier Volatile DITOLAK: untung +13,9% -> +8..11%/thn (deal Volatile yang ditolak rata-rata +1,3%)
- Rollback: git tag PRE-ekstrem-cap-live4. Status: commit 8fc9a4b.
### reclaim-af-3live (13/12, Mas Budi: "OK TAMBAHKAN" + pilih $5,25) -- UANG, add-fund live untuk KeltnerBreak-1D, TG-CalmOverbought-4h, TG-BTCSurge-4h
- Pemicu: harga sempat turun >= 1% di bawah harga beli awal lalu naik lagi ke >= harga beli awal -> tambah $5,25 satu kali per deal (RECLAIM_AF_LIVE_EXTRA, memakai reclaim_af_step + execute_add_fund yang sama dengan Hammer/Wyckoff). Tambahan 0,5x base ($3) ditolak Binance (minNotional $5), jadi dinaikkan ke $5,25 (sekitar 0,9x base $6). KeltnerBreak-12h dan TrenKonfirmasi-4h tidak ikut.
- Backtest 1 menit (scratchpad reclaim3/af3.py): tambah 1x base: 1D 1.694 deal +1,36 -> +2,16 (TRAIN +0,85 / TEST +0,75), rugi terburuk -10,4 -> -20,4; Calm 439 deal +1,35 -> +2,25 (+1,19 / +0,54), -12,3 -> -24,6; Surge 347 deal +2,33 -> +3,52 (+1,20 / +1,17), -7,9 -> -15,8. Laba per modal terpakai tidak naik. Tidak memodelkan QuickBear/AI/batas harian.
- QuickBear sudah ON untuk ketiganya (1D X=5%, Calm X=3%, Surge X=3%); QuickBear hanya aktif setelah untung >= X, jadi tidak mengurangi rugi terburuk dari deal yang tidak pernah untung.
- Rollback: git tag PRE-reclaim-af-3strats. Status: commit cdefde9.
### quickbull-4h (12/12, Mas Budi: "MAU") -- STRATEGI BARU, LATIHAN (PT, tanpa uang asli)
- Key quickbull_4h "QuickBull-4h". Tiap candle 4h tutup: koin 'lama turun' (RSI14<=35, jarak EMA200<=-25%, turun 7 hari<=-32,1%, jarak EMA50<=-22,5%, ATR 0,8-15%, vol 24j>=$2jt) masuk daftar pantau 4 jam; posisi latihan dibuka saat QuickBull menyala (3 candle 3 menit hijau berturut-turut + candle ke-4 berjalan hijau, semuanya setelah candle 4h tutup). Exit paket A (stop tier x1,1, arm 5x, tahan 15 candle 4h, QuickBear X=3%). Indikator saat open (rsi, atr, rv, r1, r6, r42, e20, e50, e200, pctb, bbw, adx, uw, lw, body, dh, dl, BTC 7 hari, BTC ST1D) disimpan di posisi latihan untuk AI. Slot latihan 5, hitungan 0/15, email tinjauan di deal ke-15. Backtest 1 menit: +1,68%/deal (337 deal, 4/5 tahun positif, 2026 negatif) -- BELUM terbukti. Didaftarkan di: Control (PT), Performance, Closed Trades, Kandidat Terdekat, Scan Blockers, Manual Scan, strategy detail, daftar label semua peta, heartbeat. Rollback: tag PRE-quickbull-strategy
### closed-reason-showall-top (cd82283, 02/12, Mas Budi: "2") -- tampilan saja, tidak menyentuh trading
- Dropdown alasan close di Closed Trades: pilihan "SEMUA + tersembunyi" (hard stop, [hold:, manual reconcile, strategi dijeda) dipindah dari paling bawah ke urutan ke-2 tepat di bawah "Semua alasan close" dan diberi nama jelas; nilai internal __show_all__ dan logikanya tidak berubah. "Semua alasan close" tetap TIDAK menampilkan baris tersembunyi
- Belum dikerjakan (opsi 1 yg tidak dipilih): multi-pilih alasan dan kategori terpisah utk Manual close / Keputusan AI
- Status: deploy 02/12 (commit cd82283)
### tg-bear-terminated (508b4c3, 03/12, Mas Budi: "MATIKAN DAN PERMANEN DESTROY DATA JUGA") -- TG-BearQuiet-4h DIHENTIKAN PERMANEN
- Alasan: 3 deal live pertama kalah semua lewat hard stop (EUL -12,17%, MARSCOIN -9,43%, MEME -11,78%, total sekitar -$2,00). Bukan bug kode. Backtest: peluang 3 rugi berturut ~1,1%, tidak ada fitur yang memisahkan deal hard stop, stop lebih ketat/arm/hold lain tidak membantu (K0,8 -> +0,53% dari +1,21%), keunggulan tidak kokoh antar tahun (proxy 4h 2022 -0,3%, 2025 -0,1%), dan tidak ada aturan pasar-turun yang positif di >= 4 tahun (n >= 120)
- Tahap 1 (kode, deploy): scan dikeluarkan dari TG_PRIORITY, key tg_bear_4h masuk get_terminated_strategies (hilang dari Strategy Control) dan PAUSED_HIDDEN_STRATEGIES (hilang dari Performance/Closed Trades default), dihapus dari dropdown Manual Scan, checkbox Closed Trades, heartbeat, daftar blocker, lencana gerbang BTC; email review 10/20 deal tidak dipanggil lagi. Konstanta/peta nama TETAP supaya deal yang mungkin masih terbuka tetap dikelola (saat ini tidak ada deal terbuka). Rollback: git tag PRE-terminate-tg-bear
- Tahap 2 (hapus data permanen) SELESAI 03/12 (Mas Budi: "sudah sepakat dihapus sampai tak ada lagi yang tersisa"): migrasi sekali-jalan purge_tgbear4h_20261203, pola sama persis dgn purge_rvolbreak8h_20261118 -- 3 baris tg_bear_4h (EUL, MARSCOIN, MEME) dihapus PERMANEN dari trades_forwardtest.csv (ireversibel, bukan disembunyikan lagi), key tg_bear_4h dicabut dari strategy_config.json/paper_test.json kalau ada. Log konfirmasi: "[MIGRASI] TG-BearQuiet-4h dihapus permanen: 3 baris ... (purge_tgbear4h_20261203)"
- Uji ketahanan lanjutan (03/12): TG-Calm lulus (positif di kedua paruh waktu 2022-24 +1,24 / 2025-26 +1,51; semua tahun >= 0; CI 95% rata2 +0,46..+2,26; 100% kombinasi ambang tetangga positif di kedua paruh); TG-Surge lemah (hanya 39 minggu unik, 2025-26 hanya 42 deal, 58% kombinasi tetangga positif di kedua paruh, sangat sensitif thd ATR) -- lihat memori feedback_new_strategy_robustness_gate_tg_bear_lesson
- Perbaikan 03/12 (Mas Budi: "kok masih tampil" lalu "masih ada loh"): (1) tab "Kandidat Terdekat per Strategi" lupa dibersihkan -- loop template-nya baca langsung semua key dict near_miss, bukan dari daftar yang sudah dibersihkan, jadi TG-BearQuiet-4h masih nyangkut dgn data beku (pola sama dgn Reversal-8h/CrossEMA-4h yg sudah ada pengecualiannya), ditambahkan ke daftar pop yang sama; (2) Closed Trades masih menampilkan 3 deal lama krn Tahap 1 cuma MENYEMBUNYIKAN (baris CSV tetap ada) -- baru benar2 hilang total setelah Tahap 2 (purge permanen) di atas dikerjakan. Rollback: git tag PRE-terminate-tg-bear (sebelum 508b4c3) -- TAPI setelah purge, rollback TIDAK mengembalikan 3 baris CSV yang sudah dihapus (ireversibel by design, sama spt rvolbreak_8h)
- Status: deploy 03/12 (commit 508b4c3, perbaikan tab 7c0941b, purge data permanen e6f8be0)
### quickbear-overlay (1a3ec49, 03/12, Mas Budi: "SETUJU" bangun, "semua mati lebih dulu") -- LAPISAN EXIT, bukan strategi; kolom baru "Apply QuickBear" di Strategy Control
- Fungsi: menutup 100% deal strategi yang kotaknya dicentang begitu 3 candle TF kecil SUDAH TUTUP bearish berturut-turut (semua terbentuk setelah deal dibuka) dan candle ke-4 yang SEDANG BERJALAN juga bearish (harga < harga bukanya), tanpa menunggu candle ke-4 tutup; syarat harga >= avg deal (entry_price, ikut add fund) + 1%; cek harga live terakhir >= entry + fee 0,2% + cadangan 0,3% (kalau tidak, ditunda). Arm/trailing/hard stop/timeout tetap; yang kena duluan menutup. Tidak pernah membuka deal; default MATI di semua strategi
- TF kecil otomatis dari TF strategi (4 candle): 4h=3 menit, 8h=5 menit (belum teruji), 12h=5 menit, 1D=10 menit; strategi 1 jam = N/A. Binance tidak punya kline 2m/10m, jadi candle TF kecil disusun dari kline 1 menit pada grid epoch (sama dgn TradingView). Cache kline 15 detik per koin; request kline hanya jika harga sudah >= avg+1%
- Kode: QB_* konstanta, quickbear_ltf_minutes/is_quickbear_enabled/_qb_opened_epoch/_qb_get_1m/quickbear_evaluate/quickbear_check; pasang di thread2_monitor sebelum blok close (_qb_forced_close melewati gerbang AI close); kategori alasan close "QuickBear" + opsi dropdown; kolom checkbox di tabel Strategy Control (konfigurasi `quickbear` per strategi di strategy_config.json) + GET /api/strategy_config menyertakan quickbear_ltf_min
- Backtest (1 menit, slippage jual 0,1%, X=1%): 4h 3m: untung-lalu-rugi 23%->9%, menang 65%->77%, rata2/deal +1,82%->+0,97%, semua close QuickBear untung bersih (terburuk +0,63%); 12h 5m: rata2 +2,26%->-0,70% (TIDAK disarankan utk KB12h); 1D 10m: +1,36%->+0,32%. Skrip: scratchpad newstrat/qb_intrabar.py, qb_adapt.py
- Uji: py_compile OK, template Jinja valid, 9 uji logika pemicu (harga <+1%, candle ke-4 belum bearish, salah satu dari 3 candle bullish, deal dibuka setelah candle mulai, data menit hilang, dll) + uji integrasi dgn harga/kline palsu (batas untung bersih, TF 1h N/A, fallback waktu buka). Belum terbukti: penutupan nyata di pasar (menunggu deal yg memenuhi), tampilan kolom di browser
- Status: deploy 03/12 (commit 1a3ec49)
- Tambahan 03/12 (2de8e3a, Mas Budi: "1% jangan hardcoded, tambah kolom"): kolom kedua "QuickBear X%" di Strategy Control per strategi (config quickbear_x_pct, default 1, step 0,5, minimal 0,5, maksimal 20; dibulatkan ke kelipatan 0,5 di server); quickbear_x_pct_for() dipakai quickbear_check/quickbear_evaluate (argumen x_pct); alasan close menampilkan X yang dipakai. X minimal 0,5% krn batas bersih fee 0,2% + cadangan 0,3% (backtest: X=0,5% untung terburuk hanya +0,07%). Uji: clamp (None,1,1.5,1.2,0.3,0,25,abc,2.25), gerbang harga per X (X=1/3/0.5), Jinja valid. Rollback: git tag PRE-quickbear-x-column
### top-gainer-strategies (92d0505, 29/11, Mas Budi: "DIPERBOLEHKAN ... DISERTAKAN SAJA") -- 3 STRATEGI BARU uang asli $6, maks 3 deal per strategi, tanpa add fund, tanpa AI
- Kejadian: tiap candle 4h tutup (+2 menit), koin masuk top-10 kenaikan 24 jam (6 candle 4h, universe koin non-excluded dgn volume 24j >= $2 juta) DAN naik >= 5%; thread T-TG (uji tanpa order saat restart). Buy-semua-top-gainer = -0,4..-0,6%/deal, jadi disaring 3 cara
- tg_calm_4h TG-CalmOverbought-4h: RSI14 >= 78, volume < 2,2x, sumbu atas >= 21% range; exit A (stop x1,1, trailing 4x, tahan 15 candle). 1 menit: 439 deal +1,37%, WR 55%, latih +1,87 / uji +0,72, 5/5 tahun
- tg_bear_4h TG-BearQuiet-4h: BTC ST1D turun, harga >= 15% di atas EMA20, volume < 1,66x, candle naik >= 0,59%; exit B (stop x1,0, trailing 2x, tahan 6 candle). 184 deal +1,21%, WR 68%, latih +0,98 / uji +1,62, 5/5 tahun
- tg_surge_4h TG-BTCSurge-4h: BTC ST1D naik, BTC 7 hari >= +10%, ATR < 3,2%; exit A. 347 deal +2,04%, WR 63%, latih +2,47 / uji +1,43, 4/5 tahun (2022 -3,6%); hanya menyala setelah BTC melonjak
- Catatan: aturan dicari dari banyak kombinasi -> angka cenderung optimis; ranking live dari koin ber-data 4h (bisa lebih sempit dari riset 209 koin); prioritas bila 1 koin lolos >1 strategi: surge, bear, calm
- Kode: konstanta TG_*, tg_features/tg_rule_checks/tg_rank_universe/thread_tg_scan/run_thread_tg, cabang sizing flat, peta nama/dashboard/Kandidat Terdekat/Strategy Control/Performance. Uji: py_compile OK (Mas Budi); tes simulasi belum
- Status: deploy 29/11 (commit 92d0505)
- REMARK + REMIND 02/12 (a4a8e9d, Mas Budi: "KAMU REMARK DAN REMIND BUAT SAYA"): TG-BearQuiet-4h 2 deal pertama rugi (EUL -12,17%, MARSCOIN -9,43%, keduanya hard stop). Dicek: BUKAN bug (stop = dasar tier x K1,0, fill = pemicu, ukuran universe 60-80 koin = riset). Backtest 1 menit: 25% deal rugi >= 8% (46/184), peluang 2 deal pertama sama-sama rugi ~10%. Bot kirim e-mail review (bukan Telegram) di 10 dan 20 deal tutup (check_tg_bear_review, file flag tg_bear_review_sent.json, hitung sejak 01/12 07:00 WIB): menang%, rata2 vs backtest +1,21%, rugi terburuk, jumlah hard stop; tidak mengubah apa pun sendiri. Jeda strategi = keputusan Mas Budi di Strategy Control. Uji simulasi CSV: 9 deal tidak kirim, 10 kirim, ulang tidak kirim, 20 kirim
- Tambahan 29/11 (c546637, Mas Budi: "jadikan saja keduanya Haiku"): AI_DECISION_MODEL Sonnet 5 -> Haiku 4.5 (sama dgn AI_DECISION_MODEL_BABAK1); hampir semua keputusan sudah Haiku, jadi efek biaya kecil
### hammer-capitulation (f2003d8, 28/11, Mas Budi: "BOLEH") -- STRATEGI BARU Hammer-Kapitulasi-4h (key hammer_cap_4h), uang asli $6, maks 3 deal
- Sinyal tiap candle 4h tutup (+2 menit), tanpa gerbang BTC: candle hijau, sumbu bawah > 1,5x badan, volume > 3x rata-rata 20 candle, RSI14 < 36, ATR < 9%, volume 24 jam >= $2 juta; BTCUSDT, koin pembungkus/stablecoin/EUR, bStocks dikecualikan
- Exit B: stop tier x1.0, trailing aktif di 2x ambang tier, tahan maks 6 candle 4h (24 jam); tanpa add fund, tanpa AI, BB-Upper arm-early OFF
- Backtest 1 menit 2022-2026 (394 sinyal, masuk 2 menit setelah tutup): +2,41%/deal, WR 78%, latih +2,07 / uji +2,81, 5/5 tahun positif, terburuk -11,2%; dgn slip +0,1% +2,26%. Strategi KEJADIAN (~1,5 sinyal/minggu), bukan pengisi hari sepi: pencarian hari sepi (8 keluarga 1 jam + peringkat harian) semuanya <= 0
- Kode: konstanta HC_*, hc_eval(), thread_hammer_scan()/run_thread_hammer() (uji tanpa order saat restart), cabang sizing flat, daftar nama/dashboard/Kandidat Terdekat/Strategy Control. Uji: hc_eval mengenali 170/170 sinyal backtest, 0 di luar daftar; py_compile penuh lolos; template Jinja valid
- Status: deploy 28/11 (commit f2003d8)
### nearmiss-tab-focus (7390e43, 27/11, Mas Budi: "poin 1 dan 2") -- hanya TAMPILAN dashboard
- Kandidat Terdekat per Strategi: tab strategi yang dipilih diingat (localStorage nm_active_strategy, juga setelah reload halaman) dan tidak lagi selalu kembali ke KeltnerBreak-12h; tombol Refresh (refreshNearMiss) hanya memperbarui KARTU strategi yang sedang fokus (dicocokkan lewat NAMA tab, bukan nomor urut), kartu lain tidak disentuh; kalau strategi hilang dari daftar, blok diganti penuh sekali lalu kembali ke tab tersimpan/pertama
- Server TIDAK berubah: endpoint /fragment/near_miss tetap merender dashboard utuh (index()) lalu dipotong; beban server per Refresh sama seperti sebelumnya. Versi yang benar2 lebih ringan butuh refactor index()
- Uji: JS dicek node --check + simulasi DOM jsdom (9 skenario: default, pilih tab, Refresh mempertahankan fokus, hanya kartu fokus yg berubah, reload memulihkan tab, strategi hilang, pergeseran urutan tab, gagal fetch)
### nearmiss-panel-gaps (1346754, 27/11, Mas Budi: "Mau") -- hanya TAMPILAN panel Kandidat Terdekat, tidak menyentuh keputusan beli/jual
- KeltnerBreak-12h: panel dulu hanya memuat koin yg GAGAL (>= 5/7); koin yg lolos 7/7 tapi tertahan (candle sudah diproses, AI skip, freshness guard) tidak tampil ("1 kandidat lolos" di log, panel kosong), dan jalur intrabar T1c/T1c-E tidak pernah menyentuh panel. Sekarang: kb12h_panel_seen() mencatat catatan dari T1c/T1c-E (TTL 2 jam) dan T1 menggabungkannya lewat kb12h_panel_items() + kandidat lolos T1 tampil dgn keterangan
- TrenKonfirmasi-4h: saat BTC Supertrend 1D turun (T_TC4H_V2) fungsi keluar tanpa memperbarui panel; sekarang panel dikosongkan + status "BTC Supertrend 1D turun, strategi diam" seperti KB1D/PB4H/WK
- Belum terbukti: brkX2-4h "Scan: -" (tidak ada log "[T1d] Scan 4h intrabar" 16 jam) -- diduga strategi dimatikan di Strategy Control, perlu dicek Mas Budi
### wk-breakeven-lock (8c2625f, 25/11, Mas Budi: "MAU" patch kunci impas, "boleh" deploy)
- Wyckoff-Spring-4h saja: setelah puncak harga >= +5% di atas entry (rata-rata), batas jual naik ke entry +0,5% menggantikan hard stop 7,7%; trailing (arm 5,5x) tetap jalan di atasnya. Memakai mekanisme impas yg sudah ada (BE_TRIGGER_BY_STRATEGY / BE_EXIT_BUFFER_PCT_BY_STRATEGY), AI close dilewati
- Dasar: uji 1 menit 325 deal 2022-2026: rata-rata +0,818% -> +0,932%/deal, deal rugi 48% -> 43%, Train +0,657 -> +0,739, Test +0,996 -> +1,146; hanya 9% deal keluar lewat impas (rata2 +0,25%), 1 dari 29 berakhir rugi bersih -0,86% (di live: dialihkan jadi cancel, koin tetap di wallet, sesuai aturan lama "impas rugi = cancel")
- TIDAK dipasang di PantulanPanik-4h: uji yang sama menurunkan hasilnya (+3,947% -> +3,774% pada +5%; netral hanya di >= +7%)
- Pemicu +4% juga positif (+0,916%), +3% negatif (-0,135), +6% kecil (+0,872)
- Pemicu SAHARA: puncak +9,7% jam 11:55 WIB tanpa trailing arm (ATR live melonjak ke tier Volatil -> ambang arm 15,1%, bukan 11%); dampak ATR live pada ambang arm diukur kecil rata2 (-0,064 poin Wyckoff, -0,038 PantulanPanik), tidak dipatch
- Status: deploy 25/11 10:30 WIB (SUCCESS, 23 thread aktif, tanpa galat)
### ind-rules (f699fb2, 25/11, Mas Budi: "juga untuk Active Deals", "pengaman yang sama dipakai SETUJU", "deploy")
- Aturan indikator ditulis sbg teks, mis. "HARGA > EMA(20,4h)", "HARGA > BBU(20,2,4h)", "RSI(14,1h) > 70" (file baru ind_rules.py: parser, 19 indikator, state persilangan). Candle yg SEDANG berjalan (harga live disuntik ke candle terakhir); hanya jual saat MENYILANG BARU (false -> true); kondisi sudah terpenuhi saat disimpan / setelah restart / aturan diganti = hanya mencatat status awal, tidak jual; setelah jual, state direset
- Auto Sell Asset: kolom aturan di sel Target Jual (tombol Cek, status live); config key rule_text; "price >= threshold" diganti hasil aturan, hold menit/trailing/sell %/BNB tetap
- Active Deals: mode TP baru "Indikator" (tp1_target_mode=rule, tp1_rule_text) di TP tunggal; pengaman tp-net-profit-gate TETAP berlaku (tidak jual kalau profit bersih <= $0; aturan tetap "armed" dan jual begitu profit > 0 selama kondisi masih terpenuhi); log gerbang itu dibatasi 1x/10 menit. TP Tier BELUM mendukung mode Indikator
- Data: klines per (koin, timeframe) di-cache 45 detik (hemat beban API); endpoint baca-saja /api/ind_rule_preview
- Uji: 56 pemeriksaan data buatan (parser, tiap indikator vs hitungan independen, mesin persilangan) + validasi dgn nilai TradingView asli (screenshot PENDLE 4h 23/11 22:47: BB 1.284/1.353/1.214, EMA20 1.313, EMA50 1.366, RSI 57.74, CCI 174.22, Williams %R -23.81, BB %b 1.04, Stoch(14,3,1) 76.19/89.95 semua cocok). ATR% tidak sama dgn panel "ATR%" di chart Mas (2.394 vs 2.82 Wilder-14)
- Status: deploy 25/11 10:48 WIB (SUCCESS). File bot utuh belum dikompilasi (plugin menolak py_compile); TP Tier belum mendukung mode Indikator
### ws-gap-repair (4fb8948, 23/11, Mas Budi: "Mau, cek juga pada jam-jam lain")
- Bug: restart yg backfill REST-nya melintasi penutupan candle (23/11: backfill 4h 22:55:42-23:00:10, WS tersambung 23:00:13) melewatkan pesan penutup candle 19:00 -> cache 737 koin kehilangan candle tertutup terakhir -> scan 4h 23:00 dilewati (log "data 4h BTC tidak lengkap sampai 20 menit"), Kandidat Terdekat kosong; penutupan berikutnya menambah candle dgn lubang di tengah (indikator meleset sampai restart). Cache 8h ikut terkena (selesai 23:01:09, batas 8h 23:00)
- Perbaikan: tiap WS tersambung/tersambung ulang (on_open) jalan _ws_repair_gap utk cache 4h (BX4H) & 8h (WS8H): koin yg candle tertutup terakhirnya lebih tua dari seharusnya diisi ulang via REST + digabung; 0 panggilan REST bila tidak ada yg tertinggal
- Cek riwayat 14-23/11 (semua "Backfill selesai"): hanya restart 23/11 22:54 yg melintasi batas candle 4h/8h; 14/11 15:00 (PB4H dilewati, dulu dikira HTTP 500) kemungkinan serupa (restart ~15:00), belum terbukti
- Belum dilindungi: cache 12h (KB12H, batas 07/19 WIB) dan 1h (MB1H, tiap jam) -- pola sama, backfill-nya lebih singkat; risiko lebih kecil
- Status: deploy 23/11
### wk-arm-5.5x (7a024c4, 23/11, Mas Budi: "addjust jadi 5,50x")
- Wyckoff-Spring-4h: ambang aktif trailing 6x -> 5,5x ATR tier (Aktif: 12% -> 11%); berlaku juga untuk deal PENDLE yg sedang terbuka (dihitung ulang tiap siklus)
- Uji 1 menit 325 deal, kelipatan 0,25 dari 2x-8x: 6x $0,164/deal, 5,5x $0,150, puncak 6,75-7x $0,182; ambang <4x jelas lebih buruk. Dipilih 5,5x agar wick PENDLE 1,398 (+11,3%) sempat mengaktifkan trailing; harga: ~-$0,014/deal vs 6x
- Exit EMA20 untuk Wyckoff TIDAK dipasang (uji dompet: 23,0% -> 21,2%/thn)
- Status: deploy 23/11
### pb4h-ema20-exit (fdb87c0, 23/11, Mas Budi: "Mau, bot dipasang aturan ini juga")
- PantulanPanik-4h: deal ikut di-close begitu candle 4h yg sudah tutup (setelah deal dibuka) tutup di atas EMA20 4h DAN di atas harga entry; gerbang AI close dilewati. Hard stop, trailing, batas 15 candle 4h tidak berubah
- Alasan: kalau harga masih naik, kenaikan lanjutan diserahkan ke strategi lain yg membuka deal baru. Dicek sekali per candle 4h per deal (jeda ulang 45 detik kalau data candle belum siap); log "[PB4H-EMA20]" hanya saat error, alasan close tampil di riwayat deal
- Dasar: uji 1 menit 2022-2026, 553 deal: exit lama +3,95%/deal menang 72% -> +4,06% menang 74%; 24% deal keluar lewat aturan ini; lama tahan 37,4 -> 34,7 jam; terburuk tetap -10,1%; Train +3,59 -> +3,62, Test +4,35 -> +4,56. Tambahan kecil (~+0,11 poin), manfaat utama modal kembali ~3 jam lebih cepat
- Indikator TradingView Panic Bounce 4h Signals: v1.6 sempat memakai aturan yg sama (opsi emaExit), lalu 23/11 DIKEMBALIKAN ke perilaku v1.5 atas permintaan Mas Budi (TradingView tidak bisa menerbitkan ulang nomor lama; versi baru diberi label "v1.5 restored"). Hanya bot yg memakai aturan EMA20
- Status: deploy 23/11
### crowd-bounce-close (56cfb2d, 21/11, Mas Budi: "(b1)")
- Semua strategi: tiap jam (siklus T2 pertama di jam baru) hitung deal aktif yg harganya >=3% di bawah entry; kalau >=4 deal -> deal2 itu ditandai (crowd_flag)
- Deal yg ditandai di-close begitu harga kembali >= +1% dari entry (gerbang AI close dilewati); tanda tetap sampai deal close. Telegram saat ada penandaan baru, log [CROWD] tiap jam
- Dasar: simulasi dompet tahap 2 (1,5%, maks 20/strategi) 2022-2026: +23,0%/thn & turun terdalam -11,5% -> +20,9%/thn & -8,2%; terburuk -19,3% -> -17,2%; Train +87 -> +81%, Test +122 -> +102%; 5/5 tahun positif. Ide 1 (stop deal tren bila 2-3 deal minus) tidak berpengaruh -> tidak dipasang
- Status: deploy 21/11
### wk-htf-size (0dc7792, 21/11, Mas Budi: "YA")
- Wyckoff-Spring-4h: sebelum open long cek candle 1D KOIN yg sudah tutup: close >=10% di bawah EMA20 1D -> modal x2 ($6 -> $12, add fund ikut $12); tidak lolos -> modal biasa
- Tag CSV entry_mode htf_lolos / htf_tidak; Telegram OPEN tampilkan hasil cek; Performance +2 baris (lolos / tidak lolos)
- Dasar: backtest 1m 2022-2026, 325 deal: $ +53 -> +99, per $ modal 1,81% -> 1,99%, Train/Test & 5/5 tahun lebih baik. Syarat PantulanPanik (OR) tidak membantu Wyckoff
- Status: deploy 21/11
### pb4h-htf-size (df5c9a0, 21/11, Mas Budi: "YA")
- PantulanPanik-4h: sebelum open long cek kondisi 1D KOIN (candle 1D tutup): turun >=40% dlm 30 hari ATAU close >=20% di bawah EMA50 1D
- Lolos -> modal x2 ($6 -> $12); tidak lolos -> tetap open, modal biasa ($6). Tag CSV entry_mode = htf_lolos / htf_tidak; Telegram OPEN tampilkan hasil cek
- Performance: 2 baris tambahan "PantulanPanik-4h (lolos cek HTF 1D, modal x2)" & "(tidak lolos HTF, modal biasa)"
- Dasar: backtest 1m 2022-2026, 691 deal: lolos 479 +3,93% WR 71%, tidak lolos 212 +1,76% WR 64%; $ +135 -> +248, Train/Test & 5/5 tahun lebih baik
- Status: deploy 21/11
### earn-on-sub (c604505, 20/11, Mas Budi: "ya")
- Earn USDT nganggur bot PINDAH ke SUB akun: sweep = Spot sub di atas cadangan -> subscribe Earn sub; refill = redeem Earn sub -> Spot sub (tanpa transfer master)
- Migrasi sekali: USDT bot yg tercatat di Earn master (idle_earn.json bot_in_earn) ditarik lewat jalur lama (redeem + master->sub), lalu di-Earn di sub; Telegram 1x
- Sesudahnya Earn master TIDAK disentuh bot lagi; master hanya menerima transfer profit. Subscribe sub ditolak -> USDT tetap di Spot sub + Telegram 1x
- Dasar: uji baca 20/11 15:09 [SUB-EARN-TEST] key sub lihat Flexible USDT canPurchase/canRedeem True. IDLE_EARN_ON_SUB=False = kembali ke alur master
- Status: deploy 20/11
### sub-earn-readonly-test (803b9fb, 20/11, Mas Budi: "MAU" uji baca saja)
- Sekali tiap restart (2 menit stlh start): pakai API key SUB, hanya GET -> daftar produk Simple Earn Flexible USDT, posisi Earn di sub, izin API key sub; hasil di log [SUB-EARN-TEST]
- Tujuan: memastikan Earn idle-USDT bisa dipindah dari master ke sub (usulan Mas Budi), TANPA subscribe/redeem/transfer
- Status: deploy 20/11
### wyckoff-stage2 (d83158f, 18/11, Mas Budi: "MAU")
- Wyckoff-Spring-4h masuk PCT_SIZING_STRATS: mulai tahap 2 (15/12) base 1,5% saldo (min $6), maks 20 deal; batas gabungan jadi 20 x 5 + 10 = 110
- Sekarang (PCT_SIZING_ENABLED=False) tidak ada perubahan: tetap $6 flat, maks 3
- Status: deploy 18/11
### wyckoff-spring-4h (be1f695, 18/11, Mas Budi: "YA" + "tampilkan di menu-menu di mana mesti ditampilkan")
- Strategi BARU Wyckoff-Spring-4h (key wyckoff_spring_4h), TF 4h, HANYA saat BTC Supertrend 1D turun; Akumulasi-4h lama tetap mati
- Kotak sideways 60 candle 4h (10 hari ke BELAKANG, bukan ramalan) sesudah turun >=20%, tinggi <=30%; spring = low jebol <=3% di bawah support lalu hijau tutup di atasnya; entry = uji ulang <=6 candle (hijau, di atas support, low > low spring); ATR<7
- $6 flat, maks 3 deal, tanpa AI; add fund 1x ($6) sekali kalau candle 4h hijau tutup >=2% di atas entry dlm 24 jam (wk_addfund_check); exit hard stop tier x1.1, trailing arm 6x, timeout 15x4h (60 jam); tanpa early exit
- Uji 1 menit 325 deal: +1,61%/deal base, TRAIN +1,53 / TEST +1,69, 5/5 tahun; dgn add fund +$0,164/deal ($6), 1,81% per $ modal; acak -0,27%
- Menu: Strategy Control, Performance, Closed Trades (filter), Kandidat Terdekat + deskripsi, Scan Blockers, Manual Scan (+detail syarat), panel gerbang BTC, heartbeat Telegram, size-cut card, label semua tabel; uji tanpa order tiap restart
- Ikut: hitungan sisa waktu/candle PantulanPanik-4h & KeltnerBreak-1D yg salah (jatuh ke default 12h) diperbaiki
- Status: deploy 18/11
### rvolbreak8h-purge (8fccc3f, 18/11, Mas Budi: "buang sama sekali tak ada bekas apapun" + riwayat "(b) dihapus permanen")
- Kode RVolBreak-8h DIBUANG total (443 baris): scan live, paper test, gerbang BTC, add-fund reclaim, sizing, hard-stop cap, timeout, near-miss, manual scan, Strategy Control, panel gerbang BTC, Performance, filter Closed Trades, Shadow/Paper panel, thread T-RVolBreak8h
- Migrasi sekali jalan purge_rvolbreak8h_20261118: baris trade strategy=rvolbreak_8h DIHAPUS PERMANEN dari trades_forwardtest.csv (ikut tab PAJAK & salinan Drive), key dihapus dari strategy_config.json & paper_test.json
- Yang tersisa hanya catatan riwayat di komentar kode (tidak tampil di dashboard)
- Status: deploy 18/11
### dashboard-light-theme (bb210a1, 18/11, Mas Budi: "adakan juga dong selain dark theme")
- Tombol "Terang/Gelap" di header dashboard; pilihan tersimpan di browser (localStorage), default tetap gelap
- 18/11 revisi: palet terang terlalu silau -> abu-abu redup (bg #c9ccd1, kartu #d8dadd, teks #262b33), tanpa putih murni
- Tema terang = token warna :root diganti + override warna gelap yg ditulis langsung di beberapa input/baris
- Ikut: baris KeltnerBreak-12h (aturan sekarang) tidak lagi menampilkan rincian fase lama (85 deal) saat di-expand
- Status: deploy 18/11
### kb12h-perf-rules-now (4139456, 17/11, Mas Budi: "B")
- Panel Performance: baris KeltnerBreak-12h kini hanya menghitung deal yg MASIH akan dibuka aturan sekarang (untung & rugi sama2)
- 85 deal LIVE dicek ulang (kline Binance saat open): 10 lolos, 70 terblokir, 5 tanpa jam open (dipertahankan kecuali DASH = bug add fund); 15 deal pra-LIVE dibuang
- Deal yg dibuka sejak patch kb12h-quality-filters (09/11 17:57) otomatis ikut. Lama 69W/31L -30,76% -> baru 12W/2L
- Status: deploy 17/11
### earn-pending-retry (52279a0, 15/11, Mas Budi: "MAU DAN HARUS")
- 15/11 11:05/11:10 redeem Earn $18.32+$8.46 ok, transfer Master->Sub ditolak Binance (-1002) -> $26.78 tertahan di Spot Master
- Bug: coba-ulang hanya jalan saat kas Sub tinggi; sekarang tiap 5 menit + sebelum refill, maks jumlah pending & saldo Spot Master
- Selfcheck mencatat izin key Master (enableInternalTransfer, ipRestrict) utk cari sebab -1002
- Status: deploy 15/11
### pb4h-swing-addfund (05ab90c, 15/11, Mas Budi: "Khusus PantulanPanik-4h, Add fund, strength 1, garis muncul + candle hijau")
- PantulanPanik-4h: add fund 1x base, SEKALI per deal, saat garis support Swing (pivot low kiri 4 / kanan 1) muncul sejak entry + candle 4h tutup HIJAU di atas support, maks 56 jam
- Dicek tiap candle 4h tutup (thread T_PB4H); add lewat execute_add_fund (avg baru, trailing reset, hard stop dari avg)
- Backtest 553 deal 1m: $/deal +0.237 -> +0.378, TRAIN +0.215 -> +0.331, TEST +0.261 -> +0.431, terburuk -$0.61 -> -$1.22
- Deal lama (UNI/WIF/HOME 15/11) ikut: garis muncul 11:00 -> add di candle hijau berikut
- Status: deploy 15/11
### stage2-cap-display (3dc3440, 15/11, Mas Budi: "mau")
- Strategy Control: catatan angka batas gabungan yg BERLAKU (tahap 2: 20 x 4 strategi + 10 = 90 deal, eksposur = saldo wallet)
- Gerbang open pakai helper yg sama (effective_global_deal_cap / effective_global_exposure_cap); perilaku tidak berubah
- Status: deploy 15/11
### scan-retry-btc-data (fc4bc0b, 14/11, Mas Budi: "Boleh")
- Kasus 14/11 15:00: Binance HTTP 500 -> data 4h BTC belum lengkap -> scan PantulanPanik-4h melewati SELURUH candle
- Sekarang: data BTC gagal/belum lengkap -> coba lagi tiap 1 menit, maks 20 menit setelah candle tutup (PB4H & KB1D)
- KB1D loop 300s -> 60s; hasil Supertrend 1D yang gagal tidak di-cache. Aturan entry tidak berubah
- Status: deploy 14/11
### nearmiss-kb1d-pb4h (c65e244, 14/11, Mas Budi: "kenapa gak ditaruh di sini")
- KeltnerBreak-1D & PantulanPanik-4h kini ada di: tab Kandidat Terdekat, Scan Blockers, dropdown Manual Scan (+ detail syarat per koin), panel status gerbang BTC (Strategy Control), heartbeat Telegram
- Status gerbang TrenKonfirmasi-4h diperbarui ke v2 (BTC Supertrend 1D naik)
- Analisis > Size Cut: kartu keterangan KB1D & PantulanPanik-4h "0 deal size-cut" (modal flat, Ekstrem ditolak)
- Pelajaran: patch menus-kb1d-pb4h (14/11) cuma 3 tempat -- strategi baru WAJIB dicek di SEMUA daftar strategi
- Status: deploy 14/11
### kb1d-ext3 (20f7ce3, 14/11, Mas Budi: "YA")
- KB1D: lewati breakout yang close-nya sudah >=3% di atas Keltner atas (aturan sama dgn KB12h)
- Uji 1 menit per deal: +1,36% WR 50% -> +1,83% WR 54%, TRAIN +1,79 / TEST +1,87, 5/5 tahun
- Sim dompet 1,5%/max20 + PantulanPanik-4h: +13,5%/thn turun -7,7% (terburuk -15,8%) -> +14,3%/thn -7,6% (terburuk -14,9%)
- Diuji tapi TIDAK layak: rem modal saat dompet turun, stop deal baru saat turun 6-10%, batas deal baru per 4 jam/hari
- Tahap 2 (15/12): Mas Budi pilih 1,5% + maks 20 deal (bukan 2%, bukan maks 15)
- Status: deploy 14/11
### base6-and-pct-sizing (14/11, Mas Budi: "diturunkan ke $6" + "Boleh")
- Tahap 1 (LIVE): modal KB12h / KB1D / TC4h v2 $8 -> $6 (KB12h Aktif $18); sim dompet $60: turun terdalam -31,7% -> -26,1%
- Tahap 2 (MATI, nyalakan stlh dana masuk 15/12): modal = 1,5% saldo (min $6), max 20 deal per strategi, batas gabungan dilonggarkan
- Nyalakan: PCT_SIZING_ENABLED = True
### Simulasi satu dompet / ukuran modal (13/11, riset)
- 3 strategi live (KB12h, KB1D, TC4h v2), uji 1 menit 2022-2026, modal per deal = % saldo
- Kunci: MAX DEALS, bukan besar modal; slot 3 cuma dapat ~+0,4%/deal (sinyal bergerombol)
- Ralat (bug hitung turun terdalam): 2%/max12-20 turun ~12-14% (terburuk 19-23%); 1,5%/max20 +10,5%/thn, turun 10,7% (terburuk 19,5%), 5/5 tahun positif
- Batas total dana di deal (cap 40-60%) tidak sepadan
- Usulan: 1,5% saldo per deal (KB12h Aktif 3x) + max 20 per strategi (butuh saldo >= $333)
- Status: belum dipasang, tunggu dana masuk + izin
### hold-floor-stop-when-empty (12/11)
- Pagar darurat hold_no_sell berhenti memantau koin yang saldonya sudah 0 (DASH: WARN gagal jual tiap menit)
- Status: deploy 12/11
### Backtest "hold dulu" sesudah hard stop (12/11)
- 531 kejadian hard stop TC4h 2022-2026 (uji 1 menit + 1 jam sesudahnya): jual langsung -8,58% vs hold+pagar -5%: 7 hari -9,33%, 30 hari -9,23%
- Hold menang cuma 24% kejadian; pagar -5% kena di 90% kejadian; hold sampai balik modal -8,52% (setara jual langsung)
- Kesimpulan: hold dulu TIDAK menolong, rata-rata sedikit merugikan
### hard-stop-sell-now (12/11, Mas Budi: "BOLEH")
- Kena hard stop / timeout rugi = LANGSUNG dijual, semua strategi (checkbox "Hold, jgn jual" default mati; centang per deal di Monitor tetap bisa)
- Balik: HOLD_NO_SELL_DEFAULT = True
- Status: deploy 12/11
### telegram-no-raw-bold-tags (12/11)
- 4 notif Telegram (Pagar Darurat Hold-No-Sell, Convert Aset, Jual ke USDT, Add Manual Tersinkron) tampil "<b>...</b>" mentah; tag dibuang
- Status: deploy 12/11
### tc4h-v2 (5db2720, tag patch-tc4h-v2, 10/11)
- Isi TrenKonfirmasi-4h diganti desain ronde 2: entry sekali per tutup candle 4h (+2 menit)
- Syarat: tembus Keltner 4h segar, RSI14 4h < 65, RVol < 3, ATR14% < 7, Supertrend 1D koin naik, BTC Supertrend 1D naik
- Exit: hard stop tier ×1,1 (dulu ×1,5), trailing aktif 6x ambang, tanpa arm-dini BB Upper, tanpa grace HTF, tanpa AI, tahan maks 20 candle 4h (dulu 15)
- Modal $8 flat, tanpa add fund; maks 3 deal; email review di deal ke-20
- Uji 1 menit: +1,35%/deal, TRAIN/TEST per coin +1,28 / +1,42, 5/5 tahun
- Balik ke versi lama: TC4H_V2_ENABLED = False
- Status: deploy 10/11 ~14:15 WIB; email review hitung deal sejak 14:15
### kb1d-keltnerbreak-1d (4363bd7, tag patch-kb1d-keltnerbreak-1d)
- 09/11: strategi BARU KeltnerBreak-1D live $8, maks 3 deal, tanpa AI
- Entry tiap tutup candle 1D (07:00 WIB): tembus Keltner, ATR<7%, BTC Supertrend 1D naik
- Exit: hard stop tier ×1,1, trailing aktif 6x ambang, tahan maks 5 hari
- Uji 1 menit: +1,36%/deal, 5/5 tahun
- Status: live; scan pertama 10/11 07:00 WIB
### binance-throttle-relax (30202b0, 09/11)
- Jarak antar-request Binance 0,3 → 0,1 detik; jeda unduh awal 0,6 → 0,2 detik
- Alasan: IP sendiri, pemakaian hanya 3-5% jatah; jaring 429/418/80% tetap
- Status: deploy sore 09/11, pantau [Binance-WEIGHT]
### tc4h-reclaim-addfund-off (70f5b57, tag patch-tc4h-reclaim-addfund-off)
- 09/11: TRENDCONFIRM_RECLAIM_ADDFUND_MAX_ADDS 2 → 0 (deal aktif + orphan)
- Alasan: uji 1 menit 6.000 deal: per $ sama, rugi $ -40% tanpa add fund
- Status: berjalan
### binance-via-own-ip (8e2ab39, tag patch-binance-via-own-ip)
- 08/11: REST Binance lewat droplet DigitalOcean SGP1 146.190.93.255 (tinyproxy) bila BINANCE_PROXY_URL diisi
- Alasan: IP Railway shared di-ban 4x (bobot IP ~9.700 dari tenant lain); Railway: tidak ada IP dedicated
- Tes droplet: ping 200, used-weight 2
- Status: LIVE 23:26 (a2cad10 guard format); IP ditambah di key Master + Sub Account 23:39 → normal
### proxy-health-email + zama-floor-stop (0b3cc97)
- 08/11: email sekali bila 24 jam lewat proxy tanpa ProxyError/-2015 → IP Railway boleh dihapus dari API key Binance
- ZAMA (sudah tidak di wallet) berhenti dicoba jual oleh pagar darurat hold-no-sell
- Status: deploy 23:45 WIB
### kb12h-aplus (0324482, tag patch-kb12h-aplus)
- 08/11: KB12h tier Aktif (ATR 2-4%) modal awal $24 (3x $8); tahan maks 120 jam (10 candle 12h)
- Email review (BUKAN Telegram) di 20 & 30 deal sejak 08/11 20:00 WIB: sesuai = ≥ +0,30% per $ & total > 0 → boleh naik ke $32
- Alasan: backtest 1 menit +0,47 → +0,69 per $, 5/5 tahun
- Status: deploy 22:09 WIB
### kb12h-exit-fix (6806348, tag patch-kb12h-exit-fix)
- 08/11: KB12h saja -- arm trailing 4x; BB-Upper arm-dini OFF; deal terbuka yg sudah armed di-un-arm sekali
- Tolak entry ATR ≥7% + Supertrend 1D turun
- Pantau dini menit 5 & 10: turun ≥2% dari entry → close
- Alasan: uji 1 menit, exit lama impas (+0,01%) → +0,47%/deal, TRAIN +0,58 / TEST +0,32
- Status: deploy 08/11 sore WIB
### KeltnerBreak-12h ganti rumus (3c5c19d)
- 03–04/10: 7-syarat lama → Keltner
- Status: berjalan; simulasi 08/11 mendukung tetap

## Masalah terbuka
- Jual manual di luar bot (BAT, DYM, TIA)
- Simulasi lama pakai candle 1 jam → terlalu optimis (terbukti: KB12h impas di 1 menit)
- Antrean ACT→SUPER gagal (NOTIONAL)
- Shared IP Railway (risiko ban) -- 08/11 terbukti: ban saat restart 17:48, ban ulang 18:43 (bobot IP 9.893, bot sendiri ~1.100) s/d ~20:27 WIB

## Langkah berikutnya
- KB12h ide a-d: hold >60 jam, setel ulang BTC-dump/early-cut, add fund saat untung, modal lebih besar tier Aktif
- Lalu TrenKonfirmasi-4h 1 menit + review-nya + "sesaat setelah add fund"
- Uji ulang "sesaat setelah open" dgn exit baru
- Tunggu 20 kejadian uji bayangan R2/R3
- Pantau [Binance-WEIGHT]
