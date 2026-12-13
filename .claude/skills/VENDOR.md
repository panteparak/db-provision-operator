# Vendored skills

Copied 2026-12-14 from the DBMS (Quarry) repo's `.claude/skills`, which vendors github.com/mattpocock/skills at commit 6fd9479 (plugin 1.3.1), MIT (`LICENSE-mattpocock-skills`). `golang-testing`, `golang-error-handling`, `golang-concurrency` come from the same repo's `.agents/skills` (copied, not linked).

Vendored: grilling, grill-with-docs, domain-modeling, research, to-spec, to-tickets, triage, tdd, implement, codebase-design, diagnosing-bugs, code-review, improve-codebase-architecture, retro, handoff, setup-matt-pocock-skills, golang-testing, golang-error-handling, golang-concurrency.

Local changes on top of the DBMS copy:
- Quarry `go-testify` / `go-patterns.md` lines in `tdd`, `implement`, `diagnosing-bugs` replaced: testify for unit tests, Ginkgo/Gomega for envtest and integration suites, test names carry AC ids, the `CLAUDE.md` checklist before done.
- Upstream changes kept from DBMS: `docs/adr/` -> `docs/architecture/adr/`; Codex files dropped; `disable-model-invocation` removed except on `grill-with-docs` and `setup-matt-pocock-skills` (user-invoked).

Project skills (not vendored): `docs-sync`, `operator-diagrams`, `user-manual`. Configuration lives outside the skills: `CLAUDE.md` (Agent skills block), `docs/agents/*.md`, `GLOSSARY.md`, `docs/architecture/adr/`.
