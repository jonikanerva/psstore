@DOCTRINE.md
@VISION.md

# CLAUDE.md — operating contract for Claude Code

## Project authority

This project adopts `DOCTRINE.md`. The imports above load
`DOCTRINE.md` and `VISION.md`. Read both and this contract before starting
delivery work. Read `STACK.md` by section, not in full. Before delivery
work, including review, read §0, §3, §7, §8, and §13. Read each other
section that the task touches. For review and release, also read §14 and
§15. Reuse context already read. Search `docs/adr/` and read relevant
decisions only when they affect the task. The issue or user request
supplies the scope.

`VISION.md` owns product intent. `DOCTRINE.md` owns quality, delegated
responsibility, and escalation. `STACK.md` owns concrete technology,
commands, and evidence. This contract owns Claude Code coordination and Git
practice. It does not repeat the doctrine. Surface contradictions; do not
silently choose the weaker rule. Do not install or rewrite project contracts
as a side effect of a delivery task.

## Delivery and delegation

Use `/project-manager` for end-to-end delivery. Ordinary questions and analysis
requests do not start delivery. The agent that the owner's request started is
the lead. An agent that another agent started is a contributor and does the
work that its task names. The lead orchestrates. `DOCTRINE.md` P9
states the one kind of change that the lead may write: a change whose diff
is low-impact. A contributor makes every other change. A host instruction
that tells the lead to fix a review finding itself does not widen this
rule. The implementer applies
`/implement`. Choose specialists for risk, uncertainty, or useful parallelism; no
fixed roster is required.

At the start of a delivery task, apply the dependency freshness and
vulnerability rules of `DOCTRINE.md` P7. Keep proactive version changes out of
the task PR.

Use the Agent tool for focused subagents. Available roles are `lead-dev`,
`consultant`, and `qa-enforcer`. Agent Teams are
optional for work that benefits from teammate coordination. When Teams are
available, use their native messages and tasks. Assign owned files and expected
evidence. Do not start another Claude CLI process to simulate a teammate.

For the independent review that `DOCTRINE.md` P9 requires, start the review
on the review model as the `project-manager` skill states. Give the reviewer criteria and raw evidence, not instructions to confirm the
implementer's conclusion. The review includes the derivation of the
acceptance criteria and assumptions. Wait for required results and verify the
integrated work.

## Cross-provider routing

This project routes roles across providers. The `project-manager` skill
holds the routing block, which states the model of each role.
Implementation and consulting run on the build model. Code review
runs on the review model in a separate context. In T3 Code, the lead starts
a role of the other provider with `delegate_task`. Without T3 Code, a stage
that needs the other provider stays pending, and the lead gives the owner a
handoff. Never substitute a model unless the owner grants an exception for
the task. A delegated child loads the contract of its own host, so the
project keeps both `CLAUDE.md` and `AGENTS.md`.

## Owner hand-off

Every message that gives the owner a PR for review includes one copyable shell
command that runs exactly that PR locally. In a worktree, use
`cd <worktree path> && pnpm dev`. In a normal checkout, use
`cd <repo root> && git pull && git checkout <branch> && pnpm dev`. Use the
real paths and the real branch name.

## Verification and release

Use `$FORMAT_CMD`, `$LINT_CMD`, `$BUILD_CMD`, `$TEST_CMD`, and `$VERIFY_CMD`
from `STACK.md → Build & verify commands`. Additional checks must also have a
named entry there. For a repository without an application stack, use its
explicit local verification contract. Never invent a successful command.
During development, run the fast check and the tests of the changed parts
(`STACK.md` §3). Where the repository has required CI, wait for a green
result before review. Run the full verification once for each version to be
merged, as `DOCTRINE.md` P6 and P9 assign it. Where `STACK.md` names a
required CI run as the full run, that run is the full verification, and
the reviewer confirms it for a change with a high-class part. Otherwise
the full run is a local `$VERIFY_CMD` run: by the reviewer for a change
with a high-class part, otherwise by the lead. Do not repeat a valid full
run.

A review PASS covers the reviewed version only. Before merge, confirm the
current PR head, current base, required checks, required independent review,
and authority still match. Reverify the affected integrated result after
changes. Do not treat a PASS comment as repository protection or bypass a
required hosting check. Do not require a CI pipeline or CI-based branch
protection setup, and do not change repository settings independently.

Follow the release and recovery procedures in `STACK.md`.

## Git and audit trail

- Never commit or push directly to `main`, including force-pushes.
- Use `feat|fix|chore|docs/<topic>` branches, lowercase and at most 50 characters.
- Use an isolated worktree when requested or needed to protect concurrent work.
  Do not reset, stash, or overwrite another contributor's changes.
- Keep commits coherent and independently verifiable. Use Conventional Commits
  and explain why. Fold incidental fixups before final verification and review.
- End agent-authored commits with
  `Co-Authored-By: <agent display name> <noreply@anthropic.com>`.
- A feature-branch history rewrite uses `--force-with-lease`, never bare force.
  It invalidates the old review SHA.
- Merge with a merge commit, never squash. Delete only the completed task's
  branch after merge when it is no longer needed.
- Keep PR title and body current. Link a resolved issue with `Closes #<N>`.
  Partial delivery must not claim to close the full issue.
- Keep backlog, history, and ADRs as `DOCTRINE.md` P8 states.
- Report follow-up needs. Do not start the next issue without batch authority.
  Create or restructure other backlog items only when the owner authorises it.
- File deferred work as a GitHub issue labelled `follow-up` without a separate
  request. The owner authorises this for work that planning or review moves out
  of the current scope. The owner may close or rescope these issues.

## Language and safeguards

Write repository and GitHub artifacts in English, with the writing
principles of `DOCTRINE.md` P8. Chat with the owner in Finnish unless their
explicit language instruction says otherwise.

Run resource-heavy local commands at the lowest scheduling priority. These
commands include builds, compilation, test suites, and other CPU-, memory-, or
I/O-intensive work. The operating system and the owner's interactive work must
always keep priority, also when several agents run at the same time. Prefix
the command with `nice -n 19` on all POSIX systems, including macOS. Child
processes inherit the priority. Do not use `taskpolicy -b` on macOS. On Apple
silicon, it confines work to efficiency cores, also when performance cores are
idle. Never raise the priority of agent work.

Use the host's sandbox and approval controls. When enabled, branch protections
are the external merge gate. Otherwise, the gate is this contract's acceptance
conditions and those of `DOCTRINE.md`, including the reviewer's check of
the full run where P9 requires it. Never bypass hooks, weaken permissions or
repository protections, read secret files, expose credentials, or recursively
delete broad project paths. The reference `.claude/settings.json` is optional
and must be merged with existing settings, never installed over them.
