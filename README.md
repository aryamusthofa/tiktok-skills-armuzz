# tiktok-skills-armuzz

Portable Agent Skill (`SKILL.md`) untuk mengunduh dan menganalisis video TikTok secara mendalam (`.mp4` + metadata `.info.json`) langsung dari URL TikTok tanpa perlu download manual satu per satu.

## Fitur Utama (`analyze-tiktok-video`)

- **Prioritas Jalur Bertingkat:** Selalu mengutamakan unduhan penuh `.mp4` + `.info.json` via `yt-dlp`, dengan *fallback* browser kondisional hanya jika akses internet VM terkunci.
- **Micro-Batch Otomatis (3 Video):** Memproses daftar link banyak (7, 10, 20+) secara bertahap per 3 video tanpa berhenti sampai link terakhir selesai.
- **Analisis Audio-Visual & FYP:** Memetakan *hook* (0-3 detik), *open loop*, sinkronisasi *beat/SFX* ke *cut* visual, maksud konten, serta rasio *engagement* publik (`Like Rate`, `Comment Rate`, `Share Rate`).
- **Ekspor Snapshot:** Mendukung ekspor `.csv` / `.json` untuk pelacakan performa publik dari waktu ke waktu.

## Cara Pasang

### Via Skills CLI
```bash
npx skills add aryamusthofa/tiktok-skills-armuzz
```

### Manual (Salin `skills/analyze-tiktok-video/SKILL.md`)
- **Standar Lintas Agen (Copilot, OpenCode, Freebuff, Cursor):** `.agents/skills/analyze-tiktok-video/SKILL.md`
- **Claude Code:** `.claude/skills/analyze-tiktok-video/SKILL.md`
- **GitHub Copilot:** `.github/skills/analyze-tiktok-video/SKILL.md`
- **OpenCode:** `.opencode/skills/analyze-tiktok-video/SKILL.md`

## Prasyarat Lokal
- `yt-dlp` (`pip install yt-dlp`)
- `ffmpeg`
