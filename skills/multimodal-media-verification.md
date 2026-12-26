---
name: multimodal-media-verification
description: "Verify images, audio, and video outputs systematically using targeted frame sampling, transcript alignment, and resolution scaling."
---

# Multimodal Media Verification

Inspect generated or edited media thoroughly with Gemini multimodal capabilities while keeping token usage bounded and observations grounded.

## Procedure

1. **Choose the right fidelity tier**: Use low resolution for broad video skimming, medium for layout and pacing checks, and high resolution only for inspecting fine typography, small UI glitches, or dense diagrams.
2. **Sample video windows intentionally**: Begin with a sparse frame rate (such as 0.2 to 0.5 fps) or transcript scan to locate key moments, then zoom into short transition segments at higher frame rates when anomalies appear.
3. **Cross-check visual and audio layers**: Pair sampled frames with the transcript or audio track to confirm captions match spoken words, visuals land on cue, and no jarring silence or distortion occurs.
4. **Inspect critical UI and text regions**: Check edge margins, contrast legibility, clipped glyphs, overlapping badges, and responsive breakpoints on both the first and final frames of each scene.
5. **Ground findings with timestamps**: Record exact millisecond or second timestamps, frame locations, and observed defects rather than vague impressions.
6. **Verify after repair**: After re-rendering a broken asset, re-inspect the repaired window plus adjacent boundary frames to confirm the fix introduced no new regressions.

## Verification Checklist

- Resolution and sampling rate fit the inspection question without wasting context.
- Every reported defect cites an exact timestamp or visual region.
- Audio and visual findings are checked together for sync and intelligibility.
- Claims of visual quality rest on directly inspected outputs, never assumptions.
