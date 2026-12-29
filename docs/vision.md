XC Archives
An AI-powered historical sports research platform
Project status: Initial design and development
Initial focus: High school cross-country
Primary technical focus: AI engineering, distributed systems and research automation
1. Executive summary
XC Archives is an AI-assisted research platform designed to reconstruct, verify and preserve the competitive history of high school athletic programs from decades of fragmented historical records.

Historical athletic results are scattered across newspaper archives, scanned documents, school websites, athletic association records, spreadsheets and modern results databases. Many records remain inaccessible to coaches, athletes and alumni without significant manual research.

XC Archives will use large language models, document processing, information retrieval and traditional software engineering techniques to transform these disparate sources into a structured, searchable and continuously updated historical database.

A central design objective is trustworthiness. Every historical conclusion should be traceable to supporting evidence, conflicting information should be explicitly represented, and uncertain conclusions should be subject to human review.

The initial implementation will focus on Cleveland STEM High School in Seattle, Washington, leveraging an existing historical research project as both a practical use case and an evaluation dataset.
2. Background and motivation
As a high school cross-country coach, I began researching the competitive history of our athletic program to answer seemingly straightforward questions.
- Who are the fastest runners in school history?
- Which teams have qualified for the state championships?
- When was the last time the school won a league championship?
- How do current athletes compare with previous generations?
- Which historical school records remain unverified?
Answering these questions required extensive research across modern results databases, historical newspapers, school district archives and other primary sources.

That work evolved into two ongoing historical research projects covering cross-country and wrestling. Both projects have required the development of research methodologies, structured databases, source verification standards and research progress tracking.

The experience exposed a broader engineering opportunity. Much of the research process involves repetitive information retrieval, document interpretation, data reconciliation and evidence evaluation that could potentially be automated using modern AI systems.

XC Archives will explore how reliably and efficiently that automation can be accomplished.
3. Project objectives
The project has two complementary objectives.
Product objectives
- Preserve historical athletic achievements that might otherwise be lost.
- Reduce the manual effort required to reconstruct athletic program histories.
- Provide coaches, athletes, historians and alumni with accessible historical records.
- Establish transparent, reproducible research and verification processes.
- Create an extensible platform capable of supporting additional schools and sports.
Technical and professional development objectives
Develop practical experience building production-quality AI applications, with particular emphasis on:
- Asynchronous Python development.
- LLM integration and orchestration.
- Multimodal document processing.
- Retrieval-augmented generation (RAG).
- AI evaluation and benchmarking.
- Stateful AI workflows.
- Distributed processing and fault tolerance.
- Human-in-the-loop verification.
- Kubernetes deployment and observability.
- TypeScript and Node.js development.
The project is intended to extend my existing professional experience in Java backend development, distributed systems, enterprise integration, AWS, messaging infrastructure and search technologies into AI engineering.
4. Core product capabilities
Historical document ingestion
Ingest historical records from heterogeneous, appropriately authorized sources, including:
- HTML results pages.
- Historical PDFs.
- Scanned newspaper articles.
- Digitized result sheets.
- Spreadsheets and CSV files.
- School and athletic association archives.
- Coach-contributed historical records.
The ingestion process will preserve source metadata, document versions and processing history.
AI-powered structured extraction
Use OCR, vision models, language models and deterministic parsers to extract structured information from historical documents.

Extracted information may include athletes, schools, competition dates, race distances, finishing times, individual placements, team scores and championship classifications.

Multiple extraction strategies will be evaluated against independently verified historical results.
Historical identity resolution
Determine whether records appearing across different sources and seasons refer to the same athlete, school or competition.

The system must account for:
- Spelling variations and abbreviations.
- OCR errors.
- School name changes.
- Grade and graduation-year progression.
- Duplicate publications.
- Conflicting historical information.
- Multiple athletes with similar names.
Ambiguous matches will be presented for human review.
Evidence verification and conflict resolution
Maintain a distinction between source material, extracted claims, inferred relationships and verified historical facts.

The system will preserve conflicting evidence and allow researchers to inspect, accept, reject or revise proposed conclusions.

Every verified result should retain a reference to its supporting evidence and verification history.
Living historical record books
Automatically maintain historical records as new information becomes available.

These will include:
- All-time individual rankings.
- Course-specific records.
- Athlete performance histories.
- Season and team rankings.
- Championship appearances and results.
- Coaching history.
- Research completeness reports.
Corrections to historical data will trigger incremental updates to affected records and summaries.
Natural-language research assistant
Eventually, users will be able to ask historical questions in natural language and receive evidence-backed answers.

The application will combine language model interpretation, structured database queries, information retrieval and deterministic statistical calculations.

Answers should communicate relevant uncertainty, missing information and limitations in historical comparisons.
5. Proposed system architecture
[Diagram export omitted. See architecture.md for the proposed prototype.]




The architecture will separate probabilistic AI operations from authoritative application state. AI components will propose structured changes, while deterministic application logic will enforce validation rules, data integrity constraints and transactional consistency.
6. Proposed technology stack
The technology stack is intentionally selected to develop practical experience with modern AI engineering and cloud-native application development.
Component	Proposed technology
Backend services	Python, FastAPI
Asynchronous processing	asyncio, AnyIO
Data validation and typing	Pydantic, Pyright
Frontend	Next.js, React, TypeScript
Backend for frontend	Node.js, TypeScript
Relational database	PostgreSQL
Vector search	pgvector
Messaging	RabbitMQ
Document storage	Amazon S3
Document processing	PyMuPDF, OCR, vision models
AI integration	Multiple LLM provider APIs
Containerization	Docker
Infrastructure	Kubernetes
Observability	OpenTelemetry, Prometheus, Grafana
Automated testing	pytest, Hypothesis
Continuous integration	GitHub Actions
Technology selections remain open to revision based on implementation experience, performance measurements and operational complexity.
7. Key engineering principles
AI proposes, application logic validates
Language models will operate within explicitly defined boundaries. Authoritative historical records will be protected by deterministic validation, database constraints and appropriate verification requirements.
Evidence-backed conclusions
Historical claims must retain their relationship to original source material. Researchers should be able to understand how a conclusion was reached and revisit it when new evidence becomes available.
Explicit uncertainty
The system should recognize insufficient evidence, conflicting sources and ambiguous identities. Abstaining from a conclusion is an acceptable and measurable outcome.
Fault-tolerant processing
Document processing and AI inference will be designed around the expectation that external dependencies will occasionally fail.

The implementation will explore:
- Bounded concurrency.
- Rate limiting.
- Timeouts and cancellation.
- Retry policies.
- Idempotent processing.
- Persistent workflow state.
- Model fallback strategies.
- Recovery from interrupted processing.
Measurable AI performance
AI-related architectural decisions will be informed by reproducible experiments measuring accuracy, reliability, latency and cost.
Responsible data management
The platform will respect source licensing, access restrictions, redistribution rights and athlete privacy. Particular care will be taken when handling historical information involving minors.
8. AI evaluation and experimentation
A major component of the project will be the development of an automated evaluation framework.

Existing manually researched historical records will provide the foundation for a curated reference dataset containing both straightforward and challenging extraction and reconciliation problems.

The evaluation framework will support comparisons across models, prompts, retrieval strategies and document processing techniques.
Evaluation metric	Purpose
Field-level accuracy	Measure correctness of extracted values
Record precision and recall	Measure extraction completeness and false positives
Identity resolution accuracy	Measure correct athlete associations
False merge rate	Detect incorrectly combined athlete histories
Citation accuracy	Verify that evidence supports extracted claims
Conflict detection recall	Measure identification of contradictory evidence
Confidence calibration	Evaluate reliability of uncertainty estimates
Human review rate	Measure remaining manual workload
Inference cost	Measure processing cost per document or record
Processing latency	Measure throughput and responsiveness
Failure recovery	Verify reliable completion of interrupted workflows
A held-out evaluation dataset will be maintained separately from development examples to assess generalization and identify regressions.
9. Initial development roadmap
The initial release will be deliberately constrained to a single school and sport, with a representative collection of historical source documents.
Phase	Estimated duration	Primary deliverable
1. Foundation	1 week	Reference dataset, database schema, Python services and CI
2. AI extraction	1 week	Document extraction pipeline and baseline evaluation
3. Orchestration	1 week	Fault-tolerant asynchronous processing
4. Verification	1 week	Identity resolution, evidence tracking and human review
5. Living record book	1 week	Searchable historical records and incremental updates
6. Production engineering	1 week	Deployment, monitoring, benchmarks and documentation
Estimated initial development effort: 60–90 hours over six weeks of part-time development.

This is a target for a demonstrable prototype. A production platform supporting multiple institutions and sports would require additional development.
10. Definition of success
The initial project will be considered successful when it can demonstrate the following end-to-end workflow.
1. A researcher uploads a historical results document.
2. The system asynchronously processes and extracts structured records.
3. Extracted claims are validated against existing historical information.
4. Previously known athletes and competitions are identified.
5. Conflicting or ambiguous information is presented for human review.
6. Approved records are committed to the historical database.
7. Affected rankings, athlete histories and record books update automatically.
8. Every published result can be traced to its supporting evidence.
9. Interrupted processing can resume without losing or duplicating records.
10. Processing accuracy, latency, reliability and cost are measurable through an automated evaluation framework.
The project should also produce a documented software architecture, reproducible benchmarks, automated tests, deployment configuration and a technical case study discussing engineering decisions and trade-offs.
11. Long-term vision
XC Archives could eventually expand into a general-purpose historical athletics research platform supporting multiple schools, leagues, states and sports.

Potential future capabilities include:
- Automated identification of missing historical results.
- Research planning and autonomous source discovery.
- Collaborative historical research.
- Cross-school and cross-era comparisons.
- Automatically maintained school athletic record books.
- Integration with additional historical archives.
- Support for wrestling, track and field, swimming and other competitive sports.
The broader engineering opportunity extends beyond athletics. Many research domains face similar challenges involving fragmented evidence, inconsistent records, ambiguous entities and evolving conclusions.

The central question behind XC Archives is how to build AI systems that can independently perform substantial portions of complex research while remaining accurate, transparent, auditable and responsive to human correction.
