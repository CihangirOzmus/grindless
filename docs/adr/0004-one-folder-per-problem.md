# 0004. One folder per problem

- Status: Accepted
- Date: 2026-12-23
- Phase: 1

## Context

Every problem has metadata (id, title, difficulty, topics), a Markdown statement, a function signature, Go starter code and JSON tests (ADR 0002).
Cihangir writes and reviews the first ten problems by hand (step 1.9); a problem author agent writes them in phase 4.
Later a problem may need more material: diagrams, images, links to videos, a longer explanation.

## Options considered

### Option A: one JSON file per problem

- Pros: one file to load and validate; an agent writes one structured output.
- Cons: Markdown and Go code become escaped strings that are hard to write and to read in diffs; `gofmt` can't format the starter code.
- Rough cost or effort: lowest.

### Option B: one folder per problem

`problems/<id>/` holds `problem.json` (metadata, signature, tests), `statement.md` and `starter.go`.

- Pros: each part stays in its own format, with syntax highlighting, `gofmt` and readable diffs; tests stay pure JSON; new kinds of material are new files, not a format change.
- Cons: the loader reads several files and must check that they match; an agent's output is split into files.
- Rough cost or effort: low; the extra checks fit into the validation in step 1.3.

### Option C: one YAML file per problem

- Pros: multi-line text stays readable in a single file.
- Cons: Go's standard library has no YAML parser, so it adds a dependency; YAML has traps (indentation, `no` parsed as `false`); it mixes formats after ADR 0002 chose JSON.
- Rough cost or effort: low, plus a dependency.

## Decision

We choose Option B because each part stays readable to write and review by hand, and a problem can gain new material later by adding a file.

## Consequences

- What gets easier: writing and reviewing problems by hand; adding material later.
- What gets harder: the loader must check that the files agree (for example, that the function named in `problem.json` exists in `starter.go`); `starter.go` sits outside the Go module, so editors may warn about it and `go vet` in `backend/` doesn't check it.
- What we must now do:
  - Name the folder after the problem id, in kebab-case (`problems/two-sum/`).
  - Make `problem.json`, `statement.md` and `starter.go` required; the loader fails if one is missing.
  - Rules for later material: diagrams as Mermaid blocks inside Markdown; small images (SVG preferred) in the problem's `assets/` folder; videos never in git, only as links; a concept lesson that several problems share lives once per topic, not copied into each problem folder.

## How we'll know it was right

Revisit if mismatches between a problem's files keep slipping past validation, or if problems need large media; then media moves to object storage.
