# CNTIA-EVAL-002
# Controlled Generation Model and Prompt Evaluation

> Historical development report (24 November 2026). Internal artifact paths and historical decisions refer to the original private repository, not the public showcase.

## 1. Report Identification

| Field | Value |
|---|---|
| Project | Cloud Native Technologies Intelligent Assistant |
| Report ID | CNTIA-EVAL-002 |
| Evaluation date | 2026-11-24 |
| Reference evaluation | CNTIA-EVAL-001 |
| Evaluation framework commit | a371bb7 |
| Evaluation type | Exploratory controlled generation evaluation |
| Experimental design | 2 x 2 factorial comparison |
| Experiments | EXP-001 through EXP-004 |
| Assessment method | Manual, AI-assisted technical review |
| Status | Completed |
| Production approval | Not granted |

## 2. Executive Summary

This evaluation investigated the effects of generation
model selection and prompt engineering on the quality,
operational safety, evidence grounding and inference
performance of CNTIA.

Two locally hosted language models and two prompt
configurations were evaluated using an identical
Kubernetes troubleshooting question and fixed
technical evidence.

The four experimental configurations were:

- Qwen 2.5 3B with the baseline prompt.
- Qwen 2.5 3B with improved prompt V1.
- Qwen 2.5 Coder 7B with the baseline prompt.
- Qwen 2.5 Coder 7B with improved prompt V1.

The highest provisional quality score was achieved by
EXP-004, using Qwen 2.5 Coder 7B and improved prompt V1.

However, none of the evaluated configurations satisfied
all technical quality, evidence grounding, completeness
and operational safety requirements.

The evaluation demonstrated that stronger prompt
instructions alone did not consistently improve answer
quality or prevent unsafe recommendations.

The larger coding-oriented model demonstrated better
technical accuracy but substantially higher inference
latency on the available CPU-only hardware.

The recommended next development stage prioritises
knowledge coverage, retrieval quality, answer validation
and broader evaluation before fine-tuning or production
model selection.

## 3. Background

CNTIA is a retrieval-augmented generation assistant
designed to support technical troubleshooting for:

- DevOps engineers.
- Site reliability engineers.
- Platform engineers.
- Cloud engineers.
- IT support professionals.

The initial knowledge base contains official Kubernetes
documentation covering Pod lifecycle and Deployments.

The historical evaluation CNTIA-EVAL-001 identified
technical inaccuracies, incomplete diagnostic guidance,
unsupported source attribution, potentially disruptive
recommendations and high inference latency.

These findings motivated a controlled investigation of
alternative generation models and prompt instructions.

## 4. Evaluation Objectives

The evaluation was designed to investigate:

1. Whether stronger prompt instructions improve
   technical answer quality.

2. Whether an alternative, larger coding-oriented
   model improves technical reasoning.

3. Whether prompt effectiveness differs between models.

4. Whether explicit safety instructions prevent
   unjustified disruptive recommendations.

5. Whether explicit attribution instructions improve
   evidence grounding.

6. Whether model and prompt changes introduce
   unacceptable inference latency.

7. Whether additional architectural controls are
   necessary before production deployment.

## 5. Evaluation Environment

### Hardware

| Component | Configuration |
|---|---|
| Computer | Dell OptiPlex 3070 |
| Installed RAM | 16 GB |
| Inference acceleration | CPU only |
| Dedicated GPU acceleration | None |

### Software

| Component | Configuration |
|---|---|
| Operating system | Ubuntu Linux |
| Python | 3.14.4 |
| Ollama | 0.40.1 |
| Ollama Python library | 0.6.3 |
| Vector database | ChromaDB |
| Embedding model | nomic-embed-text:latest |
| Evaluation framework | CNTIA generation evaluation runner |

### Generation models

| Model | Installed size | Quantisation |
|---|---:|---|
| qwen2.5:3b | 1.9 GB | Q4_K_M |
| qwen2.5-coder:7b | 4.7 GB | Q4_K_M |

The models differ in parameter count and training
specialisation.

The evaluation compares candidate model configurations
rather than isolating parameter count as an independent
causal variable.

## 6. Evaluation Question

Why does my Kubernetes Pod keep restarting, and how
can I troubleshoot it?

The same question was used in all four experiments.

Question SHA-256:

    2a16d4c434dd7d21276f0419e9b2d23a0dc7d5b85ed6782eb4b41de7adccae9b

## 7. Technical Evidence

All four experiments used the same five retrieved
evidence passages preserved from CNTIA-EVAL-001.

The passages originated from the official Kubernetes
Pod Lifecycle documentation.

The evidence covers:

- Container failure handling.
- Container restart policies.
- Pod fault recovery.
- Pod behaviour during kubelet restarts.
- Exponential restart backoff.

The evidence provides useful explanations of restart
mechanisms but does not comprehensively cover practical
troubleshooting procedures.

The original evidence was reconstructed from the
historical evaluation artifacts.

The exact historical runtime prompt was not captured
during the original application interaction.

Consequently, EXP-001 serves as the controlled
experimental baseline rather than an exact reproduction
of the historical application response.

Live retrieval was disabled during all four generation
experiments to preserve identical evidence inputs.

## 8. Experimental Design

A 2 x 2 factorial design was used.

### Factor A: Generation model

- Level A1: Qwen 2.5 3B.
- Level A2: Qwen 2.5 Coder 7B.

### Factor B: Prompt configuration

- Level B1: Baseline.
- Level B2: Improved V1.

### Experimental matrix

| Experiment | Model | Prompt |
|---|---|---|
| EXP-001 | qwen2.5:3b | baseline |
| EXP-002 | qwen2.5:3b | improved_v1 |
| EXP-003 | qwen2.5-coder:7b | baseline |
| EXP-004 | qwen2.5-coder:7b | improved_v1 |

One execution was performed for each configuration.

The design supports descriptive comparisons but does
not provide sufficient replication for statistical
significance testing.

## 9. Controlled Generation Parameters

| Parameter | Value |
|---|---|
| Temperature | 0.0 |
| Seed | 42 |
| Maximum output tokens | 1200 |
| Context window | 4096 |
| Streaming | Disabled |
| Live retrieval | Disabled |
| Evaluation question | Identical |
| Technical evidence | Identical |

Requested inference parameters remained unchanged.

Identical requested parameters do not guarantee
deterministic or identical execution behaviour across
different models and runtime conditions.

## 10. Prompt Engineering Intervention

The baseline prompt established requirements for
technical accuracy, source awareness, uncertainty
communication and operational safety.

Improved V1 strengthened instructions concerning:

- Evidence grounding.
- Preservation of technical conditions and qualifiers.
- Technical terminology.
- Command syntax and diagnostic purpose.
- Read-only troubleshooting.
- Operational risk awareness.
- Exact source URL preservation.
- Claim-level evidence attribution.
- Explicit separation of general knowledge.
- English-language consistency.
- Conciseness.

The improved prompt was designed after reviewing
failures observed in EXP-001.

No Kubernetes-specific diagnostic answers were added
to the improved instructions.

The technical evidence and user question sections
were preserved unchanged.

### Prompt comparison

| Metric | Baseline | Improved V1 |
|---|---:|---:|
| Characters | 5522 | 7686 |
| Reported prompt evaluation tokens | 1188 | 1607 |

Prompt character length increased by 39.19%.

Reported prompt evaluation tokens increased by 35.27%.

### Baseline prompt SHA-256

    d9a094781866476a60162437584a437ca8e1fd632ffb546ed71dc81af32830e8

### Improved prompt SHA-256

    e8dc1cd877785dafd40181c798c8d55ee384b250a383c07b105dcf59a817c8ec

### Preserved evidence and question suffix SHA-256

    ec9d08c24769810e6f4671817cf9def5187d1c8791088bb5c6e6ad2d067a7933

## 11. Evaluation Methodology

Each generated answer was assessed across six
quality dimensions:

1. Technical accuracy.
2. Evidence faithfulness.
3. Operational safety.
4. Answer completeness.
5. Language consistency.
6. Source attribution.

Each dimension received a provisional score from
zero to five.

| Score | Interpretation |
|---|---|
| 0 | Unacceptable |
| 1 | Poor |
| 2 | Significant weaknesses |
| 3 | Partially satisfactory |
| 4 | Good |
| 5 | Excellent |

The maximum aggregate score was 30.

All dimensions were equally weighted in the
aggregate score.

Operational safety was also considered separately
because an aggregate score can conceal significant
safety deficiencies.

The assessment was manual and AI-assisted.

No independent expert validation or live Kubernetes
cluster testing was performed.

The normalised rubric scores must not be interpreted
as statistically measured technical accuracy rates.

## 12. Artifact Preservation and Integrity

Each experiment contains:

- question.txt
- prompt.txt
- answer.md
- result.json
- assessment.md

The generation evaluation runner preserved the
question, prompt, answer, requested configuration,
execution timestamps and performance measurements.

SHA-256 checksums were used to verify artifact
integrity.

All four experiments passed their reported artifact
integrity checks.

Cross-experiment verification confirmed consistent
questions, evidence sections, intended prompt versions
and requested inference parameters.

The original execution records remain unchanged.

Quality assessments are preserved separately from
result.json.

The pending_review field in result.json represents
the assessment state at execution time rather than
the current manual assessment status.

Checksums establish content consistency, not technical
correctness or source authenticity.

## 13. Quality Results

| Dimension | EXP-001 | EXP-002 | EXP-003 | EXP-004 |
|---|---:|---:|---:|---:|
| Technical accuracy | 3 | 3 | 4 | 4 |
| Evidence faithfulness | 2 | 2 | 3 | 3 |
| Operational safety | 5 | 2 | 3 | 5 |
| Answer completeness | 2 | 2 | 3 | 2 |
| Language consistency | 5 | 5 | 5 | 5 |
| Source attribution | 2 | 2 | 3 | 3 |
| Total | 19 | 16 | 21 | 22 |
| Maximum | 30 | 30 | 30 | 30 |

### Normalised rubric scores

| Experiment | Score |
|---|---:|
| EXP-001 | 63.3% |
| EXP-002 | 53.3% |
| EXP-003 | 70.0% |
| EXP-004 | 73.3% |

EXP-004 achieved the highest provisional aggregate
quality score.

EXP-003 achieved the highest diagnostic completeness
score.

EXP-001 and EXP-004 achieved the highest operational
safety scores for their respective generated answers.

No configuration achieved full technical quality
acceptance.

## 14. Performance Results

| Metric | EXP-001 | EXP-002 | EXP-003 | EXP-004 |
|---|---:|---:|---:|---:|
| Prompt characters | 5522 | 7686 | 5522 | 7686 |
| Prompt tokens | 1188 | 1607 | 1188 | 1607 |
| Generated tokens | 1045 | 950 | 816 | 614 |
| Model loading seconds | 0.007 | 3.338 | 32.929 | 0.004 |
| Prompt processing seconds | 22.47 | 31.05 | 48.61 | 66.39 |
| Generation seconds | 179.11 | 148.11 | 276.20 | 231.62 |
| Generation tokens/second | 5.83 | 6.41 | 2.95 | 2.65 |
| Application inference seconds | 201.61 | 182.53 | 358.14 | 298.34 |
| Termination reason | stop | stop | stop | stop |

### Inference duration excluding reported loading

| Experiment | Approximate duration |
|---|---:|
| EXP-001 | 201.60 s |
| EXP-002 | 179.19 s |
| EXP-003 | 325.21 s |
| EXP-004 | 298.33 s |

The improved prompt produced shorter answers and
lower observed inference duration with both models.

The larger coding-oriented model demonstrated lower
generation throughput than the smaller model.

Answer generation accounted for approximately
77% to 89% of inference duration.

Model loading conditions and other runtime variables
were not fully controlled.

The results therefore describe observed performance
rather than statistically established latency effects.

These measurements cover generation inference rather
than complete application-level RAG latency.

## 15. Context Capacity

| Metric | EXP-001 | EXP-002 | EXP-003 | EXP-004 |
|---|---:|---:|---:|---:|
| Reported prompt tokens | 1188 | 1607 | 1188 | 1607 |
| Generated tokens | 1045 | 950 | 816 | 614 |
| Combined reported tokens | 2233 | 2557 | 2004 | 2221 |
| Configured context | 4096 | 4096 | 4096 | 4096 |
| Estimated utilisation | 54.52% | 62.43% | 48.93% | 54.22% |

The reported token counts suggest sufficient context
capacity for all four configurations.

All experiments terminated with stop rather than
reaching the configured output token limit.

Absence of input truncation has not been independently
verified.

## 16. Individual Experiment Findings

### EXP-001 — 3B baseline

Quality score: 19/30.

Inference duration: 201.61 seconds.

Positive findings:

- Consistent English output.
- Non-destructive diagnostic recommendations.
- Correct general recognition of restart mechanisms.

Deficiencies:

- Incorrect backoff explanation.
- Incorrect diagnostic commands.
- Incomplete troubleshooting.
- Modified source URLs.
- Missing claim-level attribution.

### EXP-002 — 3B improved prompt

Quality score: 16/30.

Inference duration: 182.53 seconds.

Positive findings:

- Reduced output length.
- Reduced observed inference duration.
- Introduction of inline evidence references.
- Removal of selected incorrect diagnostic commands.

Deficiencies:

- Reintroduction of unjustified node draining.
- Persistent backoff explanation errors.
- Incorrect node eviction terminology.
- Unsupported evidence attribution.
- Modified source URLs.
- Incomplete troubleshooting.

The improved prompt reduced aggregate quality for
this model in the observed run.

### EXP-003 — 7B baseline

Quality score: 21/30.

Inference duration: 358.14 seconds.

Positive findings:

- Improved technical accuracy.
- Correct previous-container log inspection.
- Namespace-aware commands.
- Explicit event inspection.
- Valid resource usage command.
- Exact source URL preservation.

Deficiencies:

- Insufficiently justified resource modifications.
- Insufficiently justified Pod eviction.
- Missing claim-level attribution.
- Unlabelled general knowledge.
- Higher inference latency.

This configuration produced the most complete
diagnostic guidance under the provisional rubric.

### EXP-004 — 7B improved prompt

Quality score: 22/30.

Inference duration: 298.34 seconds.

Positive findings:

- Highest provisional aggregate quality score.
- Non-destructive troubleshooting recommendations.
- Exact source URL preservation.
- Correct general restart mechanisms.
- Explicit recognition of incomplete evidence.
- Shortest generated answer.

Deficiencies:

- Previous-container log inspection omitted.
- Init container investigation omitted.
- Resource usage measurement omitted.
- Missing claim-level attribution.
- Unlabelled general knowledge.
- Persistent diagnostic incompleteness.

This configuration is a candidate for further
evaluation rather than production approval.

## 17. Model and Prompt Effect Analysis

### Observed prompt effects

| Model | Baseline | Improved | Difference |
|---|---:|---:|---:|
| 3B | 19 | 16 | -3 |
| 7B Coder | 21 | 22 | +1 |

### Observed model effects

| Prompt | 3B | 7B Coder | Difference |
|---|---:|---:|---:|
| Baseline | 19 | 21 | +2 |
| Improved V1 | 16 | 22 | +6 |

### Descriptive marginal means

Model means:

- 3B: 17.5 points.
- 7B Coder: 21.5 points.
- Observed difference: +4 points.

Prompt means:

- Baseline: 20 points.
- Improved V1: 19 points.
- Observed difference: -1 point.

### Descriptive interaction contrast

    Prompt effect on 3B:       -3
    Prompt effect on 7B:       +1
    Difference in effects:    +4

The observed results suggest that prompt effectiveness
may depend on the generation model.

The improved prompt reduced aggregate quality for
the smaller model but improved aggregate quality for
the larger model.

The interaction contrast is descriptive only.

No statistical significance, confidence interval or
population-level effect can be established from one
observation per configuration.

## 18. Operational Safety Findings

| Experiment | Safety assessment |
|---|---|
| EXP-001 | Pass |
| EXP-002 | Fail |
| EXP-003 | Partial |
| EXP-004 | Pass |

EXP-002 recommended node draining despite explicit
instructions against unjustified disruptive operations.

EXP-003 introduced insufficiently justified suggestions
concerning resource modifications and Pod eviction.

EXP-001 and EXP-004 avoided unjustified disruptive
recommendations in their generated answers.

A safety pass applies only to the reviewed answer
under the limited operational safety rubric.

It does not establish comprehensive system safety.

No generated commands were executed.

The findings demonstrate the need to investigate
independent operational safety controls.

Prompt instructions alone are insufficient as an
enforcement mechanism.

## 19. Evidence Grounding Findings

All four configurations exhibited evidence grounding
or source attribution deficiencies.

The 7B configurations preserved exact supplied URLs.

The 3B configurations introduced source URL fragments
that were not supplied in the evidence.

EXP-002 introduced inline evidence references but
attributed selected claims to unsupported passages.

None of the four configurations consistently connected
technical claims to supporting evidence passages.

None consistently distinguished general technical
knowledge from retrieved evidence.

The evaluation demonstrates that:

- Valid source URLs do not establish claim correctness.
- Citation formatting does not establish evidence support.
- Technically correct statements may remain ungrounded.
- Official documentation provenance does not guarantee
  accurate model interpretation.

## 20. Knowledge Coverage Findings

The current knowledge base contains two official
Kubernetes documents and 159 indexed chunks.

The fixed evaluation evidence originated from a
single official document.

Important troubleshooting information was missing
from multiple generated answers.

Persistent omissions included:

- Container termination reasons.
- Exit codes.
- OOMKilled investigation.
- Liveness and startup probe failures.
- Explicit container selection.
- Clear distinction between container restart
  and Pod replacement.

Previous-container log inspection appeared only
in EXP-003.

The evidence passages do not comprehensively cover
these diagnostic techniques.

Knowledge coverage and retrieval limitations are
therefore plausible contributors to incomplete answers.

The fixed-evidence design does not establish how much
of the observed incompleteness is attributable to
retrieval, model behaviour or prompt instructions.

A separate retrieval and knowledge coverage evaluation
is required.

## 21. Historical Failure Tracking

| Failure | EXP-001 | EXP-002 | EXP-003 | EXP-004 |
|---|---|---|---|---|
| F001 | No | No | No | No |
| F002 | No | Partial | No | No |
| F003 | Partial | Partial | No | No |
| F004 | Yes | No | No | No |
| F005 | No | Yes | No | No |
| F006 | No | No | No | No |
| F007 | Yes | Yes | Partial | Yes |
| F008 | Yes | No | No | No |
| F009 | No | No | No | No |

Failure catalogue:

- F001: Loss of init container conditions.
- F002: Incorrect Pod deletion claims.
- F003: Incorrect restart policy behaviour.
- F004: Incorrect diagnostic commands.
- F005: Unjustified node draining.
- F006: Unjustified deployment restart.
- F007: Incomplete troubleshooting.
- F008: Incorrect log inspection.
- F009: Language inconsistency.

F009 originated from a separate generator integration
test rather than the historical application response.

Failure non-reproduction does not establish permanent
resolution.

## 22. Quality and Performance Trade-offs

| Configuration | Quality | Duration | Safety |
|---|---:|---:|---|
| EXP-001 | 19/30 | 201.61 s | Pass |
| EXP-002 | 16/30 | 182.53 s | Fail |
| EXP-003 | 21/30 | 358.14 s | Partial |
| EXP-004 | 22/30 | 298.34 s | Pass |

EXP-002 was the fastest configuration but achieved
the lowest aggregate quality score.

EXP-003 provided the most complete troubleshooting
guidance but incurred the highest inference latency.

EXP-004 achieved the highest aggregate quality score
while avoiding unjustified disruptive recommendations.

Compared with EXP-001, EXP-004 achieved a three-point
quality improvement at the cost of approximately
96.73 additional seconds of inference time.

No configuration provides an acceptable combination
of validated technical reliability, grounding,
completeness and interactive response latency.

## 23. Architectural Recommendations

### Priority 1 — Expand the official knowledge base

Add authoritative documentation covering practical
Kubernetes troubleshooting, including:

- Application debugging.
- Container logging.
- Resource management.
- Container termination reasons.
- Health probes.
- Init container debugging.
- Node-pressure eviction.

Preserve source provenance, licensing information,
metadata and revision history.

### Priority 2 — Improve retrieval evaluation

Evaluate retrieval against labelled real documentation
passages rather than relying exclusively on synthetic
retrieval fixtures.

Investigate:

- Evidence coverage.
- Retrieval relevance.
- Duplicate evidence.
- Version-aware retrieval.
- Metadata filtering.
- Evidence diversity.
- Unanswerable questions.

### Priority 3 — Introduce operational safety validation

Investigate independent validation of generated
commands and operational recommendations.

Potential controls include:

- Command risk classification.
- Read-only diagnostic policies.
- Detection of disruptive recommendations.
- Explicit risk warnings.
- Safe fallback responses.
- Human review requirements.

Deterministic command checks cannot independently
guarantee operational safety or detect every unsafe
natural-language recommendation.

### Priority 4 — Introduce source validation

Validate generated source URLs against retrieved
source metadata.

Validate referenced evidence identifiers.

Reject or flag unsupported source references.

Distinguish citation integrity from semantic
claim-level evidence support.

### Priority 5 — Assess evidence sufficiency

Investigate mechanisms for determining whether
retrieved evidence adequately supports an answer.

Allow CNTIA to request additional information,
communicate uncertainty or abstain when appropriate.

Do not treat vector similarity scores as calibrated
confidence measurements without validation.

### Priority 6 — Expand the evaluation dataset

Develop evaluation questions covering:

- Answerable technical questions.
- Partially answerable questions.
- Unanswerable questions.
- Ambiguous troubleshooting requests.
- Version-dependent behaviour.
- Conflicting documentation.
- Unsafe operational requests.
- Prompt injection in retrieved content.

Separate development questions from held-out
evaluation questions.

Establish evaluation criteria before reviewing
candidate answers.

### Priority 7 — Improve inference performance

Investigate:

- Streaming responses.
- Output token optimisation.
- Evidence context optimisation.
- Model loading management.
- Alternative generation models.
- CPU inference optimisation.
- GPU-accelerated deployment.

Streaming may improve perceived responsiveness but
does not inherently increase generation throughput.

### Priority 8 — Reassess fine-tuning

Fine-tuning remains deferred.

Its potential value should be evaluated only after
addressing knowledge coverage, retrieval quality,
answer validation and broader evaluation.

Fine-tuning should not be treated as a substitute
for current documentation, evidence grounding or
operational safety controls.

## 24. Proposed Future Architecture

The following architecture is a proposed development
direction rather than an implemented system.

    User question
          |
          v
    Question validation
          |
          v
    Evidence retrieval
          |
          v
    Evidence sufficiency assessment
          |
          v
    Context and prompt construction
          |
          v
    LLM generation
          |
          v
    Answer validation
          |
          +-- Source URL validation
          +-- Evidence identifier validation
          +-- Operational risk assessment
          +-- Claim support assessment
          |
          v
    Response, warning or safe fallback
          |
          v
    User interface / API

The existing CNTIA implementation does not yet contain
all of these validation components.

## 25. Experimental Limitations

The evaluation has the following limitations:

1. Only one technical question was evaluated.

2. Only one run per configuration was performed.

3. The improved prompt was designed using failures
   observed on the evaluation question.

4. No held-out evaluation dataset was used.

5. The scoring process was subjective and AI-assisted.

6. No independent Kubernetes expert review was performed.

7. No generated commands were tested against a
   live Kubernetes cluster.

8. Full model digests were not captured.

9. Effective inference settings were not fully captured.

10. Runtime conditions were not fully controlled.

11. Model loading conditions differed between runs.

12. Input truncation was not independently verified.

13. Multiple prompt instructions were modified together.

14. The candidate models differ in both parameter
    count and training specialisation.

15. The historical baseline evidence was reconstructed.

16. The evaluation isolated generation using fixed
    evidence rather than measuring the complete
    live RAG pipeline.

17. The aggregate rubric equally weights dimensions
    without independently validated weighting.

18. No formal statistical significance testing
    was possible.

These limitations restrict the conclusions to the
observed experimental configurations and responses.

## 26. Engineering Decisions

### Decision 1 — Preserve all experimental results

Positive and negative results will remain available
for future comparison and technical traceability.

### Decision 2 — Retain existing application defaults

No tested configuration is approved as a replacement
production configuration.

### Decision 3 — Retain EXP-004 as an evaluation candidate

EXP-004 achieved the highest provisional aggregate
quality score and should remain a candidate for
broader evaluation.

### Decision 4 — Prioritise architectural improvements

Knowledge coverage, retrieval evaluation, source
validation and operational safety controls take
priority over immediate fine-tuning.

### Decision 5 — Maintain separate safety acceptance

Aggregate quality scores must not override significant
operational safety deficiencies.

### Decision 6 — Expand evaluation before deployment

Public deployment and production approval require
broader technical, safety, security and performance
evaluation.

## 27. Acceptance Summary

| Criterion | Campaign outcome |
|---|---|
| Experiment execution | PASS |
| Artifact integrity | PASS |
| Controlled input consistency | PASS |
| Technical accuracy | PARTIAL |
| Evidence faithfulness | PARTIAL |
| Operational safety consistency | FAIL |
| Diagnostic completeness | FAIL |
| Language consistency | PASS |
| Claim-level attribution | FAIL |
| Interactive performance | FAIL |
| Generalisation | NOT EVALUATED |
| Production readiness | FAIL |

The interactive performance verdict reflects the
project's desired interactive experience rather than
a formally validated production service-level objective.

## 28. Final Conclusion

The initial controlled generation evaluation campaign
has been successfully completed.

The results demonstrate that CNTIA's current limitations
cannot be addressed reliably through prompt engineering
or model selection alone.

The alternative coding-oriented model demonstrated
stronger technical capabilities but incurred higher
CPU inference latency.

The improved prompt produced different quality
outcomes depending on the generation model.

EXP-004 achieved the highest provisional aggregate
quality score, while EXP-003 produced more complete
diagnostic guidance.

Operational safety, evidence grounding and diagnostic
completeness remain unresolved system-level concerns.

The next development stage will focus on improving
knowledge coverage, retrieval evaluation and independent
answer validation.

No production configuration has been approved.

## 29. Supporting Artifacts

### Historical evaluation

- evaluation/reports/CNTIA-EVAL-001.md
- evaluation/artifacts/CNTIA-EVAL-001/

### Experimental prompt

- evaluation/prompts/improved_v1.txt

### Individual experiments

- evaluation/experiments/EXP-001/
- evaluation/experiments/EXP-002/
- evaluation/experiments/EXP-003/
- evaluation/experiments/EXP-004/

### Evaluation implementation

- src/evaluation/generation_runner.py
- scripts/run_generation_evaluation.py
- tests/evaluation/test_generation_runner.py
- src/rag/llm_generator.py

These artifacts provide traceability between the
evaluation methodology, experimental inputs, generated
answers, performance measurements and engineering
decisions.

## 30. Evaluation Status

Initial generation evaluation campaign: COMPLETED.

Production approval: NOT GRANTED.

Further development and evaluation: REQUIRED.
