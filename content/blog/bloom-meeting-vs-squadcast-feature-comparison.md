---
title: "Bloom Meeting vs SquadCast: full feature comparison"
description: "SquadCast has merged into Descript, with checkout now running through web.descript.com and recording hours priced per editor, per month. Here's what that actually means for price and features, verified against squadcast.fm's own pricing page, compared to Bloom Meeting's $49 one-time desktop app."
date: "2026-12-11"
author: "Bloom Meeting"
---

SquadCast was one of the earlier tools to popularize local-first recording for remote podcasts — record every guest's track on their own device, sync them after the fact, and never again hand your episode's audio quality to the mercy of a live call's compression. Descript acquired SquadCast a while back, and the integration has deepened: as of this writing, squadcast.fm's own pricing page opens with "SquadCast has joined Descript," and every "Subscribe Now" button on that page routes to web.descript.com for checkout. The pricing page itself still lives at squadcast.fm/pricing with its own tiers, but the product is now unmistakably the recording front door to Descript's editor rather than a standalone competitor. That's a meaningfully different shape than it was, so it's worth a current, feature-by-feature look rather than repeating what SquadCast used to cost.

## The core workflow is the same idea

SquadCast and Bloom Meeting both start from the same fix for the same problem: a live call compresses audio and video hard to stay real-time, which is why a raw Zoom or Google Meet recording sounds thin compared to anything recorded locally. Both tools split the live call from the recording — each participant's device records its own full-quality track while the call itself only has to carry enough fidelity for a natural conversation — and guests on both platforms join from a browser link with nothing to install.

Where they diverge now is in how the rest of the pipeline is built, how recording time is metered, and whether the AI processing happens on a server or on your machine.

## Pricing: current numbers, checked against SquadCast's own pricing page

As of this writing, squadcast.fm/pricing lists four tiers, priced per person per month, with up to a 35% discount for paying annually instead of monthly:

- **Free** — $0. 1 recording hour per editor per month, 1 show, up to 10 participants, 1 integration, separate and mixed audio tracks, video and screen recording, 1 hour/month of transcription, exports up to 720p with a watermark, and limited trials of SquadCast's AI features.
- **Hobbyist** — $16/mo billed annually, or $24/mo billed monthly (per person). 10 recording hours per editor/month, 5 shows, 10 participants, 2 integrations, 10 transcription hours, watermark-free exports up to 1080p, a basic AI suite (20 uses/month), and 30 minutes/month of AI Speech.
- **Creator** — $24/mo billed annually, or $35/mo billed monthly. 30 recording hours per editor/month, unlimited shows, Dolby Voice mastered audio, unlimited integrations, 30 transcription hours, watermark-free exports up to 4K, unlimited basic and advanced AI features, 120 minutes/month of AI Speech, and an unlimited stock library.
- **Business** — $50/mo billed annually, or $65/mo billed monthly. 40 recording hours per editor/month, the full professional AI suite, 300 minutes/month of AI Speech, unlimited Regenerate and Overdub, free basic collaboration seats, and priority support with an SLA.

Every tier also includes cloud backup of recordings, API/Zapier integration, unlimited sessions and storage, and recording-time analytics. Run over your monthly hours mid-session and the recording keeps going — SquadCast bills the overage at $5/hour, and unused hours roll over up to twice your plan's monthly allotment.

Bloom Meeting's price hasn't moved: $49, once. Not $49/month per editor — $49 total, for the app, which keeps working for as long as you keep it installed. Against SquadCast's cheapest tier that removes the watermark and the 1-hour free cap (Hobbyist, $16-24/mo), Bloom Meeting pays for itself in roughly two to three months. Against Creator ($24-35/mo), it's closer to six weeks. And because SquadCast prices per editor, a two-person production team on Creator is paying $48-70/mo combined — more than a full Bloom Meeting license every single month, indefinitely.

## Where the feature lines actually fall

**Participants and recording time.** SquadCast's tiers support up to 10 participants, which is genuinely more headroom than Bloom Meeting's 4-guest-plus-host cap of 5 total — if you regularly record panels larger than 5 people, that's a real point in SquadCast's favor, and the [four-guest limit](/blog/four-guest-limit-bigger-panel-workarounds) is worth reading before you commit either way. But SquadCast also meters recording hours per editor per month on every paid tier (10 hours on Hobbyist, 30 on Creator, 40 on Business) — run a weekly hour-long show with pre- and post-roll chatter and a Hobbyist or even Creator plan can get tight by month's end. Bloom Meeting has no hour meter and no per-editor pricing: one $49 license covers unlimited recording time and unlimited sessions for as long as you own the app.

**AI editing, transcription, and voice tools.** This is the real dividing line now that SquadCast's AI suite has absorbed Descript-style features — AI Speech minutes, Regenerate, and Overdub (Descript's text-to-speech voice cloning) show up by name on SquadCast's own Creator and Business tiers. Those are genuinely more powerful, more generative tools than Bloom Meeting offers. But every one of them runs through Descript's cloud, metered in minutes per month, and your audio has to leave your machine to get processed. Bloom Meeting runs a quantized Whisper model fully offline for transcription and captions, and [Dynamic Edit](/blog/dynamic-edit-explained-auto-cut-speaker-detection) — the auto-cut tool that full-screens whoever's talking and splits the screen on crosstalk — runs on that same local model. If you want AI voice cloning and script-based regeneration, SquadCast/Descript's tools do things Bloom Meeting flatly doesn't attempt. If you want your interview never leaving your laptop, that's the other side of the same tradeoff.

**Export quality and watermarks.** SquadCast's free tier caps exports at 720p with a watermark; removing both requires at least Hobbyist. 4K export needs Creator or Business. Bloom Meeting has no watermark and no export-resolution tier — every license records and exports at full quality from the start.

**Editing happens in a different product.** Worth being precise about: SquadCast records, but post-production largely happens by handing the session off into Descript's timeline editor — a separate interface with its own learning curve, even though billing is now unified. Bloom Meeting's recording and editing — Dynamic Edit, transcript-based editing, silence removal — live in one desktop app with nothing to hand off to.

**Live streaming.** Neither SquadCast's pricing page nor Descript's core product positions live streaming as a headline feature the way Riverside or StreamYard do. Bloom Meeting's [Go Live](/blog/go-live-streaming-twitch-youtube-guide) feature broadcasts via RTMP to Twitch, YouTube, or a custom server while the full local recording keeps saving in the background — included in the one $49 license, no separate product to reach for.

**Where local-only still matters.** SquadCast's cloud backup, transcription, and AI suite all depend on an account, a metered allotment, and Descript's servers being up. Bloom Meeting's recording, transcription, and editing all run on your machine regardless of any server's uptime, and nothing about your raw footage or transcript gets uploaded unless you choose to share it. For recording client calls, legal intake, or anything else sensitive, that's a structural difference no amount of AI Speech minutes closes.

## The honest case for each

Pick SquadCast (now effectively Descript's recording front end) if you want AI voice tools — Overdub, Regenerate, AI Speech — alongside your recording, you're already in or open to Descript's ecosystem, and you're comfortable with per-editor monthly pricing scaling with your team and your hours.

Pick Bloom Meeting if your job is recording a conversation in studio quality and turning it into an edited episode without an hours meter, a per-seat bill, or a cloud dependency for the processing — paid once, running locally, for as long as you keep the app installed.

## Try before you decide

[Download Bloom Meeting](/download) free, record a real test session, and see whether the local editing tools get you to a usable episode without an hours cap or a monthly bill. If it's what you need, unlock the full app for [$49, once](/#pricing). See the full side-by-side on the [Bloom Meeting vs SquadCast page](/vs/squadcast).

SquadCast pricing current as of this writing, verified directly against [squadcast.fm/pricing](https://squadcast.fm/pricing) — always check that page yourself before budgeting against it, since checkout now runs through Descript and the structure could change again.
