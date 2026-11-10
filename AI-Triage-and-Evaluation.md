# AI Triage and Evaluation



### 3.1 What the model does in TriageLens

Groq receives sanitized chronological security evidence and returns a structured
assessment: independent disposition, severity, confidence, summary, supporting reasoning, recommended
investigation actions, uncertainty and missing information. It assists analysts;
it does not execute containment, run tools or independently verify its own claims.

The application enforces evidence/label separation, secret masking, strict JSON
schema, local type/range checks, answering-model attribution and cache provenance.
Refused, truncated, mismatched or invalid responses become unavailable outcomes.
These are tested software boundaries, not a guarantee against every model error
or adversarial prompt. `GROQ_FALLBACK_MODELS` is empty by default.

### 3.2 Operator-observed live result — 2026-11-08

| Check | Observed result |
|---|---|
| Provider / model | Groq / `openai/gpt-oss-120b` |
| HTTP / verdict validation | 200 / valid |
| Elapsed time | 1248.8ms (one observation) |
| Requests / fallback / cache | 1 / 0 / disabled |
| Transport | Connection, TLS, upload and response phases completed |

Evidence: [Groq migration and live verification](https://github.com/KrishnenduOfficial/triagelens/blob/main/docs/results/groq_migration_20261108.md).
That initial result was operator-supplied. A later agent-run sample is described below.
A successful schema check does not establish correct severity or safe recommendations.

### 3.3 Six-case evaluation and remaining quality work

Six preselected synthetic cases (three malicious, three benign) produced six
HTTP 200/schema-valid verdicts with no retries, fallback, cache or enrichment.
Binary counts were TP=3, TN=3, FP=0, FN=0. Exact severity agreement was 1/6 (16.7%).
Mean request time was 1.24 seconds. Saved results matched the API's History, Run
and Fresh attempts metrics and rendered through the dashboard's real component.

The review found unsupported assertions and a recommendation to delete a dump
without specifying evidence preservation first. The subsequent
[offline audit](https://github.com/KrishnenduOfficial/triagelens/blob/main/docs/results/severity_safety_audit_20261108.md) confirmed missing
policy criteria and a malicious/LOW reference conflicting with severity-derived
binary scoring. The approved `triage-v1` contract and recommendation policy are
now implemented and verified offline (ADR-056). These six measured results predate
that policy and are unchanged. The subsequent selected `triage-v1` live check made
six successful requests: TP=3/TN=1/FN=1 across five labelled cases, one unlabelled
UNDETERMINED response, and exact severity agreement 3/5. Saved metrics matched all
four API scopes and static dashboard rendering. Review still found unsupported
TLS/success/legitimacy assertions and incomplete containment qualification. This
does not establish safe recommendations or an improvement over a different sample.
See [new-policy results and remaining gaps](https://github.com/KrishnenduOfficial/triagelens/blob/main/docs/results/triage_v1_live_check_20261108.md).
Injection resistance, real-world generalization and sustained availability remain
unmeasured. The
repository's 70-case dataset is synthetic, not a real-world SOC benchmark.
See the [six-case evidence and limitations](https://github.com/KrishnenduOfficial/triagelens/blob/main/docs/results/groq_evaluation_report.md).

New assessments separate `disposition` (MALICIOUS, BENIGN or UNDETERMINED) from
severity (response priority/impact). A malicious event can have LOW priority.
The active policy is now **`triage-v2` / `evidence-basis-v1`** (ADR-057), implemented
and verified offline after the v1 review. It adds a ninth response field with
declared support, observations, hypotheses, gaps and references to captured
sanitized evidence. Binary answers require observed references and no declared
blocking gap. UNDETERMINED requires HIGH uncertainty and a blocking gap;
it counts as available but contributes to neither binary accuracy nor calibration.
Severity agreement remains independently scored when a reference severity exists.
Confidence concerns disposition correctness, not severity or action safety.

The [versioned policy](https://github.com/KrishnenduOfficial/triagelens/blob/main/src/engine/triage_policy.py) requires evidence-qualified
claims, authorized analyst review, and preservation before destructive cleanup.
Emergency containment may precede full collection when observed ongoing harm
justifies it; the analyst must assess scope, urgency and evidence-loss tradeoffs.
Nonblank summary, reasoning and recommendations are validated locally. Free-text
correctness and safety still require human review; structural validation cannot
certify them. The exact system prompt and policy identity enter cache fingerprints.
New references and basis relationships are checked on fresh output and cache
return; the UI resolves citations against the saved sanitized snapshot. It shows
uncertainty and gaps before actions, distinguishing assessed empty lists from
unrecorded legacy values. References prove traceability, not entailment. Labelled
binary coverage and abstentions are shown alongside accuracy. Live v2 schema
acceptance and semantic quality remain unmeasured; earlier results are not v2 scores.
Old records retain their original scores and null/unrecorded new metadata;
History may mix scoring generations, so use explicit cohorts for comparisons.

### 3.4 Historical benchmark evidence

The [2026-11-06 evaluation](https://github.com/KrishnenduOfficial/triagelens/blob/main/docs/results/evaluation_report_20261106.md) and
[earlier model comparison](https://github.com/KrishnenduOfficial/triagelens/blob/main/docs/results/model_comparison_report.md) used Gemini.
They are archived evidence, not Groq performance claims. Stored history can contain
old models; use explicit run/cohort selections for a current-provider comparison.

## Evaluation mathematics

An independent label is the reference for scoring; an analyst review is recorded
separately and is not automatically ground truth. Evaluation manifests fix cohort
membership and development/test splits. Record the policy, provider, model and
scope with any result: History counts stored evaluation rows, Run counts run
occurrences, Quality selects declared case/evidence/context/policy combinations,
and Fresh attempts concerns completed fresh acquisitions. Replay and missing
outcomes affect interpretation. Small synthetic cohorts cannot establish field
performance; see the [real-data evaluation status](https://github.com/KrishnenduOfficial/triagelens/blob/main/docs/results/real_data_evaluation_20261109.md).

For independently labelled binary assessments, let TP, TN, FP and FN denote
true positives, true negatives, false positives and false negatives, and let
`N = TP + TN + FP + FN`. These counts exclude unavailable outcomes, unknown
truth and abstentions. The selected metric scope determines the counting unit.

$$
\begin{aligned}
\mathrm{Accuracy} &= \frac{TP+TN}{TP+TN+FP+FN}, &
\mathrm{Precision} &= \frac{TP}{TP+FP}, \\
\mathrm{Recall} &= \frac{TP}{TP+FN}, &
\mathrm{Specificity} &= \frac{TN}{TN+FP}, \\
\mathrm{F1} &= \frac{2TP}{2TP+FP+FN}, &
\mathrm{FPR} &= \frac{FP}{FP+TN}, \quad
\mathrm{FNR} = \frac{FN}{FN+TP}.
\end{aligned}
$$

Precision is the fraction of positive predictions that are correct; recall is
the fraction of labelled positives found. Specificity and the false-positive
rate describe performance on labelled negatives, while the false-negative rate
describes missed labelled positives. F1 combines precision and recall.

| Additional metric | Formula | Interpretation |
| --- | --- | --- |
| Severity agreement | exact matches / evaluated severities | Separate from binary disposition |
| Labelled binary coverage | labelled binary predictions / available labelled outcomes | Discloses abstentions among labelled available outcomes |
| Availability | available outcomes / (available + unavailable outcomes) | Availability of the selected stored evaluation stream, not live uptime |

Zero denominators require care: the base tracker returns zero for some metrics
and a validity flag or null for others; protocol and scope presentations can
report undefined values. Consult the selected response and its denominators.

For calibration, let $c_i$ be confidence in the **selected disposition** and
$y_i=1$ when that disposition is correct, otherwise $y_i=0$. For $n$ scored
confidence pairs, the Brier score is:

$$
\mathrm{Brier}=\frac{1}{n}\sum_{i=1}^{n}(c_i-y_i)^2
$$

For five equal-width confidence bins $B_k$, expected calibration error (ECE) is:

$$
\mathrm{ECE}=\sum_{k=1}^{5}\frac{|B_k|}{n}\left|\mathrm{confidence}(B_k)-\mathrm{accuracy}(B_k)\right|
$$

Here, $\mathrm{confidence}(B_k)$ is the bin's mean confidence and
$\mathrm{accuracy}(B_k)$ is its observed accuracy. The implementation rounds
both values before aggregation.
Abstentions are excluded from calibration.

For a rate $\hat p=s/n$, where $s$ is the number of successes, the Wilson
interval is given by:

$$
\frac{\hat p+\frac{z^2}{2n}\ \pm\ z\sqrt{\frac{\hat p(1-\hat p)}{n}+\frac{z^2}{4n^2}}}{1+\frac{z^2}{n}},\qquad z\approx1.96.
$$

The stated $z$ value gives a 95% confidence interval. Intervals describe sampling
uncertainty under their assumptions, not label quality.

The synthetic Sigma fragility demo divides lost matches by successfully evaluated,
changed mutations of matching baselines. It excludes no-ops and reports errors and
unsupported cases. Run `python scripts/run_rule_fragility.py` offline; this is not
a measurement of real-world adversary behavior. For definitions, scope and frozen
cohorts see [architecture](https://github.com/KrishnenduOfficial/triagelens/blob/main/ARCHITECTURE.md) and [evaluation implementation](https://github.com/KrishnenduOfficial/triagelens/blob/main/src/engine/evaluation.py).

[Wiki home](https://github.com/KrishnenduOfficial/triagelens/wiki/Home) · [Project README](https://github.com/KrishnenduOfficial/triagelens#readme)
