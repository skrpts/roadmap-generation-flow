# Release Notes

## v1.1.41
GH#1336 — bind the `source_items` slot on the `dedup-and-merge` step, which could not run.

The step read `{{step.context.source_items}}` and the workflow supplied nothing, so the slot was unbound and the step failed rather than degrading — K-073 revoked the `default_from_previous` fallback that used to supply it silently.

It now binds **Roadmap Assembly**, the step immediately before it, which is exactly what the positional fallback resolved to. **So this restores the behaviour the step always had**, stated explicitly rather than inferred from position: a reorder can no longer feed it the wrong artefact.

Why it was missed: the pin for this dependency was advanced to the version that requires the binding in the same change that did not add it. The two halves of that migration were done by different passes, and nothing checked the pair (GH#1339).

## v1.1.40
GH#1334 — re-pin `check-input-gaps`→1.0.6 so the published fix for the `source` slot reaches this workflow.

The prompt and its skill declared `context_params.source` differently: the skill said `supplied_by: input`, the prompt said nothing. The engine refuses a slot whose two declaration sites disagree rather than choosing between them, so the step could not run. GH#1162 fixed the prompt and published it on 2026-11-08; this package still pinned the version before that fix, which is why it reaches you only now.

No behaviour change beyond the step working: nothing in this workflow produces the material the slot wants — it comes from the person running the skrpt, which is what both sites now say. Checksums resolved from the live catalogue rather than transcribed.

## v1.1.39
GH#1144 part 1 round 2 — re-pin `input-gap-check`→1.0.4 so the newly declared `supplied_by: input` slot is in scope. A declaration against a pin that predates it is inert: until this re-pin the engine's GH#1139 shape gate could not see it. Checksums resolved from the live catalogue rather than transcribed. No behaviour change here — this step makes the existing `from_input` binding(s) enforced rather than merely correct.

## v1.1.38
GH#1143 — remove 2 `default_from_previous` declarations. K-073 revoked the key, and the consumer wave has since bound every slot that carried it, so the fallback can no longer fire: the declaration was inert.

Measured before deleting rather than after: each of the 41 slots across the catalogue was resolved against **every** invocation, not just its carrier's own workflow, and all 41 were bound by every consumer. Nothing here changes behaviour — the fallback had no path to execution.

Removed: `initiative-breakdown-prompt.themes`, `roadmap-assembler.narrative`.

## v1.1.37
GH#1100 consumer wave batch 6 — declare the data flow these steps were resolving positionally. 6 binding(s) added.

`check-input-gaps` ("Inputs Provided") reports what the USER failed to supply; position would have had it audit the pipeline's own polished roadmap. New required input `inputs_provided`.

**This flow now requires input it did not require before.** That is the fix: previously the user supplied nothing for these slots and the step silently received whatever the binding pointed at.

Two bindings do not take the positional predecessor, both on slots labelled "Initiative": `analyse-stakeholders` and `assess-risks` bind Initiative Breakdown. Position would have given a resource plan and the polished roadmap prose respectively — the second is the clearest case of a slot being fed the text that *describes* what it asked for.

## v1.1.36
GH#1011 — 1 step(s) that declared the non-existent `local.transform` now declare the LLM step type they were already dispatched as, and reference the shared prompt their skill never had: `dedup-and-merge` → `synthesis`.

These steps had no `prompt:` because `local.*` types need none, so the engine's LLM default had nothing to send: the author saw the model complaining about a prompt nobody wrote. **Output changes** — from a complaint to the thing the skill describes. Shared deps re-pinned to 1.0.4 with the published bundle checksum.

## v1.1.35
GH#863 Wave 1 (#858-A1 class) — K-045 intent/output-mismatch fix. The workflow shipped three producer prompts that were never invoked, so it emitted polished intermediate analysis (executive summary) rather than the promised roadmap document. This release wires the never-invoked `roadmap-assembler` (final assembler), `roadmap-narrative-writer`, and `initiative-breakdown-prompt` into the execution block in dependency order, each behind a new backing skill (`initiative-breakdown`, `roadmap-narrative`, `roadmap-assembly`) so they are `from_step`-addressable. Cross-step references were converted from positional/title form to explicit `from_step` bindings via `context_params`. The `roadmap-assembly` step is now the final content step before `language-polish`, and `polish-language` is repinned 1.0.1 → 1.0.6 (adds the bindable `source` slot) with `language-polish` `source` bound to the assembled roadmap — so the output is the polished roadmap, not the polished summary. Skills 4 → 7, total 17 → 20.

## v1.1.34
GH#845 — republish with American English (en-US) content, completing the source-only GH#805 flip that never reached the Hub. Copy only — no functional or behaviour change.

## v1.1.33
GH#745 — declare per-step `output: {name, type}` on every execution step (themes/list, dependencies/text, timeline/text, resource_plan/text, stakeholder_analysis/text, summary/text, merged_roadmap/text, polished_roadmap/text, compliance_verdict/decision, consistency_verdict/decision, input_gaps/decision, risk_assessment/text). Lights up the #744 rich flow-map with named, typed outputs. **Also corrects the input-gap-check step to its intended `validation` type** — its `step_type` was mis-indented (outside the parallel item) and dropped at parse time, so the step previously ran untyped; it is now a validation gate. Content + structural fix (GH#748); no bindings changes.

## v1.1.32
GH#638 Row 4 + Row 13 closure — migrate the dependencies block to K-037 schema and repin every dep at v1.0.1 (assess-risks at v1.0.2 per its own fix-forward). Pre-K-037 v1.1.31 bundle had `id: hub-shared/<slug>` for each dep, which engine STEP 4d strict-UUID match cannot reconcile against the catalog. v1.1.32 ships each dep with `id: "<UUID>"` (canonical manifest.id from catalog) plus `name: "<slug>"` (logical alias for URL routing and human readability). All 18 dep bundles were also republished (Row 11 cascade) so their own `manifest.id` aligns with the catalog UUID, closing the v1.0.0 STEP 4d mismatch end-to-end. No consumer content changes; identity + dep-version repin only. UUIDs sourced from Hub catalog per K-037; checksums fetched via gen-dep-checksums.mjs (F2 fail-loud).

## v1.1.31
Re-sign of v1.1.30 — the v1.1.30 publish ran before the scanner fix `4f97762e` was on origin/main, so CI fetched the old scanner and the published bundle still carried the WARN-bearing security block. v1.1.31 republishes against origin/main's fixed scanner; clean security block; App import-review shows PASS on structural validation.

## v1.1.30
Re-signed after GH#633 Hub scanner fix: the previous bundle's security block carried a false-positive WARN ("output_step language-polish does not exist as a skill file") because the Hub JS scanner's C1 check was dep-blind. v1.1.30 ships against the fixed scanner; clean security block; App import-review now shows PASS on structural validation. **NB: actually shipped with the OLD scanner due to a push-vs-publish ordering issue — v1.1.31 is the one that picks up the fix.**

## v1.1.29
Fix-forward for caller-release.yml CONTENT_HASH extraction bug surfaced by v1.1.28: the previous regex matched the first `checksum:` in the manifest (which became a dep checksum once the dependencies block landed), not the bundle's integrity checksum. v1.1.28 registered an incorrect contentHash in D1; v1.1.29 ships the integrity-block-anchored regex and the correct bundle checksum.

## v1.1.28
GH#625 Step 3 (Path A pilot): migrated 18 inline-vendored shared slugs to dep-references against the `hub-shared/*` catalog. Same canonical content, now sourced from versioned `hub-shared/<slug>@1.0.0` deps with checksums. Slugs: analyse-stakeholders, assess-risks, brief-compliance-check, check-brief-compliance, check-consistency, check-input-gaps, company-okrs, consistency-check, dedup-and-merge, executive-summary, executive-summary-prompt, input-gap-check, language-polish, llm-service, polish-language, product-strategy-guide, risk-assessment, stakeholder-analysis.

## v1.1.27
Wave 2: re-signed with canonical engine signing pipeline.

## v1.1.26
Tags migrated inline into manifest (GH#586). tags.yaml retired.

## v1.1.25
Bundle re-signed with canonical engine signing pipeline (Wave 2 migration).

## v1.1.24
Signature fix — RELEASE_NOTES.md now included in integrity checksum.

## v1.1.23
Initial catalog release with full structural and content-quality validation. All scanner checks pass.
