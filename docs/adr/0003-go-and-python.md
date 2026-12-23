# 0003. Go for the backend, Python for agents

- Status: Accepted
- Date: 2026-12-23
- Phase: 1

## Context

The project has two goals: become fluent in Go as a backend language, for backend roles at AI infrastructure companies where Go is the main language, and learn to build LLM and agent systems, where Python is the standard.
One developer, about 10 hours a week.

## Options considered

### Option A: Python only

- Pros: one toolchain; Python is required in most AI engineer roles; the Claude Agent SDK and eval tools are Python-first.
- Cons: no Go backend experience; the main Go goal is not met.
- Rough cost or effort: lowest.

### Option B: Go for the CLI, runner, API and LLM gateway; Python for agents and evals

- Pros: real Go backend work (HTTP, `context`, concurrency, proxies) plus the Python agent ecosystem; the same split many AI infrastructure teams use.
- Cons: two toolchains, two test setups, and two Claude clients over time.
- Rough cost or effort: about 30% more setup than Option A.

### Option C: Python everywhere except a small Go runner

- Pros: less overhead than Option B and some Go.
- Cons: too little Go backend work to build fluency.
- Rough cost or effort: between A and B.

## Decision

We choose Option B because Go backend fluency is a main goal, and agents and evals belong in Python. Python starts in phase 4; phases 1 to 3 are Go only.

## Consequences

- What gets easier: each language does what it is best at; the LLM gateway is a real Go service.
- What gets harder: keeping shared formats (problems, prompts, eval data) language-neutral.
- What we must now do: use the Anthropic Go SDK for phases 1 to 3; keep shared contracts in JSON files; add Python tooling (uv, ruff, pytest) in phase 4.

## How we'll know it was right

Revisit if running two languages delays a phase by more than two weeks, or if the target roles move away from Go.
