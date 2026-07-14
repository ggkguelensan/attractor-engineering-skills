---
name: counterfactualization
description: Use when reviewing a design, implementation, incident, migration, or proposed change whose safety depends on causal assumptions; when asking what would happen under a minimal alternate condition; or when a project is repeatedly pulled toward a harmful local state despite intended controls.
---

# Counterfactualization

## Overview

A project has a **governing attractor**: the smallest stable set of observable properties it should converge toward. A harmful local attractor is a self-reinforcing state that looks locally convenient—silent data loss, retries that amplify load, configuration drift, or a workaround that becomes permanent—but moves the system away from that goal.

Use counterfactual review to test causal claims, not to invent generic risks. Change one relevant condition at a time, trace the resulting path, and require evidence for every finding.

## Establish the fact model

Before reviewing, write down:

| Item | Required evidence |
| --- | --- |
| Governing attractor | The intended invariant, user outcome, or operational property. |
| Current state | Relevant code, behavior, metrics, tests, incident evidence, or specification. |
| Causal claim | The change or condition believed to preserve or restore the attractor. |
| Boundary | Inputs, dependencies, timing, ownership, and state excluded from the claim. |

If the governing attractor cannot be named, ask for it. Do not substitute a proxy such as “the test passes” for the actual system property.

## Generate minimal counterfactuals

Perturb only one condition that the causal claim depends on. Select probes from the applicable categories:

- **Input:** absent, stale, duplicated, malformed, maximum-size, or adversarially ordered data.
- **Time and order:** a concurrent request, delayed callback, retry, cancellation, or action just before/after a check.
- **Dependency:** timeout, partial failure, conflicting response, stale cache, unavailable queue, or permission change.
- **State:** empty, partially migrated, already-applied, rolled-back, or externally modified state.
- **Control:** disabled flag, missing configuration, failed cleanup, bypassed validation, or ownership handoff.

For each probe, trace the exact code path or operational sequence. Prefer the nearest counterfactual: the smallest deviation that changes the outcome. A finding without a plausible causal chain is a question, not a defect.

## Identify attractors

Classify each observed path:

- **Convergent:** failures are contained and the system returns to the governing attractor.
- **Neutral:** behavior stops safely but requires explicit operator or user action.
- **Harmful local attractor:** the alternate path creates incentives or feedback that make the wrong state more likely to persist or recur.

For a harmful attractor, explain the feedback loop: trigger → local workaround or state transition → reinforcement → repeated divergence. Recommend the smallest source-level change that breaks the loop and preserves the governing attractor. Do not propose a broad redesign unless the current architecture cannot express the invariant.

## Review report

Use this format:

```markdown
## Governing attractor
[Observable desired state and evidence]

## Counterfactual probes
| Probe | Causal path | Outcome | Classification |
| --- | --- | --- | --- |

## Findings
1. **[Severity] Title** — condition → path → violated invariant. Evidence: file/symbol/log/spec. Minimal correction: [change].

## Discriminating verification
- [Test or operational check that passes in the intended case and fails for the counterfactual.]
```

## Quality bar

- Distinguish established facts from assumptions and label assumptions.
- Use existing tests, code paths, or specifications as evidence; cite locations precisely.
- Prioritize a few causally supported probes over a long generic checklist.
- Test a proposed correction against the same counterfactual that exposed the defect.
- Do not call a risk “fixed” merely because the happy path remains green.
