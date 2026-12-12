---
name: analyze-tiktok-video
description: Download and deeply analyze TikTok videos (.mp4 + .info.json metadata) directly from TikTok URLs (tiktok.com, vm.tiktok.com, vt.tiktok.com) using yt-dlp. Always prioritize yt-dlp + .mp4 inspection first; use browser automation ONLY as a conditional fallback when VM outbound internet is unavailable or blocked. Covers visual frames, audio, audio-visual beat/SFX sync, TikTok FYP viral triggers (hooks, open loops, retention pacing, comment/share bait), comparative breakdowns, actionable creator/affiliate tips, public engagement metrics, and optional CSV/JSON snapshot export in 3-video micro-batches.
---
# analyze-tiktok-video

Analyze TikTok videos deeply using a conditional priority ladder: always attempt full `.mp4` + `.info.json` download via `yt-dlp` first, and only fall back to browser/web inspection if outbound network access is unavailable or blocked by environment policy.

## When to Use

- The user shares one or more TikTok URLs (`tiktok.com`, `vm.tiktok.com`, `vt.tiktok.com`) and wants a deep breakdown of visuals, audio, sync, FYP triggers, intent, or public engagement metrics.
- The user sends a large list of TikTok links (7, 10, 20+) to analyze end-to-end in a single request.
- The user wants to compare viral vs smaller videos or get actionable tips for creators, affiliates, or casual content.

## Verified Operational Rules (Session Policy & Diagnostics)

Scope note: The `POLICY_DECISION_DENY` and sandbox proxy SSL issues below have so far only been observed on Google Gemini's cloud sandbox VM environment. Local PC agents (Freebuff, OpenCode, Copilot, Claude Code) or other cloud environments typically do not have these host-level VM network restrictions.

- **Host-locked session (`POLICY_DECISION_DENY` on a single URL, Google VM):** Outbound VM internet is controlled by session configuration, not prompt wording. If outbound internet cannot be enabled in the session and a single `yt-dlp` command is denied, do not retry `yt-dlp` with loops or workarounds. Immediately pivot to **Tier 2** (or inform the user honestly and recommend a session with outbound internet or a local PC agent).
- **Avoid Python `subprocess` multi-URL loops in sandboxed bash:** On Google's sandbox VM, even when internet is enabled, inline Python scripts looping `subprocess.run` over multiple URLs in one command can trigger `POLICY_DECISION_DENY`. Prefer explicit single-URL `yt-dlp` commands (at most 3 per micro-batch step).
- **Proxy SSL & TikTok server codes:** Pass `--no-check-certificates` if proxy SSL errors (`CERTIFICATE_VERIFY_FAILED`) occur. Errors `10231` / `10240` (`Video not available`) come from TikTok's own servers (deleted/private post, geo-restriction, or photo carousel without an `.mp4` stream).

## Conditional Priority Ladder

### Tier 1 (Primary - Always Try First): Full `.mp4` + `.info.json` via `yt-dlp`

1. **Preflight check (1 link first) & dependencies:** Check `which yt-dlp || pip install -q yt-dlp` and `which ffmpeg`. Enable outbound internet access if supported. Test 1 link with an explicit `yt-dlp` command first before running a large batch. Do NOT use browser automation if Tier 1 can run.
2. **Automatic 3-video micro-batches (for >3 links):** Split URLs into sequential batches of **at most 3 links per batch** (1-3, 4-6, 7-9, etc.) and **execute all batches continuously without pausing to ask the user between batches.**
3. **Download each batch using explicit single-URL `yt-dlp` commands:** Save to `./tmp_tiktok/`:

```bash
yt-dlp --no-check-certificates --write-info-json \
  -o "./tmp_tiktok/b1_1.%(ext)s" \
  --print after_move:filepath \
  "<TIKTOK_URL>"
```

4. **Extract metrics & compute ratios:** Read `uploader`, `channel`, `title`, `description`, `duration_string`, `upload_date`, `view_count`, `like_count`, `comment_count`, `repost_count`, `track`, `artist`, and compute `Like Rate`, `Comment Rate`, and `Share Rate`.
5. **Inspect visuals and audio:**
   - Open up to 3 `.mp4` files per step directly if native video viewing is supported (downscale with `ffmpeg` if needed).
   - Otherwise extract keyframes (`ffmpeg -i input.mp4 -vf "fps=0.5,scale=720:-1" frames/frame_%03d.jpg -y`) and audio/transcript (`ffmpeg` + `whisper`/`faster-whisper`).
   - Delete processed `.mp4` files before starting the next batch.

### Tier 2 (Conditional Fallback): When VM Network Is Blocked or Unavailable

Only trigger Tier 2 if a single-URL `yt-dlp` command fails due to policy blocks or missing outbound network access:

1. **Try lightweight web fetch first** to extract resolved titles, captions, or metadata if accessible.
2. **Use a browser agent conditionally** (1-2 URLs per task):
   - Open the TikTok URL, dismiss any guest/login popup if a skip/close button (e.g., "Skip" / "Lewati" / "X") is available, and capture creator handle, caption, hashtags, audio name, visible stats (views, likes, comments, shares), opening visual scene, on-screen text, and top comments.
   - **Be transparent:** Explicitly inform the user that Tier 2 reflects web-page observation rather than full frame-by-frame `.mp4` audio/video inspection, and offer direct `.mp4` upload if deeper sync analysis is needed.

## Analysis Framework (Deep Breakdown)

1. **Metadata & Performance:** Creator, upload date, duration, audio/track, views, likes, comments, reposts, and engagement ratios.
2. **Hook (0-3s) & Open Loop:** Opening frame, text hook, spoken hook, and curiosity gap.
3. **Audio-Visual Sync & Pacing:** Timecoded mapping of music beats, SFX, or vocal emphasis aligned with visual cuts, zooms, transitions, and captions.
4. **FYP Triggers & Hidden Mechanics:** Explain algorithmic signals, rewatch loops, comment/debate bait, shareability vs niche/portfolio appeal, and why a video explodes or stalls.
5. **Comparative & Actionable Takeaways:** Compare viral vs smaller videos with concrete evidence, then close with practical tips for creators/affiliates/casual content and a clear summary conclusion.
6. **Optional Snapshot Export (CSV/JSON):** Export a structured `.csv` or `.json` with `captured_at` ISO timestamp when requested or for large batches.

## Gotchas

- **Never jump to browser if `yt-dlp` can run:** Tier 1 is always preferred for full audio, frame precision, and avoiding login walls.
- **Private TikTok Studio metrics:** Retention curves, average watch time, follower delta per video, and daily analytics are private to TikTok Studio and cannot be scraped. Ask for a TikTok Studio CSV export if needed.
- **Keep temporary paths private:** Do not expose internal working directories in your final response.