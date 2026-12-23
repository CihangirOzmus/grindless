# Grindless

**Ace coding interviews without the grind.**
The practice platform that stays with you until it clicks.

Most practice sites hand you a problem and walk away. Grindless stays with you: it runs your code, finds the idea you're missing, and gives you a hint, never the answer. Weak topics come back until they stick.

> Status: early. Phase 1 (a CLI) is in progress.

## How it works

1. **Solve.** Pick a problem and write your solution in Go.
2. **Run.** Your code runs against the tests in a sandbox.
3. **Get unstuck.** If a test fails, Grindless looks at the failing case and your code and gives a hint in three levels: a direction, the concept with a small example, then pseudocode. It never shows solution code.
4. **Remember.** Topics you struggle with come back later.

Tests decide whether your code is correct. The model only explains.

## Roadmap

| Phase | What ships |
| --- | --- |
| 1 | CLI: Go runner in a sandbox, first problems, hints from Claude |
| 2 | Web app with a Go API and Postgres, streaming hints |
| 3 | LLM gateway in Go: routing, usage limits, metrics |
| 4 | Python agents: a tutor, a problem author with a reviewer, an MCP server |

## Repository

Folders are split by toolchain ([ADR 0001](docs/adr/0001-repo-layout-by-toolchain.md)). All design decisions are in [`docs/adr/`](docs/adr/).

## License

[MIT](LICENSE)
