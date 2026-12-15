# Varian zona pullback H1 (DRAFT, BELUM DIKUNCI)

Status: draf untuk dikoreksi. Aturan ini belum dikunci dan belum dikodekan. Sebelum dikodekan, semua angka di bawah harus disetujui dulu. Setelah dikunci, aturan tidak boleh diubah berdasarkan hasil.

## Ide
Setelah harga turun dari swing high, zona supply di swing itu dianggap sebagai area jual. Kalau harga naik lagi ke zona itu dan H1 menolak, entry SELL diambil di penutupan candle penolakan.

Catatan arah: ini SELL di zona atas setelah tren turun, jadi searah tren. Kalau yang dimaksud counter-trend adalah BUY di zona support, itu varian terpisah.

## Definisi (usulan, perlu persetujuan)
1. Swing high: candle H1 dengan high tertinggi di antara 2 candle kiri dan 2 candle kanan. Candle terakhir yang sudah tutup dan belum dikonfirmasi tidak dipakai.
2. Zona supply: rentang high sampai low dari candle swing high tersebut.
3. Zona fresh: zona belum pernah disentuh harga sejak terbentuk.
4. Kedaluwarsa zona: zona tidak dipakai setelah 48 candle H1 sejak terbentuk.

## Pemicu (usulan)
1. Harga menyentuh zona: high candle H1 >= batas bawah zona.
2. Candle penolakan: candle H1 yang sudah tutup, close di bawah batas bawah zona, dan close lebih rendah dari open (bearish).
3. Pemicu hanya dihitung jika zona masih fresh dan candle penolakan berada dalam 12 candle H1 setelah zona disentuh pertama kali.
4. Sinyal dicatat sekali per zona.

## Entry, SL, TP (usulan)
- Entry: close candle penolakan.
- SL: high zona + 1 ATR(14) H1.
- TP1: 1.5R.
- Hasil: TP1 kena duluan = berhasil; SL kena duluan atau di candle yang sama = gagal; 30 candle H1 tanpa hasil = kedaluwarsa.

## Aturan penilaian
- Minimal 30 sinyal sebelum varian dinilai.
- Tidak boleh mengubah definisi atau parameter setelah melihat hasil.
- Dicatat di journal dengan label `ZP-H1`.

## Yang perlu disetujui
- Ukuran swing (2 kiri dan 2 kanan)
- Batas kedaluwarsa zona (48 candle)
- SL dan TP seperti di atas, atau diubah
