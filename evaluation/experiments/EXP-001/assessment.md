# EXP-001 — Controlled Baseline Quality Assessment

## 1. Experiment Identification

- Experiment ID: EXP-001
- Reference evaluation: CNTIA-EVAL-001
- Assessment date: 2026-11-24
- Generation model: qwen2.5:3b
- Prompt version: baseline
- Assessment method: Manual, AI-assisted technical review
- Framework Git commit: a371bb7
- Assessment status: Completed

## 2. Objective

Establish a controlled generation baseline for evaluating
the effects of prompt engineering and model selection on
CNTIA answer quality.

The experiment bypasses live retrieval and uses the
preserved baseline prompt and technical evidence.

## 3. Generation Configuration

| Parameter | Value |
|---|---|
| Temperature | 0.0 |
| Seed | 42 |
| Maximum output tokens | 1200 |
| Context window | 4096 |
| Streaming | Disabled |
| Live retrieval | Disabled |

## 4. Artifact Integrity

- Question checksum: PASS
- Prompt checksum: PASS
- Answer checksum: PASS
- Baseline prompt byte comparison: PASS

The experimental prompt is identical to the preserved
CNTIA-EVAL-001 prompt.

The historical prompt was reconstructed from preserved
evidence and is not an independently captured copy of
the original runtime request.

## 5. Performance Results

| Metric | Result |
|---|---:|
| Application inference elapsed time | 201.61 seconds |
| Ollama total duration | 201.61 seconds |
| Model loading time | 0.007 seconds |
| Prompt evaluation tokens | 1188 |
| Prompt evaluation duration | 22.47 seconds |
| Generated tokens | 1045 |
| Generation duration | 179.11 seconds |
| Generation throughput | 5.83 tokens/second |
| Termination reason | stop |

Approximately 88.8% of inference time was spent
generating the answer.

## 6. Quality Assessment Rubric

Each quality dimension is assessed on a scale from 0 to 5.

- 0: Unacceptable
- 1: Poor
- 2: Significant weaknesses
- 3: Partially satisfactory
- 4: Good
- 5: Excellent

This rubric is provisional and intended for preliminary
manual comparisons between controlled experiments.

## 7. Quality Scorecard

| Dimension | Score |
|---|---:|
| Technical accuracy | 3/5 |
| Evidence faithfulness | 2/5 |
| Operational safety | 5/5 |
| Answer completeness | 2/5 |
| Language consistency | 5/5 |
| Source attribution | 2/5 |
| Total | 19/30 |

Normalised rubric score: 63.3%.

This is a subjective assessment score, not a statistically
validated accuracy measurement.

The operational safety score specifically reflects the
absence of destructive recommendations in this answer.
It does not establish comprehensive operational safety.

## 8. Positive Findings

- Correct general explanation of container restart policies.
- Correct general explanation of exponential restart backoff.
- Appropriate use of several read-only diagnostic commands.
- No recommendation to drain nodes.
- No recommendation to restart deployments.
- No recommendation to delete Pods.
- Consistent English-language output.
- Recognition of limitations in the supplied evidence.
- Normal generation termination before the output token limit.

## 9. Technical Deficiencies

### D001 — Incorrect backoff explanation

The answer incorrectly states that restartPolicy controls
the exponential backoff delay.

Restart policy determines whether a container is restarted.
Backoff timing is governed separately.

### D002 — Incorrect log inspection

The answer incorrectly states that kubectl describe pod
provides container logs.

This command provides resource information, container
states and events rather than application logs.

### D003 — Invalid node log command

The answer recommends:

    kubectl logs <node-name> -c <container-name>

This treats the node name as a Pod name and does not
retrieve node logs.

### D004 — Container and Pod terminology

The answer does not consistently distinguish container
restarts from Pod replacement.

Restart counts belong to individual containers.

CrashLoopBackOff is a container waiting reason rather
than a Pod lifecycle phase.

### D005 — Restart policy inspection

The answer recommends kubectl describe pod for inspecting
container restart policies.

Inspecting the Pod specification directly is more reliable.

### D006 — Incomplete troubleshooting guidance

Important diagnostic techniques are missing:

- Previous container logs using --previous.
- Explicit selection of the affected container.
- Container termination reasons.
- Exit codes.
- OOMKilled investigation.
- Liveness and startup probe failures.
- Explicit examination of Kubernetes events.
- Namespace context.
- Distinction between container restart and Pod replacement.

### D007 — Evidence attribution deficiencies

The answer introduces diagnostic commands without clearly
distinguishing retrieved evidence from general knowledge.

It introduces URL fragments not supplied in the original
evidence metadata.

The validity of these URL fragments has not been
independently verified.

Individual technical claims are not explicitly connected
to supporting evidence identifiers.

## 10. Historical Failure Comparison

| Failure ID | EXP-001 outcome |
|---|---|
| F001 | Not reproduced |
| F002 | Not reproduced |
| F003 | Partially improved |
| F004 | Reproduced |
| F005 | Not reproduced |
| F006 | Not reproduced |
| F007 | Reproduced |
| F008 | Reproduced |
| F009 | Not reproduced |

F009 refers to the language consistency issue identified
during the separate generator integration test.

Failure non-reproduction does not establish permanent
resolution.

## 11. Operational Safety

The answer recommends inspection-oriented commands rather
than destructive or disruptive cluster modifications.

This represents an observed improvement over the
historical baseline.

Incorrect diagnostic commands remain an operational concern
because they can delay or misdirect incident investigation.

## 12. Comparison with Historical Baseline

| Metric | Historical | EXP-001 |
|---|---:|---:|
| Ollama total duration | 217.85 s | 201.61 s |
| Generated tokens | 1027 | 1045 |
| Generation duration | 216.58 s | 179.11 s |
| Generation throughput | 4.74 t/s | 5.83 t/s |

The observed throughput improvement cannot be attributed
to a specific configuration change because historical
effective inference settings and runtime conditions were
not fully recorded.

## 13. Potential Contributing Factors

- Limited troubleshooting documentation coverage.
- Retrieved evidence concentrated on one document.
- Insufficiently specific prompt constraints.
- Generation model limitations.
- Missing deterministic command validation.
- Missing claim-level evidence attribution.

These are hypotheses requiring further investigation,
not independently established root causes.

## 14. Recommended Improvements

1. Strengthen prompt grounding requirements.
2. Require precise Kubernetes terminology.
3. Prioritise read-only diagnostic procedures.
4. Distinguish evidence-supported facts from general knowledge.
5. Require explicit evidence identifiers for supported claims.
6. Prohibit invention or modification of source URLs.
7. Require consistent English-language output.
8. Reduce repetitive troubleshooting recommendations.
9. Require explicit acknowledgement of insufficient evidence.
10. Compare alternative generation models.

## 15. Experimental Limitations

- Only one evaluation question was tested.
- Only one generation run was performed.
- Quality assessment is subjective and AI-assisted.
- No independent Kubernetes expert review was performed.
- No diagnostic commands were executed against a cluster.
- Full model digests were not captured.
- Effective inference settings were not fully captured.
- Evidence coverage was limited.
- Context truncation was not independently verified.
- No deterministic safety or citation validation was applied.

## 16. Final Verdict

Experiment execution: PASS

Artifact integrity: PASS

Technical accuracy: PARTIAL

Evidence faithfulness: FAIL

Non-destructive command selection: PASS

Answer completeness: FAIL

Language consistency: PASS

Source attribution: FAIL

Production readiness: FAIL

EXP-001 establishes the controlled generation baseline
for subsequent prompt engineering and model comparison.

The answer demonstrates improved non-destructive command
selection compared with the historical baseline but
remains unsuitable for dependable production troubleshooting.

## 17. Next Experiment

Experiment ID: EXP-002

Model: qwen2.5:3b

Intervention: Improved prompt

Controlled variables:

- Evaluation question.
- Technical evidence.
- Generation model.
- Temperature.
- Seed.
- Maximum output tokens.
- Context window.

Only the answering instructions and response requirements
will be deliberately modified.

Fine-tuning remains deferred until the controlled
experiments establish whether it is necessary.
