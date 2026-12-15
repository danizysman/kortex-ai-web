---
title: "Spec-Driven Agentic Harness: The Elephant + Goldfish Protocol"
kicker: "Methodology // Bounded-Context Engineering"
description: "Context-bounded engineering protocol using isolated subagent loops and explicit architectural specs to prevent context rot and regression across multi-slice builds."
stack: "Antigravity / Claude Code, pstack Playbooks, Bounded Context Loops, Verification Gates"
diagram_image: "/images/elephant-goldfish-loops.svg"
diagram_alt: "Spec-Driven Agentic Harness diagram showing persistent Elephant architectural specs driving isolated Goldfish subagent slices and automated verification gates"
---

Long-running coding sessions with autonomous agents fail in predictable ways. Early in a session, the model tracks naming conventions, invariants, and architectural boundaries accurately. By the thirtieth tool call, the context window is saturated with stale stack traces, superseded edits, and contradictory intermediate plans.

## The Failure Mode: Context Rot and Silent Regressions

As token history grows, attention degrades across three failure modes:

- **Constraint evaporation:** Early architectural rules are pushed into low-attention regions of the prompt and quietly ignored.
- **Patch-on-patch drift:** Agents repair symptoms from previous turns instead of returning to the root contract, introducing subtle coupling.
- **Silent regressions:** Without a deterministic boundary between tasks, a fix in one module breaks an invariant in another while the agent reports success.

Trying to solve this by stuffing more instructions into a single monolithic session makes the problem worse. The harness must separate long-term architectural memory from short-term execution state.

## Elephant Memory (Persistent)

The **Elephant** layer holds everything the system must never forget across sessions, models, or contributors. Instead of relying on chat history, architectural intent lives in versioned repository files:

- **Architectural specs:** Canonical data models, token budgets, and non-negotiable system constraints versioned alongside the codebase.
- **Guardrails and rules:** Machine-readable repository instructions that define forbidden patterns, security boundaries, and required conventions.
- **Acceptance contracts:** Explicit Definition of Done checklists and schema contracts that remain invariant while implementation details evolve.

Because Elephant memory is disk-backed and reviewed in Git, any agent starting a task reads the exact same source of truth.

## Goldfish Subagents (Isolated Slices)

The **Goldfish** layer executes work. Rather than running an entire feature or refactor inside one sprawling conversation, the coordinator decomposes the work into narrow vertical slices. Each slice is handed to a fresh subagent with a clean context window containing only three inputs:

1. The relevant Elephant spec and repository guardrails.
2. The target files and interfaces for that single slice.
3. The specific acceptance test the slice must pass.

Once the slice lands, the Goldfish subagent is discarded. Stale reasoning, dead-end debugging logs, and intermediate tool noise never bleed into the next slice.

## Automated Verification Gates

Memory separation only holds if transitions between slices are policed by deterministic tooling, not model self-assessment. Between every Goldfish slice, the harness runs automated verification gates:

- **Static checks and linters:** Verify type safety, formatting, and forbidden-token rules.
- **Unit and integration suites:** Confirm existing contracts still hold alongside new behavior.
- **Production build checks:** Run the full build and packaging pipeline and fail hard on any compiler error, broken reference, or warning.

A slice is only merged into the working tree when every gate exits zero.

{{< diagram src="/diagrams/elephant-goldfish-loops.html" title="Spec-Driven Agentic Workflow Diagram" caption="Interactive Elephant + Goldfish loop: persistent specs feed stateless slice threads through deterministic gates and adversarial review." >}}

## Foundations & Prior Art

This protocol builds on three open engineering practices for bounded-context agentic delivery:

- **[The Elephant-Goldfish Method (EGM)](https://egm.dev/guide/):** Separates persistent repository memory ("Elephant") from ephemeral execution workers ("Goldfish") so long-running projects do not degrade under context saturation.
- **[REPPIT Framework (MLOps Community)](https://home.mlops.community/public/blogs/reppit-a-framework-to-ship-production-code-2-3x-faster):** Formalizes structured spec-first planning, isolated execution loops, and deterministic verification to ship production software faster without sacrificing reliability.
- **[Cursor pstack Plugin](https://github.com/cursor/plugins/tree/main/pstack):** Codifies reusable engineering playbooks, explicit architectural checkpoints, and artifact-level verification before declaring work complete.

## Put Bounded-Context Engineering to Work

If your engineering team is scaling agentic workflows and fighting context drift or brittle AI-generated PRs, [get in touch](/#contact) to discuss an architecture engagement, or run the interactive [Deployment Readiness Gate](https://readiness.kortexintelligence.com) to stress-test your production AI posture.
