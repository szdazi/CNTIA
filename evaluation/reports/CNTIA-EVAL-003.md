# CNTIA-EVAL-003 — Comparative Retrieval Evaluation

**Date:** 2026-11-24  
**Project:** Cloud Native Technologies Intelligent Assistant (CNTIA)  
**Status:** Completed exploratory evaluation; accepted for local development

> Historical development report (24 November 2026). Internal artifact paths and historical decisions refer to the original private repository, not the public showcase.

## 1. Objective

Determine whether expanding the curated Kubernetes knowledge base improves retrieval coverage, ranking and evidence diversity without degrading retrieval on existing topics. This evaluation does not measure generated answer accuracy.

## 2. Experimental configuration

| Parameter | Baseline | Expanded |
|---|---|---|
| Index | CNTIA-IDX-002 | CNTIA-IDX-003 |
| Documents | 2 | 9 |
| Chunks | 159 | 346 |
| Embedding model | nomic-embed-text:latest | Same |
| Embedding dimensions | 768 | 768 |
| Chunk size / overlap | 1000 / 150 characters | Same |
| Vector store / distance | ChromaDB / cosine | Same |
| Top K | 5 | 5 |

The inventory comparison reported 159 shared chunk IDs, 187 new IDs and zero removed IDs. Shared identities do not establish identical vectors. The comparison uses existing persisted indexes and the same embedding generator, with a warmup before evaluation. The baseline was evaluated first. Runtime model identity was not independently rechecked by the comparison runner.

## 3. Dataset and methodology

Dataset version 1.0 contains 20 questions: four existing-knowledge, eight expanded-knowledge, four cross-document and four out-of-scope. The 16 answerable questions contribute to macro-average quality metrics. Relevance labels were prepared using indexed content before this comparative ranking run; label ID membership in the expanded index passed validation. Labels are AI-assisted, development-informed and potentially non-exhaustive, not independently expert-validated.

Precision@5 is the fraction of returned top-five chunks matching labels. Recall@5 is the fraction of all labelled relevant chunks recovered, using the same expanded-corpus denominator for both indexes. MRR averages the reciprocal rank of the first labelled hit; hit rate measures the fraction of questions with at least one hit. Relevant source count measures distinct source IDs among labelled hits. Latency includes query embedding and retrieval, not answer generation. Out-of-scope queries are examined separately; their empty label sets do not establish abstention performance.

## 4. Aggregate results

| Metric | Baseline | Expanded |
|---|---:|---:|
| Precision@5 | 0.2000 | 0.4875 |
| Recall@5 | 0.1948 | 0.6372 |
| MRR | 0.5156 | 0.9187 |
| Hit rate@5 | 0.5625 | 1.0000 |
| Mean relevant sources | 0.6250 | 1.2500 |
| Mean latency (ms) | 49.0 | 51.5 |

Precision improved by 28.75 percentage points and recall by 44.24 percentage points (using reported rounded values). Hits increased from 9/16 to 16/16. Relevant source count doubled. The observed latency increase of 2.5 ms is descriptive only.

## 5. Category results

| Category | Index | P@5 | R@5 | MRR | Hit rate | Relevant sources | Latency ms |
|---|---|---:|---:|---:|---:|---:|---:|
| Existing | 002 | .4500 | .5042 | 1.0000 | 1.0000 | 1.000 | 46.7 |
| Existing | 003 | .4500 | .5042 | 1.0000 | 1.0000 | 1.000 | 47.7 |
| Expanded | 002 | .0250 | .0312 | .0312 | .1250 | .125 | 42.9 |
| Expanded | 003 | .4000 | .7723 | .8375 | 1.0000 | 1.000 | 52.0 |
| Cross-document | 002 | .3000 | .2125 | 1.0000 | 1.0000 | 1.250 | 63.5 |
| Cross-document | 003 | .7000 | .5000 | 1.0000 | 1.0000 | 2.000 | 54.5 |

Existing-topic metrics were unchanged on the four tested questions. Seven of eight expanded-topic questions had no labelled evidence in the baseline. Cross-document labelled evidence availability increased from 8/29 to 29/29, and retrieved labelled chunks increased from 6 to 14. These are query-chunk associations, not unique chunk counts.

## 6. Question-level results

| ID | Topic | Available labels 002 / 003 | P@5 002 / 003 | R@5 002 / 003 | RR 002 / 003 |
|---|---|---|---|---|---|
| cmp_001 | Deployment revisions | 3/3 | .2/.2 | .333/.333 | 1/1 |
| cmp_002 | Paused deployments | 6/6 | .4/.4 | .333/.333 | 1/1 |
| cmp_003 | Pod identity | 4/4 | .6/.6 | .750/.750 | 1/1 |
| cmp_004 | Progress deadline | 5/5 | .6/.6 | .600/.600 | 1/1 |
| cmp_005 | Previous logs | 0/1 | 0/.2 | 0/1 | 0/.2 |
| cmp_006 | Log storage | 0/4 | 0/.6 | 0/.750 | 0/1 |
| cmp_007 | CPU scheduling | 0/7 | 0/.6 | 0/.429 | 0/1 |
| cmp_008 | Init container status | 1/4 | .2/.4 | .250/.500 | .25/1 |
| cmp_009 | Eviction thresholds | 0/4 | 0/.4 | 0/.500 | 0/1 |
| cmp_010 | Eviction prioritisation | 0/3 | 0/.6 | 0/1 | 0/1 |
| cmp_011 | Termination fallback | 0/1 | 0/.2 | 0/1 | 0/.5 |
| cmp_012 | TCP probes | 0/1 | 0/.2 | 0/1 | 0/1 |
| cmp_013 | Slow startup | 5/10 | .6/1 | .300/.500 | 1/1 |
| cmp_014 | OOMKilled | 1/10 | .2/.8 | .100/.400 | 1/1 |
| cmp_015 | Service connectivity | 1/5 | .2/.6 | .200/.600 | 1/1 |
| cmp_016 | CrashLoopBackOff | 1/4 | .2/.4 | .250/.500 | 1/1 |

Recall improved on 12 questions and remained unchanged on four. No regression was observed in precision, recall or reciprocal rank on these questions. Fourteen expanded-index questions had a labelled hit at rank one. Previous logs ranked fifth and termination fallback ranked second. Questions with more than five labels cannot achieve full recall at K=5.

## 7. Unsupported questions

| ID / domain | Closest distance 002 | Closest distance 003 |
|---|---:|---:|
| cmp_017 AWS | .5177 | .4700 |
| cmp_018 Azure/Terraform | .4752 | .4752 |
| cmp_019 OpenTelemetry | .4662 | .4417 |
| cmp_020 Docker | .4105 | .4105 |

Both indexes returned five chunks for each unsupported question, with no labelled relevant hits. Expansion reduced the nearest distance for two unsupported questions. Cosine distance is not calibrated confidence. No universal cutoff is justified by these observations. Evidence sufficiency and unsupported-question handling remain necessary before external deployment.

## 8. Limitations and decision

This is a small exploratory, development-informed benchmark, not an independent test set. Labels may omit valid evidence; recall measures recovery of selected labels and combines corpus coverage with ranking effectiveness. Relevant hits do not prove complete evidence or correct generated answers. Latencies are single-run, fixed-order observations without uncertainty estimates. No live-cluster or independent expert validation was performed. The comparison does not isolate every possible index-construction effect.

Accept IDX-003 for local development. Retain the embedding model, chunking, semantic search and Top K=5. Defer hybrid search, reranking and further retrieval optimisation. Monitor previous-log ranking, evidence diversity, OOMKilled coverage and CPU scheduling coverage. Prioritise evidence sufficiency, response safety and answer evaluation before external access. This decision is not production approval.

## 9. Artifact integrity

The following SHA-256 values were reported by the local terminal; this report was prepared from the supplied terminal outputs rather than an independent inspection of the full results JSON.

```text
9de445f7d0a58633e26d7da7fac5921ab5c9cd4dffd1ea59cd168423e4ec49a2  evaluation/retrieval_comparison_dataset.yaml
63724054e05fd9fe106d6fb8d35d675ff7790c10cc99376fdeb90e6ade81a215  scripts/run_retrieval_comparison.py
42a6d0dce54e78d9569259efa6525dc453dfc1e8bcaa4178f9d317270eeb2cd9  evaluation/results/retrieval_comparison.json
```

Results JSON contains retrieved documentation text. Review attribution and redistribution requirements before public release; retain the exact artifact locally. Regression tests and Git commit are pending at the time of this report.
