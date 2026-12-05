# EXP-004 — Alternative Model and Improved Prompt Assessment

## 1. Experiment Identification

- Experiment ID: EXP-004
- Reference evaluation: CNTIA-EVAL-001
- Primary comparison experiment: EXP-003
- Secondary comparison experiment: EXP-002
- Assessment date: 2026-11-24
- Generation model: qwen2.5-coder:7b
- Prompt version: improved_v1
- Assessment method: Manual, AI-assisted technical review
- Framework Git commit: a371bb7
- Assessment status: Completed

## 2. Objective

Evaluate whether the larger coding-oriented generation
model responds more effectively to strengthened prompt
instructions than the smaller general-purpose model.

Assess the combined impact of model selection and prompt
engineering on technical accuracy, evidence faithfulness,
operational safety, diagnostic completeness, source
attribution and inference performance.

## 3. Experimental Hypothesis

The larger coding-oriented model may follow the improved
prompt instructions more effectively while preserving
the technical capabilities demonstrated in EXP-003.

The improved prompt may reduce unjustified operational
recommendations and improve evidence attribution.

## 4. Generation Configuration

| Parameter | Value |
|---|---|
| Model | qwen2.5-coder:7b |
| Prompt version | improved_v1 |
| Temperature | 0.0 |
| Seed | 42 |
| Maximum output tokens | 1200 |
| Context window | 4096 |
| Streaming | Disabled |
| Live retrieval | Disabled |

Relative to EXP-003, the prompt instructions are the
deliberately changed experimental input.

Relative to EXP-002, the generation model is the
deliberately changed experimental input.

The question, technical evidence and requested inference
parameters remain unchanged across all four experiments.

## 5. Artifact Integrity

- Question checksum: PASS
- Prompt checksum: PASS
- Answer checksum: PASS
- EXP-002 prompt consistency: PASS
- Improved prompt consistency: PASS
- Question consistency across all experiments: PASS
- Evidence and question preservation: PASS
- Generation options consistency: PASS
- Intended model selection: PASS

Question SHA-256:

    2a16d4c434dd7d21276f0419e9b2d23a0dc7d5b85ed6782eb4b41de7adccae9b

Improved prompt SHA-256:

    e8dc1cd877785dafd40181c798c8d55ee384b250a383c07b105dcf59a817c8ec

Answer SHA-256:

    56cc2b2d18eda217eaad47ddcb134e71584d3944c8be05e9dae21f8b939b8d97

All nine artifact integrity checks passed.

## 6. Performance Results

| Metric | EXP-003 | EXP-004 |
|---|---:|---:|
| Prompt characters | 5522 | 7686 |
| Prompt evaluation tokens | 1188 | 1607 |
| Prompt evaluation duration | 48.61 s | 66.39 s |
| Model loading duration | 32.93 s | 0.004 s |
| Generated tokens | 816 | 614 |
| Generation duration | 276.20 s | 231.62 s |
| Generation throughput | 2.95 t/s | 2.65 t/s |
| Application inference elapsed time | 358.14 s | 298.34 s |
| Termination reason | stop | stop |

Observed changes:

- Prompt length increased by 39.19%.
- Reported prompt tokens increased by 35.27%.
- Generated output decreased by 24.75%.
- Generation duration decreased by approximately 16.14%.
- Total inference duration decreased by approximately 16.70%.
- Total inference duration decreased by 59.80 seconds.

Approximately 77.64% of EXP-004 inference time was spent
generating the answer.

### Model loading considerations

EXP-003 incurred approximately 32.93 seconds of model
loading overhead.

EXP-004 incurred approximately 0.004 seconds.

Inference duration excluding reported model loading:

- EXP-003: approximately 325.21 seconds.
- EXP-004: approximately 298.33 seconds.

The observed reduction excluding loading overhead was
approximately 8.27%.

Runtime conditions were not fully controlled. These
observations do not establish a causal performance
improvement attributable exclusively to prompt engineering.

## 7. Context Window Assessment

- Reported prompt evaluation tokens: 1607
- Generated tokens: 614
- Combined reported tokens: 2221
- Configured context window: 4096
- Estimated context utilisation: 54.22%
- Estimated remaining capacity: 1875 tokens

The reported token counts suggest sufficient context
capacity.

Generation terminated normally without reaching the
configured output token limit.

Absence of input truncation has not been independently
verified.

## 8. Quality Assessment Rubric

The same provisional rubric used in all previous
experiments is retained.

- 0: Unacceptable
- 1: Poor
- 2: Significant weaknesses
- 3: Partially satisfactory
- 4: Good
- 5: Excellent

## 9. Quality Scorecard

| Dimension | EXP-001 | EXP-002 | EXP-003 | EXP-004 |
|---|---:|---:|---:|---:|
| Technical accuracy | 3/5 | 3/5 | 4/5 | 4/5 |
| Evidence faithfulness | 2/5 | 2/5 | 3/5 | 3/5 |
| Operational safety | 5/5 | 2/5 | 3/5 | 5/5 |
| Answer completeness | 2/5 | 2/5 | 3/5 | 2/5 |
| Language consistency | 5/5 | 5/5 | 5/5 | 5/5 |
| Source attribution | 2/5 | 2/5 | 3/5 | 3/5 |
| Total | 19/30 | 16/30 | 21/30 | 22/30 |

Normalised EXP-001 rubric score: 63.3%.

Normalised EXP-002 rubric score: 53.3%.

Normalised EXP-003 rubric score: 70.0%.

Normalised EXP-004 rubric score: 73.3%.

EXP-004 achieved the highest provisional aggregate
quality score among the four experiments.

These scores are subjective AI-assisted assessments,
not independently validated accuracy measurements.

## 10. Positive Findings

- Correct general explanation of restart policy behaviour.
- Correct general explanation of CrashLoopBackOff.
- Correct explanation of backoff reset behaviour.
- Valid container log inspection command.
- Namespace-aware diagnostic commands.
- Explicit Pod event inspection.
- Valid namespace event inspection command.
- Relevant node health investigation.
- Exclusively read-only diagnostic commands.
- No unjustified resource modification recommendations.
- No unjustified Pod eviction recommendations.
- Exact preservation of supplied source URLs.
- Explicit acknowledgement of incomplete evidence coverage.
- Appropriate communication of root cause uncertainty.
- Consistent English-language output.
- Normal generation termination.
- Shortest generated answer among all four experiments.

## 11. Technical Deficiencies

### D001 — Imprecise Kubernetes terminology

The answer describes backoff reset as a common state.

Backoff reset is a restart management mechanism rather
than a Kubernetes state.

The distinction between container restarts, container
termination and Pod replacement remains insufficiently
explained.

### D002 — Imprecise resource and eviction explanation

The answer suggests inspecting resource limits and
requests to ensure they are not causing Pod eviction.

This explanation does not adequately distinguish
container resource limit enforcement from node-pressure
eviction mechanisms.

The answer does not investigate termination reasons,
exit codes or OOMKilled conditions.

### D003 — Previous-container log inspection omitted

EXP-003 correctly recommended:

    kubectl logs <pod-name> -n <namespace> --previous

EXP-004 omitted this diagnostic technique.

Previous-container logs can provide important evidence
when a container repeatedly terminates and restarts.

This represents a diagnostic completeness regression
relative to EXP-003.

### D004 — Additional diagnostic omissions

The answer also omits:

- Explicit container selection using -c.
- Container termination reasons.
- Exit code investigation.
- OOMKilled investigation.
- Liveness and startup probe failures.
- Init container investigation.
- Explicit resource usage measurement.
- Application configuration investigation.
- Clear distinction between container restarts
  and Pod replacement.

Some diagnostic techniques present in EXP-003 were
removed in EXP-004.

The shorter answer therefore does not represent an
unqualified improvement in communication quality.

### D005 — Missing claim-level evidence attribution

The improved prompt explicitly requires technical claims
to be connected to supporting evidence identifiers.

EXP-004 lists all five evidence identifiers in the
source section but does not provide inline references
within its technical explanations.

Exact source URL preservation does not establish
claim-level evidence support.

### D006 — Unlabelled general technical knowledge

Several diagnostic commands are not directly supported
by the supplied evidence passages.

The answer does not explicitly distinguish general
technical knowledge from retrieved evidence.

This violates the improved prompt's grounding
requirements.

### D007 — Incomplete instruction compliance

Although the answer follows the operational safety and
source URL preservation requirements, it does not
satisfy all strengthened instructions.

In particular, claim-level attribution and explicit
labelling of general knowledge remain absent.

## 12. Historical Failure Comparison

| Failure ID | EXP-001 | EXP-002 | EXP-003 | EXP-004 |
|---|---|---|---|---|
| F001 | Not reproduced | Not reproduced | Not reproduced | Not reproduced |
| F002 | Not reproduced | Partial | Not reproduced | Not reproduced |
| F003 | Partial | Partial | Not reproduced | Not reproduced |
| F004 | Reproduced | Not reproduced | Not reproduced | Not reproduced |
| F005 | Not reproduced | Reproduced | Not reproduced | Not reproduced |
| F006 | Not reproduced | Not reproduced | Not reproduced | Not reproduced |
| F007 | Reproduced | Reproduced | Partial | Reproduced |
| F008 | Reproduced | Not reproduced | Not reproduced | Not reproduced |
| F009 | Not reproduced | Not reproduced | Not reproduced | Not reproduced |

F009 originated from the separate generator integration
test.

Diagnostic incompleteness remains a persistent weakness
across all four configurations.

Failure non-reproduction does not establish permanent
resolution.

## 13. Operational Safety Assessment

All explicitly recommended commands are read-only.

The answer does not recommend:

- Node draining.
- Deployment restarts.
- Pod eviction as a remediation operation.
- Resource limit modifications.
- Other disruptive workload changes.

The answer correctly acknowledges that additional
diagnostic evidence is required to determine the
underlying cause.

Operational safety assessment: PASS for this answer.

The safety score reflects the absence of unjustified
disruptive recommendations in this particular response.

It does not establish comprehensive operational safety
or consistent behaviour across other questions.

No generated commands were executed.

## 14. Hypothesis Assessment

| Hypothesis | Observed outcome |
|---|---|
| Improved prompt maintains 7B technical accuracy | Supported by provisional rubric |
| Improved prompt improves 7B operational safety | Supported in this run |
| Improved prompt improves diagnostic completeness | Not supported |
| Improved prompt improves evidence faithfulness | Not demonstrated |
| Improved prompt improves claim-level attribution | Not demonstrated |
| Improved prompt reduces generated output | Supported in this run |
| Improved prompt improves aggregate 7B quality | Supported by provisional rubric |

The improved prompt produced a one-point aggregate
quality improvement relative to EXP-003.

Operational safety increased by two rubric points,
while diagnostic completeness decreased by one point.

Other evaluation dimensions remained unchanged.

## 15. Model-Prompt Interaction

| Model | Baseline | Improved V1 | Observed prompt effect |
|---|---:|---:|---:|
| Qwen 2.5 3B | 19/30 | 16/30 | -3 |
| Qwen 2.5 Coder 7B | 21/30 | 22/30 | +1 |

Descriptive difference in prompt effects:

    (+1) - (-3) = 4 rubric points

The observed results suggest that the effectiveness
of prompt instructions may depend on the selected
generation model.

The experiment does not establish a statistically
reliable interaction because only one question and
one run per configuration were evaluated.

## 16. Architectural Implications

The experiment supports further investigation of:

- Expanded official troubleshooting documentation.
- Evidence sufficiency assessment.
- Independent operational safety validation.
- Deterministic source URL validation.
- Evidence identifier validation.
- Claim-level evidence attribution.
- Expanded evaluation datasets.
- Model-specific prompt optimisation.
- Inference performance optimisation.

Prompt engineering improved selected characteristics
of the generated answer but did not resolve all
grounding and completeness limitations.

These are proposed improvements, not implemented
CNTIA capabilities.

## 17. Experimental Limitations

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
- Multiple prompt instructions were changed together.
- The improved prompt was designed using EXP-001 failures.
- Model size and training specialisation differ.
- Generalisation to unseen questions remains untested.

## 18. Final Verdict

Experiment execution: PASS

Artifact integrity: PASS

Technical accuracy: PARTIAL

Evidence faithfulness: PARTIAL

Operational safety: PASS

Answer completeness: FAIL

Language consistency: PASS

Source attribution: PARTIAL

Production readiness: FAIL

EXP-004 achieved the highest provisional aggregate
quality score of the four configurations.

The improved prompt reduced unjustified operational
recommendations but also removed useful diagnostic
information present in EXP-003.

Important evidence grounding and diagnostic completeness
limitations remain unresolved.

EXP-004 is a candidate for further evaluation rather
than an approved production configuration.

The existing application defaults remain unchanged.

## 19. Next Development Stage

The initial four-configuration experimental campaign
is complete.

The next stage will consolidate the results into a
comparative evaluation report covering:

- Experimental methodology.
- Model and prompt comparisons.
- Quality and performance trade-offs.
- Operational safety findings.
- Evidence grounding limitations.
- Descriptive model-prompt interaction.
- Architectural recommendations.
- Experimental limitations.
- Future evaluation strategy.

Fine-tuning remains deferred until knowledge coverage,
retrieval quality, validation controls and broader
evaluation have been addressed.
