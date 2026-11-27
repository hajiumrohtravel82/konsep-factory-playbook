# PLAYBOOK — Operasional Konsep Factory

Dokumen kerja untuk mitra developer yang akan menjalankan pipeline ini sendiri.
Baca berurutan: Gate 1 → Gate 2 → checklist produksi → pola QC.

---

## 1. GATE 1 — Konsep cerita (T1)

**Prinsip:** keputusan yang salah di T1 harganya 100× lebih murah daripada di T5.

Keluaran wajib sebelum gate lolos:

1. **Naskah 3 babak** — pembuka (hook, 0–5 dtk), isi (perjalanan/bukti), penutup (CTA).
2. **18 scene** dengan satu baris deskripsi per scene.
3. **1 baris hook** — kalimat yang bikin orang berhenti scroll.
4. **Contact sheet klip** — 4 klip/query disusun jadi 1 grid, lalu 1 vision call
   menilai SEMUA isi sekaligus.

### Checklist review Gate 1

- [ ] Hook muncul di detik pertama (bukan judul brand)?
- [ ] Pilar emosional jelas & berbeda dari musim sebelumnya?
- [ ] Tiap klip sudah lewat kurasi subjek (bukan cuma "cocok query")?
- [ ] Klip ber-bendera/logo/teks asing sudah dibuang?
- [ ] Klaim sejarah punya dasar (nama situs, tahun, sumber)?
- [ ] Contact sheet tersimpan sebagai bukti review?

**Putaran 2 (pasca-unduh) wajib:** klip yang sudah diunduh bisa tetap salah —
kasus nyata: gereja bersalib & menara gaya Maroko lolos query, masuk daftar buang
di putaran 2. Selalu periksa ULANG isi file setelah unduh.

---

## 2. GATE 2 — Lagu (T2)

Keluaran wajib:

1. **MP3 draft per kandidat seed** (minimal 2) — jangan render final sebelum pilihan.
2. **Lirik bertanda bagian** (verse/bridge/reff/outro) — untuk cek struktur take.
3. **Verifikasi tagline ekor** via transkrip: tagline brand harus UTUH di detik
   terakhir, bukan terpecah/terpotong.

### Pola kegagalan ACE-Step yang sudah diketahui

- **Ekor mengulang** baris reff/akhir → cek 10 detik terakhir selalu.
- **Kuota baris diperebutkan**: satu seksi penuh → seksi lain terpotong.
  Take seimbang > take sempurna di satu seksi.
- **Baris pendek 5–9 suku kata** → struktur take jauh lebih utuh.
  (Bukti: bridge 8 baris sering gugur, bridge 6 baris lolos utuh.)
- Verifikasi BUKAN dari file mp3 hasil potong (bisa meleset ±8 dtk) —
  potong dari WAV dengan `-ss` SETELAH `-i`, atau transkrip master penuh dulu.

### Checklist review Gate 2

- [ ] Semua kandidat seed sudah didengar + punya catatan jujur (blend/potong/vokal asing + timestamp)?
- [ ] Tagline ekor terverifikasi UTUH (sebutkan rentang detik)?
- [ ] Lirik final terkunci (perubahan teks = render ulang)?
- [ ] Durasi audio sesuai durasi video target?

---

## 3. Checklist produksi (T3–T5)

**Aset (T3)**
- [ ] 15–18 klip portrait terpilih, kredit tercatat (kewajiban lisensi Pexels).
- [ ] Putaran 2 pasca-unduh sudah dilakukan.

**Timeline (T4)**
- [ ] `timeline.json` valid, semua baris lolos **gerbang lebar otomatis**
      (baris terlebar ≤ lebar frame − margin; kalau lebar → render dibatalkan).

**Render (T5)**
- [ ] Master disimpan lokal, **encode web terpisah** (crf27 ≈ 30 MB) yang diupload.
- [ ] Satu produksi dipotong jadi 3: Reels penuh + teaser 60s + hook 15s.

---

## 4. QA (T6) — gate terakhir sebelum live

QA otomatis, tapi hasilnya dibaca manusia. Dua pemeriksaan:

1. **Margin piksel per baris** — teks tidak menyentuh tepi, tidak terpotong kiri/kanan.
2. **OCR per timestamp** — teks di frame == teks yang diinginkan (menangkap
   caption basi, newline literal, huruf hilang).

Lolos = semua titik PASS. Gagal = kembali ke T4/T5 (mesin), BUKAN ke T1
(kalau kembali ke T1 berarti brief-nya yang salah — beda masalah).

### Daftar wajib saat ganti caption (anti-caption-basi)

Setiap kali mengubah caption, periksa SEMUA titik ini:
`video` → `poster.jpg` (OCR) → salinan halaman → `og:description` → tombol katalog → deskripsi scene.

---

## 5. Pola QC yang bisa dipakai ulang

**Contact sheet + 1 vision call** — untuk menilai banyak gambar sekaligus:
grid berlabel indeks → satu pertanyaan vision → semua nilai dalam satu langkah.
Terbukti: 24 klip → 3 FLAG dalam 5 menit.

**Verifikasi klaim sejarah sebelum render** — cocokkan kalimat di narasi dengan
fakta (tahun, nama asal-usul situs). Kasus nyata: "Giralda dulunya menara masjid"
dikonfirmasi → klaim aman; query yang menipu (klip kota lain) dibuang.

**Durasi video = durasi lagu, atau sebaliknya** — dua mode pipeline:
- normal: lagu dibuat sesuai durasi video;
- terbalik: video dipotong sesuai durasi lagu (kasus "lagu dibuat menyesuaikan durasi video").
Pilih salah satu di brief, jangan campur di tengah.

---

## 6. Aturan yang tidak boleh dilanggar

1. **Tidak ada script/secret di webroot.** Token selalu server-side, tak pernah lewat HTTP.
2. **Render = mesin.** Kalau ada selera manusia yang dibutuhkan di T4–T6, itu
   berarti Gate 1/2 belum cukup baik — kembali ke atas, bukan menyelipkan review manual.
3. **Satu perubahan caption = enam titik diperiksa.** Tanpa kecuali.
4. **Setiap cacat baru yang ditemukan → ditambahkan sebagai baris di tabel
   "5 cacat" README** — pabrik belajar secara terbuka.
