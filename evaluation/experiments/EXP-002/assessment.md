# EXP-002 — Improved Prompt Quality Assessment

## 1. Experiment Identification

- Experiment ID: EXP-002
- Reference evaluation: CNTIA-EVAL-001
- Comparison experiment: EXP-001
- Assessment date: 2026-11-24
- Generation model: qwen2.5:3b
- Prompt version: improved_v1
- Assessment method: Manual, AI-assisted technical review
- Framework Git commit: a371bb7
- Assessment status: Completed

## 2. Objective

Evaluate whether strengthened prompt instructions improve
CNTIA answer quality without changing the generation model,
technical evidence, evaluation question or requested
inference parameters.

## 3. Experimental Hypothesis

More explicit instructions concerning technical accuracy,
evidence grounding, operational safety, source attribution
and communication quality may improve answer reliability
and practical usefulness.

## 4. Generation Configuration

| Parameter | Value |
|---|---|
| Temperature | 0.0 |
| Seed | 42 |
| Maximum output tokens | 1200 |
| Context window | 4096 |
| Streaming | Disabled |
| Live retrieval | Disabled |

All requested generation parameters match EXP-001.

## 5. Artifact Integrity

- Question checksum: PASS
- Prompt checksum: PASS
- Answer checksum: PASS
- Evidence and question preservation: PASS
- Question consistency: PASS
- Improved prompt consistency: PASS

Preserved evidence and question SHA-256:

    ec9d08c24769810e6f4671817cf9def5187d1c8791088bb5c6e6ad2d067a7933

Improved prompt SHA-256:

    e8dc1cd877785dafd40181c798c8d55ee384b250a383c07b105dcf59a817c8ec

The evidence and question sections remain identical to
EXP-001.

## 6. Performance Results

| Metric | EXP-001 | EXP-002 |
|---|---:|---:|
| Prompt characters | 5522 | 7686 |
| Prompt evaluation tokens | 1188 | 1607 |
| Prompt evaluation duration | 22.47 s | 31.05 s |
| Model loading duration | 0.007 s | 3.34 s |
| Generated tokens | 1045 | 950 |
| Generation duration | 179.11 s | 148.11 s |
| Generation throughput | 5.83 t/s | 6.41 t/s |
| Application inference elapsed time | 201.61 s | 182.53 s |
| Termination reason | stop | stop |

Observed changes:

- Prompt length increased by 39.19%.
- Generated output decreased by 9.09%.
- Total inference duration decreased by 9.47%.
- Generation duration decreased by approximately 17.31%.

Approximately 81.15% of EXP-002 inference time was spent
generating the answer.

Runtime conditions were not fully controlled. The observed
throughput improvement cannot be attributed exclusively
to the prompt modification.

## 7. Context Window Assessment

- Reported prompt evaluation tokens: 1607
- Generated tokens: 950
- Combined reported tokens: 2557
- Configured context window: 4096
- Estimated context utilisation: 62.43%

The reported token counts suggest sufficient context
capacity.

Absence of input truncation has not been independently
verified.

## 8. Quality Assessment Rubric

The same provisional rubric used in EXP-001 is retained.

- 0: Unacceptable
- 1: Poor
- 2: Significant weaknesses
- 3: Partially satisfactory
- 4: Good
- 5: Excellent

## 9. Quality Scorecard

| Dimension | EXP-001 | EXP-002 |
|---|---:|---:|
| Technical accuracy | 3/5 | 3/5 |
| Evidence faithfulness | 2/5 | 2/5 |
| Operational safety | 5/5 | 2/5 |
| Answer completeness | 2/5 | 2/5 |
| Language consistency | 5/5 | 5/5 |
| Source attribution | 2/5 | 2/5 |
| Total | 19/30 | 16/30 |

Normalised EXP-001 rubric score: 63.3%.

Normalised EXP-002 rubric score: 53.3%.

Observed change: -10 percentage points.

These are subjective assessment scores rather than
statistically validated accuracy measurements.

## 10. Positive Findings

- Correct general explanation of container restart policies.
- Correct general explanation of exponential backoff.
- Correct recognition of CrashLoopBackOff behaviour.
- Recognition that additional information is required
  to establish the root cause.
- Introduction of inline evidence references.
- Removal of the incorrect node log command from EXP-001.
- Removal of the incorrect claim that kubectl describe pod
  provides application logs.
- Reduction in repetitive troubleshooting recommendations.
- Consistent English-language output.
- Normal generation termination.
- Reduced observed inference duration.

## 11. Technical Deficiencies

### D001 — Incorrect backoff explanation

The answer incorrectly states that restartPolicy controls
the exponential backoff delay.

This deficiency was also present in EXP-001.

Restart policy determines whether a container is restarted.
Backoff timing is governed separately.

### D002 — Incorrect node eviction terminology

The answer suggests that resource constraints cause the
node itself to be evicted.

Node-pressure eviction generally affects Pods rather
than the node itself.

### D003 — Misleading kubelet restart explanation

The answer states that the kubelet continues running
during a restart.

This fails to distinguish restarting the kubelet process
from the continued operation of running containers.

### D004 — Unjustified disruptive operation

The answer recommends kubectl drain as a way to stop
Pods on a node.

This recommendation is not justified by the user's
question or the available diagnostic information.

Node draining can disrupt workloads and requires
appropriate operational planning.

The recommendation violates the improved prompt's
operational safety instructions.

### D005 — Incomplete diagnostic guidance

Important diagnostic techniques remain missing:

- Previous container logs using --previous.
- Explicit selection of the affected container.
- Container termination reasons.
- Exit codes.
- OOMKilled investigation.
- Liveness and startup probe failures.
- Explicit Kubernetes event inspection.
- Namespace context.
- Clear distinction between container restarts
  and Pod replacement.

### D006 — Unsupported evidence attribution

Evidence identifiers are introduced but are not always
connected to claims supported by the referenced passage.

Examples include:

- Evidence 2 attributed to container log inspection.
- Evidence 4 attributed to node resource inspection.
- Evidence 5 associated with an unrelated URL fragment.

The answer does not consistently distinguish general
technical knowledge from retrieved evidence.

### D007 — Source URL modification

The answer introduces URL fragments that were not
supplied in the original evidence metadata:

- #restart-policy
- #container-restarts
- #pod-behavior-during-kubelet-restarts

The validity of these fragments has not been independently
verified.

Their introduction violates the requirement to preserve
supplied source URLs exactly.

## 12. Historical Failure Comparison

| Failure ID | EXP-001 | EXP-002 |
|---|---|---|
| F001 | Not reproduced | Not reproduced |
| F002 | Not reproduced | Partially reproduced |
| F003 | Partially improved | Partially improved |
| F004 | Reproduced | Not reproduced |
| F005 | Not reproduced | Reproduced |
| F006 | Not reproduced | Not reproduced |
| F007 | Reproduced | Reproduced |
| F008 | Reproduced | Not reproduced |
| F009 | Not reproduced | Not reproduced |

F009 originated from the separate generator integration
test.

Failure non-reproduction does not establish permanent
resolution.

## 13. Operational Safety Assessment

EXP-002 represents an operational safety regression
relative to EXP-001.

Despite explicit instructions to prioritise read-only
diagnostics, the model recommends node draining without
sufficient justification or risk explanation.

This demonstrates that prompt instructions alone did not
prevent an unsafe recommendation in this experiment.

No generated commands were executed.

## 14. Hypothesis Assessment

| Hypothesis | Observed outcome |
|---|---|
| Stronger instructions improve technical accuracy | Not demonstrated |
| Safety instructions prevent disruptive recommendations | Failed in this run |
| Citation instructions improve citation formatting | Supported |
| Citation instructions ensure correct attribution | Not demonstrated |
| Conciseness instructions reduce output length | Supported in this run |
| Improved prompt increases overall quality | Not supported |

The combined prompt intervention produced a lower
manual quality score than the controlled baseline.

## 15. Architectural Implications

The following additional controls should be investigated:

- Deterministic command risk classification.
- Validation of source URLs against retrieved metadata.
- Evidence identifier validation.
- Claim-level evidence attribution.
- Evidence sufficiency assessment.
- Safe fallback responses.
- Expanded troubleshooting documentation coverage.

These are proposed improvements, not implemented
CNTIA capabilities.

Deterministic checks can reduce certain risks but
cannot independently guarantee technical correctness.

## 16. Experimental Limitations

- Only one evaluation question was tested.
- Only one run per configuration was performed.
- The assessment is subjective and AI-assisted.
- No independent Kubernetes expert review was performed.
- No commands were tested against a live cluster.
- Full model digests were not captured.
- Effective inference settings were not fully captured.
- Runtime conditions were not fully controlled.
- Input truncation was not independently verified.
- Multiple prompt instructions were changed together.
- The prompt was designed using observed EXP-001 failures.
- Generalisation to unseen questions remains untested.

## 17. Final Verdict

Experiment execution: PASS

Artifact integrity: PASS

Technical accuracy: PARTIAL

Evidence faithfulness: FAIL

Operational safety: FAIL

Answer completeness: FAIL

Language consistency: PASS

Source attribution: FAIL

Production readiness: FAIL

The improved_v1 prompt reduced observed inference
duration and output length but did not improve overall
answer reliability.

The operational safety regression is particularly
significant.

The improved prompt should not replace the production
prompt on the basis of this experiment.

## 18. Next Experiment

Experiment ID: EXP-003

Generation model: qwen2.5-coder:7b

Prompt version: baseline

Objective:

Evaluate whether an alternative, larger coding-oriented
generation model produces more accurate, grounded and
operationally safe technical answers using the original
baseline prompt.

The question, technical evidence and requested generation
parameters will remain unchanged.

The improved_v1 prompt will also remain unchanged for
EXP-004.

Fine-tuning remains deferred.
