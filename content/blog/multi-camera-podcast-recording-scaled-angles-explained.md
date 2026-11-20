---
title: "Multi-camera podcast recording on a single-camera budget: Scaled Angles explained"
description: "How Bloom Meeting's Scaled Angles turns one high-resolution camera into several cuttable 'virtual' angles — plus how real multi-camera recording works for anyone with more than one physical camera to plug in."
date: "2026-11-20"
author: "Bloom Meeting"
---

A single static camera is the thing that separates a podcast clip that feels produced from one that feels like a Zoom recording with better lighting. The fix professional studios reach for is more cameras — a wide establishing shot, a tight shot on whoever's talking, a cutaway angle — switched or cut between in the edit. That's also the fix most solo and small-team podcasters never get around to, because it means buying, mounting, and syncing two or three cameras instead of one. Bloom Meeting's Scaled Angles exists for the version of this problem where buying more cameras isn't the answer: it turns a single high-resolution feed into several independently cuttable "angles" without touching your camera budget. Here's how it actually works, how it's different from recording with real multiple cameras, and where each approach makes sense.

## Two different features, often confused for one

Bloom Meeting's Record view (the local camera/screen recorder built into the desktop app, separate from the browser-link Meeting flow used for remote guests) actually supports two distinct ways to get more than one angle out of a session, and it's worth being precise about which is which before deciding which one you need.

**Real multi-camera recording** means plugging in more than one physical camera and recording all of them at once. The camera picker in the Record view is a checklist rather than a dropdown — check as many detected cameras as you have connected, give each an optional nickname ("Side," "Straight-on"), and Bloom Meeting opens a separate capture and a separate recording file for every one you checked, all sharing a single microphone track so the audio stays in sync across every file without the mic being opened more than once. If a checked camera gets unplugged mid-recording, the app shows a warning and keeps recording everything else rather than aborting the whole take.

**Scaled Angles** is the software-only version of the same idea: instead of adding cameras, you crop one camera's frame into multiple regions — a wide shot, a tight face zoom, a rule-of-thirds crop — and each region records out as its own file, timed identically to the source. You get footage that cuts like a multi-cam shoot without a second camera on the desk.

These aren't mutually exclusive. You can run two physical cameras and define Scaled Angles on either or both of them, which is how you'd get four or five cuttable angles out of two cameras instead of needing four or five cameras.

## What Scaled Angles is actually for

The feature is built around a specific hardware situation that's more common than people realize: a single high-resolution source feed that has more detail in it than a 1080p or 720p output needs. The clearest example is a mirrorless or DSLR camera fed into the computer through an HDMI capture card — to Bloom Meeting, that capture device just shows up as an ordinary camera, but the image coming off it is often native 4K or close to it. A straight recording of that feed throws away the extra resolution. Scaled Angles uses it instead: crop a region of that frame down to a tight shot and scale it back up to fill a normal 16:9 output, and because you started with more pixels than you needed, the crop still looks sharp rather than visibly digitally zoomed.

The same idea works with a decent 1080p webcam too, just with less headroom — a half-frame crop on a 1080p source is a real 2x digital zoom with real quality loss, so it's a better fit for an occasional tight cutaway than for a shot you'll hold on for a full answer. The better your source camera's native resolution, the more useful Scaled Angles gets.

## How it works in practice

1. **Check a camera in the Record view.** Scaled Angles is per-camera — each checked camera gets its own **Angles** button next to it in the checklist, showing a count once you've defined any (e.g., "Angles (2)").
2. **Open the Angles editor.** It shows a live preview of that specific camera's feed.
3. **Draw a crop box.** Click **+ Add Angle** to drop a box onto the preview, then drag it to reposition or drag the corner handle to resize. Resizing is locked to the recording's aspect ratio, so you can't accidentally create a crop that would come out stretched or letterboxed when it's scaled back up.
4. **Read the zoom multiplier.** Each angle shows its effective zoom — a half-width crop reads as roughly 2x, a third-width crop as roughly 3x, and so on. It's a direct way to sanity-check how much detail you're asking that crop to hold before you commit to it.
5. **Watch the live thumbnail.** Every angle in the list has its own small live-rendered preview using the exact crop-and-scale math the recorder will use at capture time, so you're looking at the real framing while you drag, not guessing from a selection rectangle.
6. **Name, reorder, or delete angles freely**, and use **Reset** to clear all angles on a camera if you want to start over (it asks for confirmation first, since it's destructive).
7. **Save a template if it's a setup you'll reuse.** A fixed desk rig — same camera, same angle framing, every episode — is exactly what templates are for: define the angles once, then load the same set next session instead of redrawing boxes from scratch.

At recording time, a camera with angles defined produces its full raw feed *and* one additional file per angle — each one rendered live by drawing the cropped region onto a canvas, scaling it up to a full frame, and capturing that as its own file. That render loop keeps running even if you minimize the main app window mid-recording, so switching to other work during a long take doesn't interrupt angle capture.

## What it doesn't do

Worth being direct about the limits, because it's easy to oversell a feature like this:

- **It's not a different camera position.** A crop of a wide shot can't give you a true change in perspective or parallax — the background and depth of field are whatever the source camera saw. It simulates a lens change on the same shot, not a second camera in a different spot in the room.
- **There's no automatic angle switching.** Unlike [Dynamic Edit's](/blog/dynamic-edit-explained-auto-cut-speaker-detection) speaker-driven auto-cut for remote meeting tracks, Scaled Angles just produces the raw angle files — choosing which angle plays at which moment is still a manual edit, done in whatever editor or in Bloom Meeting's trim/export tools.
- **Quality depends entirely on your source.** A 4K or near-4K input through a capture card gives you real headroom to crop into. A standard 1080p webcam gives you a real but limited amount before a tight crop starts looking soft.

## Where this fits in a real recording setup

Scaled Angles lives in the Record view, which is the host's own local camera/screen recorder — separate from the Meeting view used to host remote guests over a browser link. That makes it most useful for the recording situations where you actually control a physical camera in the room: an in-person two-person interview, a solo self-tape intro or outro you'll cut into an episode, or a host who wants a second framing of themselves even on an otherwise fully remote episode. For a fully remote, multi-guest conversation, the per-person studio-quality tracks from the Meeting flow and [Dynamic Edit's](/blog/dynamic-edit-explained-auto-cut-speaker-detection) auto-cut are already doing the "feels edited" work; Scaled Angles is the tool for the parts of production that happen in front of a camera you own.

Once you've got raw angle files in the Library, the rest of Bloom Meeting's toolkit treats them like any other clip — trim and export through the [Player](/blog/editing-a-podcast-by-editing-the-transcript), run [Remove Silences](/blog/remove-dead-air-podcast-remove-silences-walkthrough) or [Edit Transcript](/blog/editing-a-podcast-by-editing-the-transcript) on whichever angle you're using as the primary track, and pull [Make Reels](/blog/make-reels-explained-vertical-clips-from-long-interviews) candidates from it for social.

## The actual cost comparison

A second physical camera, a capture card if it's not natively USB, a mount, and the cabling to get it to your machine is a real line item — easily $100-$300+ depending on what you already own, before you've spent a minute syncing footage. Scaled Angles doesn't replace that for every situation (nothing replaces an actual second camera position), but for the specific case of "I have one good camera and want more than one angle out of it," it's already included in Bloom Meeting's $49 one-time price, alongside every other recording and editing tool in the app — no separate purchase, no subscription tier gating it off.

## Try it on your own setup

Whether Scaled Angles is worth using comes down entirely to how much resolution your source camera actually has to spare, which is easiest to judge by looking at your own footage rather than a description of the math. [Download Bloom Meeting](/download), check a camera in the Record view, open its Angles editor, and draw a tight crop against your real setup to see how it holds up. It's free to try end-to-end, and $49 once if you decide to keep using it — see the [pricing page](/#pricing) for the full picture.
