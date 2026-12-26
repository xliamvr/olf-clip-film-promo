# SOP banding rasio footage — skor tertinggi tercocok dipilih

Perintah Liam (2026-12-26): bandingkan sendiri berdasarkan skill
riset, cari skor tertinggi dan tercocok, lalu dipilih. Jangan asal
milih. Keseluruhan output tetap 9:16 (1080x1920); yang dibandingkan
hanya rasio footage film di dalamnya. Patokan Liam 2026-12-27:
utama 1:1 di tengah kanvas; bila footage terlalu zoom, wajah
terlalu besar, atau konteks hilang pakai 4:3; rasio lain
(3:4, 4:6, 16:9) hanya bila skor riset terbukti lebih baik dan
tidak melanggar dua aturan itu.
Metodologi risetnya ada di `templates/riset-akademik.md` di repo ini,
tidak perlu membaca skill akademik terpisah.

## Cara membandingkan (wajib, per scene terpilih)

1. Ambil frame uji yang sama dari scene terpilih: frame hook, frame
   emosi puncak, frame payoff. Crop frame yang sama ke rasio kandidat (wajib 1:1 dan 4:3),
   subjek diposisikan mengikuti subjek, jangan gepeng/stretch.
2. Hitung untuk tiap rasio: ukuran footage di kanvas (px dan % tinggi
   frame), faktor upscale dari resolusi sumber, tinggi band atas/
   bawah yang tersisa.
3. Nilai tiap rasio dengan matriks skor di bawah. Skor adalah
   penilaian pemakai skill berdasarkan frame uji, disebut sebagai
   penilaian, bukan fakta. Tulis bukti per skor (frame/detik/angka),
   bukan kesan umum.
4. Devil's Advocate tiap rasio: tulis kenapa rasio itu bisa gagal
   untuk scene ini, termasuk rasio pemenang.
5. Pilih skor total tertinggi yang tercocok. Seri: menangkan yang
   subjeknya paling utuh, lalu yang upscale-nya paling kecil, lalu
   yang paling dekat referensi/brief. Catat tie-break-nya.
6. Buktikan pilihan di QA frame berdampingan rasio kandidat sebelum
   render penuh. Rasio tanpa matriks/ledger = belum lolos.

## Matriks skor (0-5 per kriteria, total maks 30)

| Kriteria | Yang dinilai dari frame uji |
|---|---|
| Subjek utuh | Muka/badan subjek utama tidak kepotong, kepala tidak mentok batas footage/band |
| Aksi terbaca | Gerakan, lawan main, konteks scene yang membuat momen kuat tetap kelihatan |
| HD jernih | Faktor upscale kecil, tidak soft/pecah; downscale menang |
| Margin aman | Band cukup untuk logo+tanggal, kartu hook, quote tanpa kepotong/menimpa wajah; lockup logo dihitung terhadap tinggi band |
| Layar besar | Footage mengisi frame, tidak kecil full-width di kanvas kosong, band tidak mendominasi |
| Cocok referensi/brief | Bahasa visual sama referensi TikTok/brief Liam, bukan gaya karangan |

Skor 0 = gagal fatal (mis. muka kepotong, logo kepotong, upscale
pecah). Satu skor 0 di Subjek utuh atau Margin aman menggugurkan
rasio itu berapa pun totalnya.

## Template ledger banding rasio (isi per klip, simpan di ledger)

| Rasio | Footage px / % tinggi | Upscale | Subjek | Aksi | HD | Margin | Layar | Referensi | Total | Devil's Advocate |
|---|---|---|---|---|---|---|---|---|---|---|
| 1:1 | | | | | | | | | | |
| 3:4 | | | | | | | | | | |
| 4:6 | | | | | | | | | | |
| 4:3 | | | | | | | | | | |
| 16:9 | | | | | | | | | | |

Keputusan: rasio terpilih, skor, alasan spesifik, tie-break bila ada,
frame QA yang membuktikan. Ragu atau data kurang: pertahankan yang
sudah terbukti dan tanya Liam, jangan menebak.
