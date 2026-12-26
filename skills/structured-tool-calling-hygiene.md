---
name: structured-tool-calling-hygiene
description: "Design strict JSON tool schemas, validate arguments cleanly, keep responses bounded, and handle retries deterministically."
---

# Structured Tool Calling Hygiene

Keep agent tool interactions reliable, predictable, and safe across multi-step workflows inspired by Google Gemini developer guidelines.

## Procedure

1. **Define explicit, minimal schemas**: Specify exact JSON types, descriptions, enums, and `required` lists for every tool parameter. Prefer flat, unambiguous fields over deeply nested polymorphic blobs.
2. **Distinguish reads from effects**: Mark inspection tools clearly as read-only and require explicit identifiers, expected hashes, or revision numbers on state-changing operations.
3. **Validate before executing**: Check required keys, type constraints, numeric bounds, and path boundaries before touching files or invoking side effects. Reject unknown or malformed arguments loudly.
4. **Bound response payloads**: Keep structured tool responses concise and well under size limits (for example, under 36,000 bytes) by paginating lists, summarizing verbose logs, and returning exact identifiers.
5. **Batch independent calls cleanly**: Execute independent reads and checks in parallel when safe, and chain dependent effects only after verifying the prerequisite receipt.
6. **Return actionable error shapes**: Include a stable error code, the offending field name, and a brief correction hint so callers can fix invalid arguments on the next turn.
7. **Cap retry loops**: Retry only transient or schema-fixable errors with updated arguments. Stop and report blockers cleanly instead of looping identically.

## Verification Checklist

- Every parameter has an explicit type, clear description, and bounded valid range.
- Tool responses stay compact, deterministic, and strictly valid JSON.
- Error outputs point directly to the invalid field without leaking secrets.
- No side effect runs when schema validation or authorization fails.
