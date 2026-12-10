# AGENTS.md — operating contract for Codex

## Project authority

This project adopts `DOCTRINE.md`. Before delivery work, read `DOCTRINE.md`
and `VISION.md` in full, plus this contract. Read `STACK.md` by section, not
in full: §0, §3, §7, §8, and §13 before delivery work, and each other section
that the task touches. For review and release, also read §14 and §15. Read an
ADR in `docs/adr/` only when it affects the task. The issue or user request
supplies the scope.

`VISION.md` owns product intent. `DOCTRINE.md` owns quality and authority.
`STACK.md` owns technology, commands, and evidence. This contract owns
Codex coordination and Git practice. Surface a contradiction; do not
silently choose the weaker rule.

## Delivery

Use `$project-manager` for end-to-end delivery. A question or an analysis
request does not start delivery. The agent that the owner's request started
is the lead. The lead implements the change with `$implement`. The lead may
give a slice to a contributor. Available roles are `lead_dev`, `consultant`,
and `qa_enforcer`. Use native Codex subagents for delegation. A reviewer runs
`$codereview` in a separate context. Do not start another Codex CLI process
to simulate a subagent.

## Cross-provider routing

The `project-manager` skill holds the routing block, which states the model
of each role. Implementation and consulting run on the build model. Code
review runs on the review model in a separate context. In T3 Code, the lead
starts a role of the other provider with `delegate_task`. Without T3 Code, a
stage that needs the other provider stays pending, and the lead gives the
owner a handoff. Never substitute a model unless the owner grants an
exception for the task. A delegated child loads the contract of its own
host, so the project keeps both `CLAUDE.md` and `AGENTS.md`.

## Verification and release

Use `$FORMAT_CMD`, `$LINT_CMD`, `$BUILD_CMD`, `$TEST_CMD`, and `$VERIFY_CMD`
from `STACK.md → Build & verify commands`. Never invent a successful
command. `DOCTRINE.md` Checks states who runs the full check. A review PASS
covers the reviewed version only. Before merge, confirm that the PR head,
the required checks, and any required review still match. Do not change
repository settings. Follow the release and recovery procedures in
`STACK.md`.

## Git

- Never commit or push to `main`.
- Use `feat|fix|chore|docs/<topic>` branches, lowercase and at most 50
  characters.
- Use an isolated worktree when requested or needed to protect concurrent
  work. Do not reset, stash, or overwrite another contributor's changes.
- Use Conventional Commits and explain why.
- End agent-authored commits with `Co-Authored-By: Codex <noreply@openai.com>`.
- A feature-branch history rewrite uses `--force-with-lease`, never bare
  force.
- Merge with a merge commit, never squash. Delete the task branch after
  merge.
- Link a resolved issue with `Closes #<N>`. Partial delivery does not close
  the issue.

## Language and safeguards

Write repository and GitHub artifacts in English. Chat with the owner in
Finnish unless the owner says otherwise.

Prefix resource-heavy local commands with `nice -n 19`: builds, compilation,
test suites, and other CPU-, memory-, or I/O-intensive work. Child processes
inherit the priority. Do not use `taskpolicy -b` on macOS; it confines work
to efficiency cores. Never raise the priority of agent work.

Use the host's sandbox and approval controls. Never read secret files,
expose credentials, or recursively delete broad project paths. Custom-agent
sandbox defaults supplement these rules; they do not replace the current
session permissions.

## Project-specific rules

### Owner hand-off

Every message that gives the owner a PR for review includes one copyable shell
command that runs exactly that PR locally. In a worktree, use
`cd <worktree path> && pnpm dev`. In a normal checkout, use
`cd <repo root> && git pull && git checkout <branch> && pnpm dev`. Use the
real paths and the real branch name.

### Backlog

Do not start the next issue without batch authority.
