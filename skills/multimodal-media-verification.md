---
name: multimodal-media-verification
description: "Verify images, audio, video, and PDF outputs systematically using resolution tiers, FPS sampling math, and transcript timestamp alignment."
---

# Multimodal Media Verification

## Define what must be observed

Use this procedure to audit supplied images, audio, video, and PDF material. Record asset digest, duration, dimensions, channel count, sample rate, page count, and decoder warnings where applicable. Separate file integrity checks from perceptual review: a valid container can contain illegible text, drifted captions, or blank pages. Write acceptance criteria before sampling, such as readable diagram labels at delivery size and speech captions within 150 milliseconds of the agreed reference event.

Confirm the chosen Gemini model accepts the media type and the selected input resolution control. Resolution names, frame ingestion behavior, file retention, and token costs vary by model. Record the actual setting and observed usage rather than promising a universal low-cost tier. Use authorized source material and preserve original files; inspection derivatives need their own identifiers and transformation records.

## Choose fidelity for the question

Start with a low-detail overview to locate scenes, pages, or regions. Use medium detail for composition and broad object checks, then inspect high-detail crops for small text, tables, UI glyphs, or fine defects. A crop must retain enough surrounding context to identify its location. Record original pixel dimensions and the crop rectangle. Do not claim text was correct because a low-resolution preview looked plausible; compare critical labels with the source text and inspect at the intended display size.

For PDFs, inspect both extracted text and rendered pages. Compare the cover, a dense page, a table, a rotated page, and the final page, then cover all pages that carry decision-critical claims. Page 1 in an extraction may be printed page i or an unnumbered cover. Keep the physical page index and printed label distinct. Check multi-column reading order, minus signs, superscripts, footnotes, and OCR substitutions such as zero versus letter O. Extraction success does not establish layout quality.

## Sample video with explicit limits

For duration T seconds and sampling frequency f frames per second, plan approximately ceil(T times f) frames, plus endpoints when the sampler excludes them. A 120 second clip at 0.5 FPS yields about 60 samples and a 2 second spacing. A defect lasting 100 milliseconds can fall entirely between samples. Therefore sparse sampling can locate broad issues but cannot certify absence of brief glitches. For scene cuts, subtitles, or fast transitions, inspect short windows at native presentation timestamps or use a deterministic frame check.

Choose representative windows around the opening, every scene boundary, action peaks, and ending. Escalate a suspect 4 second interval from 0.5 FPS to 5 FPS for roughly 20 frames, then inspect consecutive frames if the defect remains ambiguous. Use presentation timestamps for variable-frame-rate material; frame index divided by nominal FPS can mislocate the event. Record missing frames, decode failures, and sampling gaps as coverage limits rather than silent passes.

## Align audio and transcript evidence

Normalize all timestamps to a single media origin and retain offsets introduced by trimming. At 48,000 samples per second, 4,800 samples represent 100 milliseconds. Compare at least three audible anchors near the start, middle, and end. A roughly constant discrepancy suggests an offset; a growing discrepancy suggests clock drift or retiming. Record signed error as caption time minus observed speech time, so positive values consistently mean late captions.

Listen to the actual audio around each disputed anchor. A model transcript can omit repetitions or invent words in noise, so confidence labels are not listening receipts. Inspect clipped peaks, dropouts, abrupt joins, and channel imbalance using waveform measures alongside audition. State the configured loudness and peak targets for the destination rather than asserting one target fits speech, cinema, and every platform. Distinguish intended silence from missing audio using the edit plan.

## Repair verification and delivery

Give each finding an asset ID, exact time or page, region, observed symptom, expected result, severity, and evidence reference. Separate certain observations from uncertain interpretation: a frozen frame is observable, but its encoder cause may require logs. After a repair, inspect the corrected window and at least one adjacent boundary on each side, then recheck the complete duration, track count, and export dimensions. A local correction can shift later captions or crop a different page.

The release record should list inspected coverage, unresolved defects, and uninspected intervals. Exercise one known clipped caption, one deliberately shifted transcript, one blank PDF page, and one short video glitch to establish what the workflow catches. Require direct inspection of the final exported asset, not only an editor preview. Do not translate a sampled review into a claim that every frame or spoken word was verified.
