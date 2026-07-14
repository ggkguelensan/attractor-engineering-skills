# Attractor Engineering Skills

A portable collection of agent skills for making the **governing attractor** of a software project explicit, then moving the real system toward it instead of letting it settle into harmful local attractors.

A governing attractor is the observable state the project should reliably converge toward: a safety invariant, user outcome, operational property, or delivery constraint. A harmful local attractor is a self-reinforcing shortcut that keeps the project in a worse state—for example, retry storms, silent data corruption, drift, permanent workarounds, or green happy-path tests that conceal broken failure paths.

## Included skills

| Skill | Purpose |
| --- | --- |
| [`counterfactualization`](skills/counterfactualization/SKILL.md) | Evidence-based review of causal claims through minimal alternate conditions. It identifies the governing attractor, traces the nearest counterfactual path, and exposes harmful local attractors with discriminating verification. |

## Install

The repository preserves the multi-harness plugin structure used by [obra/superpowers](https://github.com/obra/superpowers), so the collection can be installed per project or globally by supported coding-agent harnesses.

### Claude Code

```text
/plugin marketplace add ggkguelensan/attractor-engineering-skills
/plugin install attractor-engineering-skills@attractor-engineering-skills
```

### Kimi Code

```text
/plugins install https://github.com/ggkguelensan/attractor-engineering-skills
```

Start a fresh session after installing or updating the plugin.

### OpenCode

Add the Git repository as a plugin:

```json
{
  "plugin": [
    "attractor-engineering-skills@git+https://github.com/ggkguelensan/attractor-engineering-skills.git"
  ]
}
```

### Pi

```bash
pi install git:github.com/ggkguelensan/attractor-engineering-skills
```

### Any Agent Skills-compatible project

Copy or symlink `skills/counterfactualization/` into the harness's project or user skills directory. The skill is self-contained and has no runtime dependency on this repository.

## Using `counterfactualization`

Invoke it explicitly when a code review, design review, incident analysis, migration, or proposed change depends on a causal assumption:

```text
Use counterfactualization to review this payment retry change. Our governing attractor is at-most-once charge capture with an auditable terminal status.
```

The skill does not produce a generic risk checklist. It changes one relevant condition at a time, traces the resulting path from code or operational evidence, and reports only causally supported findings. Each correction needs a test or check that distinguishes the intended path from the counterfactual that revealed the risk.

## License and provenance

This repository is MIT licensed. Its multi-harness packaging structure is derived from [obra/superpowers](https://github.com/obra/superpowers), also MIT licensed; the original copyright notice is retained in [`LICENSE`](LICENSE).
