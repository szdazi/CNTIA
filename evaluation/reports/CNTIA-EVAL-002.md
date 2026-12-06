# CNTIA-EVAL-002 — Model and Prompt Evaluation

**Date:** 24 November 2026

## Objective

Following the findings from CNTIA-EVAL-001, I evaluated whether changing the generation model or improving the prompt would improve technical accuracy, evidence grounding and operational safety.

## Experimental configuration

All four experiments used the same hardware (Dell OptiPlex 3070, 16 GB RAM, CPU-only Ollama), question and reconstructed technical evidence.

### Generation parameters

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

## Experiment matrix

| Experiment | Model | Prompt |
|---|---|---|
| EXP-001 | Qwen2.5 3B | Baseline |
| EXP-002 | Qwen2.5 3B | Improved V1 |
| EXP-003 | Qwen2.5-Coder 7B | Baseline |
| EXP-004 | Qwen2.5-Coder 7B | Improved V1 |

The revised prompt introduced stronger instructions for evidence grounding, technical accuracy and operational safety.

## Quality assessment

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

Each criterion was scored from 0 to 5 using manual, AI-assisted qualitative assessment. These are rubric scores, not measured factual accuracy percentages.

## Performance results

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

## Observations

- EXP-001: Safety passed; diagnostic accuracy and grounding remained insufficient.
- EXP-002: Shorter inference duration but lower quality score and failed safety assessment.
- EXP-003: Better technical accuracy, grounding and diagnostic completeness; safety partially satisfactory.
- EXP-004: Highest overall score and passed safety assessment; completeness and attribution still required improvement.

The improved prompt did not produce consistent improvements across both models. The 7B model achieved higher technical accuracy and evidence faithfulness scores but required more inference time.

## Engineering decisions

I retained EXP-004 as the candidate for further evaluation without immediately changing application defaults. I prioritised official documentation coverage, retrieval relevance, independent response validation, source attribution, operational safety and a broader evaluation dataset over fine-tuning.

## Evaluation notes

Each configuration was executed once using the same question and evidence. The revised prompt was developed using that question. No independent expert or live-cluster validation was performed. The results support engineering decisions within this experiment but do not establish general model performance.

## Experiment records

- [EXP-001](../experiments/EXP-001/result.json)
- [EXP-002](../experiments/EXP-002/result.json)
- [EXP-003](../experiments/EXP-003/result.json)
- [EXP-004](../experiments/EXP-004/result.json)
