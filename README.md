# Dayry n Co.

Mesin produksi video edukasi animasi pendek untuk YouTube Shorts.

Secara teknis ini adalah *LLM-based multi-agent workflow* dengan pola *orchestrator-workers* dan *human-in-the-loop*: urutan tahap diatur oleh kode (GitHub Actions), setiap tahap dikerjakan agent berbasis Claude dengan peran berbeda, dan manusia menyetujui di dua gerbang (memilih ide dan menyetujui video jadi). Tidak ada video yang tayang tanpa persetujuan manusia.

## Struktur

| Folder | Isi |
|---|---|
| `.github/workflows/` | Workflow GitHub Actions (uji, produksi, publikasi, statistik) |
| `pipeline/` | Orchestrator, retry, checkpoint |
| `render/` | Wrapper HyperFrames, ffmpeg, Whisper |
| `publisher/` | Klien YouTube Data API |
| `dashboard/` | Dashboard (Cloudflare Pages) |
| `worker/` | API Cloudflare Worker, cron watchdog, migrasi D1 |
| `schemas/` | Skema JSON antar tahap |

`DESIGN.md` adalah sistem desain dashboard.

## Catatan

Repo ini hanya berisi mesin. Prompt agent, aset karakter, dan arsip konten disimpan terpisah secara privat. Secret disimpan di GitHub Actions Secrets dan Cloudflare, tidak pernah di repo.

Status: dalam tahap persiapan.
