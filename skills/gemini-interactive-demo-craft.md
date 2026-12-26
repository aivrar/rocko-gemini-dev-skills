---
name: gemini-interactive-demo-craft
description: "Build focused interactive Gemini demonstrations with explicit state contracts, bounded inputs, streaming resilience, and verified outcomes."
---

# Gemini Interactive Demo Craft

## Choose one observable lesson

Use this procedure to build a small demonstration of a Gemini capability with an outcome a viewer can verify. Define one user action and one expected observation, such as changing retrieval scope and comparing cited evidence. Avoid combining unrelated capabilities into one screen. Write a deterministic local example first so the interaction remains understandable when the model service is unavailable. Clearly label fixture output as simulated and live output as generated for the current request.

Set input bounds before layout work: for example, a 2,000 character prompt, at most three attachments, and a server-enforced byte ceiling appropriate to the supported model. The specific limits are product choices and must also fit provider limits. Show units, allowed formats, and meaningful empty states. Keep credentials on a trusted server, validate uploads there, and reject unsupported media before consuming model quota.

## Define a state machine

Use explicit states such as idle, validating, submitting, streaming, complete, cancelled, and failed. Each transition has a trigger and a guard. Only a terminal response with accepted finish status may move streaming to complete. Maintain a request ID and a monotonically increasing generation counter. When reset or a new submission increments the counter, old responses can no longer update visible state even if cancellation arrived too late to stop server work.

Separate form values, committed request parameters, streaming buffer, validated result, and presentation state. Reset restores documented defaults, clears pending output, aborts active work where supported, and releases resources. It must not imply that previously incurred provider usage was refunded. Preserve user input after a recoverable error so retry does not require retyping. A retry creates a new display generation while retaining any operation identifier needed to prevent duplicated effects.

## Render streaming honestly

Use the supported SDK stream parser or a tested event parser. Network chunks are not complete messages. Append only text deltas for the selected candidate, and track tool activity separately. Render text as text or through a restrictive markup sanitizer; generated markup must not execute scripts or create arbitrary embedded content. For structured output, show a provisional status or raw preview, then render the authoritative result only after completion, parsing, and schema validation.

Coalesce visual updates to animation frames or a modest interval such as 50 milliseconds rather than rerendering on every byte. Keep a bounded buffer, for example 100,000 characters, with an explicit overflow state. Measure long tasks and preserve input responsiveness. On cancellation, retain a clearly marked partial result only if useful, and disable actions that require complete data. Retry must not concatenate a new generation onto an abandoned partial answer.

## Make controls and outcomes accessible

Use native buttons, labels, and input elements with visible focus. Explain the primary action in concrete words such as Compare evidence rather than Run. Provide a keyboard-accessible reset and cancel control. Keep status announcements separate from the token stream: announce started, completed, cancelled, or failed once, not every generated word. Do not move focus as text arrives. After an explicit user action, move focus only where it helps complete that action predictably.

Honor reduced-motion preferences by replacing nonessential animation with static state changes. Ensure narrow layouts and 200 percent zoom retain controls and output. Provide text equivalents for charts, color indicators, and canvas scenes. A demonstration of latency should expose measured milliseconds in text, not only an animated progress bar. Distinguish client-observed first-token time from server inference time; they include different sources of delay.

## Bound cost and make failure legible

Enforce one active generation per demo session unless concurrency is the lesson itself. Apply server-side request limits and an explicit total deadline. Display a short recovery action for invalid input, rate limiting, unavailable service, truncated output, and safety interruption. Do not hide a fallback model switch: show the actual model and whether the result came from a fixture, cached response, or live request. Never claim that a successful button animation proves the model or downstream tool completed.

Track request ID, model, prompt version, start time, first visible token, completion time, finish status, and usage when returned. Keep logs free of credentials and minimize user content retention. Use these records to compare the local fixture with live behavior without presenting fixture speed as provider performance.

## Verification gate

Exercise default input, empty input, maximum size, repeated activation, reset during streaming, cancellation after completion, delayed stale responses, and a simulated disconnect. Confirm a late response cannot overwrite the new generation. Test keyboard-only use, reduced motion, narrow layout, and zoom. Verify every displayed success state corresponds to an accepted result or an actual tool receipt. Deliver the runnable demo with its fixture, configuration requirements, tested scenarios, and any provider-dependent features identified explicitly.
