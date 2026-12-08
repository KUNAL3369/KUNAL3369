# Kunal Prabhakar

**Applied AI Engineer | AI Systems & Full-Stack Engineering**

I build document-processing, retrieval and AI workflow systems with Python, FastAPI, PostgreSQL and React. My projects cover release checks for extraction, human approval for tool actions and provider integrations in TypeScript.

[LinkedIn](https://www.linkedin.com/in/prabhakarkunal) · [Email](mailto:kunal.prabhakar3082@gmail.com)

![Three areas of selected work: evaluation, approval and routing](profile/cards/header.svg)

## Selected work

### ChangeGuard AI

[Repository](https://github.com/KUNAL3369/changeguard-ai)

An extractor change can break one field while leaving the rest of the invoice intact. ChangeGuard replays fixed synthetic invoices and compares baseline and candidate outputs field by field. The deterministic Python evaluator runs without a database, and the repository includes a pytest suite and GitHub Actions workflow.

![Synthetic invoice comparison: a changed due date prompts a release hold](profile/cards/changeguard.svg)

### OpsBridge AI

[Repository](https://github.com/KUNAL3369/opsbridge-ai)

An AI recommendation needs evidence and human sign-off before it can trigger an action. The LangGraph workflow retrieves context from pgvector and pauses a draft for human review. A database constraint allows at most one approval per run. Execution is simulated, with idempotency keys and append-only audit records. Operational route authorization is incomplete in the verified MVP.

![Synthetic approval workflow: a draft waits for review before any simulated execution](profile/cards/opsbridge.svg)

### AI-Gateway

[Repository](https://github.com/KUNAL3369/AI-Gateway)

Provider-specific APIs can force client applications to handle different request formats. The public TypeScript and Fastify gateway offers a shared interface, client SDK and provider adapters. The linked repository contains the earlier public implementation. Subsequent remediation and local verification remain unpublished.

The diagram illustrates a normalization boundary.

![Synthetic architecture diagram: an SDK sends a request to a normalization core that branches to provider adapters](profile/cards/ai-gateway.svg)

## Technical capabilities

- **Applied AI systems:** structured invoice extraction, knowledge-base retrieval and provider integration across the three flagship projects.
- **Evaluation and testing:** fixed fixtures, deterministic comparisons, field-level regressions and pytest in ChangeGuard.
- **Retrieval and workflow design:** LangGraph, pgvector, human review and auditable execution in OpsBridge.
- **Backend and full-stack engineering:** FastAPI and PostgreSQL for workflow services, React for review interfaces and TypeScript and Fastify for provider integration.

## Supporting work

- [JobHunt AI](https://github.com/KUNAL3369/Jobhunt-AI) is a React dashboard for comparing résumé fit and preparing application materials.
- [BookLeaf Publishing](https://github.com/KUNAL3369/BookLeaf-Publishing) is an author support portal with role-scoped tickets and Gemini suggestions for human review.

## Engineering principles

- Replay the same fixtures before judging a change.
- Keep evidence available to reviewers at decision time.
- Enforce approval and duplicate-action constraints in the backend.
