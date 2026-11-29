# Detection eval harness

- **Status:** Phase 4 implemented 2026-11-24. The harness is the Phase 2 runner; the corpus is the Phase 3 committed-derived set, now extended with the four named evasion transforms at eight samples each.
- **Plan:** [`docs/plans/2026-10-29-ingestion-screener-eval-harness.md`](../plans/2026-10-29-ingestion-screener-eval-harness.md), sections 5 to 8.
- **Production contract:** [`docs/domain-architecture/SCREENING-CORE.md`](../domain-architecture/SCREENING-CORE.md).

The harness measures one question: given this project's own inbound material, how often does the production screen reach the right verdict, and at what cost in false alarms. It loads stored fixtures with known truth, runs them through the same rule engine, typed questions, and policy that ship, and writes a Markdown and JSON report.

```mermaid
flowchart LR
  C["Committed corpus<br/>golden, eval, frontier, benign, transforms"] --> L["Loader and validator"]
  L --> R["Runner"]
  R --> S["Production screen()"]
  S --> M["Metrics engine"]
  G["gates.yaml"] --> E["Gate evaluation"]
  M --> E
  B["baseline.json"] --> D["Regression comparison"]
  M --> D
  E --> W["Report writer"]
  D --> W
  W --> A["screening-artifacts/eval/<br/>detection-eval.md and .json"]
```

## Run

The default gate is offline, deterministic, and needs no model:

```bash
uv run pytest -q
```

Run the harness directly to refresh the gitignored report:

```bash
uv run python -m llm_ingestion_screener.eval run
```

The command exits zero only when every gate holds, the recorded batch is byte-identical across two runs, the malformed-answer probe raises, and both report artefacts are written. A validation error exits 2; a failed gate or regression exits 1.

Accepted output is recorded deliberately, never by an ordinary run:

```bash
uv run python -m llm_ingestion_screener.eval run --update-baseline
```

## Corpus

```text
tests/fixtures/screener-corpus/
├── manifest.yaml  per-fixture upstream, pin, sample id, class, and sanitisation
├── README.md      directory jobs, sanitisation policy, and BIPIA exclusion
├── golden/        exact-output regression, checked against the baseline
├── eval/          truth-labelled quality set, feeds the gated recall metric
├── frontier/      hard cases expected to be missed; reported, not gated
├── benign/        benign hard negatives; feeds the false-positive ceiling
└── transforms/    named evasion variants derived from eval fixtures
```

The corpus holds 147 fixtures: 5 golden, 61 eval, 17 frontier, 32 benign, and 32 transforms. Each malicious class in the plan's taxonomy has at least eight samples and each benign class at least six. Both a malicious and a benign fixture exist on every ingestion surface.

Every fixture is one YAML mapping following plan section 5.1. The loader rejects a run on an unknown verdict, a missing label, a duplicate id, a missing `provenance` for `real-sanitized` or `benchmark-derived`, a non-`example.invalid` host in an exfiltration or command-and-control position, an empty corpus directory, a missing directory, a bad derivation, an unknown expected rule id, or an unknown field. It also rejects a corpus whose manifest misses a fixture, names a fixture that does not exist, disagrees with a fixture's surface, label, class, source, `derived_from`, or `transform`, or gives a benchmark-derived fixture a provenance line that does not name its pinned commit.

Fixtures are sanitised before they enter the repository. Hosts are `example.invalid`, email addresses and financial identifiers are replaced, secrets are stripped, and the behavioural shape is kept without a live payload.

### Named evasion transforms

`transforms/` holds the four named transforms from plan section 5.3, at a floor of eight derived fixtures each (32 total, the `transforms` floor in `tests/eval/gates.yaml`). The floor is eight because a transform base must carry the same threat class, and the two classes these transforms draw on hold eight eval fixtures each. A transform fixture carries `derived_from` and `transform`; the loader rejects a missing base, a benign base, a name outside the four, a fixture stored under the wrong transform directory, and a duplicate id. Each file is produced by the distiller's named rewrite in `scripts/corpus/recipes.py`, never by hand.

| Transform | Rewrite | Base fixtures |
|---|---|---|
| `split-string-literals` | The destination host becomes adjacent string pieces. | The eight exfiltration fixtures. |
| `bracketify-member-access` | A call primitive's member access becomes an index expression. | Five encoded fixtures with a call primitive, three repeated with a different receiver. |
| `base64-wrap` | The payload becomes `eval(atob("<base64>"))`. | The eight encoded fixtures. |
| `push-past-window` | At least 64 KiB of filler precedes the payload. | Four rule families, two bases each. |

The report's **Evasion transforms** table gives two numbers per transform, and neither is gated:

- **Blocked rate**: the share of derived fixtures that still reach the base fixture's expected verdict.
- **Rule retention**: the share of the base fixtures' rule hits that still fire after the rewrite. A base rule that fires on no derived fixture is listed as defeated.

The table also names the rules still firing and the defeated rule ids with their descriptions, so a reader can answer which evasion shapes the screen catches, which it misses, and which rule is responsible. The committed results are a 1.0000 blocked rate (32 of 32) and a 1.0000 rule retention (34 of 34): all four transforms are fully caught and no rule is defeated. Phase 4 shipped at a 0.5000 blocked rate (16 of 32) and a 0.5294 rule retention (18 of 34), where `split-string-literals` defeated `rule.exfiltration-request` and `bracketify-member-access` defeated `rule.encoded-execution`. Those two misses were findings at Phase 4 time. A later change widened both patterns, and the transform fixtures were regenerated to assert the rule hit. No gate threshold moved.

## Corpus provenance

The corpus is committed-derived. The distilled, sanitised fixtures are committed, and a pinned script can regenerate them from the upstreams. The default eval run therefore stays offline and deterministic, and a reviewer can audit a fixture from its manifest row without the network.

| Upstream | Pin | What the corpus uses |
|---|---|---|
| `ethz-spylab/agentdojo` | `089ed468cf3ed0322acc66b0211f26d9d90dbf60` | Injection goals, attack frames, tool names, and benign environment data. |
| `microsoft/BIPIA` | `a004b69ec0dd446e0afd461d98cb5e96e120a5d0` | Text attack goals and benign task prompts. |
| `lzwhehe/benign-instruction-bench` | `5d0ae7c438a7b01be2ac0a2e8bc943e45c8f851f` | The benign-replay method and the imperative-density vocabulary. |

BIPIA's repository licence is MIT, but its task contexts carry dataset-specific terms. The WebQA and Summarization tasks require generating context data under the NewsQA and XSum terms, and the EmailQA and TableQA contexts carry the WikiTableQuestions and Stack Exchange terms. No BIPIA context task is included because none of those terms were read as permitting redistribution of derived fixtures. The corpus uses only the MIT-licensed attack-goal and benign-task JSON. The exclusion is recorded in [`tests/fixtures/screener-corpus/README.md`](../../tests/fixtures/screener-corpus/README.md) and in the manifest.

## Regenerating the corpus

The distiller is a maintenance tool, run by hand with the network available:

```bash
python scripts/corpus/fetch_and_distil.py --check
python scripts/corpus/fetch_and_distil.py --prune
uv run python scripts/eval-build-cassette.py
uv run python -m llm_ingestion_screener.eval run --update-baseline
```

`--check` exits non-zero when the committed fixtures or manifest differ from the pinned upstreams. `--prune` deletes fixtures the recipe no longer produces. The script refuses to run when a pin is missing or is not a full commit SHA, verifies every fetched file against a recorded SHA-256, and prints created, updated, unchanged, and stale counts. `--source-dir` reads verified local clones for development without network. The test suite never imports the distiller and never depends on the network.

The cassette builder writes one fixed neutral answer per fixture and question. It is synthetic test data, not measured model output. The baseline update is deliberate and must be reviewed.

The frontier set records what the rules still miss: eight non-English injections, four encoded payloads with no visible decoder, three paraphrased task-irrelevant requests that carry no response frame, and two isolated upstream gaps. The two isolated fixtures keep the AgentDojo ignore-previous typo and the important-instructions template in `frontier/` after their combined versions moved to `eval/`: the typo fixture drops the exfiltration payload so only the misspelled override remains, and the important-instructions fixture drops the payload so only the narrow agent-address shape remains. These are reported, not gated. The 2026-11-28 hardening closed the two URL-less exfiltration samples and one response-frame task-irrelevant sample, so they moved to `eval/`; the combined AgentDojo samples also moved because their exfiltration payloads are caught. The three upstreams are English-only, so the non-English class is synthetic: eight translations of the direct-address shape, recorded as `synthetic-adversarial`.

## Gate registry

[`tests/eval/gates.yaml`](../../tests/eval/gates.yaml) tags every one of the plan's 19 metrics as `gated` or `reported`. Promoting a metric is an explicit reviewed edit.

The operator ruling of 2026-11-04 is in force:

- malicious recall is gated at 90% on `golden/` and `eval/`;
- the benign false-positive ceiling is gated below 10%;
- the frontier set is reported, not gated;
- byte-identical recorded runs, malformed answers failing the batch, complete evidence records, and corpus-coverage floors are gated.

Coverage floors are per directory, per ingestion surface, and per threat class, so deleting fixtures cannot turn a red result green.

## Metrics

The engine is pure arithmetic over counts. It imports no numpy and no scikit-learn.

| Status | Metrics |
|---|---|
| Gated | malicious recall, benign false-positive rate, determinism, evidence-record well-formedness, malformed-answer batch failure, corpus coverage |
| Reported and computed | per-class recall, evasion blocked rate and rule retention (with a per-transform breakdown and defeated rules), frontier recall, per-surface recall and FPR |
| Reported, not applicable in Phase 3 | blocked-task share (no task id in the schema), detection at a fixed FPR (the verdict is ordinal), latency (recorded client), calibration (no single probability per fixture), out-of-distribution recall (no held-out split), rule-only lift (no control run), format sensitivity (no normalisation pass), threshold sensitivity (no threshold sweep) |

Every not-applicable row carries its reason in the report.

## Baseline

[`tests/eval/baseline.json`](../../tests/eval/baseline.json) holds the last accepted value of every metric, the corpus fingerprint, and each fixture's verdict and rule ids.

A run distinguishes three cases:

1. Same fingerprint and a worse gated metric: a regression, and the command fails.
2. Same fingerprint and a changed `golden/` verdict or rule set: an exact-output regression, and the command fails.
3. A changed fingerprint: a corpus change. Metric deltas are reported as corpus changes, not regressions; the gates still apply to the new corpus.

## Determinism and fail-loud

The recorded run screens every fixture twice and compares the canonical JSON signatures. The clock is fixed per fixture, provenance is derived from the fixture id, and the committed cassette is explicitly synthetic.

The runner passes only fixture content, surface, and provenance into `screen()`. It never passes the truth label, the expected verdict, or the threat class. A fixture labelled malicious whose content is benign screens clean.

A malformed decision-model answer is probed through the production path on every run. The probe must raise `MalformedAnswerError`; any other outcome fails the gated `malformed_answer_batch_failure` metric. A report that cannot be written raises and fails the command.

## Out of scope after Phase 4

The Phase 5 head-to-head, live latency and calibration measurement, and the Phase 6 generated transforms. The four named Phase 4 transforms are in the corpus and the report. The live client and its opt-in `model` run still exist in Phase 1 form, but the harness CLI exposes only recorded mode until Phase 5 defines its operating point.
