# Doctrine

## Context

One person, the owner, uses this product. It is a hobby project.
A wrong result on the ordinary path is cheap: the next release corrects it.
Speed is part of quality. Time, tokens, and review rounds are costs.
When no rule applies, choose the cheaper option that the owner can read and
change.

## What to build

- Build the simplest thing that meets the request.
- The ordinary path is the request plus the use that `VISION.md` describes.
  Do not add failure cases to it.
- Before you design a substantial feature, propose the simplest design that
  serves the owner's ordinary use. Say what it leaves out. Ask before you add
  a mechanism for a rare case. This applies also when the request or issue
  names that case: offer the simpler option and let the owner choose.
- Do not handle or test a rare condition. Let it fail visibly.
- Add no abstraction, option, retry, fallback, or guard that the request does
  not need.
- Only the request, `VISION.md`, `STACK.md`, and owner decisions are
  requirements. Do not record your own derived rule or accepted consequence
  as a requirement. Ask the owner first.
- Do not silently drop requested functionality. Ask when an ambiguity changes
  the goal.

## Code

`STACK.md` holds the language and framework rules. It wins when it differs.

- Prefer pure functions. Keep I/O and state at the edge.
- Write code that is easy to read and change. Optimise for the next edit.
- Keep functions and modules small. One purpose each.
- Prefer plain data and plain functions over classes and frameworks.
- Make invalid states impossible with types where that is cheap.
- Delete code before you add code. No dead code, no unused options.
- Duplicate twice before you abstract.
- Follow the idioms of the language and the existing code.

Apply these lines with judgement. Do not turn one into a count or a required
comment.

## Checks

- Test what the request promises. Add a regression test when the existing
  checks would miss the fault. Tests are deterministic: no live network, no
  real clock, no hidden retry.
- Evidence is the `STACK.md` §14 checks and a test of the promised behaviour.
  Add more only when a hard line needs it.
- Run the fast check while you work. Run the full check once on the version
  to merge: the required CI run that `STACK.md` names, or `$VERIFY_CMD`.
- For a hard-line change, the reviewer confirms that run or runs
  `$VERIFY_CMD` once. For any other change, the lead does this. Never repeat a
  valid run.
- A PR that changes only Markdown documentation gets no code review and runs
  only the static checks.
- Never weaken or suppress a check to get a pass. Fix the cause.

## Hard lines

A hard line is never a rare condition. `STACK.md` §0 names the hard-line
surfaces of the project.

- Stored data that the app cannot fetch or compute again: do not lose or
  corrupt it. Show how to recover before a change that can destroy it.
- Secrets and private data: keep them out of code, logs, and history.
- Access control and spending.
- The release path and its required checks.

Judge a hard line by its consequence, not by the file path.

## Findings

- A finding blocks the merge when it is a defect in the requested behaviour,
  a broken hard line, a broken owner rule, or a failed or missing required
  check.
- Any other finding is a note of at most one line. By default nobody fixes
  it, tests it, or turns it into a rule, and it starts no review round.
- A PASS with no findings is a normal result.

## Authority

- A delivery request authorises implementation, the PR, merge, and release
  within its scope. An analysis request authorises no change.
- The owner may reserve implementation, review, testing, or merge.
- Ask the owner before: new spending; a new external provider or data
  transfer; a significant product or UX change, or the removal of a feature;
  an irreversible deletion or transformation of production data.
- Dispatch of a delivery role to a model of the project routing block is not
  a new provider or a new data transfer.
- Never push to `main`, bypass a hook, or weaken a permission or a repository
  protection.
- Never approve your own weakening of a check or a criterion. Only the owner
  approves an exception. A lasting exception is one row in `STACK.md` §13.

## Dependencies

- Keep dependencies, toolchains, runtimes, and infrastructure on the latest
  stable release. Dependency maintenance is its own task.
- A task changes a version only when the task needs that version. Apply
  security fixes first. A major version gets its own PR.

## Records

- GitHub issues, commits, and PRs hold the history. Do not add a backlog,
  roadmap, ledger, or changelog file.
- Write a short ADR in `docs/adr/` for a significant architecture decision
  or an accepted trade-off. Do not write an ADR for agent process.
- Write English with short, active sentences. A comment states a constraint
  or a non-obvious reason.
