# 0005. Architecture conformance and quality gates checked in the pipeline

**Status:** Accepted (reflexion model in CR-24; gates that fail the pipeline in CR-59)

## Context

The intended layers (pages → features → components/hooks → services → types) were only described in
the README. When the reflexion model was first run during the Phase 2 inspection it found two imports
that broke them (A1, A2), which no test had noticed. The report then only showed the result; nothing
failed when a rule was broken.

## Decision

`tools/quality-report.mjs` compares the intended module rules with the real imports on every push
(Murphy et al., 1995). From CR-59 it also acts as a quality gate: the pipeline fails if there is any
divergence, a file without an `@file` header, a function with complexity above 12, or a main bundle
above 80 kB gzip (NFRs N01, N07, N08).

## Consequences

- Architecture drift and quality loss are found the day they happen, not at the next review.
- The rules are code, so changing the architecture means changing the rules and adding a record here.
- The check sees imports only, not run-time calls.
