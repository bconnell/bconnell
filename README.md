# Brandon Connell

**Software Engineer · Native systems, game engines, developer tooling & full-stack applications**

I build software from the underlying systems up: C17 game-engine technology, native tools, GPU architecture research, backend APIs, and real business applications. I bring practical experience developing and maintaining client-facing systems since 2003 and a **Master of Science in Computer Science (2026)**, with a focus on software engineering.

I care about clear architecture, measurable performance on ordinary hardware, data integrity, repeatable builds, and proving that systems work before calling them complete.

**Open to remote, full-time software engineering opportunities.** My interests include native and systems development, game engines, graphics, simulation, developer infrastructure, applied AI, and substantial backend/full-stack engineering. I'm also interested in building experience in robotics, sensors, controls, and physical systems.

[Flagship project](#flagship-project-henka-engine) · [Live websites](#live-websites) · [Selected engineering work](#selected-engineering-work) · [Contact](#contact)

## Flagship project: Henka Engine

<p align="center">
  <a href="https://github.com/bconnell/HenkaEngine">
    <img src="https://raw.githubusercontent.com/bconnell/HenkaEngine/main/assets/branding/henka_engine_lockup.png" width="240" alt="Henka Engine logo">
  </a>
</p>

### [Henka Engine](https://github.com/bconnell/HenkaEngine) · C17, OpenGL, SDL3, CMake

My most ambitious engineering project: an open-source native game engine and integrated authoring environment. The engine brings together a renderer-independent runtime, a native 3D editor, terrain, physics, asset/material workflows, and game-authoring foundations.

- **Native architecture:** C17 runtime APIs, bounded validation, persistent scene identities, and renderer-independent systems.
- **Integrated authoring:** object and component modeling, transactional topology editing, UV and material workflows, undo/redo, scene persistence, and native editor tools.
- **World and simulation:** terrain streaming, collision and rigid-body physics, procedural sky and deterministic weather, spatial audio, and bounded 2D/2.5D foundations.
- **Tooling and delivery:** external-project templates, headless/dedicated-server foundations, semantic editor automation through a bounded MCP harness, and source-provenanced Windows packages.
- **Engineering evidence:** [PR #276](https://github.com/bconnell/HenkaEngine/pull/276) passed seven Windows CI/CD jobs, including Debug and Release validation, packaged modeling/runtime, sanitizers, external consumer templates, and delivery attestation. The client and server packages and exact merged source tree were independently verified.

**Maturity:** Active engine development, with an implemented and tested native 3D path and bounded foundations for other workflows. Windows x64 is the primary validated platform; full desktop-platform support and production feature completion remain in progress.

**Explore:** [Source & feature overview](https://github.com/bconnell/HenkaEngine) · [Capability matrix](https://github.com/bconnell/HenkaEngine#capability-matrix) · [Current capabilities](https://github.com/bconnell/HenkaEngine/blob/main/docs/current-capabilities.md) · [Build & testing](https://github.com/bconnell/HenkaEngine/blob/main/docs/building.md) · [MCP harness](https://github.com/bconnell/HenkaEngine/blob/main/docs/mcp-qa-harness.md)

## Live websites

### [SellerInquiry](https://sellerinquiry.com/)

<a href="https://sellerinquiry.com/"><img align="left" width="150" hspace="8" vspace="4" src="docs/screenshots/sellerinquiry-homepage.png" alt="SellerInquiry website homepage screenshot"></a>

A public business-owner inquiry website focused on Virginia and North Carolina. It provides owner guidance, state-specific information, and a confidential inquiry pathway for people considering selling a business.

**Status:** Live website; ongoing improvements and lead workflows are maintained separately from the public site. [Visit SellerInquiry](https://sellerinquiry.com/) · [Portfolio screenshot](docs/screenshots/sellerinquiry-homepage.png)

<br clear="both">

### [Web Design Taxi](https://webdesigntaxi.com/) · Established 2003

My web development, custom software, and digital marketing business. I design, deploy, and maintain purpose-built PHP/JavaScript/MySQL websites and business applications, including lead intake, customer-facing workflows, technical SEO, and administration functionality.

**Status:** Live business website. [Visit Web Design Taxi](https://webdesigntaxi.com/)

## Selected engineering work

Additional public projects demonstrating systems, application, and developer-tool engineering. Each repository documents its actual scope and limitations.

### [NodeCaliper](https://github.com/bconnell/NodeCaliper) · Rust, local AI benchmarking

A hardware-aware toolkit for local model resource assessment, bounded GGUF inspection, hardware observations, and opt-in benchmark execution with a selected local inference runtime. It is designed for reproducible measurements without requiring a cloud account.

**Maturity:** Early development; model-fit and cross-hardware performance prediction calibration remain research goals. [Overview](https://github.com/bconnell/NodeCaliper#readme)

### [Rapid Robot Job Assistant](https://github.com/bconnell/Rapid-Robot-Job-Assistant) · TypeScript, React, Chromium extensions

A local-first browser extension for reviewing job listings and preparing application field suggestions. Its form-fill process requires user approval and leaves final application submission manual. The implementation emphasizes persisted-data validation, safe field handling, page identity, and recovery.

**What to inspect:** [Overview and usage](https://github.com/bconnell/Rapid-Robot-Job-Assistant#readme) · [Roadmap and known limits](https://github.com/bconnell/Rapid-Robot-Job-Assistant/blob/main/docs/roadmap.md)

### [TriageDock](https://github.com/bconnell/TriageDock) · Python, Django, PostgreSQL, React

<a href="https://github.com/bconnell/TriageDock/blob/main/docs/screenshots/dashboard.webp"><img align="right" width="150" hspace="8" vspace="4" src="https://raw.githubusercontent.com/bconnell/TriageDock/main/docs/screenshots/dashboard.webp" alt="Actual TriageDock incident dashboard screenshot"></a>

An incident intake and response application. It groups repeated alerts into incidents, records status changes, and lets operators review, acknowledge, and resolve them in a browser. The current source also includes scoped ingestion credentials, operator permissions, and retry recovery for optional notifications.

**Maturity:** [v1.0.0 released](https://github.com/bconnell/TriageDock/releases/tag/v1.0.0) for local evaluation. Further hardening is merged on `main`. It is not an internet-ready monitoring or paging service.

**What to inspect:** [Dashboard screenshot](https://github.com/bconnell/TriageDock/blob/main/docs/screenshots/dashboard.webp) · [Engineering walkthrough](https://github.com/bconnell/TriageDock/blob/main/docs/PROJECT_OVERVIEW.md) · [API contract](https://github.com/bconnell/TriageDock/blob/main/docs/API.md)

### [OnceLedger](https://github.com/bconnell/OnceLedger) · Java 21, Spring Boot, PostgreSQL

A demonstration transfer ledger for handling repeated requests safely. PostgreSQL coordinates requests sharing an idempotency key and commits balance updates, ledger entries, and the saved response in one transaction. A matching retry reuses its receipt; a different request with the same key is rejected.

**Maturity:** Local technical demonstration with simulated credits, not a payment service. The full Maven and Testcontainers suite is provided.

**What to inspect:** [Application and API](https://github.com/bconnell/OnceLedger#readme) · [Transaction and failure model](https://github.com/bconnell/OnceLedger/blob/main/docs/architecture.md) · [Local verification](https://github.com/bconnell/OnceLedger#local-quality-gates)

### [LogSpindle](https://github.com/bconnell/LogSpindle) · Rust, CLI, JSONL

A lightweight command-line tool for filtering and summarizing structured application logs without a database or server. The source handles timestamp and severity filters, standard input, malformed records, and deterministic error summaries. Local text validation, integration tests, and release verification scripts are included.

**Maturity:** Source implementation merged with a committed Cargo lockfile. A local diagnostic tool, not a monitoring platform.

**What to inspect:** [CLI and input format](https://github.com/bconnell/LogSpindle#readme) · [Rust source](https://github.com/bconnell/LogSpindle/blob/main/src/main.rs) · [CLI tests](https://github.com/bconnell/LogSpindle/blob/main/tests/cli.rs) · [Validation contract](https://github.com/bconnell/LogSpindle/blob/main/docs/VALIDATION.md)

### [GroundedTrail](https://github.com/bconnell/GroundedTrail) · Python, FastAPI, LangChain, PostgreSQL/pgvector

<a href="https://github.com/bconnell/GroundedTrail/blob/main/docs/screenshots/workspace.png"><img align="left" width="150" hspace="8" vspace="4" src="https://raw.githubusercontent.com/bconnell/GroundedTrail/main/docs/screenshots/workspace.png" alt="Actual GroundedTrail source retrieval workspace screenshot"></a>

A document retrieval and evidence workspace for indexing Markdown and plain text, finding source passages, and inspecting citations. It includes a browser interface, optional model-generated answers, and reference-based retrieval evaluation.

**Maturity:** Local technical demonstration. API tests cover the temporary backend.

**What to inspect:** [Application screenshot](https://github.com/bconnell/GroundedTrail/blob/main/docs/screenshots/workspace.png) · [Overview and setup](https://github.com/bconnell/GroundedTrail#readme) · [Evaluation cases](https://github.com/bconnell/GroundedTrail/blob/main/eval/questions.json)

### [Lead Intake API](https://github.com/bconnell/lead-intake-api) · Java 21, Spring Boot, PostgreSQL

A REST API for creating, searching, updating, and reporting on leads. It separates HTTP contracts, services, persistence, and database migrations. The repository documents validation with H2-backed tests and PostgreSQL integration tests using Testcontainers. Local portfolio API; a secured gateway is required before public deployment.

**What to inspect:** [API and setup](https://github.com/bconnell/lead-intake-api#readme) · [Validation contract](https://github.com/bconnell/lead-intake-api/blob/main/docs/VALIDATION.md) · [Portfolio scope and limits](https://github.com/bconnell/lead-intake-api/blob/main/docs/PORTFOLIO_COMPLETENESS.md)

### [CGX1](https://github.com/bconnell/CGX1) · GPU architecture, RTL, C++

An engineering reference for a compact GPU architecture, covering execution, memory, scheduling, graphics, power, and the prototype path. The repository includes design contracts and validation material.

**Maturity:** Architectural and prototype design. **No custom ASIC has been fabricated.** Performance figures are targets, not measured hardware results.

**What to inspect:** [Engineering specification](https://github.com/bconnell/CGX1/blob/main/docs/ENGINEERING_SPEC.md) · [Project status](https://github.com/bconnell/CGX1/blob/main/docs/STATUS.md) · [Validation](https://github.com/bconnell/CGX1/blob/main/docs/VALIDATION.md)



## Engineering approach

- **Boundaries first:** Define ownership, expected behavior, and failure handling before implementation.
- **Evidence over claims:** Keep actual regression results, validation instructions, limitations, and measured performance visible. A design target is not a benchmark.
- **Practical performance:** Favor maintainable native code, restrained dependencies, and equivalent-quality optimization on affordable hardware.
- **Reproducible delivery:** Use source control, isolated changes, exact candidate validation, artifact integrity checks, and non-destructive recovery practices.
- **Responsible automation:** Apply explicit authority, user-controlled actions, privacy, deterministic checks, and independently verified output.

**Technologies:** C, C++, C#, .NET, Java, Python, TypeScript, JavaScript, PHP, Rust, SQL, PostgreSQL, MySQL, CMake, Git, GitHub Actions, Windows, Linux.

The repositories are independent projects with different development and release stages. Check each README for current scope, licensing, and setup instructions.

## Contact

Based in Illinois; open to **remote software engineering roles** in native systems, rendering, simulation, developer tools, applied AI, backend and full-stack applications.

- **Email:** [brandon@brandonconnell.com](mailto:brandon@brandonconnell.com)
- **LinkedIn:** [Brandon Connell](https://www.linkedin.com/in/brandon-c-b317a81b/)
- **Portfolio:** [Public repositories](https://github.com/bconnell?tab=repositories)
