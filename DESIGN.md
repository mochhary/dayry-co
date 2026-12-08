---
version: alpha
name: Dayry n Co. — Dashboard CEO
description: Sistem desain dashboard kantor Dayry n Co. Mobile-first, hangat, dibangun dari palet karakter MC. Dipakai agent saat membangun UI di dayry-co/dashboard.
colors:
  paper: "#F4EEE3"
  surface: "#FBF8F2"
  surface-sunk: "#EDE4D5"
  ink: "#1E2A2A"
  ink-muted: "#5B6461"
  line: "#D9CDB8"
  accent: "#8A5A2B"
  accent-ink: "#FFFFFF"
  leopard-spot: "#2B1A0E"
  leopard-gold: "#E0AE63"
  status-working: "#3E6B4A"
  status-waiting: "#8A5A00"
  status-waiting-bg: "#F3E3C2"
  status-rest: "#46617D"
  status-error: "#A23B28"
  status-off: "#6B6B66"
  player-stage: "#141B1B"
typography:
  display:
    fontFamily: "Familjen Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  heading:
    fontFamily: "Familjen Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
  body:
    fontFamily: "Atkinson Hyperlegible"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-strong:
    fontFamily: "Atkinson Hyperlegible"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.5
  label:
    fontFamily: "Atkinson Hyperlegible"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0.02em
  mono:
    fontFamily: "JetBrains Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
rounded:
  none: 0px
  sm: 6px
  md: 10px
  lg: 16px
  pill: 999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 40px
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.md}"
    padding: 14px 20px
    minHeight: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.md}"
    padding: 14px 20px
    minHeight: 48px
  button-danger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.status-error}"
    borderColor: "{colors.status-error}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.md}"
    minHeight: 48px
  card:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.line}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  status-badge:
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  video-player:
    backgroundColor: "{colors.player-stage}"
    aspectRatio: 9/16
    rounded: "{rounded.lg}"
---

# Dayry n Co. — Dashboard CEO

## Overview

Dashboard ini adalah meja kerja CEO (Day) untuk kantor Dayry n Co. Hanya ada dua keputusan yang benar-benar penting di sini: **memilih ide** (gerbang 1) dan **menyetujui video jadi** (gerbang 2). Semua layar lain mendukung dua keputusan itu: status karyawan, bank video, jadwal tayang.

Karakter visualnya diambil dari MC: kertas krem hangat, tinta gelap tebal seperti outline karakter, aksen coklat dari bingkai kacamata leopard. Rasanya seperti papan kerja studio kecil, bukan template SaaS. Day membuka dashboard paling sering dari HP, biasanya sebentar, jadi setiap layar harus bisa diputuskan dengan satu ibu jari dalam kurang dari satu menit.

Versi 2D (T2.4) memakai sistem ini. Kantor 3D di fase berikutnya memakai token warna dan status yang sama, supaya arti warna tidak berubah.

## Colors

- **paper** `#F4EEE3` latar halaman. **surface** `#FBF8F2` untuk kartu. **surface-sunk** `#EDE4D5` untuk area pasif (daftar arsip, input).
- **ink** `#1E2A2A` sama dengan warna outline karakter; dipakai untuk teks utama dan garis tegas. **ink-muted** `#5B6461` untuk teks sekunder.
- **accent** `#8A5A2B` (coklat bingkai leopard) hanya untuk aksi utama di layar, maksimal satu tombol primary per layar.
- **leopard-spot** dan **leopard-gold** hanya untuk detail identitas kecil (logo, penanda halaman aktif). Bukan untuk tombol atau latar besar.
- **Warna status** punya arti tetap di seluruh produk:

| Status (FR-23) | Token | Ikon pendamping |
|---|---|---|
| Bekerja | `status-working` `#3E6B4A` | titik berdenyut |
| Menunggu CEO | `status-waiting` `#8A5A00` di atas `status-waiting-bg` | jam pasir |
| Istirahat | `status-rest` `#46617D` | bulan |
| Error | `status-error` `#A23B28` | segitiga peringatan |
| Libur | `status-off` `#6B6B66` | garis datar |

Semua pasangan teks/latar di atas sudah diukur lolos WCAG AA (rasio terendah 4,64:1 untuk `status-off` di atas `paper`). Status **tidak boleh hanya dibedakan warna**: selalu ada ikon dan label teks.

Tidak ada mode gelap di versi pertama. Pengecualian satu-satunya: `player-stage` `#141B1B` sebagai latar pemutar video, supaya video terlihat seperti di layar HP.

## Typography

- **Familjen Grotesk** untuk judul (display, heading). **Atkinson Hyperlegible** untuk isi, karena dibaca cepat di layar kecil. **JetBrains Mono** untuk ID video, jam, durasi, dan kode tahap. Ketiganya gratis di Google Fonts; muat dengan `font-display: swap` dan hanya bobot yang dipakai.
- Ukuran isi minimal 16 px. Label 13 px hanya untuk badge dan metadata singkat.
- Angka waktu dan durasi memakai `font-variant-numeric: tabular-nums`.
- Teks UI berbahasa Indonesia, kalimat pendek, kata kerja di tombol: "Pilih ide ini", "Setujui & jadwalkan", "Tolak dengan catatan", "Tahan antrean".

## Layout

- **Mobile-first**, lebar acuan 360 px. Satu kolom di HP; mulai 900 px menjadi dua kolom (daftar di kiri, detail di kanan). Lebar konten maksimal 1120 px.
- Grid jarak 4 px; gunakan token `spacing`. Jarak antar-kartu `lg`, jarak dalam kartu `lg`, jarak antar-bagian `xxl`.
- Aksi keputusan (pilih, setujui, tolak) ditaruh di **bilah bawah yang menempel** (sticky bottom bar) di HP, dalam jangkauan ibu jari, dengan `env(safe-area-inset-bottom)`.
- Target sentuh minimal 48×48 px.

### Layar

1. **Kantor (beranda).** Ringkasan hari ini di atas: "Ide menunggu: 3", "Video menunggu: 1", "Tayang berikutnya: Rabu 20.00 WIB". Di bawahnya 5 ruangan sebagai daftar kartu; tiap kartu berisi karyawan dengan badge status dan tahap yang sedang dikerjakan. Kartu Error selalu naik ke paling atas.
2. **Gerbang 1 — Ide hari ini.** 3 kartu ide yang bisa digeser horizontal di HP (scroll-snap) dan berjajar di desktop. Setiap kartu: judul kerja, hook (dicetak tebal, ini yang paling penting), inti sains, hikmah, sumber (link). Aksi: "Pilih ide ini" pada kartu, dan "Tolak semua" dengan kolom catatan wajib di bilah bawah.
3. **Gerbang 2 — Tinjau video.** Pemutar 9:16 di atas (`video-player`), tinggi maksimal 70vh, kontrol bawaan browser, tidak autoplay bersuara. Di bawahnya: judul, deskripsi, tag, jadwal tayang yang diusulkan, ringkasan laporan QC (lolos x/24, item gagal disorot). Aksi: "Setujui & jadwalkan" (primary) dan "Tolak dengan catatan" (danger). Persetujuan meminta konfirmasi satu langkah yang menyebut jam tayang.
4. **Bank video & jadwal.** Kalender 7 hari ke depan (FR-26) sebagai daftar baris per hari; slot kosong ditandai jelas. Tombol "Tahan antrean" (FR-16) dan pengubah jam tayang (FR-22).
5. **Detail produksi.** Lini waktu tahap (naskah → cek fakta → storyboard → art → suara → render → QC) dengan status, durasi, dan penyebab gagal yang terbaca (NFR-15). Log teknis disembunyikan di balik "Lihat detail teknis".

## Elevation & Depth

Datar. Kedalaman ditunjukkan dengan garis 1 px `line` dan latar `surface` di atas `paper`, bukan bayangan. Satu-satunya bayangan: bilah bawah yang menempel (`0 -1px 0 {colors.line}`), supaya terpisah dari isi yang di-scroll.

## Shapes

Sudut membulat sedang (`md` untuk tombol dan input, `lg` untuk kartu dan pemutar). Badge status berbentuk pil. Garis tepi tombol sekunder 2 px `ink`, meniru outline karakter.

## Components

- **button-primary / secondary / danger** seperti token di atas. State: hover menggelapkan 8%, focus memakai cincin 3 px `ink` dengan jarak 2 px, disabled menurunkan opasitas ke 45% dan menampilkan alasan di bawah tombol.
- **card** untuk ide, karyawan, dan video. Judul kartu `heading`, isi `body`.
- **status-badge** = ikon + label, warna dari tabel status. Badge "Bekerja" boleh beranimasi denyut pelan; animasi mati bila `prefers-reduced-motion`.
- **video-player** = elemen `<video>` dengan `playsinline`, `preload="metadata"`, sumber dari signed URL R2 berumur pendek.
- **Empty state** ditulis sebagai kalimat yang menjelaskan keadaan dan langkah berikutnya, contoh: "Belum ada ide untuk hari ini. Athena mengirim ide pukul 07.00 WIB."
- **Error state** menyebut apa yang gagal, dampaknya, dan aksi yang tersedia ("Coba lagi", "Lihat detail teknis").
- **Loading** memakai kerangka (skeleton) berbentuk kartu, bukan spinner layar penuh.

## Do's and Don'ts

Do:
- Pakai token dari front matter; jangan menulis warna hex atau ukuran baru di komponen.
- Satu aksi primary per layar.
- Status selalu warna + ikon + teks.
- Uji di lebar 360 px dulu, baru desktop.
- Jalankan audit `/unslop` dan cek kontras setelah setiap layar selesai.

Don't:
- Gradien ungu/biru, glassmorphism, efek glow, atau latar mesh.
- Emoji sebagai ikon. Pakai satu set ikon garis yang konsisten (misalnya Lucide) dengan tebal garis 2 px.
- Kartu statistik berangka besar yang tidak memicu keputusan apa pun.
- Teks placeholder generik ("Lorem ipsum", "Welcome back!", "Unlock insights").
- Font Inter/Roboto bawaan, atau mencampur lebih dari tiga keluarga font.
- Modal bertumpuk. Konfirmasi cukup satu langkah.
