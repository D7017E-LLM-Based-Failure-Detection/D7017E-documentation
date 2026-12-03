# Rasmus Kebert

> GitHub: [@Kebertr](https://github.com/Kebertr) · Current group: see [people/README.md](README.md)

## Activity log

Newest first. Format and rules: [people/README.md](README.md).

<!-- Add new entries directly below this line -->
- 2026-12-02 — ALL — Met with the full project group to align on project status and remaining work.
- 2026-12-02 — G2 — Met with Tatiana, followed by an internal G2 meeting to discuss the outcomes and next steps.
- 2026-12-02 — G2 — Configured split DNS so that RAG and MCP could be accessed behind the VPN.
- 2026-12-01 — G2 — Updated documentation and finalized the Kubernetes cluster.
- 2026-12-01 — G2 — Met with Måns to discuss a potential lab based on the project.
- 2026-11-30 — G2 — Held an internal progress meeting to review the group's status and remaining work, and continued setting up the Kubernetes cluster.
- 2026-11-27 — G2 — Continued setting up the Kubernetes cluster and added a package registry for MCP.
- 2026-11-26 — G2 — Added package-registry deployment support for MCP and lifting luggage and moved the RAG Dockerfile into the knowledge component.
- 2026-11-24 — G2 — Integrated frontend evaluation settings, configured CORS, moved to license-free GraphDB 10, and added API health checks.
- 2026-11-22 — G2 — Compared fixed and adaptive RAG with MCP and designed a shared observability and evaluation plan.
- 2026-11-19 — G2 — Held a sprint review and planning meeting.
- 2026-11-17 — G2 — Improved API error handling, input validation, entity-retrieval timeouts, and the end-to-end setup guides.
- 2026-11-16 — G2 — Reconciled branch changes, restored shared MAESTRO and time-series content, and removed obsolete RAG files.
- 2026-11-15 — G2 — Added schema-retrieval tests, Ruff linting, CI checks, and GitHub Container Registry publishing.
- 2026-11-13 — G2 — Refactored entity and schema retrieval, added unit tests, and separated local and Docker GraphDB configuration.
- 2026-11-11 — G2 — Met with Evgeny to demonstrate the tracer.
- 2026-11-11 — G2 — Updated the system architecture with a Pizza example and mapped the project's technical flow.
- 2026-11-10 — G2 — Verified the project startup, API-key configuration, and frontend access to the backend API.
- 2026-11-09 — G2 — Added two Pizza evaluation datasets containing three question sets and configurable model inputs while reorganizing the RAG pipeline components.
- 2026-11-06 — G2 — Traced the backend-to-GraphDB call flow and tested Pizza and lifting-luggage questions through the API.
- 2026-11-05 — G2 — Generalized the entity and schema retrieval pipeline, added the FastAPI and GraphDB Docker stack, and documented the RAG architecture.
- 2026-11-04 — G2 — Added minimal FastAPI endpoints for asking questions and running Pizza evaluations.
- 2026-11-02 — G2 — Evaluated Pizza question failures and debugged schema sufficiency, OWL context, SPARQL generation, and token usage.
- 2026-10-30 — G2 — Refactored the RAG call chain, added evaluation limits, and fixed schema-query and entity-expansion errors.
- 2026-10-28 — G2 — Updated the activity logs.
- 2026-10-27 — G2 — Added LLM token-usage tracking to support RAG pipeline evaluation.
- 2026-10-26 — G2 — Added GraphDB entity retrieval and continued implementing iterative SPARQL reasoning, schema retrieval, and evaluation.
- 2026-10-24 — G2 — Evaluated and debugged the RAG pipeline's schema retrieval, SPARQL reasoning, and semantic answer grading.
- 2026-10-23 — G2 — Developed entity and schema retrieval using question decomposition, FAISS, exact matching, and LLM selection.
- 2026-10-22 — G2 — Created the ontology RAG pipeline diagram and designed the flow from entity retrieval through schema retrieval to SPARQL execution.
- 2026-10-21 — G2 — Prepared a short demonstration of document-based RAG.
- 2026-10-20 — G2 — Added the initial document and GraphDB RAG pipelines together with example documents, dependencies, and setup instructions.
- 2026-10-19 — G2 — Ran the document RAG pipeline, integrated the cluster certificate, and reviewed chunking, embeddings, and FAISS retrieval.
- 2026-10-18 — G2 — Simplified the base agent and designed a staged approach for document retrieval followed by knowledge-graph RAG.
- 2026-10-15 — G2 — Designed an architecture combining the LLM, RAG, MCP, ontology databases, and live data.
- 2026-10-15 — G2 — Prepared slides for the project meeting.
- 2026-10-14 — G2 — Refined the GraphDB agent's context, SPARQL handling, ontology reasoning, and final answer output.
- 2026-10-13 — G2 — Implemented a minimal agent API for the cluster LLM and Pizza GraphDB and debugged VPN, TLS, and SPARQL issues.
- 2026-10-12 — G2 — Created RAG text documents and a loader while planning a minimal FAISS and SentenceTransformers pipeline.
- 2026-10-09 — G2 — Debugged an LLM-generated SPARQL prefix error and documented the agent and MCP query flow.
- 2026-10-08 — G2 — Inspected the Pizza ontology and studied ABox, TBox, ontology IRIs, SPARQL restrictions, and inferred knowledge.
- 2026-10-07 — G2 — Updated the G2 documentation with the MCP integration and selected technology decisions.
- 2026-10-06 — G2 — Connected the basic MCP server to the agent.
- 2026-10-05 — G2 — Set up a basic MCP server for the agent integration.
- 2026-10-02 — G2 — Tried out the functions available for the LLM hosted on the LTU cluster.
- 2026-10-02 — G2 — Added an LLM-generated SHACL constraint to the Pizza ontology example and documented how to import and test it in GraphDB. → [Pizza example](https://github.com/D7017E-LLM-Based-Failure-Detection/llm-kg/tree/pizza/knowledge/pizza_example)
- 2026-10-01 — G2 — Started working on the Pizza ontology example and began setting it up in GraphDB. → [Pizza example](https://github.com/D7017E-LLM-Based-Failure-Detection/llm-kg/tree/pizza/knowledge/pizza_example)
- 2026-09-30 — G2 — Met with the creator of MAESTRO and gained clarity on what to do next.
- 2026-09-29 — G2 — Helped provide context for the local LLM while attempting to query the MAESTRO ontologies.
- 2026-09-24 — G2 — Spent September 21–24 studying the MAESTRO ontologies to better understand them.
- 2026-09-22 — G2 — Created a Docker Compose setup for GraphDB, uploaded the ontologies, and documented the setup and import process. → [GraphDB setup](https://github.com/D7017E-LLM-Based-Failure-Detection/llm-kg)
