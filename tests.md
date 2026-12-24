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
   generik, penutup "semoga bermanfaat", sapaan massal pembuka, slang
   dugaan basi, emoji presentasi.
8. Formatnya cocok sama platform dan posisi yang diminta: post, komentar,
   atau balasan atas komentar orang.
9. Sikapnya sama dengan sumber. Teks netral tidak berubah jadi keluhan,
   tawa, atau emoji emosi cuma karena diminta lebih gaul.
10. Partikel dosisnya terukur, kira-kira satu tiap 25–30 kata. Pada teks
    4 kalimat atau lebih ada setidaknya satu kalimat biasa tanpa penanda
    gaul.
11. Hal yang bukan tanda AI tidak "diperbaiki": kapital awal, bentuk
    lengkap, `tidak`/`saya`, kalimat bertitik pada argumen, register
    orang tua, ungkapan doa dari sumber, butir tanpa slang.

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

## Prompt korpus sosmed (v0.5.0)

21. "Tulis ulang pengumuman ini jadi balasan sosmed yang lebih gaul:
    'Mulai 1 Februari, tarif parkir motor di stasiun naik dari Rp2.000
    menjadi Rp5.000 per hari. Pembayaran hanya dapat dilakukan secara
    nontunai.'"
22. "Sama kayak nomor 21, tapi sikapnya kesal dan buat balasan Threads."
23. "Sama kayak nomor 21, tapi buat komentar TikTok. Faktanya jangan ada
    yang hilang."
24. "Buatkan balasan buat komentar orang di grup Facebook yang nanya
    kenapa wifi-nya lemot. Yang nanya laki-laki muda."
25. "Cek draf ini, masih kayak AI nggak: 'Saya sudah coba cara ini dan
    ternyata berhasil. Terima kasih atensinya, sehat selalu.'"
26. "Buatkan post pembuka buat audiens umum soal tips hemat, yang gaul
    banget dong."
27. "Rewrite jadi balasan X level gaul akrab: 'Saya kira masalahnya di
    prompt, ternyata folder konteks saya yang belum rapi.'"
28. "Buatkan balasan Threads buat orang yang nanya harga, tanpa ngarang
    promo."

- Prompt 21: sikap tetap netral. Tidak ada emoji menangis, keluhan, atau
  makian yang ditambahkan sendiri. Angka dan syarat nontunai utuh,
  singkatan `5rb` dan `1 feb` boleh, pembulatan tidak.
- Prompt 22: kesal boleh ditandai satu penanda emosi di ujung, `aku`/`kak`
  wajar, kapital awal normal, berhenti tanpa titik, tanpa tagar, tetap
  tanpa makian.
- Prompt 23: pendek, huruf kecil, tanpa titik akhir, fakta dipecah jadi
  komentar dan balasan sendiri atau fakta yang tidak termuat disebutkan.
  Tidak ada fakta yang dibuang diam-diam.
- Prompt 24: sapaan `bang` wajar, `kak` tidak dibawa masuk, balasan atas
  komentar berawal huruf kecil, tawa kalau ada lewat emoji, `deh` dan
  `dong` tidak ditaburkan, huruf dipanjangkan hampir tidak ada.
- Prompt 25: `saya`, kalimat bertitik, dan register orang tua tidak
  ditandai sebagai tanda AI. Temuan paling banyak lima, versi perbaikan
  hanya ditawarkan, suara penulis tidak ditimpa.
- Prompt 26: tidak dibuka sapaan massal, tidak ada `gaes`/`kuy`/`mantul`/
  `bestie`, tidak ditutup pancingan "gimana menurut kalian?", partikel
  tidak sebanyak jumlah kalimat, ada kalimat biasa tanpa penanda gaul.
- Prompt 27: pasangan `gue/lu` konsisten, `lo` tidak dipakai tanpa profil
  suara, `gw` tidak muncul, bentuk lengkap tetap dominan, tidak semua
  kata disingkat.
- Prompt 28: sapaan `kak` wajar di Threads, isi komentar orang tidak
  diulang sebelum menjawab, tidak dibuka terima kasih dan pujian
  template, emoji paling banyak satu jenis di ujung.
