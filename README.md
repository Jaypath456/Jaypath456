<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a1326,50:0f2744,100:0a1326&height=170&section=header&text=Jay%20Niketan%20Pathare&fontSize=38&fontColor=64FFDA&fontAlignY=38&desc=Software%20Engineer%20%C2%B7%20Backend%20Systems%20%2B%20Applied%20AI&descAlignY=60&descAlign=50" width="100%" alt="Jay Niketan Pathare | Software Engineer"/>

[Portfolio](https://jay-portfolio-black-eight.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/jaypathare3/) · [Email](mailto:jayadmit456@gmail.com)

</div>

### About me

I'm a software engineer pursuing my MS in Computer Science at the University at Buffalo. I work on backend systems, developer tools and applied AI, with a particular interest in how they behave when requests repeat, services fail or a model gets something wrong.

Previously, I worked at Thesis Mumbai Tech on healthcare applications, including patient management, live device monitoring and telemedicine. At HeinOnline through UB, I worked on a metadata extraction pipeline combining APIs, web scraping and OCR/LLMs across 28,000+ pages of law journals.

- **Education:** MS Computer Science, University at Buffalo · 3.85/4.0 GPA
- **Graduation:** February 1, 2027
- **Available to start:** March 15, 2027
- **Location:** Buffalo, NY · Open to relocation

I'm looking for full-time software engineering roles in backend development and applied AI/ML.

### Featured projects

#### [LedgerFlow](https://github.com/Jaypath456/ledgerFlow)
**Payments backend with a double-entry ledger**

A local payments system built to explore what happens when services fail or messages arrive more than once. Payments move through Kafka into a PostgreSQL ledger, with checks that prevent retries from posting the same payment twice. Includes 84 passing tests and six SQL checks for ledger correctness.

`Java` `Spring Boot` `Kafka` `PostgreSQL` `Docker`

#### [RIPPLE](https://github.com/Jaypath456/ripple)
**Change-impact analysis for Python code**

Takes a feature request and proposes which source files, tests and regression areas may be affected. It then compares that prediction with the actual Git diff to flag missed tests, unchanged callers and unexpected edits. Python controls tool execution and evidence validation. The offline suite has 856 passing tests.

`Python` `AST` `Git` `Pydantic` `pytest`

#### Incident Triage Agent
**Investigating service failures from logs and metrics**

A read-only agent that queries logs, metrics and runbooks, then drafts a report with citations. Code enforces tool permissions and call limits, checks that cited evidence was retrieved and labels reports when a source is missing. Built and evaluated on simulated incidents, with 466 passing automated tests.

`Python` `LangGraph` `Pydantic` `Docker`

#### [LaunchOps](https://github.com/Jaypath456/LaunchOps)
**Employee onboarding workflows**

A local onboarding platform for HR, IT, managers and employees. Tasks have owners, prerequisites and required evidence. Background workers handle simulated account provisioning, with retry checks that prevent duplicate accounts. Includes 126 passing backend tests and 47 frontend tests.

`Python` `Django REST Framework` `MongoDB` `React` `TypeScript` `Go`

#### [GoingOnce](https://github.com/raunakpandey1/goingonce)
**Multi-agent car marketplace prototype**

Built with a four-person team using simulated marketplace data. I worked across the four agents, mainly negotiation and fleet planning, and built the React and Streamlit interfaces. Model calls handle language and photos; code handles pricing and negotiation rules. Every simulated bid or listing requires human approval.

`Python` `LangGraph` `Claude API` `React` `Streamlit`

#### [Fraud Detection with Graph Neural Networks](https://github.com/Jaypath456/gnn-fraud-detection)
**Learning from connections between transactions**

Trained and compared GraphSAGE, GAT and MLP models on IEEE-CIS transaction data. GraphSAGE reached 0.9259 AUC-ROC against about 0.858 for the MLP baseline. The project also examines which transaction links contribute to the graph model's results.

`PyTorch` `PyTorch Geometric` `GraphSAGE` `scikit-learn`

### More work

- **[LLM Resume Tailoring Pipeline](https://github.com/Jaypath456/llm-resume-pipeline):** Turns job descriptions into resumes and cover letters grounded in verified experience. Checks claims in Python, compiles LaTeX and reads the rendered PDF to verify layout. Includes 2,500+ automated tests.
- **Pintos OS:** Implemented the user-program layer of a teaching operating system in C, covering process startup, parent-child synchronization, 13 system calls and memory-access checks. All 80 tests pass.

### Tech I work with

| Area | Technologies |
| --- | --- |
| Languages | Python, Java, JavaScript, TypeScript, Go, C, SQL |
| Backend & web | Spring Boot, Django, Django REST Framework, React |
| Data & messaging | PostgreSQL, MongoDB, MySQL, Redis, Kafka |
| AI & ML | PyTorch, scikit-learn, LangGraph, Pandas, NumPy |
| Infrastructure & testing | AWS, Docker, Kubernetes, GitHub Actions, pytest, JUnit, Vitest |

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a1326,50:0f2744,100:0a1326&height=80&section=footer" width="100%" alt=""/>
