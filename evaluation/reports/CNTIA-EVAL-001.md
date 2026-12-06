# CNTIA-EVAL-001 — Initial RAG Evaluation

**Date:** 24 November 2026
**Application version:** v0.1.0-alpha
**Git commit:** fba013f

## Objective

Evaluate the initial RAG implementation, focusing on retrieval relevance, technical accuracy, evidence grounding, operational safety and response time.

## Test configuration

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

## Test question

Why does my Kubernetes Pod keep restarting,
and how can I troubleshoot it?

## Performance

| Metric | Result |
|---|---|
| Generated tokens | 1027 |
| Generation speed | 4.74 tokens/second |
| Generation duration | 216.58 seconds |
| Ollama request duration | Approximately 217 seconds |
| HTTP response | 200 |
| Context truncation | None reported |
| Complete application latency | Not recorded |

## Retrieval results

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

## Findings

| ID | Finding | Severity |
|---|---|---|
| F001 | Incorrect interpretation of init container restart behaviour | High |
| F002 | Unsupported claim regarding automatic Pod deletion | High |
| F003 | Incorrect interpretation of restart policies | High |
| F004 | Incorrect resource inspection command | Medium |
| F005 | Unjustified recommendation to drain a node | High |
| F006 | Inappropriate recommendation to restart a deployment | Medium |
| F007 | Incomplete diagnostic guidance | Medium |
| F008 | Incorrect explanation of kubectl describe | Medium |

The response did not adequately cover previous container logs, OOMKilled termination reasons, exit codes or probe failures.

## Assessment

The end-to-end RAG pipeline was functional, and retrieval returned relevant documentation. However, the generated answer contained technical inaccuracies and inappropriate operational recommendations.

Potential contributing factors included model capability, prompt constraints, knowledge coverage and missing response validation. This evaluation did not establish the generation model as the sole cause.

## Decision

I decided to compare the existing 3B model with Qwen2.5-Coder 7B using two prompt configurations. The question and retrieved evidence would remain unchanged to isolate the observed effects of model and prompt selection.

See [CNTIA-EVAL-002](CNTIA-EVAL-002.md).

## Evaluation notes

This was a single-question baseline assessment, not a general accuracy benchmark. The original runtime evidence and prompt were reconstructed after the test. Exact reproduction of the original inference request cannot be guaranteed.
