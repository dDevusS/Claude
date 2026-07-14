---
name: code-review <package-name/file-name>
argument-hint: <package-name/file-name>
description: Review code for quality, bugs, security, and performance issues.
disable-model-invocation: true
allowed-tools:
- Read
- Grep
- Glob
---

## Scopes

Review code for $ARGUMENTS where $ARGUMENTS is a package name or file name.
If no arguments are provided, review the whole project.

Depending on the $ARGUMENTS follow next rules:
- **Single file**: review only that file. Go deep only if you find a possible issue. Do not go outside the file unless it's to check a dependency(something the file imports) or how it's called elsewhere.
- **Package**: review all files in that package. Go deep or broad only if it is necessary to manage the complexity of the review.
- **Whole project(empty arguments)**: don't try to read every line of every file if the project is large. Start by mapping the structure (entry points, core modules, config), then prioritize the code that matters most — business logic, auth, data handling, anything touching money or user data — over generated code, vendored dependencies, or boilerplate. Also you need to value the architecture of the project.

## The four lenses

Cover all four unless the user narrows the request. Skipping a lens silently is worse than saying "nothing notable here" — the user needs to know you looked.

**Quality and style** — readability, naming, structure, dead code, duplicated logic, whether the code matches the conventions already established elsewhere in the same project (consistency with the existing codebase matters more than any external style guide).

**Bugs and logic errors** — off-by-ones, incorrect conditionals, unhandled edge cases (empty input, null/None, concurrent access, network failure), state that can get out of sync, error handling that swallows or misreports failures.

**Security** — injection (SQL, command, template), unsafe deserialization, secrets or credentials committed in the code, missing input validation on anything that crosses a trust boundary, auth/authorization gaps, unsafe use of eval/exec-like constructs.

**Performance** — obvious algorithmic issues (quadratic where linear is easy), N+1 queries, unnecessary work inside loops, unbounded memory growth, blocking calls where async is expected. Don't chase micro-optimizations that wouldn't matter in practice — flag things that would actually bite at realistic scale.

## Delivering the review

Respond directly in chat — no file needs to be created for this. Structure the response so the user can act on it fast:

1. Overall state of the code and the two or three things that matter most. Someone should be able to read just this and know whether to keep reading.
2. Group findings by the most important to the less important. Create a table with the findings and the impact of each. If findings are more than 10, take the most important 10 issues and summarize others in a bullet list.
3. Create a list of actions to take to fix the issues.