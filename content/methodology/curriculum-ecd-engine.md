---
title: "Kortex Curriculum & ECD Engine: Verifiable Competency Architecture"
kicker: "Architecture Note // Evidence-Centered Design"
description: "Multi-agent curriculum synthesizer backed by a deterministic 6-layer Evidence-Centered Design ontology graph and a static Python AST evaluator."
stack: "FastAPI, LangGraph, Vertex AI, Pydantic v2, Python AST, React 19, TypeScript, React Flow"
diagram_image: "/images/curriculum-ecd-engine.svg"
diagram_alt: "Evidence-Centered Design ontology graph and Python AST evaluator schematic"
---

Generic LLM-generated courses fail technical teams because they lack grounded citations, drift away from real job-market demands, and rely on subjective grading. **Kortex Curriculum & ECD Engine** solves this competency verification problem across three registered engineering verticals (`bioai`, `agentic_ai`, and `mlops_data_eng`) by pairing multi-agent synthesis with deterministic graph projection and static code analysis.

## Use Cases

Engineering enablement leads, AI platform teams, and curriculum architects use the system to:

- **Synthesize Grounded Syllabi:** Turn job-market signals and verified academic or open-source references into 2 to 4 structured modules with measurable resource and latency targets.
- **Trace Skill Coverage:** Inspect exact lineage from job roles and market signals down to individual rubric checks, surfacing unmapped skill gaps explicitly rather than hiding them.
- **Verify Coding Competence:** Score submitted Python solutions deterministically against Evidence-Centered Design (ECD) rubrics without executing untrusted code.

## Architecture: LangGraph Pipeline, ECD Ontology & Static AST

The backend separates probabilistic generation from deterministic validation and scoring:

1. **5-Node LangGraph Pipeline:** Orchestrates `market`, `curation` (arXiv, bioRxiv, Crossref, GitHub, PyPI), `synthesizer`, `ecd`, and `validation_gate` nodes using Vertex AI Gemini models, bounded by Pydantic v2 schemas, a Toy-EDA filter, and DNS-pinned SSRF URL verification probes.
2. **Evidence-Centered Design Contracts:** Every capstone links a `CompetencyModel`, a `TaskModel`, and an `EvidenceItem` rubric whose weights sum to `1.0`, requiring at least `0.60` deterministic weight (`AST_Analysis`, `Unit_Test`, or `Static_Type_Check`).
3. **Deterministic 6-Layer Ontology Projector:** Pure Python projects each curriculum into a namespaced DAG (`JobRole -> MarketSignal -> Skill -> Module -> VerifiedSource / ECDTask -> EvidenceRule`) with JSON-LD and Neo4j Cypher export. Skills sharing fewer than two specific non-stopword tokens with any module are marked `UNMAPPED` instead of fabricating edges.
4. **Static Python AST Evaluator:** Parses submissions with `ast.parse` without executing code, resolves import aliases, prunes dead branches, and evaluates five synchronous `AST_Analysis` rules while separating live `evaluated_weight` from `pending_external_runner` checks.

## Explore the Live System

Open the [Kortex Curriculum & ECD Engine](https://curriculum.kortexintelligence.com) (including the local-capable AST Evaluator tab) or [get in touch](/#contact) to discuss custom competency modeling and technical enablement architecture.
