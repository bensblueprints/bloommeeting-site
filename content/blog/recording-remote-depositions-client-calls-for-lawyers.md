---
title: "A lawyer's guide to recording remote depositions and client calls at broadcast quality"
description: "How to set up a remote deposition, witness prep session, or client call so the recording holds up — on audio quality, confidentiality, and what to keep in mind about the official record."
date: "2026-12-21"
author: "Bloom Meeting"
---

Remote depositions and video client calls stopped being a pandemic workaround a while ago — for a lot of firms, they're just how the work gets done now. But most lawyers are still recording them the same way they'd record a casual video call: whatever tool is already open, default settings, audio that sounds fine live and noticeably worse on playback. That's a bigger problem in a legal context than almost anywhere else, because the recording isn't just a convenience — it's sometimes evidence, it's often privileged, and it frequently needs to be reviewed closely, months later, by someone listening for exact wording. Here's how to think about the setup so the recording actually holds up.

## First, know what the recording is actually for

This matters before any gear or software decision, because it changes what "good enough" means.

If you're recording a formal deposition that needs to become part of the official record, most jurisdictions have specific rules about who can certify that record — typically a certified court reporter or legal videographer, following procedures set out in your jurisdiction's civil procedure rules (Federal Rule 30(b)(3) governs this at the federal level in the U.S., with state equivalents). Nothing here replaces that. If the deposition needs to be admissible as the certified record, you still need a qualified reporter or videographer handling the official capture, on video or on paper, per the applicable rules — check with local counsel or your jurisdiction's rules if you're not sure.

What a general-purpose recording tool like Bloom Meeting is genuinely good for is everything around that: witness prep sessions where you're not creating an official record but absolutely want a clean reference recording; client review calls and intake interviews; internal strategy sessions with co-counsel or experts on video; and — even when a certified reporter is running the official deposition — keeping your own high-quality backup recording for your team's internal use, so you're not solely dependent on a transcript weeks later to remember exactly how something was phrased or how a witness's tone read in the moment.

## Why "sounds fine on the call" isn't the bar

Most video call tools compress audio and video in real time so the call stays smooth over whatever connection either side has. That's the right tradeoff for a live conversation, but it's the wrong one for a recording you might need to review carefully later. A live call that sounds perfectly clear can produce a recording with artifacts, dropped syllables, or audio that's noticeably harder to parse the tenth time you listen to a specific exchange — exactly the situation you're in when you're pulling an exact quote for a brief or reviewing a witness's answer word by word.

The fix is the same one serious podcast producers use: record locally on each participant's own device, independent of the live call. [We've written about the technical reasons this matters more broadly](/blog/local-recording-vs-cloud-recording) — the short version is that a shaky connection can make the live conversation choppy without touching the quality of what's actually being recorded, because the recording and the live call are never the same data. Bloom Meeting works this way: your client, witness, or co-counsel just clicks a browser link (no install, no account), and their side of the conversation records locally in studio quality while the live call carries only what's needed to talk in real time.

## The confidentiality problem with cloud recording tools

This is the part that should matter most to anyone in this field, more than audio fidelity. A lot of recording and cloud-meeting platforms store your recording on their servers, run their transcription through a third-party API, or otherwise mean a vendor has a copy of a privileged conversation sitting somewhere outside your control, governed by whatever retention policy they publish — and whatever changes they make to it later.

For a profession where attorney-client privilege and work product protection are the whole ballgame, that's worth pausing on. It's not that these vendors are necessarily careless — it's that "a third party has a copy of this recording" is itself the exposure, regardless of how well they handle it. The safer default is a tool where nothing leaves your machine to get recorded, transcribed, or edited. Bloom Meeting's entire processing pipeline — recording, local AI transcription via an on-device Whisper model, captioning, and auto-editing — runs on your own computer. [We go into more detail on what local AI transcription actually changes](/blog/local-ai-transcription-whisper-for-podcasters) for anyone handling sensitive recordings generally, not just legal ones, but the principle is the same one your IT or compliance team would want anyway: no audio uploaded anywhere just to get a transcript back.

## Setting up the call itself

A few practical habits make the difference between a usable recording and one you'll regret:

- **Send a real pre-call checklist, not just a link.** Ask your client or witness to use headphones (prevents echo), find a quiet room with soft furnishings (hard walls cause the boxy echo you hear in a lot of amateur recordings), and sit reasonably close to whatever microphone they're using — even a laptop's built-in mic sounds dramatically better at 8-12 inches than from across a desk.
- **Do a brief mic check before anything substantive starts.** Thirty seconds of "can you hear me, say a sentence" catches the obvious problems — too quiet, background hum from an HVAC unit, position too far from the mic — while they're still trivially fixable.
- **Keep video on, even if you only need audio.** People engage differently on camera, and having video gives you the option later to reference a specific moment visually, not just by timestamp in a transcript.
- **Don't let a dropped connection cost you the session.** If a participant's wifi hiccups mid-call, what matters is whether the recording already captured survives. A tool that continuously uploads the recording in small chunks as the session happens — rather than assembling one file only at the very end — means a disconnect costs you, at worst, a few seconds, not the whole prep session. This is exactly the failure mode you don't want in the middle of witness prep the day before a deposition.

## Multi-party calls: why separate tracks matter more here than almost anywhere

A client call or prep session often isn't two people — it's you, a client, maybe a witness, maybe co-counsel or a paralegal taking notes out loud. On a single mixed recording, crosstalk and overlapping speech make it genuinely hard to isolate who said what, which is a real problem if you're later trying to pull an exact quote from one specific speaker. Bloom Meeting records each participant to their own separate, clean track — audio and video — and syncs them automatically with a server-stamped start time, so a four-person prep session comes out of the recording as tracks that already line up, each one isolated to one speaker. That separation is also what makes local transcription reliable in a multi-speaker setting: transcribing one person's isolated track is a far more tractable problem than transcribing overlapping speech off one blended file.

## Turning the recording into something usable afterward

Once you have clean, separated, locally-recorded tracks, review gets faster too. [Transcript-based editing](/blog/dynamic-edit-explained-auto-cut-speaker-detection) means you can search the written transcript for a phrase instead of scrubbing a timeline, and jump straight to that moment in the recording — useful when you're trying to find exactly where in a two-hour prep session a witness said something you want to revisit. Because the transcript is generated locally and stays on your machine, that searchability doesn't come with a new vendor in the privilege chain.

## The practical take

For anything that needs to become the certified, admissible record of a deposition, follow your jurisdiction's rules and use a certified court reporter or legal videographer — that part isn't optional and no general recording app changes it. For everything else — witness prep, client calls, intake interviews, internal review recordings, and even a private backup layer alongside the official record — the bar should be the same one a careful litigator would set for any other working document: good enough quality to review precisely, and no unnecessary third party holding a copy of a privileged conversation.

If you want to see how this holds up on your own calls, [Bloom Meeting](/download) is free to test end-to-end as a desktop app, and $49 once — not a monthly seat fee per attorney — if you decide to keep using it. Check the [pricing page](/#pricing) to see how that compares to what a per-seat subscription recording tool would cost a small firm over a year.
