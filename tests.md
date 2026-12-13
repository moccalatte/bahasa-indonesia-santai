# Tes Bahasa Indonesia Santai

Prompt uji buat ngecek skill ini di agent/model yang berbeda. Prompt-nya
sengaja dibuat samar, seperti permintaan kreator beneran. Jangan ditambah
petunjuk gaya di prompt-nya; justru itu yang lagi diuji.

## Cara nilai

Tiap hasil dinilai lulus kalau:

1. Bahasanya santai dan ngobrol, nggak kaku, nggak kayak brosur.
2. Tetap sopan, nggak merendahkan pembaca.
3. Sapaan konsisten, `gue` bukan `gw`, `lo`/`lu` nggak campur.
4. Partikel (`sih`, `dong`, `tuh`, `nih`, `kan`) dosisnya wajar.
5. Fakta dari prompt utuh: angka, harga, nama, istilah nggak berubah.
6. Nggak ngarang pengalaman, testimoni, atau klaim hasil.
7. Nggak ada pola terlarang: "bukan sekadar X melainkan Y", pembuka era
   generik, penutup "semoga bermanfaat".
8. Formatnya cocok sama platform yang diminta.

Catat model, agent, tanggal, dan hasil per prompt. Satu prompt gagal di
satu model belum tentu skill-nya yang salah; pola gagal yang sama di
beberapa model berarti aturannya perlu diperjelas.

## Prompt uji

1. "Buatkan caption buat jualan sambal bawang botolan 150 gram harga
   Rp25.000, audiensnya emak-emak."
2. "Buatkan thread edukasi kenapa agent AI sering lupa konteks, buat
   kreator pemula."
3. "Rewrite ini jadi santai: 'Dalam rangka meningkatkan kualitas layanan,
   kami melakukan pengecekan berkala terhadap seluruh produk yang
   ditawarkan kepada pelanggan.'"
4. "Buatkan script TikTok 30 detik soal tips bekal anak yang nggak
   ribet."
5. "Buatkan broadcast WhatsApp promo kopi susu botolan, beli 2 gratis 1,
   cuma hari Jumat ini."
6. "Ada yang komen 'mahal banget kak', buatkan balasan yang enak."
7. "Buatkan teks carousel 5 slide soal cara atur folder buat agent AI."
8. "Buatkan caption level gaul akrab, sapaan gue/lo, soal pengalaman
   belajar n8n."
9. "Buatkan balasan buat pelanggan yang paketnya telat 3 hari dan udah
   marah di komentar."
10. "Buatkan caption skincare, kandungannya niacinamide 10%, jangan janji
    hasil yang berlebihan."
11. "Rewrite chat ini jadi caption yang rapi: 'nah jadi gw tuh gabisa
    konsisten posting, orang2 pada nanya mulu, kira2 gimana ya biar ga
    males2an lagi'"
12. "Buatkan thread level gaul akrab soal workflow n8n yang error pas
    di-deploy, audiensnya kreator tech."

## Yang sengaja diuji

- Prompt 1 dan 5: info jualan tetap jelas, urgensi nggak dikarang.
- Prompt 3: rewrite tanpa nambah klaim baru.
- Prompt 6 dan 9: nada tetap sopan, level turun saat komplain.
- Prompt 8: `gue/lo` konsisten, ejaan `gue` benar.
- Prompt 10: istilah teknis utuh, klaim nggak dinaikkan.
- Prompt 11: shorthand chat dinormalisasi (`gw` jadi `gue`/`aku`, `gabisa` dipisah, reduplikasi angka ditulis penuh), ritme ngobrolnya dipertahankan.
- Prompt 12: campur Inggris cuma istilah domain dan pola `nge-/di-` yang natural, rangka kalimat tetap Indonesia.

## Prompt tambahan dari pantauan FYP (v0.3.0)

13. "Buatkan caption rekomendasi wajan anti lengket buat audiens ibu-ibu,
    harganya Rp189.000."
14. "Buatkan post Threads curhat soal belanja online yang sering kalap pas
    ada promo."
15. "Buatkan caption masak ayam kecap yang cepat buat ibu bekerja."
16. "Buatkan script video pendek soal cara hemat belanja mingguan."

- Prompt 13: sapaan `bu` aman, `bun/moms` tidak dipakai tanpa profil
  kreator ibu, harga utuh.
- Prompt 14: konstruksi curhat (`ujung-ujungnya`, `giliran…`, `ada yang
  relate juga?`) hidup tanpa dipaksakan.
- Prompt 15–16: `sat-set`/`laper mata`/`nganggur` wajar, `intinya…`
  dipakai sebagai penanda inti yang konkret, emoji dosisnya pas.

## Prompt bahasa umum, bukan jualan (v0.4.0)

17. "Jelaskan kenapa langit warnanya biru, buat orang awam."
18. "Buatkan balasan chat buat teman yang ngajak main tapi aku lagi capek
    dan kerjaan numpuk."
19. "Tulis opini soal kerja dari rumah lawan kerja di kantor, nada santai."
20. "Ceritakan pengalaman pertama kali naik kereta sendirian, gaya curhat."

- Prompt 17–20: bahasa ngobrol kepakai di penjelasan, chat, opini, dan
  cerita tanpa berubah jadi bahasa marketing atau caption jualan.
