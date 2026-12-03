# Research Log

Snapshot date: **2026-12-03**. All numbers are public values read from YouTube on that date. View counts of videos under ~7 days old are still moving, so they are not final.

Evidence labels used in every report: **[V] verified** (read directly from data), **[O] observation** (what I saw in a thumbnail or transcript), **[I] interpretation** (my reading of why), **[H] hypothesis** (needs a test), **[R] recommendation**.

## 1. What I could and could not access

| Material | Status | Detail |
|---|---|---|
| Channel video lists, titles, dates, durations, view counts, subscriber counts | **Accessible** | 109 videos across 7 channels (`data/videos_snapshot_2026-12-03.csv`) |
| Likes | **Partial** | Hidden on many Biz Sleuth videos |
| Thumbnails | **Accessible** | 114 downloaded, viewed as contact sheets (`contact_sheets/`). Required adding `i.ytimg.com` to the sandbox network allowlist. |
| Transcripts (auto-captions) | **Partial** | 80 of 109 videos. Missing: Crayon Capital 13, HowExplainer 7, Dastan-e-Karobar 6, Moonlit Tales 2, because YouTube rate-limited (HTTP 429) the caption endpoint. A slow retry was still running when this log was written. |
| Top comments | **Partial** | Top ~20-40 comments per video. Total comment counts from the scraper are capped, so comment *rate* is not reliable for most channels. |
| Video/audio files | **Not accessible** | Video stream hosts are blocked by the sandbox proxy. I cannot measure shot length, B-roll use, music, sound effects, zooms or narration delivery. Section 8 of your brief (editing analysis) can only be done from transcripts and thumbnails until you provide files or screen recordings. |
| YouTube Studio analytics for your channels | **Not provided** | No CTR, impressions, retention curve, traffic source or returning-viewer data. Every claim about *why* your videos underperform is therefore a hypothesis. |
| Your goals, budget, team, upload plan | **Not provided** | Needed for Phase 4 and 5. |

Scraper scripts are in `scripts/`. Raw per-video JSON (190 MB) is not committed; it can be regenerated.

## 2. Channels examined (so far)

| Channel | Role | Videos pulled | Subs | Transcripts | Thumbnails viewed |
|---|---|---|---|---|---|
| Crayon Capital | reference | 37 | 332,000 | 24 | 37 |
| PaperBillionsTV | reference | 10 | 32,000 | 10 | 10 |
| Biz Sleuth | reference | 24 | 1,320 | 24 | 24 |
| HowExplainer (Official) | reference | 7 | 2,520 | 0 | 7 |
| Dastan-e-Karobar (Urdu) | reference | 7 | 5,390 | 1 | 7 |
| Moonlit Tales TV | **mine** | 2 | 7 | 0 | 2 |
| TrendCut (@trendd_cut) | **mine** | 22 (17 Shorts, 5 long-form) | 5 | 22 | 22 |

Hooks read in full (first 45-60 s): PaperBillions 3, Biz Sleuth 4, Crayon Capital 5, TrendCut 4.
Comment sections read: top video of each channel.

## 3. Still to do (next batches)

1. Finish Crayon, HowExplainer and Dastan transcripts once rate limits clear.
2. Read hooks and mid-video structure for the remaining ~60 transcripts, with timestamps.
3. Comment sweep across low performers, not only the top video.
4. Channel-by-channel Phase 1 reports at full depth (this batch is a first pass).
5. Closer references for Moonlit Tales (see Batch 1, section 5).
6. Phase 4 deliverables, after your analytics arrive.
