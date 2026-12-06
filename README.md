# CNTIA — Cloud Native Technologies Intelligent Assistant

Independent proof of concept for governed enterprise knowledge management using RAG, agentic AI and workflow automation.

## Why I built CNTIA

In enterprise IT operations, finding reliable technical information often takes longer than resolving the issue itself. I built CNTIA to explore two related tasks: answering questions from trusted documentation and bringing new documentation into the knowledge base under human control. The project also gave me practical experience alongside my Microsoft Certified: AI Transformation Leader credential (AB-731).

## Architecture

![Solution architecture](architecture/solution-architecture.png)

The local application uses Python, FastAPI, Streamlit, ChromaDB, Nomic Embed Text, Ollama and n8n on a CPU-only Ubuntu workstation with 16 GB RAM.

The RAG application checks technology scope, retrieves and assesses evidence, generates an answer using Qwen2.5-Coder 7B and validates the response before delivery. Source references are managed by the application. Unsupported scope or insufficient evidence can prevent generation.

![Agentic workflow architecture](architecture/agentic-workflow-architecture.png)

| Workflow | Responsibility |
|---|---|
| WF-001 | 3B agent selects discovery tools and candidate IDs; returns review URL |
| WF-002 | Retrieve registered technology status |
| WF-003 | Discover links from registered official sources |
| WF-005 | Validate approval, persist decision, ingest, build and activate index |

A reviewer selects documents in a separate interface. CNTIA prepares metadata before submitting the decision to WF-005. Four conditional gates control decision validity, approved documents, ingestion success and index construction success. The agent cannot activate an index directly.

## Results and governance

| Measure | Observed result |
|---|---|
| Active index | CNTIA-IDX-008; 369 chunks |
| Supported domains | Kubernetes, Terraform, OpenTelemetry |
| Retrieval precision@5 | 20% → 48.75% |
| Retrieval recall@5 | 19.48% → 63.72% |
| OpenTelemetry integration | Two documents; mandatory metadata complete without manual entry; approximately 95 seconds from decision to activation |
| Docker integration | Blocked for missing licence evidence |
| Ansible integration | Blocked at registration boundary |
| Regression baseline | 346 passing tests before final agent integration |

The retrieval benchmark compared IDX-002 and IDX-003 using 20 development-informed questions (16 answerable). It does not measure factual answer accuracy. Response validation checks evidence IDs, generated URLs and selected disruptive commands; it is not independent factual verification.

The implementation was frozen on 29 November 2026. This is a local advisory prototype, not an autonomous infrastructure remediation system or a production deployment.

## Demonstration

- [Cntia main interface](screenshots/cntia-main-interface.png)
- [Rag kubernetes](screenshots/rag-kubernetes.png)
- [Rag kubernetes evidence](screenshots/rag-kubernetes-evidence.png)
- [Rag terraform](screenshots/rag-terraform.png)
- [Rag terraform evidence](screenshots/rag-terraform-evidence.png)
- [Rag scope governance](screenshots/rag-scope-governance.png)
- [Agent chat interface](screenshots/agent-chat-interface.png)
- [Human document review](screenshots/human-document-review.png)
- [Wf001 agent orchestration](screenshots/wf001-agent-orchestration.png)
- [Wf002 technology status](screenshots/wf002-technology-status.png)
- [Wf003 official source discovery](screenshots/wf003-official-source-discovery.png)
- [Wf005 governed integration](screenshots/wf005-governed-integration.png)
- [Index activation success](screenshots/index-activation-success.png)
- [Licensing governance block](screenshots/licensing-governance-block.png)

## Documentation

| Document | Focus |
|---|---|
| [Executive summary](consulting/01_Executive_Consulting_Summary.pdf) | Business opportunity and pilot approach |
| [Architecture](consulting/02_Architecture_Implementation.pdf) | Implementation and workflow contracts |
| [Governance](consulting/03_Governance_Accuracy_Accountability.pdf) | Controls and accountability |
| [Testing](consulting/04_Testing_Findings_Improvement.pdf) | Findings and corrective actions |
| [KPI and ROI](consulting/05_KPI_ROI_Business_Value.pdf) | Measured technical outcomes and illustrative financial scenarios |
| [Agentic AI and n8n](consulting/06_Agentic_AI_n8n_Competencies.pdf) | Practical learning and design decisions |
| [Evaluation records](evaluation/README.md) | Four evaluations, experiments, datasets and results |

Financial scenarios are illustrative; no realised enterprise ROI or labour savings were measured.

[Copyright](COPYRIGHT.md)
