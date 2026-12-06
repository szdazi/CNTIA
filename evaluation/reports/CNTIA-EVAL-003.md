# CNTIA-EVAL-003 — Retrieval Evaluation

**Date:** 24 November 2026

## Objective

Check whether expanding the Kubernetes knowledge base improves retrieval without reducing relevance on existing topics.

## Test configuration

| Parameter | Baseline | Expanded |
|---|---|---|
| Index | CNTIA-IDX-002 | CNTIA-IDX-003 |
| Documents | 2 | 9 |
| Chunks | 159 | 346 |

Both indexes used Nomic Embed Text, ChromaDB, cosine distance and Top K=5. Chunk size and overlap remained unchanged (1,000 / 150 characters).

I used 20 questions: 16 answerable questions and four outside the supported scope. Only the 16 answerable questions contributed to the retrieval quality scores.

## Results

| Metric | Baseline | Expanded |
|---|---:|---:|
| Precision@5 | 20.00% | 48.75% |
| Recall@5 | 19.48% | 63.72% |
| MRR | 0.5156 | 0.9187 |
| Hit rate@5 | 56.25% | 100% |
| Mean relevant sources | 0.625 | 1.250 |
| Mean retrieval latency | 49.0 ms | 51.5 ms |

Relevant evidence was retrieved for 16 of 16 answerable questions, compared with nine in the baseline. Recall improved on 12 questions and remained unchanged on four. Existing-topic scores did not decline.

Both indexes returned chunks for unsupported questions, despite having no labelled relevant evidence.

The dataset was development-informed, with AI-assisted relevance labels. This test measures retrieval against those labels, not generated answer accuracy or generalisation to unseen questions. Latency was measured in a single comparison run.

## Engineering decision

I accepted IDX-003 for local development and retained the existing embedding model, chunking and retrieval configuration. I deferred hybrid search and reranking and prioritised evidence sufficiency, response validation and answer evaluation.

## Evaluation records

- [Test dataset](../datasets/retrieval_comparison_dataset.yaml)
- [Detailed results](../results/retrieval_comparison.json)
