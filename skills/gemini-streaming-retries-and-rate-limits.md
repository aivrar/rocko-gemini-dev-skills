---
name: gemini-streaming-retries-and-rate-limits
description: "Handle SSE streaming chunks, partial structured output safety, exponential backoff with jitter, circuit breakers, and tier failover."
---

# Gemini Streaming, Retries, and Rate Limits

## Treat transport and generation separately

Use this procedure for a Gemini application that streams output or must recover from transient failures. Pin the model and SDK version, and record whether the SDK exposes parsed stream events or raw server-sent events. Prefer the native parser when it covers the required protocol. A TCP read, UTF-8 character, event frame, JSON value, and model response part are different boundaries. Never assume one network chunk contains one complete event.

For raw SSE, decode UTF-8 incrementally, retain incomplete lines between reads, join data lines according to the event protocol, and dispatch only after an event boundary. Handle line-ending variants and comments. Bound both per-event size and accumulated response size, for example 1 MiB per event and 4 MiB total if suitable for the product. Treat these as local safety limits, not service constants. On overflow, terminate with an explicit result rather than silently clipping JSON.

## Build a terminal-state contract

Track request ID, candidate identity, accumulated text, function-call parts, finish reason, usage metadata, and transport status separately. Handle responses containing no text, including tool-only turns and safety interruptions. Preserve provider-native parts required for subsequent function calls. A closed socket does not establish a completed answer; require the SDK's completion semantics and inspect finish status. Distinguish complete, truncated, blocked, cancelled, failed, and unknown outcome.

Provisional text may be displayed while streaming, but structured objects cannot drive effects until the response is complete, parsed, validated, and authorized. If a stream disconnects after partial output, mark the partial result clearly. A restarted generation has a new buffer and display generation ID. Do not append its output to the abandoned text or assume the provider can resume from the last token unless an explicit supported resume mechanism exists.

## Retry only the right failures

Classify errors before retrying. Invalid arguments, unsupported settings, and authentication failures need correction rather than backoff. Rate limiting and selected transient service errors may be retried within the deadline. A timeout after a tool effect requires an operation-status check or idempotency receipt before replay. Keep transport retry counters separate from one permitted schema-repair attempt; otherwise nested loops can multiply request volume unexpectedly.

Use capped exponential backoff with full jitter. For attempt k starting at zero, let cap_k = min(8 seconds, 0.5 seconds times 2 to the power k), then sample delay uniformly from zero to cap_k. For an initial request plus three retries, cap values are 0.5, 1, and 2 seconds for those retries. Respect valid Retry-After guidance as a lower bound when it fits the remaining deadline. If the indicated wait exceeds the deadline, return a retryable result rather than occupying the worker indefinitely.

Do not retry cancellation or continue background generations after the user has abandoned the operation unless the product explicitly supports that behavior. Before every retry, check remaining time, retry quota, circuit state, and whether the operation can safely repeat. Log the reason and chosen delay without copying private prompts into telemetry.

## Apply admission control before overload

Track request and token quotas separately by project, model, and applicable service tier. Provider limits vary and may count dimensions differently; configure them from the actual account. Reserve estimated tokens before admission, then reconcile with usage metadata when available. Keep a bounded queue and reject excess work with a meaningful retry hint. Limit concurrency independently from requests per minute because long generations can exhaust active capacity at a modest arrival rate.

As a planning approximation, expected active requests equal arrival rate times mean service time. At two requests per second and a three second mean, expect about six active requests before adding headroom for bursts. Use measured tail latency and quota headroom to choose the actual concurrency cap. Avoid synchronizing all clients on a fixed retry interval; jitter and admission control work together to prevent repeated bursts.

## Circuit breaking and fallback

A starting breaker policy might open after five transient failures in a rolling 20-request window, wait 30 seconds, then allow one probe. Tune the minimum sample size and thresholds from traffic. Exclude user input errors from outage counts. Close only after a successful probe and reopen on a failed probe. Store state at the scope that matches the failing dependency so one tenant's bad input does not disable unrelated traffic.

Fallback is allowed only to an explicitly configured model or tier with compatible privacy, region, media, tool, and schema requirements. Revalidate settings rather than copying unsupported parameters. Record the actual route and expose material behavior changes. If no compatible route exists, stop with a recoverable error instead of silently downgrading correctness.

## Verification gate

Feed the parser split multibyte text, fragmented JSON, multiple events in one chunk, blank events, malformed data, and an oversized event. Simulate a disconnect before completion, a rate limit with Retry-After, a timeout after a committed effect, and breaker recovery. Assert no effect is triggered by a partial object, no duplicate mutation occurs, total retries remain bounded, and terminal status matches the observed stream. Report first-token and total latency separately with retry counts and final route.
