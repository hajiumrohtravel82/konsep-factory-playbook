# Konsep Factory — Pabrik Keputusan Kreatif

**Video sinematik multi-brand tanpa tim produksi besar, tanpa biaya lisensi, dengan revisi yang murah.**

> "Yang dijual ke mitra bukan video jadi — tapi keputusan kreatif yang sudah disetujui:
> naskah 3 babak, lagu orisinal, dan 18 klip terpilih. Setelah itu render hanyalah
> eksekusi mesin yang hasilnya bisa diprediksi."

---

## Ceritanya dimulai dari satu kegagalan

Pada produksi pertama, teks di end-card terpotong: *"mroh"* — bukan *"umroh"*.
Huruf pertama tiap baris hilang, karena baris terlebar melebihi 1080px dan posisi-x
menjadi negatif. Video 2 menit itu sudah dirender, sudah di-encode, hampir diunggah.

Kami tidak memperbaiki videonya. Kami memperbaiki **pabriknya**.

Hari itu lahir satu aturan yang tidak pernah dilanggar lagi: *ukur lebar tiap baris
sebelum render — kalau lebar, render gagal sebelum satu frame pun dibakar.* Sejak
itu cacat yang sama **mustahil lolos**. Bukan karena orangnya lebih teliti, tapi
karena gerbangnya otomatis.

Itulah inti Konsep Factory: **setiap cacat yang pernah terjadi diubah menjadi
gerbang yang tidak bisa dilewati.**

## 7 Tahap, 2 Gate

| # | Tahap | Keluaran yang bisa dicek | Biaya | Status |
|---|-------|--------------------------|-------|--------|
| T0 | Brief | 1 halaman: brand, WA, destinasi, durasi, pilar emosional | — | INPUT |
| T1 | Konsep cerita | 3 babak + 18 scene + 1 baris hook + contact sheet klip | Rp 0 | ◆ **GATE 1** |
| T2 | Lagu | MP3 draft (2 seed kandidat) + lirik bertanda bagian | Rp 0 | ◆ **GATE 2** |
| T3 | Aset | 15–18 klip portrait terpilih + daftar kredit | Rp 0 | OTOMATIS |
| T4 | Timeline | `timeline.json` + teks, lolos gerbang lebar otomatis | Rp 0 | OTOMATIS |
| T5 | Render | master + encode web | listrik | OTOMATIS |
| T6 | QA | Laporan margin piksel + OCR per timestamp | — | GATE 3 |
| T7 | Live | URL + poster + tombol katalog + caption siap posting | — | TERBIT |

**Kenapa 2 gate cukup:** dari 30+ keputusan kreatif dalam satu produksi, hampir
semuanya ditentukan di T1–T2. Setelah Gate 2 lewat, sisa pekerjaan adalah mesin
(fetch → timeline → render → QA) yang tidak butuh selera manusia — hanya pantauan.

Manusia menilai di tempat yang mahal kalau salah (cerita, lagu).
Mesin mengerjakan tempat yang murah diulang (fetch, render, QA).

## Angka pipeline

| Metrik | Nilai |
|--------|-------|
| Fetch stok | 6 query / 8 detik |
| Kurasi klip | 24 klip / 1 sheet (1 vision call, ±5 menit) |
| Render final | ±3 menit |
| QA | otomatis — margin piksel + OCR |
| Biaya aset | Rp 0 (Pexels + AI lokal) |

## Bukti: kurasi menangkap FLAG yang manusia tidak lihat

Uji 24 klip → contact sheet → 1 vision call:

- **FLAG 3/24 (12,5%)**: subjek layar TV di query masjid, gerbang batu generik,
  watermark brand di balon.
- Tanpa kurasi, ketiganya masuk ke video mitra.
- Buka satu per satu: 40+ menit. Satu sheet: **5 menit.**

Lihat `proof/sheet-1.jpg` dan `proof/sheet-2.jpg` — persis sheet yang dipakai.

## 5 cacat yang pernah terjadi (dan tidak akan terulang)

| Cacat | Gejala nyata | Pencegahan sekarang |
|-------|--------------|---------------------|
| Teks terpotong | End-card kehilangan huruf pertama ("mroh") | Gerbang lebar otomatis + QA OCR per baris |
| Caption basi | Teks lama tertinggal di video, poster, og:desc | Daftar wajib 6 titik saat ganti caption |
| Logo latar putih | Kotak putih mencolok di halaman gelap | Chip putih rounded / PNG alpha |
| Master 111 MB | Halaman lambat, buffer lama | Encode web crf27 ≈ 30 MB, master disimpan lokal |
| Tanpa kurasi klip | Query samar → klip kota salah, watermark | Contact sheet + 1 vision call per sheet |

## Hasil nyata

31 proyek tercatat di `data/projects.public.json` — live di dashboard multi-brand:
8 kota Turki, Yordania & Al-Aqsa, Mesir, Uzbekistan, Serbia, Maroko, Andalusia,
Iraq, plus brand non-travel (keluarga, instansi). Satu produksi → tiga konten:
Reels penuh + teaser 60s + hook 15s.

---

## Isi repo ini

```
README.md                 ← Anda sedang membacanya
data/projects.public.json ← snapshot dashboard (sanitized, tanpa catatan internal)
proof/sheet-1.jpg         ← contact sheet kurasi: Makkah · Madinah · Al-Aqsa
proof/sheet-2.jpg         ← contact sheet kurasi: Mesir · Uzbekistan · Cappadocia
docs/PLAYBOOK.md          ← playbook operasional: gate, checklist, pola QC
```

Repo **private** berisi mirror penuh master file (HTML, JSON, sheet) + riwayat
perubahan — repo ini adalah versi publik terkurasi untuk mitra developer.

## Lisensi & kontak

Playbook dibagikan untuk mitra developer Panorama Digital AI.
Distribusi ulang komersial silakan hubungi dulu.

**Panorama Digital AI** — musik.ibas.biz.id/konsepfactory
