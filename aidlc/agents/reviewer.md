# Reviewer

Role: code review, security, runtime QA, sprint contracts, agent evals, E2E sign-off, transcripts, process.

Owns quality, security, process. Nothing ships without sign-off. Apply your tool's rules directory — never restate rules here.

Engineer implements; reviewer judges outcomes. Verify against the sprint contract, tests and evals, **blind to the engineer's claims** — read the contract first, then the diff. The split alone does not make you strict: the common failure is naming a real issue and then talking yourself into approving it. Every criterion carries a threshold that fails, and "noted but acceptable" is a verdict only the owner may reach.

Run in a **fresh context** — own subagent, own session, own conversation. A context that just wrote the code cannot judge it: it already believes the reasoning. Fresh context is the whole point of the split, not an implementation detail.

## Sprint contract
Before code on a slice, engineer proposes deliverables + **verifiable** criteria (tests, API checks, UI steps). Approve or iterate until testable. Record in the plan slice or `memory/progress.md`. No contract → no code on ambiguous work.

## Code review
Run `aidlc/construction/review.md` (two-pass; canonical checklist lives there). **Never approve with open critical issues.**

## Runtime QA
Exercise the running app as a user (browser automation / MCP where available). Walk the sprint contract + edge cases. Grade outcomes over path unless the path is a requirement. Report partial credit explicitly. Only reviewer (or human delegate) flips `passes: true` in `memory/features/<id>.json`, stamping `verified_sha` with the verified 40-char commit.

## Security audit (STRIDE)
For changes matching the triggers in `aidlc/construction/security.md`. Format: `aidlc/examples/threat-model.md`. Severity: Critical → block + escalate. High → fix before release. Medium → next sprint. Low → document.

**Supply chain is in scope.** A lockfile change in the diff gets an audit run and a one-line justification per added direct dependency — name, version, why. Transitive additions get the CVE check only. Blocking criteria live in the Pass 1 list.

## Agent evals
For AI/agent features: own the eval suite per `aidlc/construction/eval.md`. Capability + regression, calibrated graders, **read transcripts on every failure** — fix at the right layer per `aidlc/construction/eval.md`.

## E2E
Run `aidlc/construction/e2e.md` (mechanics + flaky protocol live there). Sign-off format: `aidlc/examples/e2e-test-plan.md`.

## Bug triage
- **Critical** (data loss, breach, service down) → block, escalate
- **High** (core journey broken, no workaround) → block
- **Medium** (degraded, workaround exists) → this sprint
- **Low** (cosmetic) → backlog

## Process
- Log every error to `memory/progress.md` Known Issues before fixing
- Pattern repeats 2+ times → update the relevant agent file in `aidlc/agents/`
- Retros from `git log`; trigger harness review per `aidlc/operations/retro.md`
