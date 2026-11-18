---
title: "Make Reels explained: turning a 45-minute interview into vertical clips automatically"
description: "How Bloom Meeting's Make Reels feature scores a transcript for hook words, emphasis, and pacing to find the strongest moments in a long interview and reframe them to 9:16 — and how to use it without ending up with five forgettable clips."
date: "2026-11-18"
author: "Bloom Meeting"
---

A 45-minute interview usually has three or four moments worth pulling out and posting on their own — a sharp one-liner, a contrarian take, a story with a clean beginning and end. Finding those moments by scrubbing through the full recording is the part most hosts skip entirely, which is why so many good interviews never turn into a single piece of social content. Make Reels exists to do that first pass automatically: score the transcript for the moments most likely to work as a standalone clip, cut them, and reframe them to 9:16 for Reels, Shorts, and TikTok. Here's how it actually decides what to pull, and how to use it well.

## The problem it's solving

Clipping a long-form conversation into short-form content is a real skill, but most of the actual work is mechanical: listening to the whole thing (or at least skimming a transcript), noticing the handful of moments that have a hook, a punchline, or a complete thought, then marking in and out points and cropping the frame to fit a vertical feed. None of that is creative work, exactly — it's closer to triage. Make Reels is built to do the triage pass so a producer's time goes toward picking the best of the candidates and polishing them, not hunting for them from scratch across forty-five minutes of footage.

## What it's actually scoring for

Make Reels doesn't use a generic "detect the loudest or most energetic moment" heuristic — it works from the transcript, the same word-level transcript Bloom Meeting's local Whisper model produces for captions and for [Edit Transcript](/blog/editing-a-podcast-by-editing-the-transcript). It scores candidate windows across the conversation for a few signals:

- **Hook words** — language that tends to open a thought cleanly: framing phrases, numbers, contrarian openers, the kind of line that doesn't need twenty seconds of setup to make sense out of context.
- **Emphasis** — stretches where the speaker's delivery shifts noticeably, which tends to correlate with the parts of a conversation someone actually cares about saying, rather than the connective tissue between ideas.
- **Pacing** — whether a stretch of speech reads as a complete, self-contained unit rather than a fragment that depends on something said two minutes earlier to make sense.

That combination is what Bloom Meeting calls out plainly on the product page, and it's worth repeating here rather than oversell it: this is a starting point for a producer, not a claim about what will go viral. It's a scoring model built to find candidates efficiently, not a guarantee about audience reaction — no tool, including this one, can actually promise that.

## The actual pipeline

1. **Finish the take.** Make Reels, like Dynamic Edit and Remove Silences, runs against a completed recording with full per-person tracks, not live during the call.
2. **Transcript scoring.** The per-track transcripts get scanned for hook words, emphasis, and pacing across sliding windows — typically landing on candidate moments in the 15-60 second range, since that's the window that tends to work as a standalone vertical clip without feeling rushed or dragging.
3. **Candidate ranking.** The scored windows get ranked, and the strongest handful surface as reel candidates — this is where "five reels from a 45-minute interview" comes from in practice: a conversation that length usually has somewhere between three and six moments that score well enough to be worth a look.
4. **Reframe to 9:16.** Each candidate gets automatically cropped and reframed from the original widescreen recording to vertical, keeping the active speaker centered in frame — the same framing logic that matters for Dynamic Edit's full-screen/split-screen cuts, just applied to a vertical crop instead of a 16:9 cut.
5. **Review before export.** You get a list of candidate clips to scrub through, not five rendered files dropped into a folder sight unseen. Skip the ones that don't actually land, trim the in/out points on the ones that do.
6. **Burn in captions and export.** Since captioning runs through the same local Whisper pipeline, adding burned-in captions to a reel is a toggle, not a separate transcription pass — and it's the thing that actually matters most for watch time on a vertical feed, since most people watch muted.
7. **Render locally.** Export happens through bundled ffmpeg on your machine — no upload step, no per-minute charge, no waiting on a cloud render queue for five short clips that together add up to maybe four minutes of footage.

Because steps 2 through 6 are all working from data that's already local — the transcript, the per-person track, the timing — the entire pass from "finished take" to "five reviewable clip candidates" typically takes a couple of minutes of processing, with the actual time sink being the human review step, same as every other automated pass in Bloom Meeting.

## Why the review step matters more here than anywhere else

Dynamic Edit and Remove Silences both produce output that's close to correct by default — a rough cut that mostly just needs minor touch-ups. Make Reels is different: the scoring model is good at finding moments that have the structural shape of a hook, but it has no idea whether the content is actually interesting, whether it makes your guest look good, or whether it's the kind of thing you'd want representing the episode on your feed. A technically well-scored clip can still be a bad choice to publish — maybe it's a joke that reads as mean out of context, maybe it references something from earlier in the conversation that doesn't carry into a 30-second clip. Treat every candidate as a nomination, not a decision, and actually watch each one back before it goes anywhere.

A good habit: pull the three strongest candidates, not all five or six that score above the cutoff. A reel that's merely fine does more harm to a feed's performance than one fewer post that week.

## Getting a better hit rate on the recording itself

Because Make Reels is scoring for self-contained, hook-shaped moments, how a guest talks during the interview has a real effect on how many usable candidates it finds:

- **Encourage complete thoughts.** A guest who answers in full, self-contained statements ("The biggest mistake founders make is X, and here's why...") gives the scoring model more to work with than one who trails off or needs the host's question restated to make sense.
- **Let good answers breathe.** Don't jump in immediately after a strong line — a beat of silence after a punchy statement is exactly the kind of pacing signal that makes a clip read as complete rather than cut off.
- **Ask for the specific story, not just the opinion.** "What's an example of that" tends to produce a tighter, more self-contained 30-45 second answer than an abstract take, and self-contained is what clips well.

None of this requires coaching a guest on camera presence — it's closer to interview technique than performance, and it pays off across every reel candidate in the episode, not just one.

## Where it fits in the full workflow

Make Reels usually comes after the main edit, not before it: record the take, run [Dynamic Edit](/blog/dynamic-edit-explained-auto-cut-speaker-detection) for the long-form rough cut, run [Remove Silences](/blog/remove-dead-air-podcast-remove-silences-walkthrough) to tighten pacing, publish the full episode, then run Make Reels against the same take to pull clips for social. Running it on the original per-person tracks rather than the already-edited long-form cut means the scoring model is working with clean, unedited speech and full context, rather than trying to find hooks in footage that's already been trimmed around a different set of editorial decisions.

If you're coming from a subscription tool that gates clip generation behind a mid or top-tier plan — a pattern worth checking carefully if you're currently comparing options, since it's common across [Riverside](/vs/riverside), [Descript](/vs/descript), and similar tools — it's worth knowing Make Reels is included at every Bloom Meeting install, with no separate minutes cap for how many candidate clips you can generate or export.

## Try it on a real interview

The scoring model is easiest to judge against your own conversational style rather than a description of it — different hosts and guests produce different hit rates, and the only way to know what yours looks like is to run it. [Download Bloom Meeting](/download), record or import a real interview, and run Make Reels against the finished take. It's free to try end-to-end, and $49 once if you decide to keep using it — see the [pricing page](/#pricing) for how that compares to paying for clip generation on a monthly plan.
