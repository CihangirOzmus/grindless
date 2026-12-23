# 0001. One repo, folders split by toolchain

- Status: Accepted
- Date: 2026-12-23
- Phase: 1

## Context

Grindless has a Go backend (CLI, runner, API, LLM gateway), Python agents (phase 4), a web UI, and files that several parts share: problems, prompts and evals.
One developer works on it, about 10 hours a week. A feature often touches more than one part, for example the Go API, a prompt and the web UI.

## Options considered

### Option A: folders per project phase (`p1-cli/`, `p2-web/`, ...)

- Pros: easy to map a folder to the plan.
- Cons: Go and Python mix inside folders; folder names stop making sense once a phase is over.
- Rough cost or effort: low now, growing confusion later.

### Option B: one repo, folders per toolchain (`backend/`, `agents/`, `web/`, ...)

- Pros: each folder has one language and one toolchain; shared files (`problems/`, `prompts/`, `evals/`) live once at the root; one commit and one CI pipeline cover a whole feature.
- Cons: a feature can touch two folders.
- Rough cost or effort: low.

### Option C: one repo per part (`grindless-api`, `grindless-web`, ...)

- Pros: the strongest separation; independent releases.
- Cons: shared files must be copied or published as packages; one feature needs several PRs; several CI pipelines; harder to show as one project.
- Rough cost or effort: high for one developer.

## Decision

We choose Option B because it keeps every folder to one toolchain while a feature stays one commit. Phases are milestones in the plan, not folders.

## Consequences

- What gets easier: shared files have one home; one README and one CI pipeline; Go commands run in `backend/`, Python commands in `agents/`.
- What gets harder: Go and Python each need their own tooling setup.
- What we must now do: put `go.mod` in `backend/` (module `github.com/CihangirOzmus/grindless/backend`); create each folder only when it is first needed.

## How we'll know it was right

Revisit if a part needs its own release cycle or its own repo, for example if we publish the LLM gateway as a standalone open-source project.
