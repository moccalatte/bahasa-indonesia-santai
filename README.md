# Bahasa Indonesia Santai

Skill buat agent AI supaya nulis Bahasa Indonesia yang santai dan agak
gaul tapi tetap sopan, seperti orang Indonesia ngobrol sehari-hari. Buat
chat, penjelasan, cerita, opini, humor, caption, dan teks apa pun yang
capek lihat hasil AI yang kaku kayak buku pelajaran atau brosur. Ini
skill bahasa dan register, bukan skill jualan.

Versi: 0.4.0

## Bedanya dengan skill bahasa lain

- Skill bahasa polos (plain language) fokus ke kejelasan dan EYD buat
  dokumen, UI, dan layanan publik. Skill ini fokus ke register ngobrol
  sehari-hari: chat, penjelasan, cerita, opini, humor, sampai caption.
- Skill humanizer fokus ngilangin pola tulisan AI sambil mempertahankan
  nada yang sudah ada. Skill ini ngajarin nada santai-gaul-sopan dari awal,
  termasuk level bahasa, dosis partikel, dan preset platform.

Keduanya bisa dipakai bareng: skill ini buat nulis draft-nya, humanizer
buat audit terakhir kalau perlu.

## Cara pasang

Skill ini cuma satu file `SKILL.md`. Salin folder ini ke folder skill
agent kamu, misalnya:

- Claude Code: `~/.claude/skills/bahasa-indonesia-santai/`
- Codex CLI: `~/.agents/skills/bahasa-indonesia-santai/`
- Hermes: folder `skills/` di profil yang mau dipakai.
- Agent lain yang baca `SKILL.md`: ikuti folder skill-nya masing-masing.

Kalau agent kamu nggak mendukung skill, tempel isi `SKILL.md` sebagai
instruksi sistem atau konteks proyek. Isinya tetap jalan.

## Cara pakai

Cukup minta seperti biasa, skill-nya yang ngatur bahasanya:

- "Jelaskan kenapa langit warnanya biru, buat orang awam."
- "Rewrite teks ini jadi santai tapi tetap sopan: ..."
- "Buatkan balasan chat buat teman yang ngajak main tapi aku lagi capek."
- "Buatkan thread sharing tips hemat listrik buat ibu-ibu."
- "Buatkan caption sambal bawang botolan, harga Rp25.000 per 150 gram."

Tanpa detail tambahan, default-nya level santai sopan, sapaan `aku/kamu/kita`,
audiens umum.

## Profil suara (disarankan)

Hasil paling enak datang kalau agent tahu suara kamu. Isi template ini,
simpan di file konteks agent kamu, atau tempel di awal sesi:

```md
## Profil suara
- Lawan bicara / pembaca:
- Level: santai sopan / gaul akrab / gaul tongkrongan
- Sapaan diri: aku / gue / saya / nama brand
- Sapaan pembaca: kamu / lo / lu / kak / bun / teman-teman
- Konteks utama: chat / penjelasan / cerita / konten / jualan
- Kata yang sering dipakai:
- Kata yang dilarang:
- Contoh tulisan yang paling mirip suara saya:
  1.
  2.
  3.
```

Catatan ejaan: yang benar `gue`, bukan `gw`. `lo` dan `lu` dua-duanya
boleh, pilih satu dan konsisten.

## Isi folder

- `SKILL.md` — skill-nya, ini yang dibaca agent.
- `README.md` — file ini.
- `tests.md` — prompt uji dan kriteria lulus buat ngecek skill ini beneran
  kepakai di agent dan model yang berbeda.

## Lisensi

MIT. Bebas dipakai, diubah, dan disebar, termasuk buat keperluan komersial.
