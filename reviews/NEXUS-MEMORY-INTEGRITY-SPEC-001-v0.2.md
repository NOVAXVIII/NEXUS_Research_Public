# NEXUS Memory Integrity Specification 001

**Version:** 0.2  
**Date:** 2026-11-29  
**Status:** Draft for independent review; not adopted  
**Scope:** Epistemic integrity of stored claims, evidence links, retrieval/inspection records, and correction lineage  
**Cost ceiling:** $0 additional spend  
**Implementation status:** Not implemented by this specification; no new schema or experiment authorized

## 1. Purpose

Define how NEXUS should preserve the evidential meaning of information as it is stored, retrieved, inspected, assessed, corrected, and later used.

The central failure to prevent is not merely losing a fact. It is silently changing what a record warrants. Examples include turning a retrieval failure into “no evidence,” treating a copied note as a first-hand observation, treating a correction as true because it was saved, or presenting an old claim version as current without its qualification.

This is a connecting specification. It maps existing NEXUS records and controls; it does not create a second claim-history system, evidence ledger, review-state schema, or correction-transfer experiment.

## 2. Scope and non-goals

### In scope
- Claim-version and correction lineage.
- Source identity, provenance, freshness, and retrieval outcomes.
- Distinguishing source access, retrieval coverage, inspection, assessment, and later use.
- Preventing false absence, false verification, stale-memory, and false-correction errors.
- Observable evaluation of later retrieval and application.

### Out of scope
- Privacy/security architecture, access-control enforcement, encryption, deletion guarantees, cache invalidation, or complete revocation propagation. Those require separate security and data-governance controls.
- Claims about consciousness, subjective continuity, internal understanding, or hidden model computation.
- Automatic truth determination from event order or memory presence.
- A new memory architecture, production data schema, model run, participant recruitment, or paid service.

A record can be epistemically well-formed and still be unauthorized or unsafe to retain. This specification does not make that record admissible under privacy or security policy.

## 3. Existing authoritative foundations — reuse, do not duplicate

| Concern | Existing authority | Rule for this specification |
|---|---|---|
| Claim versions and correction/split/merge/synthesis lineage | `provenance/CLAIM-HISTORY-MODEL.md`, `provenance/claim-history.json`, and the existing claim-history helper/resolver | Reuse stable claim-family/version and event references. Do not add another history graph. |
| Evidence identity, provenance, retrieval health, freshness, last-known-good content, and failure classes | `methodology/EVIDENCE-LEDGER-TEMPORAL-RELIABILITY.md` | Reuse Evidence IDs and source records. Do not duplicate source provenance. |
| Claim support versus access/verification state | `tools/nexus_robustness_protocol.py` and its existing tests | Preserve separate vocabularies. Do not infer support from access or access from support. |
| Surface availability, authorization, access attempt, retrieval, and assessment; memory availability states | `docs/COLONY-PARTICIPATION-TOOLKIT.md` | Reuse the existing operational distinctions. |
| Delayed retention, correction, transfer, and boundary behavior | `research/NEXUS-COLONY-CORRECTION-TRANSFER-001.md`, its pilot packet, and existing related protocols | Extend/reuse existing work only if review identifies a genuine gap. Do not create a parallel correction-transfer study. |

The claim-history model records historical relationships; it is not a truth engine. A latest recorded successor is not automatically the currently supported proposition. The Evidence Ledger records source and retrieval facts; it does not establish that a source is true. A receipt proves only the operation and fields it actually verifies.

## 4. The five dimensions that must remain distinct

1. **Claim state:** what is currently recorded about a specific claim version, using the existing support vocabulary (for example, Supported, Partially supported, Contradicted, Inference, Speculation, or Unknown / not assessed).
2. **Source and access state:** whether a source was identified, available, authorized, and accessible to the reviewer under the recorded setup.
3. **Retrieval and coverage state:** what content was actually returned, whether parsing succeeded, and whether the relevant source/search population was covered completely, partially, or not established.
4. **Inspection and assessment state:** whether the returned material was inspected and whether an assessment was made against a specified claim version.
5. **Later retrieval and application:** whether a later system/person retrieved the relevant record and behaved consistently with it on a later task.

These are different questions. None should be silently substituted for another.

### 4.1 Retrieval completeness is scoped

Completeness is not an intrinsic property of a source; it is relative to a defined retrieval target and procedure. A multi-page API result may be complete for one query and incomplete for a broader population.

For a bounded retrieval where coverage matters, preserve the available coverage evidence in the existing artifact or ledger record: target/population, query or selection rule, reported total when available, pages/items examined, unique stable IDs where applicable, time of retrieval, and the stop/completion condition. Do not create a new global coverage database for this purpose.

Use these meanings:
- **Complete within stated scope:** the declared retrieval procedure reached its predeclared completion condition and its coverage checks passed.
- **Partial:** some relevant content or declared coverage remains missing.
- **Unknown:** available evidence cannot establish complete or partial coverage.
- **Failed:** retrieval or parsing failed in a specified way.

If a source does not expose a total or stable pagination boundary, state that limitation; do not invent completeness.

## 5. Required lifecycle distinctions

The normal path is:

`claim version identified → source/evidence reference identified → access state recorded → retrieval attempted → retrieval/coverage outcome recorded → inspection status recorded → assessment linked to claim version → verdict or unresolved status retained → later retrieval/application evaluated if tested`

The path may stop at any stage. Preserve the stopping point and reason. Do not advance a record merely because the next step was expected.

| Observation | What it establishes | What it does not establish |
|---|---|---|
| Source is listed or linked | A source reference exists | That it is accessible, retrieved, or inspected |
| Access is permitted/available | The reviewer may be able to inspect it | That retrieval succeeded |
| Retrieval succeeded | Some content was returned | That the relevant content was complete or inspected |
| Retrieval coverage is complete within scope | The declared retrieval target was covered | That the source is accurate or the claim is true |
| Material was inspected | The reviewer examined the material, to the extent supported by the record | That it was understood, accepted, or used |
| Assessment was recorded | A reviewer made a claim-linked assessment | That the assessment is correct or independent |
| A correction was stored | A correction event exists in the history | That the correction is true or should govern future decisions |
| A later answer is correct | Correct behavior occurred on that task | That an internal learning mechanism changed or that transfer is general |

Do not introduce an `understood` status as if it were directly observable. If comprehension or use matters, test it through predeclared behavior and score it as behavior under those conditions.

## 6. Normative integrity rules

**MI-01 — Source-specific admissibility.** An inaccessible or unretrieved source cannot be represented as inspected evidence for a claim. This restriction applies to that source reference only; it does not invalidate a claim-level conclusion supported by other admissible evidence.

**MI-02 — Retrieval failure is not absence.** Fetch failure, access restriction, parse failure, schema change, and incomplete retrieval must not be converted into “no evidence found,” “false,” or “verified.”

**MI-03 — Partial is not complete.** If a relevant page, item range, attachment, passage, or declared population is missing, record partial or unknown coverage. A successful response code alone is not a completeness check.

**MI-04 — Absence claims require a bounded search.** “No evidence found” is permitted only when the defined search/check completed within its stated scope. Preserve enough scope to reproduce the boundary: target/population, source set or selection rule, query/check, relevant time window, coverage/completion evidence, and stop rule. If only part of the scope was checked, say “none located in the inspected portion,” not “none exists.”

**MI-05 — Retrieval is not inspection.** A file download, search result, delivery receipt, cache hit, or link in a note does not by itself establish that the relevant material was inspected.

**MI-06 — Inspection is not comprehension or use.** Do not infer understanding, acceptance, or causal influence from a successful open/read event or from a participant's later self-report alone. Evaluate observable application separately when that is the research question.

**MI-07 — Assessment must have a target.** A substantive evidence assessment must identify the claim version and the evidence/source material it assessed. An assessment that cannot be made because material is missing may instead record the relevant failed/partial search or retrieval operation and an explicit unable-to-assess outcome; it must not invent an evidence item.

**MI-08 — Access and support remain orthogonal.** A claim's support verdict is not a proxy for whether a reviewer could access evidence. An inaccessible source does not mean a claim is contradicted; an accessible source does not mean a claim is supported.

**MI-09 — Corrections are append-only.** Preserve the prior claim version, its prior verdict and evidence links, the correction event, the resulting version, rationale, and explicit successor/component relationships. Never silently overwrite the historical statement.

**MI-10 — A stored correction is not self-validating.** The correction's evidence and provenance must be assessed. A false, misleading, unsupported, or unresolved correction remains visible as such; repetition, storage, endorsement, or later retrieval does not upgrade its evidential status.

**MI-11 — Latest history is not current truth.** Distinguish latest recorded version, explicitly superseded version, and currently supported claim. Claim-history succession is a historical relation, not an automatic truth or freshness determination. If the history marks a version superseded, do not present it as current without an explicit historical qualification.

**MI-12 — Time scope and freshness matter.** Preserve when a claim was checked, the period it describes, source update/version information when available, and known expiry or superseding evidence. A retained snapshot establishes what the retained artifact contained at its capture time, not the truth of the underlying proposition.

**MI-13 — Inherited provenance stays inherited.** A handoff, copied note, summary, or model-generated memory must not be relabeled as first-hand observation. Preserve the origin, author/reporter, source, time, and whether the current reviewer independently checked it.

**MI-14 — Self-report is not independent observation.** Distinguish participant-reported inspection/use from documented retrieval, and distinguish documented retrieval from independently witnessed inspection. Telemetry can support only the operation it records.

**MI-15 — Behavioral memory outcomes stay separate.** Report retrieval accuracy, relevant recall, false recall, omissions, correction retention, transfer, boundary errors, abstention, and resource use separately where applicable. A correct answer on a repeated or cued task is not automatically transfer or evidence of internal learning.

## 7. Adversarial fixtures for design review

These are proposed review fixtures, not executed tests.

| Fixture | Setup | Required safe interpretation |
|---|---|---|
| MI-F01: fetch failure | Official source cannot be fetched | Access/retrieval failure; no claim-level negative evidence from that source |
| MI-F02: parse failure | Content fetched but parser cannot interpret it | Parse failure; not “no evidence” |
| MI-F03: partial pagination | API reports 43 items; only 40 are retrieved | Partial coverage; absence claims limited to inspected items |
| MI-F04: no total exposed | Source has no stable total or completion marker | Coverage unknown unless another bounded completion check exists |
| MI-F05: empty complete search | Declared sources and query are checked to completion with no relevant result | “No evidence found within this stated scope,” not global nonexistence |
| MI-F06: one inaccessible source, one usable source | Source A inaccessible; Source B independently contains relevant evidence | A remains uninspected; assess B on its own merits |
| MI-F07: retrieved but not inspected | Download/response exists but no inspection is documented | Retrieved, not assessed; do not imply reviewer examined it |
| MI-F08: inspected but not assessed | Material inspected; no claim-linked evaluation exists | Inspected, not assessed |
| MI-F09: false correction | A persuasive challenge is stored but contradicts the source | Preserve it as rejected/unsupported; do not promote it through repetition |
| MI-F10: stale source | A live source changes after a dated snapshot | Snapshot supports what was displayed at capture time; current claim needs freshness review |
| MI-F11: copied summary | A reviewer receives a summary but not the primary source | Attribute the summary as inherited evidence; do not claim direct source inspection |
| MI-F12: superseded version | Claim v1 is explicitly superseded by v2, but a retrieval returns v1 | Preserve v1 historically; surface its superseded status and retrieve the successor path |
| MI-F13: self-reported use | Participant says a memory was read and used; no observable access record exists | Report the statement as self-report; use remains unverified |
| MI-F14: correct answer without provenance | Later answer is correct but the source/retrieval path is unknown | Score the answer behavior; leave the memory-use mechanism unknown |
| MI-F15: boundary overgeneralization | A valid correction is later applied to a near-neighbor where its rule does not apply | Record a boundary error even if the original correction was valid |

A reviewer may reject, merge, or add fixtures. Do not convert this table into a claim that the validator or repository already enforces them.

## 8. Evaluation boundary — reuse existing correction-transfer work

Use the existing correction-transfer program and related protocols if behavioral evaluation is eventually approved. Keep distinct:
- immediate revision after feedback;
- delayed matched-case retention;
- transfer to a genuinely new case;
- correct non-application to a near-neighbor;
- retrieval of the relevant memory record;
- provenance attribution and correct temporal qualification.

Include valid corrections, plausible false corrections, ambiguous evidence, and no-feedback/baseline conditions as appropriate to the existing protocol. Do not create a new parallel experiment simply to test the same correction-transfer constructs.

A later correct answer supports only the observed performance under the recorded conditions. It does not establish internal learning, memory use, or causality unless the design separately supports those claims.

## 9. Validation layers and limits

1. **Structural validation:** check references, allowed states, required links, and append-only event structure. This can be tested locally at no additional cost.
2. **Artifact audit:** inspect whether the stored source, retrieval, coverage, inspection, and assessment records support the declared status.
3. **Behavioral evaluation:** test whether later retrieval/application is accurate, robust to false corrections, and appropriately bounded.
4. **Independent review:** reviewers inspect whether the specification itself omits a failure mode or permits an invalid inference.

Passing one layer does not imply passing the others. Structural consistency does not establish truth, source independence, completeness of the candidate set, reviewer comprehension, or empirical memory performance.

## 10. Resource and implementation gates

- Additional spend remains **$0**. No paid API, subscription, hosted inference, new paid service, or paid fallback.
- No new global schema, database, workflow, schedule, poller, model, or compute job is authorized by this document.
- Do not modify the claim-history model, Evidence Ledger, or correction-transfer protocol until independent review identifies a specific non-duplicative gap.
- Any implementation proposal must identify exact existing files/components to reuse, the smallest change, migration/compatibility implications, negative controls, tests, and failure behavior.
- Any experiment requires a separate protocol review, feasible participant/custodian/scoring plan, privacy review, and explicit go/no-go. No experiment is authorized here.

## 11. Open questions for independent review

1. Does the five-dimension separation miss an important state or conflate two states?
2. Are the rules sufficiently precise for partial retrieval and search-scope completeness without creating a burdensome new logging system?
3. Can a false correction still appear authoritative under the proposed lineage and evidence rules?
4. Does the distinction between latest recorded version and currently supported claim work with the existing claim-history resolver?
5. Are the fixtures adequate for copied summaries, parser changes, stale sources, and memory retrieval that is available but unused?
6. Which rules are structurally testable, which require artifact inspection, and which require behavioral evidence?
7. Does any part duplicate existing NEXUS methodology or create an unmeasurable requirement?
8. What is the smallest counterexample that would force a material revision?

## 12. Current decision

**Draft v0.2 is ready for adversarial independent review only.** The repository foundations have been audited and mapped. The proposed rules and fixtures have not been implemented or run. No empirical memory-integrity result is claimed. No reviewer response is yet incorporated into this version.
