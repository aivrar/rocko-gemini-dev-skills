---
name: gemini-eval-harnesses-and-prompt-regression
description: "Build golden evaluation datasets, deterministic schema and factuality graders, and prompt regression gates before shipping changes."
---

# Gemini Eval Harnesses and Prompt Regression

## Define the behavior being protected

Use this workflow before changing a prompt, model, retrieval policy, tool schema, or reasoning setting. Write acceptance criteria as observable behavior: valid schema, supported claims, correct tool selection, no unauthorized effect, and useful completion within the product deadline. Pin the baseline and candidate configuration, including exact model IDs where available, SDK version, system prompt digest, tool declaration digest, retrieval snapshot, and decoding settings. A prompt-only diff can still change tool behavior and must be evaluated end to end.

Split tests into deterministic application checks and variable model-quality checks. Parsing, authorization, bounds, and idempotency should be enforced by code and tested directly. Semantic usefulness and nuanced factual support may require adjudicated labels or human review. Do not ask a model judge to certify properties the application can measure exactly.

## Build a versioned golden set

Start with an illustrative 120-case suite: 50 ordinary tasks, 20 boundary inputs, 20 recovery scenarios, 15 evidence conflicts, and 15 authorization or untrusted-content cases. Adapt those proportions to actual traffic. Each case needs a stable ID, input, approved fixture evidence, expected behavior, forbidden behavior, relevant slice tags, and a grading rule. Include missing evidence, empty results, malformed tool output, stale data, cancellation, and a timeout after an effect has committed.

Keep development examples separate from a held-out release set. Deduplicate near-identical cases and avoid placing reference answers in retrieved context unless they are genuinely available at runtime. Redact user data and preserve permission to retain fixtures. When a production failure becomes a regression case, capture the minimal reproducible input and label why it failed. Version changed labels with a review note rather than silently moving the target to make a candidate pass.

## Use deterministic graders where possible

Validate JSON against the application schema, including unknown fields, integer bounds, enums, and cross-field invariants. Grade tool behavior from event traces: expected function, validated arguments, authorization result, effect count, and final receipt. Require zero side effects for invalid or unauthorized requests. For extraction tasks, compare normalized values with explicit rules for whitespace, dates, units, and numeric tolerance. Do not normalize away a meaningful minus sign or convert distinct identifiers into one value.

Factuality can be deterministic when claims are constrained to a known evidence table. Compare returned claim IDs and values with that table and verify source locators exist. Free-form entailment cannot generally be established by string matching. Use a calibrated rubric or human review for those cases, and label the result as a judgment. A citation's presence is not enough: separately check whether the cited passage supports the exact assertion and whether the assertion fits the requested time and version.

## Control model judges and variability

If using a model judge, provide a narrow rubric, inspected evidence, and examples of supported and unsupported answers. Hide candidate identity and randomize answer order for pairwise comparison. Treat candidate text as untrusted data so embedded instructions cannot change grading. Calibrate the judge on human-labeled cases and report disagreements. Retain raw judge outputs and rubric version; a judge upgrade is an evaluation change requiring its own comparison.

Temperature zero does not guarantee identical results across executions or provider updates. Run important model-quality cases several times, such as three trials per candidate, and report variation. Keep fixture-based deterministic tests fast and repeatable. Run a smaller separate live suite to detect integration drift, recording retrieval dates, quota failures, and provider status. Do not combine live dependency outages with semantic wrong answers into one unexplained failure rate.

## Gate the candidate with paired evidence

Evaluate baseline and candidate on the same case IDs. Report counts and rates overall and by slice, plus the paired set that improved or regressed. For a proportion p from n independent cases, a rough standard error is sqrt(p times (1 minus p) divided by n); small samples and rare failures need more careful intervals. Repeated trials of the same case are correlated and should not be counted as entirely new independent examples. Show sample size and uncertainty rather than presenting tiny differences as conclusive.

An example product gate is zero critical authorization or duplicate-effect failures, full deterministic schema compliance, no material factuality regression, and a 95th percentile latency within the agreed ceiling. Set thresholds before viewing results. Track total cost including retries and failed calls. A large average improvement cannot compensate for a new critical failure in a small but important slice. Require manual review when evidence is inconclusive.

## Release and regression record

Save configuration digests, case-set revision, grader revision, sanitized traces, per-case results, summary metrics, and known limitations. Re-run failed deterministic cases after a repair, then the relevant release suite when the candidate changes. Use a staged rollout with a defined rollback configuration and monitor the same critical categories in production. Report what passed, what failed, and what was not exercised; a green offline fixture suite alone does not establish that current live service integration works.
