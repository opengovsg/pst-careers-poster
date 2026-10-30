# ADR 0003: Two-call architecture with row-ID frame in `generateContent`

## Status

Accepted.

## Context

`generateContent` writes the LinkedIn post. The original implementation made a single LLM call with a long prompt that asked the model to simultaneously:

- Curate 6-10 roles from a CSV of all featured listings
- Reproduce each role's URL verbatim, including a UUID and UTM parameters (~80 characters each)
- Write a creative hook paragraph
- Stay under LinkedIn's effective 2,400-character cap
- Group listings by agency, with an introductory sentence per agency block
- Avoid Markdown (LinkedIn doesn't render it)
- Use passive voice and British English

This combination worked on Claude Sonnet 4.5 but was brittle on smaller models. An eval across multiple free-tier candidates — GLM-4.5 Air, GLM 4.7 Flash, Llama 4 Scout, Nemotron 120B, Gemma 4 26B, Sea-Lion 27B, Mistral 24B, and others — found that every model failed at least one of the following in ways the prompt could not fix:

- **URL hallucination.** Models invented UUIDs that looked plausible but pointed at wrong listings. Llama 4 Scout duplicated listings under different agency headers.
- **Length blowouts.** Output character counts varied from 1,629 to 16,739 across models on identical input.
- **Markdown contamination.** Reasoning-class models would explicitly read the "no Markdown" rule, draft with `**bold**` anyway, and tick "No \*\*" on their own self-check.
- **Reasoning-budget exhaustion.** Chain-of-thought consumed the completion-token budget before the model emitted any user-facing token, returning empty content with `finish_reason: length`.

The only viable single-call model was Sonnet. This was acceptable when running on shared infrastructure, but conflicts with a goal of running the workflow on segregated credentials without paid third-party API dependencies.

## Decision

Replace the single LLM call with two narrow calls plus deterministic assembly.

### (1) Listings call

Build a slim CSV with a leading integer `id` column (`1..N`) and feature columns: `jobTitle`, `agency`, `remainingDays`, `experienceYearsMin`, `experienceYearsMax`. The model is asked to output 6-10 integer ids, one per line — nothing else. The runner validates each emitted id against an `idToRow` map, dedups, and joins back to canonical `{jobTitle, agency, url}` from the source data. URLs are never reproduced by the model.

### (2) Intro call

Feed the model the chosen `Title — Agency` pairs (no URLs, no CSV) and ask for a 1-2 sentence hook. The output surface is small enough that format compliance becomes near-automatic.

### (3) Deterministic assembly

Intro + blank line + listings grouped by agency (agency as section header, `- Title - URL` lines underneath, sections ordered by count descending with ties broken by the model's first-pick order; single-agency runs collapse to a flat bullet list) + blank line + boilerplate closing.

The LLM's only remaining responsibilities are ranking row ids and writing a short hook. Both are well within the capabilities of small free-tier models. The architecture was validated against `workers-ai/@cf/zai-org/glm-4.7-flash`, `workers-ai/@cf/meta/llama-4-scout-17b-16e-instruct`, `workers-ai/@cf/nvidia/nemotron-3-120b-a12b`, and `workers-ai/@cf/google/gemma-4-26b-a4b-it`. All four pass.

### Why integer ids and not URLs

URLs are ~80-character opaque strings (`hrp/<jobId>/<UUID>?utm_...`). Verbatim reproduction is hard for small models even with copy-friendly prompting. Integers in `1..N` collapse the validation surface from "exact-match a long URL string" to "is this integer in range?" Three layered backstops in the runner:

1. **Range validation** — drop any integer outside `1..jobs.length`.
2. **Dedup** — if the model emits the same integer twice, count it once.
3. **Floor check + retry** — if fewer than `RANKING_FLOOR` valid ids parse, retry once. Best-of-N across attempts; throw only if every attempt yields zero.

### Why grouping is runner-side, not LLM-side

In the single-call eval, models that tried to group listings frequently hallucinated agency labels (placing a CSIT role under a "Government Technology Agency" header, etc.). The agency is a column in the source data; the runner already has it via the id lookup; the LLM never needs to emit it. Removing the temptation removes the failure mode.

### `maxOutputTokens` calibration

The listings call uses `maxOutputTokens: 8192` and the intro call uses `4096`. Lower values silently truncate reasoning-class models — visible chain-of-thought consumes the completion budget before any user-facing token is emitted, returning empty content with `finish_reason: length`. Non-reasoning models (Llama-class) are unaffected by the larger limits.

## Consequences

- Free-tier models become viable for the writer step. Choice between Cloudflare AI Gateway candidates (Llama 4 Scout for speed, Gemma 4 26B for voice quality, Nemotron 120B for distinctiveness, GLM 4.7 Flash for cost) is now a tuning concern, not a quality blocker.
- Two LLM round-trips per post instead of one. Total latency is roughly 2-4× the original, depending on the model.
- The writer's prompts no longer need URL-preservation rules, length caps, agency-grouping instructions, or Markdown bans. Those are deterministic concerns now, and the prompts shrink accordingly.
- Title and agency strings always come from source data; the writer cannot drift from the input even if it tries.
- A missing entry in `ROLE_TAGS` (ADR-0001, ADR-0002) does not affect the writer — only feature selection and tech-role visibility upstream.
- Operational surface in the runner grows: id validation, dedup, retry, lookup join, grouping. None of these require LLM calls.

## Addendum: row-ID frame extended to trend selection

The `'trend'` branch of `identifyFeatures` (the one LLM-driven feature-selection path) originally returned a nested `{ feature, listings: { jobId, postingNo }[] }` schema, with the CSV exposing `jobId` and `postingNo` columns the model had to reproduce. A Gemma 4 26B reasoning trace showed this reproduced the exact failure modes this ADR set out to remove, in the one place the frame had not been applied:

- **Shape collapse.** The CSV pairs the identifiers as `jobId,postingNo` per row; the model emitted the `listings` array as flat `"jobId,postingNo"` strings rather than objects, treating the comma-joined pair as one atomic token. The nested-object schema did not bind.
- **Identifier corruption.** Even when it tried, it truncated and transposed the ~36-character `postingNo` UUIDs (and emitted an empty one), spending most of its reasoning budget re-verifying them against the CSV and still getting them wrong.

The fix applies the same integer row-ID frame: the trend CSV now leads with a `1..N` `id` column and drops `jobId`/`postingNo`; the schema returns `{ feature, ids: number[] }`; the runner maps ids back to canonical `{ jobId, postingNo }` with range-validation and dedup. The model never reproduces an opaque identifier. Trend candidates feed the listings ranking call downstream, which re-selects anyway, so the branch only needs to emit a clean candidate set. Floor-check + retry is not duplicated here — the downstream ranker already enforces it.

## Addendum: listings call moved to structured output

The listings call originally asked for one integer id per line, backed by a list of output prohibitions ("no titles, no URLs, no prose, no preamble, …") repeated in the user prompt, and a tolerant regex that pulled a leading integer off each line. That stack existed to force a machine-readable shape out of free text, and it had a gap: a preamble line starting with a digit ("8 roles chosen:") parsed as id 8.

The call now returns `{ ids: number[] }` through `Output.object`, the same mechanism the trend addendum above uses, already in production on Gemma 4 26B for the trend call. The format instruction and prohibition list are gone from both prompts; the system prompt ends at "Pick 6-10 roles and return their ids, best first." Everything downstream of the ids is unchanged: range validation, dedup, floor check + retry, best-of-N.

Failure handling maps onto the existing floor check. A response that fails the schema (`NoObjectGeneratedError`) or is truncated before any output (`NoOutputGeneratedError`) counts as a zero-id attempt and triggers the re-roll. Network, auth, and rate-limit errors propagate, so the workflow step's own retry handles them as before.

The line format is what this ADR validated across all four candidate models; at the time of this change the schema path had been exercised only on Gemma 4 26B, via the trend call. If the gateway model moves to one without reliable JSON-mode support, the line format is the fallback.
