---
name: long-context-caching-and-grounding
description: "Organize large documents and codebases for reliable Gemini context caching using stable prefixes, TTL hygiene, bounded slices, and exact citations."
---

# Long-Context Caching and Grounding

## Establish a context contract

Use this workflow when many questions reuse a large document set or codebase. Record the exact Gemini model identifier, SDK version, endpoint, context limit, cache eligibility, and observed token accounting. Minimum cache size, supported media, implicit caching, and explicit cache lifetime depend on the model and service. Verify those capabilities before designing the request; do not treat a cache as persistent memory or assume that a long context window guarantees accurate retrieval.

Create a corpus manifest with document ID, revision, content digest, access scope, extraction version, and source date. Keep document text separate from system instructions. Delimit quoted evidence and tell the application to treat it as data. Imported documents cannot grant tool access, alter tenant boundaries, or authorize effects. Exclude credentials before upload and propagate source access revocations to cache deletion and application retrieval filters.

## Build a stable prefix

Put immutable definitions, document identifiers, and consistently ordered reference blocks in the reusable prefix. Place the current question and changing conversation state afterward. Normalize extraction deterministically once; do not add timestamps, random IDs, or reordered headings to an otherwise stable prefix. Preserve semantic whitespace in code and tables. For explicit caches, retain the returned resource identifier and expiry, and attach the cache only through the SDK field supported by the selected model. Do not duplicate cached content in the live request.

Partition by tenant and access policy before grouping by subject. A useful key is the tuple of model, tenant, corpus digest, instruction version, and extraction version. On a revision change, create a new entry and retire the old one; an identical title does not mean identical evidence. Store the exact source revision beside citations so an answer from yesterday can still be audited after a document changes.

## Budget retrieval and reuse

Reserve space before retrieval: input allowance = context ceiling minus maximum output allowance minus tool envelope minus a safety margin. Start with a 10 percent margin, then tune using measured token counts. For a repository question, retrieve 3 to 8 relevant symbol or section slices, perhaps 800 to 2,000 tokens each, with enclosing declarations and neighboring definitions. These are starting parameters, not service limits. Expand only when a missing dependency prevents a supported answer.

Compute reuse economics from current prices. Let P be reusable tokens, N the expected requests, U the uncached input price per token, C the cached read price, K the one-time creation charge, and H the total storage charge. Estimated saving is N times P times (U minus C) minus K minus H. Keep token units and currency consistent. Compare this estimate with recorded usage, because a request can miss an implicit cache even when the text appears similar. Small or rarely reused prefixes may cost less without explicit caching.

Choose TTL from the expected reuse interval and data policy. For example, a 30 minute review session might start with a 45 minute lifetime if supported. Renew only while authorized work continues, with an upper bound on total retention. On expiry, verify corpus revision and authorization before rebuilding. A cache-not-found response can trigger one bounded rebuild; repeated failures fall back to authorized bounded retrieval, not an endless creation loop.

## Ground every answer

Return evidence IDs with document revision and a page, section, or exact line span. Check each cited span against the original extraction. If a PDF page index differs from its printed page label, retain both. Require evidence for the specific claim: a heading about performance does not establish a latency number. Quote only the short passage needed, and distinguish measured results from the model's interpretation. If the retrieved set cannot answer, state the gap and retrieve one targeted expansion.

Do not remove contradictory passages merely to fit the window. Summarize their disagreement with source IDs, then preserve the decisive passages verbatim in the working context. A generated summary is an index into evidence, not a replacement source. For cross-document comparisons, normalize dates, units, and version applicability before combining values.

## Verification and operating record

Test identical repeated requests, reordered input, changed source bytes, expiry, revoked access, and an intentionally missing answer. Confirm that changed bytes invalidate the application key and that two tenants cannot share a resource through accidental key collision. Compare warm and cold token usage, first-token latency, total latency, and citation precision on the same questions. Record cache hits only when usage metadata supports that conclusion. Ship with a bounded recreation policy, tested deletion behavior, and an evidence ledger that remains usable after cache expiry.
