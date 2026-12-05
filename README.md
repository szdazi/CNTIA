# CNTIA — Cloud Native Technologies Intelligent Assistant

### Governed Enterprise Knowledge Management using RAG, Agentic AI and Workflow Automation

**Independent AI Transformation Proof of Concept**

[Executive summary](consulting/01_Executive_Consulting_Summary.pdf) · [Architecture](#3-solution-architecture-and-implementation) · [Governance](#4-ai-governance-and-human-accountability) · [Evaluation](#5-evaluation-results-and-continuous-improvement) · [Demonstration](#9-project-demonstration-and-documentation)

### Key achievements

| Area | Demonstrated result |
| --- | --- |
| Knowledge coverage | Kubernetes, Terraform and OpenTelemetry; 369 indexed chunks |
| Retrieval improvement | Precision@5: 20.00% → 48.75%; Recall@5: 19.48% → 63.72% |
| Governed integration | Human review, mandatory metadata validation and four workflow gates |
| Metadata automation | 100% mandatory field completion for two integrated OpenTelemetry documents, without manual metadata entry or additional AI calls |
| Governance enforcement | Docker integration blocked for incomplete licensing evidence |
| Quality assurance | 346 passing tests at the recorded RAG regression baseline |

Retrieval results are from a development-informed Kubernetes benchmark, not a held-out factual accuracy assessment.

---

## 1. Project Overview and Motivation

Throughout my career in enterprise IT, technical support and application operations, I have experienced how challenging it can be to find relevant, reliable and up-to-date knowledge.

I developed CNTIA to explore how artificial intelligence could address two complementary business challenges:

- Improving access to existing organizational knowledge.
- Automating the discovery and integration of new knowledge.

My objective was to design and implement a governed AI solution that combines intelligent knowledge retrieval, agentic AI, workflow automation and human accountability.

I also wanted to complement my Microsoft Certified: AI Transformation Leader certification with hands-on experience, connecting theoretical knowledge with practical implementation.

I selected cloud-native technical documentation as the knowledge domain for this proof of concept because it provides a relevant environment for exploring knowledge management, technical decision support, information reliability and governance.

---

## 2. Business Objectives and Project Scope

I defined the following objectives for CNTIA:

- Improve access to relevant technical knowledge.
- Reduce manual documentation research.
- Automate knowledge discovery and integration.
- Establish transparent and traceable knowledge sources.
- Maintain human accountability throughout AI-assisted processes.
- Evaluate AI model suitability and architectural efficiency.
- Measure performance and identify improvement opportunities.
- Assess potential business value through KPIs and ROI scenarios.

The project combines four complementary capabilities within a governed architecture.

| Capability | Purpose |
| --- | --- |
| Retrieval-Augmented Generation (RAG) | Provide evidence-grounded answers using existing knowledge |
| Agentic AI | Discover and recommend relevant documentation |
| Workflow Automation | Orchestrate controlled knowledge integration |
| AI Governance | Maintain validation, transparency and human accountability |

---

## 3. Solution Architecture and Implementation

I designed CNTIA around the separation of AI-driven recommendations, deterministic execution and human authorization.

Each architectural component has a defined responsibility.

| Component | Responsibility |
| --- | --- |
| RAG Pipeline | Knowledge retrieval and evidence-grounded answer generation |
| AI Agent | Documentation discovery and candidate selection |
| n8n Workflows | Process orchestration and service integration |
| CNTIA Backend | Validation, metadata preparation, ingestion and index management |
| Human Reviewer | Document review and approval, subject to mandatory governance checks |
| Governance Controls | Enforce defined integration and validation requirements |

### Overall Solution Architecture

![CNTIA Solution Architecture](architecture/solution-architecture.png)

### Technology Stack

| Component | Technology |
| --- | --- |
| Frontend | Streamlit |
| Backend | FastAPI |
| Programming Language | Python |
| Agentic AI and Workflow Automation | n8n |
| Local AI Runtime | Ollama |
| Agent Model | Qwen2.5 3B |
| RAG Generation Model | Qwen2.5-Coder 7B |
| Embedding Model | Nomic Embed Text |
| Vector Database | ChromaDB |
| Document Processing | BeautifulSoup |
| Automated Testing | pytest |
| Operating System | Ubuntu Linux |
| Version Control | Git |

I selected the technologies and models based on their functional suitability, integration capabilities, resource efficiency and relevance to the project objectives.

### Knowledge Consumption

I implemented a RAG pipeline that retrieves relevant technical documentation and uses it as context for answer generation.

The process includes:

1. Technology scope assessment.
2. Semantic knowledge retrieval.
3. Evidence assessment.
4. Context and prompt preparation.
5. Answer generation.
6. Response validation.
7. Source references.

This approach provides users with evidence-grounded technical guidance while maintaining visibility of the underlying knowledge sources.

### Agentic Workflow Architecture

![CNTIA Agentic Workflow Architecture](architecture/agentic-workflow-architecture.png)

### Knowledge Integration

I implemented an agent-assisted workflow that supports the discovery and controlled integration of additional technical knowledge.

The process includes:

1. Technology identification.
2. Official documentation discovery.
3. AI-assisted candidate selection.
4. Human document review and approval.
5. Automated metadata preparation.
6. Governance and validation checks.
7. Document ingestion.
8. Knowledge index construction.
9. Controlled index activation.

I designed the integration process around reusable workflows rather than creating separate automation logic for each technology.

This approach demonstrates how AI-assisted knowledge management can combine intelligent recommendations with structured, repeatable business processes.

---

## 4. AI Governance and Human Accountability

Governance was an integral part of my solution design rather than a separate activity introduced after implementation.

I established clear responsibilities between the AI agent, workflow automation, backend validation services and human reviewers.

### Implemented Governance Controls

| Governance Area | Implemented Control |
| --- | --- |
| Technology Scope | Registered technology validation |
| Source Management | Official documentation discovery |
| Human Oversight | Document review and approval |
| Metadata Quality | Automated preparation and mandatory field validation |
| Source Provenance | Source references and document traceability |
| Licensing | Mandatory licensing information and references |
| Document Integrity | Checksums and revision tracking |
| Knowledge Integration | Controlled ingestion and index activation |
| Response Reliability | Evidence reference and selected operational risk checks |
| Accountability | Recorded approval decisions and integration outcomes |

The AI agent recommends documentation, but it does not independently authorize knowledge integration.

I implemented deterministic validation services to enforce integration requirements and prevent documents with incomplete mandatory information from entering the active knowledge base.

### Governance gates

| Gate | Control | False branch |
| --- | --- | --- |
| G1 | Route Validated Decision | Stops before workflow decision persistence |
| G2 | Route Approved Documents | Stops before ingestion |
| G3 | Check Ingestion Success | Stops before index construction |
| G4 | Check Index Construction Success | Stops before index activation |

The review form records a reviewer name; authenticated reviewer identity verification was not demonstrated. Automated response checks assess defined reliability conditions, not independent claim-level factual accuracy.

### Governance in Practice

I evaluated the governance mechanisms using both successful integration scenarios and scenarios where the required conditions were not satisfied.

| Technology | Outcome |
| --- | --- |
| Kubernetes | Initial knowledge domain successfully implemented |
| Terraform | Successfully integrated through the governed workflow |
| OpenTelemetry | Successfully integrated through the governed workflow |
| Docker | Integration prevented due to incomplete licensing evidence |
| Ansible | Integration prevented because the technology was not registered |

These scenarios demonstrate the ability of the solution to support authorized knowledge integration while enforcing defined governance boundaries.

CNTIA operates as an advisory assistant, with technical decisions and operational actions remaining under human responsibility.

---

## 5. Evaluation, Results and Continuous Improvement

I evaluated CNTIA throughout its development to understand the behavior of the AI models, retrieval pipeline, workflow components and governance mechanisms.

My evaluation activities included:

- Baseline performance assessment.
- Comparative model and prompt evaluation.
- Retrieval performance measurement.
- Response reliability assessment.
- Workflow execution analysis.
- Automated testing.
- Positive and negative integration scenarios.
- Architectural and resource efficiency assessment.

### Measured Retrieval Performance

Through iterative improvements to the knowledge base and retrieval implementation, I achieved the following results:

| Metric | Baseline | Improved |
| --- | ---: | ---: |
| Precision@5 | 20.00% | 48.75% |
| Recall@5 | 19.48% | 63.72% |
| Mean Reciprocal Rank | 0.5156 | 0.9187 |
| Retrieval Hit Rate | 56.25% | 100% |

These measurements were obtained using a development-informed Kubernetes retrieval benchmark and reflect performance within that evaluation scope.

The results demonstrate how structured evaluation and iterative improvement can increase the relevance and accessibility of retrieved knowledge.

### Knowledge Integration Results

| Metric | Result |
| --- | --- |
| Integrated knowledge domains | 3 |
| Supported technologies | Kubernetes, Terraform, OpenTelemetry |
| Final active knowledge index | CNTIA-IDX-008 |
| Indexed knowledge chunks | 369 |
| Integration governance | Successfully demonstrated |

### Automated Metadata Preparation

During the OpenTelemetry integration scenario, I automated the preparation of mandatory document metadata using deterministic processing.

| Metric | Result |
| --- | ---: |
| Mandatory metadata field completion | 100% |
| Documents approved and integrated | 2 |
| Manual metadata field entry | 0 |
| Additional AI calls for metadata preparation | 0 |

This demonstrated that combining AI-assisted discovery with deterministic automation can improve process efficiency without introducing unnecessary AI processing.

### Historical integration execution evidence

| Metric | OpenTelemetry (execution 368) | Docker (execution 373) |
| --- | --- | --- |
| Decision validation | Passed | Failed |
| Workflow duration | 95.026 seconds | 0.299 seconds |
| Ingestion and index activation | Executed | Not executed |
| Outcome | CNTIA-IDX-008 activated | Integration blocked at G1 |

The successful OpenTelemetry execution recorded 14 indexed documents, 369 chunks and a cleared pipeline cache. The Docker execution completed successfully as a workflow because the governance block operated as intended.

### Quality Assurance

I incorporated automated testing, functional validation, comparative evaluation and execution analysis throughout development.

The recorded RAG implementation regression baseline achieved 346 passing automated tests.

I also used functional integration scenarios to evaluate workflow orchestration, human approval, metadata preparation, governance enforcement and knowledge index activation.

---

## 6. KPIs, ROI and Business Value Assessment

An important objective of CNTIA was to explore how the value of an AI solution could be assessed beyond its technical implementation.

I identified relevant performance indicators covering knowledge accessibility, process efficiency, governance, resource utilization and business outcomes.

### Key Performance Indicators

| KPI | Business Objective |
| --- | --- |
| Knowledge search time | Improve employee productivity |
| Knowledge integration time | Improve process efficiency |
| Retrieval precision and recall | Improve knowledge relevance |
| Metadata completeness | Improve governance quality |
| Manual processing effort | Reduce repetitive activities |
| Human intervention rate | Assess automation effectiveness |
| Knowledge freshness | Maintain relevant information |
| Workflow reusability | Reduce implementation effort |
| Resource consumption | Optimize operational efficiency |
| Cost per knowledge integration | Assess economic efficiency |

### Business Value Assessment

I explored potential business value across several dimensions:

| Value Dimension | Potential Benefit |
| --- | --- |
| Employee Productivity | Reduced time spent searching for information |
| Process Automation | Reduced manual knowledge integration activities |
| Knowledge Accessibility | Improved access to relevant organizational information |
| Knowledge Management | Structured and traceable knowledge integration |
| Governance | Consistent validation and human accountability |
| Operational Efficiency | Reusable workflows and deterministic automation |
| Resource Optimization | Appropriate model selection and reduced unnecessary inference |

I also developed illustrative ROI scenarios considering employee productivity, time savings, adoption, implementation costs and operational expenses.

### Illustrative first-year ROI scenarios

I modeled a hypothetical organization of 500 employees, 220 working days per year, 15 minutes of potential daily time savings per employee and a loaded hourly cost of €40. The resulting theoretical annual productivity value is €1.1 million before adoption and realization adjustments. The model assumes €100,000 implementation costs and €60,000 annual operating costs.

| Scenario | Adoption | Realization | Annual modeled benefit | First-year ROI |
| --- | ---: | ---: | ---: | ---: |
| Conservative | 25% | 40% | €110,000 | −31.25% |
| Base | 50% | 60% | €330,000 | 106.25% |
| Optimistic | 75% | 80% | €660,000 | 312.50% |

These are illustrative projections, not observed enterprise savings or realized financial returns. See the [KPI, ROI & Business Value assessment](consulting/05_KPI_ROI_Business_Value.pdf).

My approach distinguishes measured technical results from projected business benefits, providing a structured foundation for assessing AI investment decisions.

---

## 7. Agentic AI and Workflow Automation — My Practical Experience

Before implementing the agentic capabilities of CNTIA, I had no previous hands-on experience with n8n.

I used this project to develop practical competencies in agent design, tool integration, workflow orchestration and AI-assisted process automation.

### Practical Competencies Developed

- Designing AI agents around defined functional objectives.
- Defining agent instructions, responsibilities and decision boundaries.
- Selecting appropriate tools and workflow components.
- Implementing native model tool calling.
- Connecting AI agents to backend services through REST APIs.
- Designing reusable and modular workflows.
- Implementing asynchronous human approval processes.
- Combining AI-driven recommendations with deterministic execution.
- Evaluating workflow execution and identifying inefficiencies.
- Optimizing model selection and AI resource utilization.
- Implementing governance and validation mechanisms.

### Architectural Lessons

Through experimentation and implementation, I established several design principles:

**Business requirements before technology selection**

I start by identifying the functional objective and determining which capabilities are required to achieve it.

**AI where it provides value**

I use AI for tasks that benefit from interpretation, reasoning and recommendation.

**Deterministic automation where consistency is required**

I use structured workflows and validation logic for tasks that require predictable execution and repeatable outcomes.

**Human accountability by design**

I define where human authorization and oversight are required within the process.

**Evaluation-driven improvement**

I use measurable results and observed behavior to guide architectural and implementation decisions.

One of my most valuable lessons was understanding that effective AI solutions are not defined by the number of AI components they contain, but by how effectively those components contribute to the intended business outcome.

---

## 8. Enterprise Applicability

Although I selected cloud-native technical documentation as the demonstration domain, the architectural principles behind CNTIA are applicable to broader enterprise knowledge management scenarios.

The combination of knowledge retrieval, agent-assisted discovery, controlled integration and human accountability provides a reusable approach to organizational knowledge management.

| Business Domain | Potential Application |
| --- | --- |
| IT Operations | Technical documentation and operational procedures |
| Human Resources | Internal policies and employee knowledge |
| Customer Service | Product information and support knowledge |
| Compliance | Regulatory and procedural documentation |
| Manufacturing | Technical instructions and operational standards |
| Finance and Procurement | Internal policies and business procedures |
| Project Management | Methodologies, standards and organizational knowledge |

From an AI transformation perspective, CNTIA demonstrates how a defined business challenge can be translated into a functional AI solution through:

- Business requirements analysis.
- Use case assessment.
- Solution architecture.
- Technology and model selection.
- Functional implementation.
- Responsible AI and governance.
- Performance evaluation.
- KPI definition.
- Business value assessment.

The project provides a practical foundation for exploring governed AI adoption across different organizational knowledge domains.

---

## 9. Project Demonstration and Documentation

This repository is dedicated to presenting the functional implementation, architecture, evaluation methodology and business value assessment of CNTIA.

### Functional Demonstration

This showcase presents selected screenshots and historical execution evidence from the local proof of concept. It is not a hosted application or a full source-code distribution.

#### Application workspace

![CNTIA main interface showing supported technologies and active index](screenshots/cntia-main-interface.png)

#### Knowledge consumption and response governance

| Scenario | Observed behavior | Evidence |
| --- | --- | --- |
| Kubernetes troubleshooting | Response delivered with a reliability warning | [Response](screenshots/rag-kubernetes.png) · [Evidence references](screenshots/rag-kubernetes-evidence.png) |
| Terraform plan and apply | Response delivered after automated checks passed | [Response](screenshots/rag-terraform.png) · [Evidence references](screenshots/rag-terraform-evidence.png) |
| Unsupported AWS Lambda question | Scope rejection; no evidence references; validation not performed | [Scope governance](screenshots/rag-scope-governance.png) |

Passing automated checks does not guarantee factual accuracy or operational safety. CNTIA does not execute infrastructure commands.

#### Agent-assisted discovery and human review

| Stage | Evidence |
| --- | --- |
| Agent interaction and review URL generation | [Agent chat interface](screenshots/agent-chat-interface.png) |
| Human document selection and approval form | [Human document review](screenshots/human-document-review.png) |

#### Implemented n8n workflows

| Workflow | Responsibility | Screenshot |
| --- | --- | --- |
| WF001 | Agent orchestration and review URL generation | [Agent orchestration](screenshots/wf001-agent-orchestration.png) |
| WF002 | Deterministic technology status retrieval | [Technology status](screenshots/wf002-technology-status.png) |
| WF003 | Deterministic official source discovery | [Official source discovery](screenshots/wf003-official-source-discovery.png) |
| WF005 | Governed knowledge integration | [Governed integration](screenshots/wf005-governed-integration.png) |

![WF005 governed integration architecture](screenshots/wf005-governed-integration.png)

#### Governance in execution

**Successful integration — OpenTelemetry (execution 368)**

![Historical successful index activation](screenshots/index-activation-success.png)

**Blocked integration — Docker (execution 373)**

![Historical licensing governance block](screenshots/licensing-governance-block.png)

These historical executions demonstrate the successful integration path and the early termination of integration when mandatory licensing requirements are not satisfied. The blocked execution did not reach the workflow decision persistence, ingestion, index construction or activation nodes.

### Consulting Documentation

I documented CNTIA from both technical and AI transformation
consulting perspectives, covering solution architecture, governance,
evaluation, business value and practical implementation competencies.

| Document | Focus |
|---|---|
| [Executive Consulting Summary](consulting/01_Executive_Consulting_Summary.pdf) | Business objectives, demonstrated outcomes and enterprise applicability |
| [Solution Architecture & Implementation](consulting/02_Architecture_Implementation.pdf) | Technical architecture, implementation and design decisions |
| [AI Governance, Accuracy & Accountability](consulting/03_Governance_Accuracy_Accountability.pdf) | Governance controls, accuracy evaluation and human accountability |
| [Testing, Findings & Continuous Improvement](consulting/04_Testing_Findings_Improvement.pdf) | Functional testing, findings and corrective actions |
| [KPI, ROI & Business Value](consulting/05_KPI_ROI_Business_Value.pdf) | Measured technical KPIs and illustrative business value assessment |
| [Agentic AI & n8n Competencies](consulting/06_Agentic_AI_n8n_Competencies.pdf) | Practical competencies and architectural lessons learned |


### Evaluation Evidence

I conducted structured evaluations throughout CNTIA development
to assess retrieval performance, model behavior, answer reliability
and the effectiveness of corrective actions.

The following records document measured results, experimental
findings and evidence-based technical decisions.

| Evaluation | Focus |
|---|---|
| [Evaluation Overview](evaluation/README.md) | Evaluation methodology, measured results and findings |
| [CNTIA-EVAL-001](evaluation/reports/CNTIA-EVAL-001.md) | Baseline RAG assessment |
| [CNTIA-EVAL-002](evaluation/reports/CNTIA-EVAL-002.md) | Controlled model and prompt experimentation |
| [CNTIA-EVAL-003](evaluation/reports/CNTIA-EVAL-003.md) | Quantitative retrieval performance comparison |
| [CNTIA-EVAL-004](evaluation/reports/CNTIA-EVAL-004.md) | Answer reliability and corrective verification |
| [Retrieval Benchmark Results](evaluation/results/retrieval_comparison.json) | Recorded question-level retrieval metrics |
| [Corrective Evaluation Results](evaluation/results/corrective_evaluation.json) | Corrective validation evidence |

## 10. Project Outcome

Through CNTIA, I successfully designed and implemented a governed AI knowledge management proof of concept combining RAG, Agentic AI and Workflow Automation.

The project enabled me to connect my enterprise IT experience with practical AI transformation competencies, covering the journey from business objectives and solution design to functional implementation, governance, evaluation and business value assessment.

CNTIA represents my approach to AI transformation:

**Understand the business problem. Design the appropriate solution. Implement responsibly. Evaluate continuously. Measure the value. Maintain human accountability.**

---

## Copyright and Publication Rights

Copyright © 2026 Saad Zdazi. All rights reserved.

See [Copyright and Publication Rights](COPYRIGHT.md)
for further information.
