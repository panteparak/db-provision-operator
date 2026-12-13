---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
---

Implement the work described by the user in the spec or tickets.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Go tests: testify for unit tests, Ginkgo/Gomega for envtest and integration suites (see `tdd`). Before claiming done, run the operator checklist in `CLAUDE.md` (`make test`, `make test-envtest`, `make manifests`, `make test-templates`, `golangci-lint run ./...`).

Once done, call the Skill tool with "code-review" to review the work.

Commit your work to the current branch.
