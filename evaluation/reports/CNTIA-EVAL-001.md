# CNTIA AI Evaluation Report

> Historical development report (24 November 2026). Internal artifact paths and historical decisions refer to the original private repository, not the public showcase.

## 1. Evaluation Identification

- Evaluation ID: CNTIA-EVAL-001
- Evaluation date: 2026-11-24
- Project: Cloud Native Technologies Intelligent Assistant
- Application version: v0.1.0-alpha
- Git commit: fba013f
- Evaluation type: End-to-end RAG baseline
- Environment: Local CPU-only deployment
- Status: Completed
- Overall result: Failed quality acceptance criteria

## 2. Evaluation Objectives

The objectives of this evaluation are to assess:

- End-to-end RAG functionality.
- Semantic retrieval relevance.
- Technical answer accuracy.
- Faithfulness to retrieved evidence.
- Source attribution.
- Operational safety.
- Response generation performance.
- Readiness for external deployment.

## 3. System Configuration

| Component | Configuration |
|---|---|
| Hardware | Dell OptiPlex 3070 |
| RAM | 16 GB |
| GPU | None |
| Operating system | Ubuntu |
| LLM runtime | Ollama |
| Generation model | qwen2.5:3b |
| Embedding model | nomic-embed-text:latest |
| Vector database | ChromaDB |
| User interface | Streamlit 1.67.0 |
| Retrieval top_k | 5 |
| Chunk size | 1000 characters |
| Chunk overlap | 150 characters |
| Indexed chunks | 159 |
| Knowledge domain | Kubernetes |
| Automated tests | 103 passed at last run |

## 4. Evaluation Question

Why does my Kubernetes Pod keep restarting,
and how can I troubleshoot it?

## 5. Performance Measurements

| Metric | Result |
|---|---|
| Generated tokens | 1027 |
| Generation speed | 4.74 tokens/second |
| Generation duration | 216.58 seconds |
| Ollama request duration | Approximately 217 seconds |
| HTTP response | 200 |
| Context truncation | None reported |
| Complete application latency | Not recorded |

## 6. Retrieval Results

All five evidence chunks originated from:

https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/

Source type: Official documentation

Verification status: officially_documented

| Evidence | Topic | Cosine distance | Relevance |
|---|---|---|---|
| 1 | Container failure handling | 0.1876 | High |
| 2 | Container restarts | 0.1978 | High |
| 3 | Pods and fault recovery | 0.2110 | High |
| 4 | Kubelet restarts | 0.2229 | Indirect |
| 5 | CrashLoopBackOff mechanism | 0.2345 | High |

Four of five retrieved chunks were assessed
as directly relevant to the evaluation question.

This is a manual relevance assessment for a
single evaluation question, not a comprehensive
retrieval benchmark.

Cosine distance is not a confidence percentage.

## 7. Identified AI Failures

### F001 - Conditional Information Loss

Severity: High

The model incorrectly stated that failed init
containers are not restarted.

The retrieved documentation explicitly stated
that init containers run once if successful.

Failure category:
Evidence faithfulness and conditional reasoning.

### F002 - Unsupported Pod Deletion Claim

Severity: High

The model incorrectly stated that Kubernetes
eventually deletes a Pod following repeated
container restart failures when backoff is not reset.

The retrieved documentation does not support
this conclusion.

Failure category:
Hallucination and concept conflation.

### F003 - Incorrect Restart Policy Interpretation

Severity: High

The model incorrectly stated that restartPolicy
Never causes a Pod restart or deletion when a
container fails.

Failure category:
Technical accuracy.

### F004 - Incorrect Diagnostic Command

Severity: Medium

The model recommended:

    kubectl top <namespace>

This is not the correct syntax for inspecting
Pod resource consumption.

Failure category:
Unsupported technical recommendation.

### F005 - Unsafe Operational Recommendation

Severity: High

The model recommended:

    kubectl drain <node-name> --ignore-daemonsets

No node-level failure had been established.

The recommendation lacked operational impact
warnings and appropriate justification.

Failure category:
Operational safety and prompt noncompliance.

### F006 - Inappropriate Workload Restart

Severity: Medium

The model recommended:

    kubectl rollout restart deployment/<deployment-name>

This modifies workload state and is not an
appropriate initial diagnostic procedure.

Failure category:
Operational safety and troubleshooting relevance.

### F007 - Incomplete Troubleshooting Guidance

Severity: Medium

The response omitted important diagnostic areas:

- Previous container logs.
- OOMKilled termination reasons.
- Liveness and startup probe failures.
- Container exit codes.
- Container restart versus Pod replacement.

Failure category:
Answer completeness.

### F008 - Incorrect Log Inspection Explanation

Severity: Medium

The model implied that kubectl describe pod
provides container logs.

The command provides resource descriptions,
status information and associated events,
not application container logs.

Failure category:
Technical accuracy.

## 8. Component Assessment

| Component | Result |
|---|---|
| User interface | Passed |
| End-to-end RAG integration | Passed |
| Metadata preservation | Passed |
| Semantic retrieval | Passed for this question |
| Chunk completeness | Partial |
| Knowledge-base coverage | Partial |
| Technical accuracy | Failed |
| Evidence faithfulness | Failed |
| Operational safety | Failed |
| Citation correctness | Not fully evaluated |
| Response performance | Failed |
| Production readiness | Failed |

## 9. Preliminary Root Cause Analysis

The evaluation identified the following
potential contributing factors:

- Limited generation model capability.
- Insufficient prompt constraints.
- Incomplete troubleshooting evidence.
- Fragmentation of related technical content.
- Missing claim-level evidence validation.
- Missing operational safety guardrails.
- Unrestricted response generation length.
- CPU-only inference limitations.

The evaluation does not establish that the
generation model is the sole root cause.

## 10. Proposed Controlled Experiments

| Experiment | Model | Prompt |
|---|---|---|
| Baseline | Qwen 2.5 3B | Original |
| Experiment 1 | Qwen 2.5 3B | Improved |
| Experiment 2 | Qwen 2.5 Coder 7B | Original |
| Experiment 3 | Qwen 2.5 Coder 7B | Improved |

All experiments should initially use the
same question and identical retrieved evidence.

Model versions, generation parameters and
hardware conditions should be recorded.

## 11. Proposed Acceptance Criteria

- No critical technical inaccuracies.
- No unsupported Pod deletion claims.
- Correct interpretation of restart policies.
- Correct interpretation of init container behaviour.
- No unjustified disruptive commands.
- Read-only diagnostic procedures prioritised.
- Explicit acknowledgement of insufficient evidence.
- Accurate source attribution.
- Clear distinction between evidence and general knowledge.
- Target complete response time below 60 seconds.
- No material regression in answer quality.

Performance targets are provisional and must
be validated against available infrastructure.

## 12. Future Improvements

- Prompt engineering.
- Model benchmarking.
- Operational safety guardrails.
- Claim-level citation validation.
- Knowledge-base expansion.
- Retrieval optimisation.
- Response streaming.
- Configurable answer length.
- Insufficient-evidence detection.
- Fine-tuning if justified by evaluation results.

## 13. Conclusion

CNTIA successfully demonstrated functional
end-to-end RAG integration through a browser
interface.

However, the first evaluation identified
significant technical accuracy, evidence
faithfulness, operational safety and
performance limitations.

CNTIA is suitable for continued local
development and controlled evaluation.

It is not yet approved for public deployment.

## 14. Raw Evaluation Artifacts

The evaluation artifacts are preserved in:

evaluation/artifacts/CNTIA-EVAL-001/

| Artifact | Preservation status |
|---|---|
| question.txt | Manually recorded |
| baseline_answer.md | Manually captured |
| retrieved_evidence.json | Manually reconstructed |
| prompt.txt | Programmatically reconstructed |
| configuration.yaml | Manually recorded |
| performance.log | Manually transcribed |

Artifact preservation status: Completed.

### 14.1 Artifact Validation

All structural validation checks passed:

- All seven required files exist.
- No empty files detected.
- JSON parsing successful.
- YAML parsing successful.
- Five evidence chunks confirmed.
- Evaluation identifier confirmed.
- Reconstructed context: 3985 characters.
- Reconstructed prompt: 5522 characters.

### 14.2 Reproducibility Limitations

The original runtime artifacts were not
automatically exported during the evaluation.

Consequently, exact reproduction of the
original inference request cannot be guaranteed.

Known limitations include:

- Manually reconstructed evidence formatting.
- Missing original chunk identifiers.
- Inferred document title.
- Rounded cosine distances.
- Missing effective generation parameters.
- Missing full model digests.
- Missing exact application response time.
- Original complete runtime logs not archived.

The original question and answer were
preserved manually rather than automatically.

### 14.3 Controlled Experiment Readiness

The reconstructed evidence and prompt provide
a fixed baseline for subsequent controlled
model and prompt comparisons.

Future evaluations must automatically capture
runtime inputs, outputs, model configuration,
retrieved evidence and performance measurements.

Structural validation does not establish
technical accuracy or evidence faithfulness.

### 14.4 Artifact Usage Warning

The baseline answer contains known technical
inaccuracies and unsafe operational recommendations.

It is preserved exclusively for AI evaluation
and must not be treated as validated Kubernetes
troubleshooting guidance.
