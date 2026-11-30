---
id: VE-02
title: Export Settings and Platform Video Specs
domain: Professional Video Editing
used_by: [Video Editor, Social Media Manager, Studio Producer]
tags: [export, bitrate, codec, h264, resolution, safe zone, reels, tiktok, shorts, youtube, meta ads]
volatility: high
last_verified: 2026-12-01
---

# Export Settings and Platform Video Specs

> **Volatility: HIGH.** Platform limits and safe zones change several times a year. Re-check the official source before a big campaign.

## Overview
A great edit can look cheap if it is exported wrong. Every platform re-compresses uploads, so the goal is to give it a clean, high-quality master that survives re-compression. This module covers master export settings, per-platform specs, and safe zones for text.

## Core principles
1. **Upload better than the platform needs.** The platform will compress again. A clean source loses less quality.
2. **Never change frame rate at export.** Export at the frame rate you shot and edited in. YouTube's official guidance says content should be uploaded at the same frame rate used during recording.
3. **One vertical master, many placements.** Design 9:16 with all key content in the safe zone and it works across Reels, Stories, TikTok and Shorts.
4. **Loudness is part of the spec.** A quiet video feels low-quality even when the picture is perfect.

## Beginner fundamentals: the universal social master
| Setting | Value |
|---|---|
| Container | MP4 |
| Video codec | H.264 (High profile) |
| Resolution | 1080x1920 (9:16) for vertical, 1920x1080 (16:9) for horizontal |
| Frame rate | Same as source (25, 30 or 60) |
| Bitrate | VBR, target 12–20 Mbps for 1080p vertical |
| Chroma | 4:2:0, 8-bit, Rec.709 |
| Audio | AAC, 48 kHz, stereo, 320 kbps |
| Loudness | About -14 LUFS integrated, true peak below -1 dBTP |
| Fast start | On (moov atom at the front) |

## Platform specs (verified 2026-12-01)
| Platform | Aspect | Max length | Notes |
|---|---|---|---|
| Instagram Reels | 9:16 | Up to 20 min | Reels over 3 min are not recommended to non-followers. 90s–3 min gets the most reach in Buffer data |
| TikTok | 9:16 | 10 min in-app, 60 min upload | Completion still matters most, so long videos must earn their length |
| YouTube Shorts | 9:16 or 1:1 | Up to 3 min (since Oct 15, 2024) | Vertical, under 3 min = Short |
| YouTube long-form | 16:9 | No practical cap for verified accounts | Upload highest resolution available |
| Meta Feed ads | 4:5 recommended (1440x1800 or 1080x1350) | | 1:1 still accepted |
| Meta Stories / Reels ads | 9:16 (1440x2560 or 1080x1920) | Check Ads Manager per placement | MP4/MOV, H.264, up to 4 GB |
| Meta in-stream | 16:9 | | |

## YouTube official upload bitrates (SDR, H.264)
| Resolution | Standard frame rate (24–30) | High frame rate (48–60) |
|---|---|---|
| 1440p (2K) | 16 Mbps | 24 Mbps |
| 1080p | 8 Mbps | 12 Mbps |
| 720p | 5 Mbps | 7.5 Mbps |

YouTube's page also lists HDR rates (1080p 10/15 Mbps, 1440p 20/30 Mbps, 4K 44–56 / 66–85 Mbps). Recommended audio: stereo 384 kbps, AAC-LC, 48 kHz. Settings: MP4, H.264 High profile, progressive scan, variable bitrate, 4:2:0 chroma, Fast Start.

**Pro tip:** upload 1080p content as 1440p (upscaled) to YouTube. YouTube assigns its higher-quality codec to higher-resolution uploads more readily, so 1080p viewers often see a cleaner picture. This is widely used by creators, but it is an observed behaviour, not an official promise.

## Safe zones for 9:16 (text, logos, faces, prices)
Meta unified the Stories and Reels safe zone in March 2026. Guides derived from the Meta Ads Guide put it at roughly:
- **Top 14%** clear (about 270 px on 1920 tall)
- **Bottom 20–35%** clear (use 35% for Reels; about 670 px on 1920 tall). The bottom is where caption, CTA button and profile name sit.
- **Sides about 6%** clear (about 65 px on 1080 wide)
- If the ad carries a disclaimer, Meta's text-overlay help says to keep the bottom 40% clear.

**Practical rule for all short-form platforms:** keep key text between about y=270 and y=1250 on a 1080x1920 frame, and at least 65–90 px from each side. TikTok and Shorts have similar right-side button columns, so keep text slightly left of centre if it is long.

In Meta Ads Manager, turn on the **Safe zone guardrail** in the media preview to see the covered areas.

## Intermediate: export presets to save
Create these presets once in Premiere Pro, Resolve or CapCut:
1. `SOCIAL_9x16_1080_30` (master above at 30 fps)
2. `SOCIAL_9x16_1080_60` (for fast motion or gaming)
3. `META_FEED_4x5_1080` (1080x1350)
4. `YT_16x9_1440_UPSCALE` (2560x1440, 24 Mbps for 30 fps)
5. `CLIENT_PREVIEW_720_LIGHT` (720p, 4 Mbps, burned-in watermark for review)

## Advanced techniques
- **ffmpeg master for social** (for automation pipelines):
  `ffmpeg -i in.mov -c:v libx264 -profile:v high -preset slow -crf 17 -pix_fmt yuv420p -r 30 -c:a aac -b:a 320k -ar 48000 -movflags +faststart out.mp4`
  CRF 16–18 is visually near-lossless for social. Use `-preset veryfast` for speed when quality is less critical.
- **Loudness normalisation:** `-af loudnorm=I=-14:TP=-1:LRA=11` (two-pass for best results).
- **Avoid banding** in gradients and skies: add light grain (1–2%) before export. Compression handles grain better than smooth gradients.
- **Colour shift after upload:** usually a colour tag mismatch. Export Rec.709 with matching tags. In Premiere, check that the timeline and export colour space match.

## Step-by-step: pre-upload check
1. Play the export file (not the timeline) on a phone.
2. Check first frame, text in safe zone, audio level and sync.
3. Check file size is sensible (a 30s 1080p reel at 16 Mbps is about 60 MB).
4. Name it: `CLIENT_PROJECT_PLATFORM_V#_YYYYMMDD.mp4`.

## Checklist
- [ ] Correct aspect ratio for the placement
- [ ] Frame rate matches source
- [ ] H.264, MP4, 4:2:0, Fast Start
- [ ] Audio AAC 48 kHz, about -14 LUFS, no clipping
- [ ] Key text inside safe zone
- [ ] Watched on a phone after export

## Common mistakes
- Exporting 25 fps footage at 30 fps (judder).
- Very low bitrate to save upload time (blocky dark areas after re-compression).
- Text sitting under the CTA button in ads.
- Uploading through messaging apps first (WhatsApp compresses video heavily). Transfer files via Drive or cable.
- Different loudness across a client's videos.

## Troubleshooting
| Problem | Fix |
|---|---|
| Blurry after Instagram upload | Upload from phone over Wi-Fi with "Upload at highest quality" on. Export at 1080x1920, not 4K |
| Washed-out colours | Colour space mismatch. Export Rec.709, check gamma settings |
| Audio out of sync | Variable frame rate phone footage. Convert to constant frame rate before editing |
| Banding in gradients | Add grain, raise bitrate |
| Rejected ad file | Check Ads Manager spec for that placement (length, size, ratio) |

## Professional recommendations
- Keep a 9:16 master and generate 4:5 and 1:1 versions by reframing, not by shrinking with bars.
- Archive the project, the master export and the music licence for every client video.

## Tools and resources
- Premiere Pro, DaVinci Resolve, CapCut desktop, HandBrake (re-encoding), ffmpeg (automation), MediaInfo (check a file's real specs).
- Official: YouTube Help "Recommended upload encoding settings", Meta Ads Guide, TikTok Ads specs page.

## Sources and references
- YouTube Help: Recommended upload encoding settings (support.google.com/youtube/answer/1722171).
- Meta unified safe zone (March 2026) as reported by Billo, AdNabu, Moda and Lilach Bullock, summarising the Meta Ads Guide and Business Help Centre.
- Reels length and reach: Buffer (Nov 2026). Shorts 3-minute limit: YouTube (Oct 2024).

## Last verified
2026-12-01
