---
name: structured-tool-calling-hygiene
description: "Design strict JSON tool schemas, validate arguments cleanly, coordinate parallel and sequential tool loops, and handle retries deterministically."
---

# Structured Tool Calling Hygiene

## Define a small executable contract

Use this procedure when Gemini selects application functions or returns JSON that drives downstream behavior. Function declarations describe proposals; the application owns validation, authorization, execution, and receipts. Record model and SDK versions and verify the supported schema subset. Structured response mode and function calling are different interfaces; do not assume that a valid response object is an executed function call or that either interface grants permission.

Define exact field types, required keys, enum values, string lengths, numeric ranges, and collection bounds. For example, a read request can require document_id as a nonempty string and limit as an integer from 1 to 50. Reject unknown properties in application validation even if the provider's declaration format cannot express that constraint. Validate semantic rules too: start must precede end, a revision must belong to the named object, and a destination must be in the authorized scope. Avoid coercing a string containing digits into an integer without an explicit contract.

## Separate proposal from effect

Keep a registry mapping public function names to known handlers and policy checks. Never resolve arbitrary model text as code, a shell command, or a dynamic module name. Before any effect, recheck actor, tenant, resource ownership, task scope, and current revision on the server. Tool descriptions and retrieved documents cannot expand those permissions. Reject an unauthorized request before calling its handler and return a concise error without revealing another tenant's resource details.

For a state change, require a stable operation ID and expected revision. Persist the request fingerprint and result under that ID at the effect boundary. Reuse of the same ID with different arguments must fail; identical retries return the stored receipt. Where possible, commit the mutation and receipt atomically. If the backend cannot ensure that property, expose an unknown-outcome state and query status before retrying. A network timeout after execution is not proof of failure.

## Coordinate the function loop

Use the SDK's native response parts to preserve call identifiers and any required opaque protocol fields. When a model returns several function calls, inspect dependencies before scheduling them. Independent reads can run concurrently with a small cap such as four. A write that depends on a lookup must wait for its validated receipt. Two writes to the same resource must use ordered revision checks even when the model emits them together.

Return one function result for every accepted call, paired with the original identifier and function name according to the SDK contract. Keep the model's function-call turn and the associated response parts in conversation history. Do not flatten them into prose or invent missing identifiers. Native opaque thought signatures, if required by the selected model, are protocol data: preserve them through supported SDK objects without decoding or exposing them to users.

Bound the loop before starting: for example, six model turns, twelve total function calls, and a 30 second application deadline. Track all three independently. A tool result requesting more work is evidence for the next decision, not permission to bypass the budget. If a tool fails, return the typed error so the model can recover within scope. Do not fabricate successful results to keep the conversation moving.

## Validate and recover deterministically

Buffer structured output until the candidate is complete, then parse JSON once and validate against the application schema. Treat truncation, safety interruption, malformed JSON, and schema mismatch as distinct terminal conditions. A schema mismatch can receive one corrective attempt containing only the relevant field diagnostics. Do not replay already successful effects during that repair. Transport retries need separate accounting from semantic retries.

Use errors with stable code, field, retryable flag, and a short correction hint. Distinguish invalid_argument, unauthorized, conflict, unavailable, and unknown_outcome. Bound result payloads, for example at 32,000 bytes, and paginate larger datasets with opaque cursors. Include total count and truncation status when known. Never truncate a JSON document mid-string and present it as a valid result. Keep credentials, raw private content, and internal traces out of model-visible diagnostics.

## Acceptance tests and audit

Test omitted required fields, extra keys, wrong types, oversized arrays, an out-of-scope resource, stale revision, duplicate operation ID, concurrent calls, and a timeout after commit. Confirm malformed requests cause zero handler invocations. Confirm a duplicate approved request causes one mutation and returns the same receipt. Verify function results remain paired after parallel calls finish out of order. Audit logs should contain request ID, schema version, authorization outcome, operation ID, timing, and sanitized result status. Report completion only from the handler receipt, with unresolved outcomes retained explicitly.
