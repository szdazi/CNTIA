# CNTIA — Evaluation evidence

I evaluated CNTIA through baseline assessment, controlled model and prompt experiments, retrieval benchmarking and corrective reliability verification. These records describe the historical Kubernetes RAG development stage on 24 November 2026, not a new benchmark of the final multi-technology index.

## Evaluation reports

| Report | Focus |
|---|---|
| [EVAL-001](reports/CNTIA-EVAL-001.md) | Baseline findings and acceptance criteria |
| [EVAL-002](reports/CNTIA-EVAL-002.md) | Four controlled model/prompt experiments |
| [EVAL-003](reports/CNTIA-EVAL-003.md) | Comparative retrieval benchmark |
| [EVAL-004](reports/CNTIA-EVAL-004.md) | Model selection, reliability controls and corrective verification |

## Measured retrieval results

| Metric | IDX-002 | IDX-003 |
|---|---:|---:|
| Indexed chunks | 159 | 346 |
| Precision@5 | 20.00% | 48.75% |
| Recall@5 | 19.48% | 63.72% |
| MRR | 0.5156 | 0.91875 |
| Hit rate@5 | 56.25% | 100% |
| Mean relevant sources | 0.625 | 1.25 |
| Mean retrieval latency | 49.0 ms | 51.5 ms |

The benchmark used 20 development-informed questions, of which 16 were answerable and four were outside the indexed scope. Retrieval metrics are not factual answer accuracy. Labels were AI-assisted and not independently expert-validated.

[Recorded retrieval metrics and ranked identifiers](results/retrieval_comparison.json) · [Benchmark dataset](datasets/retrieval_comparison_dataset.yaml)

## Model and prompt experiments

| Experiment | Model | Prompt | Provisional rubric score |
|---|---|---|---:|
| [EXP-001](experiments/EXP-001/assessment.md) | Qwen2.5 3B | Baseline | 19/30 |
| [EXP-002](experiments/EXP-002/assessment.md) | Qwen2.5 3B | Improved | 16/30 |
| [EXP-003](experiments/EXP-003/assessment.md) | Qwen2.5-Coder 7B | Baseline | 21/30 |
| [EXP-004](experiments/EXP-004/assessment.md) | Qwen2.5-Coder 7B | Improved | 22/30 |

These are manual rubric scores for a single question, not general accuracy percentages. Each experiment includes its recorded execution metrics and separate assessment. The execution-time `pending_review` field is historical.

## Reliability verification

The later five-question-per-model comparison recorded pass/warning/fail counts of 0/2/3 for 3B and 2/2/1 for 7B. Delivered answers were 2 and 4 respectively; mean response times were 143.26 and 275.12 seconds. The 7B model was selected for the RAG application. A targeted read-only diagnostic verification passed structural checks; an unsupported AWS question was blocked before retrieval and generation, as documented in EVAL-004.

[Corrective verification record (selected fields)](results/corrective_evaluation.json)

## Publication scope and provenance

The reports retain historical findings and decisions; the project name and publication context have been updated. Internal paths refer to the private repository. Raw prompts, generated answer files, retrieved documentation passages and internal configuration are not included. The two results JSON files are publication extracts, not byte-identical originals. Original checksums in historical reports and experiment records refer to private artifacts. The [earlier demo dataset](datasets/retrieval_dataset.yaml) is retained separately and is not the 20-question benchmark. No new test runs are claimed. Later agentic workflow and governance evidence is described in the [consulting documentation](../consulting/03_Governance_Accuracy_Accountability.pdf) and [testing report](../consulting/04_Testing_Findings_Improvement.pdf).
