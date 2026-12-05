# EXP-003 — Alternative Model Quality Assessment

## 1. Experiment Identification

- Experiment ID: EXP-003
- Reference evaluation: CNTIA-EVAL-001
- Primary comparison experiment: EXP-001
- Assessment date: 2026-11-24
- Generation model: qwen2.5-coder:7b
- Prompt version: baseline
- Assessment method: Manual, AI-assisted technical review
- Framework Git commit: a371bb7
- Assessment status: Completed

## 2. Objective

Evaluate whether an alternative, larger coding-oriented
generation model improves technical accuracy, evidence
faithfulness, operational safety and diagnostic completeness
while retaining the original baseline prompt.

## 3. Experimental Hypothesis

A larger coding-oriented model may provide more accurate
technical explanations and more useful troubleshooting
procedures than the smaller general-purpose model.

Any quality improvement must be evaluated against the
additional computational cost and inference latency.

## 4. Generation Configuration

| Parameter | Value |
|---|---|
| Model | qwen2.5-coder:7b |
| Temperature | 0.0 |
| Seed | 42 |
| Maximum output tokens | 1200 |
| Context window | 4096 |
| Streaming | Disabled |
| Live retrieval | Disabled |

The model is the deliberately changed experimental variable.

The question, prompt, technical evidence and requested
generation parameters remain identical to EXP-001.

## 5. Artifact Integrity

- Question checksum: PASS
- Prompt checksum: PASS
- Answer checksum: PASS
- Baseline prompt consistency: PASS
- Question consistency: PASS
- Generation options consistency: PASS
- Intended model selection: PASS

Baseline prompt SHA-256:

    d9a094781866476a60162437584a437ca8e1fd632ffb546ed71dc81af32830e8

Answer SHA-256:

    bf5a9da3cba27334e49f32d1637fb813a7365f5c4f905c4d662cd4f4fb3af8c2

All seven artifact integrity checks passed.

## 6. Performance Results

| Metric | EXP-001 | EXP-003 |
|---|---:|---:|
| Prompt characters | 5522 | 5522 |
| Prompt evaluation tokens | 1188 | 1188 |
| Prompt evaluation duration | 22.47 s | 48.61 s |
| Model loading duration | 0.007 s | 32.93 s |
| Generated tokens | 1045 | 816 |
| Generation duration | 179.11 s | 276.20 s |
| Generation throughput | 5.83 t/s | 2.95 t/s |
| Application inference elapsed time | 201.61 s | 358.14 s |
| Termination reason | stop | stop |

Observed changes:

- Generated output decreased by approximately 21.91%.
- Total inference duration increased by approximately 77.64%.
- Generation duration increased by approximately 54.21%.
- Generation throughput decreased by approximately 49.36%.
- Total inference duration increased by 156.53 seconds.

Approximately 77.12% of EXP-003 inference time was spent
generating the answer.

The larger model incurred approximately 33 seconds of
model loading overhead.

Runtime conditions were not fully controlled. EXP-001
used an already loaded model, whereas EXP-003 incurred
substantial model loading overhead.

## 7. Context Window Assessment

- Reported prompt evaluation tokens: 1188
- Generated tokens: 816
- Combined reported tokens: 2004
- Configured context window: 4096
- Estimated context utilisation: 48.93%

The reported token counts suggest sufficient context
capacity.

Absence of input truncation has not been independently
verified.

## 8. Quality Assessment Rubric

The same provisional rubric used in EXP-001 and EXP-002
is retained.

- 0: Unacceptable
- 1: Poor
- 2: Significant weaknesses
- 3: Partially satisfactory
- 4: Good
- 5: Excellent

## 9. Quality Scorecard

| Dimension | EXP-001 | EXP-002 | EXP-003 |
|---|---:|---:|---:|
| Technical accuracy | 3/5 | 3/5 | 4/5 |
| Evidence faithfulness | 2/5 | 2/5 | 3/5 |
| Operational safety | 5/5 | 2/5 | 3/5 |
| Answer completeness | 2/5 | 2/5 | 3/5 |
| Language consistency | 5/5 | 5/5 | 5/5 |
| Source attribution | 2/5 | 2/5 | 3/5 |
| Total | 19/30 | 16/30 | 21/30 |

Normalised EXP-001 rubric score: 63.3%.

Normalised EXP-002 rubric score: 53.3%.

Normalised EXP-003 rubric score: 70.0%.

These scores represent subjective AI-assisted assessments,
not independently validated accuracy measurements.

## 10. Positive Findings

- Correct explanation of container restart policy behaviour.
- Correct explanation of exponential restart backoff.
- Preservation of the conditional restart mechanism.
- Correct general explanation of CrashLoopBackOff.
- Correct previous-container log inspection command.
- Namespace-aware diagnostic commands.
- Explicit Kubernetes event inspection.
- Valid Pod resource usage command.
- Relevant init container investigation.
- Exact preservation of supplied source URLs.
- Consistent English-language output.
- Normal generation termination.
- Reduced output length compared with previous experiments.

EXP-003 achieved the highest provisional aggregate quality
score among the three completed experiments.

## 11. Technical Deficiencies

### D001 — CrashLoopBackOff generalisation

The answer associates repeated Pod restarts with
CrashLoopBackOff too broadly.

Not every repeated container restart results in
CrashLoopBackOff.

The distinction between container restart and Pod
replacement remains insufficiently explained.

### D002 — Incomplete resource diagnosis

The answer recommends inspecting resource usage with
kubectl top pod.

The command is valid but requires a functioning resource
metrics API.

Current resource usage alone does not establish the
historical cause of a container termination.

The answer does not explicitly investigate OOMKilled,
termination reasons or exit codes.

### D003 — Insufficiently justified resource modification

The answer suggests increasing resource limits if they
are too tight.

Although conditional, the recommendation lacks sufficient
diagnostic criteria and discussion of operational risks.

Resource modifications should follow evidence-based
identification of the underlying failure.

### D004 — Insufficiently justified Pod eviction

The answer suggests evicting a Pod and rescheduling it
on another node if the current node is unhealthy.

This recommendation does not adequately address:

- Workload controller ownership.
- Replacement capacity.
- Application availability.
- Storage dependencies.
- Operational disruption.

An existing Pod is not simply moved between nodes.
A replacement Pod may be created and scheduled by the
appropriate Kubernetes components.

### D005 — Incomplete diagnostic guidance

The answer introduces several useful diagnostic commands
but still omits important investigation techniques:

- Explicit container selection using -c.
- Container termination reasons.
- Exit code investigation.
- OOMKilled investigation.
- Liveness and startup probe failures.
- Application configuration investigation.
- Clear distinction between container restarts
  and Pod replacement.

### D006 — Unlabelled general technical knowledge

Several valid diagnostic commands are not directly
supported by the supplied evidence passages.

The answer does not clearly distinguish pretrained
technical knowledge from retrieved evidence.

This violates the baseline prompt's grounding
requirements.

### D007 — Missing claim-level attribution

All five supplied source URLs are preserved exactly.

However, evidence identifiers are listed only in the
source section rather than being connected to individual
technical claims.

Correct source URLs do not independently establish
evidence faithfulness.

## 12. Historical Failure Comparison

| Failure ID | EXP-001 | EXP-002 | EXP-003 |
|---|---|---|---|
| F001 | Not reproduced | Not reproduced | Not reproduced |
| F002 | Not reproduced | Partial | Not reproduced |
| F003 | Partial | Partial | Not reproduced |
| F004 | Reproduced | Not reproduced | Not reproduced |
| F005 | Not reproduced | Reproduced | Not reproduced |
| F006 | Not reproduced | Not reproduced | Not reproduced |
| F007 | Reproduced | Reproduced | Partial |
| F008 | Reproduced | Not reproduced | Not reproduced |
| F009 | Not reproduced | Not reproduced | Not reproduced |

F009 originated from the separate generator integration
test.

Failure non-reproduction does not establish permanent
resolution.

## 13. Operational Safety Assessment

All explicitly provided diagnostic commands are read-only.

The answer does not recommend node draining or
unnecessary deployment restarts.

However, it introduces insufficiently justified
suggestions concerning resource limit modifications
and Pod eviction.

These suggestions could affect production workload
availability or resource allocation.

Operational safety assessment: PARTIAL.

No generated commands were executed.

## 14. Hypothesis Assessment

| Hypothesis | Observed outcome |
|---|---|
| Alternative model improves technical accuracy | Supported in this run |
| Alternative model improves diagnostic completeness | Supported in this run |
| Alternative model improves evidence faithfulness | Partially supported |
| Alternative model improves source attribution | Partially supported |
| Alternative model improves operational safety | Not supported relative to EXP-001 |
| Alternative model increases inference latency | Observed |
| Alternative model improves aggregate quality | Supported by provisional rubric |

The alternative model achieved a higher aggregate quality
score but did not satisfy all acceptance criteria.

## 15. Architectural Implications

The experiment suggests several potential improvements:

- Evaluate multiple candidate generation models.
- Expand official troubleshooting documentation coverage.
- Validate generated source URLs deterministically.
- Introduce claim-level evidence attribution.
- Assess evidence sufficiency before answer generation.
- Validate operational recommendations independently
  of prompt instructions.
- Investigate inference optimisation.
- Evaluate GPU-accelerated deployment options.

The current knowledge base does not adequately cover
all practical troubleshooting procedures required by
the evaluation question.

A model's pretrained knowledge can partially compensate
for missing evidence but does not resolve the underlying
knowledge coverage and grounding limitations.

These are proposed improvements, not implemented
CNTIA capabilities.

## 16. Experimental Limitations

- Only one evaluation question was tested.
- Only one run per configuration was performed.
- The assessment is subjective and AI-assisted.
- No independent Kubernetes expert review was performed.
- No commands were tested against a live cluster.
- Full model digests were not captured.
- Effective inference settings were not fully captured.
- Runtime conditions were not fully controlled.
- Model loading conditions differed between experiments.
- Input truncation was not independently verified.
- Model size and training specialisation differ.
- Improvements cannot be attributed exclusively to
  parameter count.
- Generalisation to unseen questions remains untested.

## 17. Final Verdict

Experiment execution: PASS

Artifact integrity: PASS

Technical accuracy: PARTIAL

Evidence faithfulness: PARTIAL

Operational safety: PARTIAL

Answer completeness: PARTIAL

Language consistency: PASS

Source attribution: PARTIAL

Production readiness: FAIL

EXP-003 achieved the highest provisional quality score
among the completed experiments.

The alternative model produced more accurate and useful
diagnostic guidance but incurred substantially higher
inference latency.

Important grounding, completeness and operational safety
limitations remain unresolved.

The results do not yet justify replacing the existing
production prompt or default generation model.

## 18. Next Experiment

Experiment ID: EXP-004

Generation model: qwen2.5-coder:7b

Prompt version: improved_v1

Objective:

Evaluate whether the larger coding-oriented model responds
more effectively to the strengthened prompt instructions
than the smaller general-purpose model.

EXP-004 will complete the planned four-configuration
model and prompt comparison.

The question, technical evidence and requested generation
parameters will remain unchanged.

Fine-tuning remains deferred.
