# 0002. Tests are data, run by a small Go harness

- Status: Accepted
- Date: 2026-12-23
- Phase: 1

## Context

Users solve problems in Go only for now. More languages may come later.
Several AI features need test results as clean data: diagnosis needs "input, expected, got" for the failing test; the problem author agent (phase 4) needs a structured output to produce; evals need datasets.

## Options considered

### Option A: a Go test file (`_test.go`) per problem

- Pros: the fastest start; `go test` does everything.
- Cons: test results are text that must be parsed; an agent would have to write Go test code, which is hard to validate; a second language means rewriting every problem.
- Rough cost or effort: about one session.

### Option B: fully language-neutral problems

- Pros: any language can be added without touching problems.
- Cons: needs a neutral type system and a code generator per language before we need them.
- Rough cost or effort: three to four sessions.

### Option C: tests as JSON data plus a small Go harness

- Pros: tests are data for diagnosis, agents and evals; the harness uses `reflect` to decode JSON into the user's parameter types, call the function and compare the result.
- Cons: about one extra session compared with Option A; types are limited to what JSON can express until we add a convention for trees and linked lists.
- Rough cost or effort: about two sessions.

## Decision

We choose Option C because clean test data serves every AI feature we plan, at a small extra cost, and it keeps a later language cheap without building it now.

## Consequences

- What gets easier: diagnosis prompts get exact failing cases; agents generate tests as structured output; eval datasets are plain files.
- What gets harder: we maintain a harness instead of relying on `go test` alone.
- What we must now do: define the problem file format in `problems/`; write the Go harness; decide a JSON convention for trees and linked lists when the first such problem arrives.

## How we'll know it was right

Revisit if the harness can't express a problem we need, or when we add a second solution language (then a neutral signature becomes worth it).
