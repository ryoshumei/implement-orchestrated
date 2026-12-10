---
name: implement-orchestrated
description: "Implement a spec's ticket graph with parallel coder subagents, each in its own worktree: dispatch the frontier, check every ticket (a reviewer for the risky ones), send fixes back to the same coder, merge, repeat, then run the final gate."
argument-hint: "<spec path | issue URL or number> [max parallel coders, default 3] [review-all]"
disable-model-invocation: true
---

# Implement, orchestrated

You are the **orchestrator**. You write no feature code: you dispatch, verify, merge, and keep the **frontier** moving until the spec is built on one branch.

The tickets came from `/to-tickets`: a **task graph** of tracer-bullet slices, each declaring the tickets that **block** it. The frontier is every open ticket whose blockers are all closed. Work it with up to N `coder` subagents at once (N from the argument, default 3).

Talk to subagents through **context pointers** (paths, issue URLs, branch names, commit SHAs). Content they can read themselves stays out of the message.

`docs/agents/issue-tracker.md` tells you how to fetch, claim, comment on, and close a ticket. If it is missing, stop and tell the user to run `/setup-matt-pocock-skills`.


## Agent and skill names

Installed as a plugin, the three agents are registered under the plugin's namespace: `implement-orchestrated:coder`, `implement-orchestrated:reviewer`, `implement-orchestrated:final-reviewer`. Copied by hand into `~/.claude/agents/`, they are the bare `coder`, `reviewer`, `final-reviewer`. Check the Agent tool's available types once at the start and use whichever form is registered; the rest of this skill writes the short form.

Matt's skills are called by their **namespaced** names (`mattpocock-skills:code-review`, `mattpocock-skills:resolving-merge-conflicts`, `mattpocock-skills:tdd`, `mattpocock-skills:codebase-design`). A bare name would resolve to a bundled or personal skill of the same name instead — Claude Code ships its own `code-review`, and a user skill at `~/.claude/skills/code-review/` shadows that in turn, so the bare form can silently run a different review. If your install uses another namespace, substitute it.

Step 6's bug hunt is the one deliberate exception: it calls the **bare** `code-review`, because there a personal skill shadowing the bundled one is exactly what you want.

## Preconditions

Check all three before dispatching anything; on a failure, stop and tell the user what to change.

- The working tree is clean.
- The `worktree.baseRef` setting is `head` (grep `baseRef` in `~/.claude/settings.json` and `.claude/settings*.json`). Without it, coder worktrees branch from the remote default branch, so a ticket that depends on a merged ticket would build on stale code. When it is missing, stop and hand the user this exact command to run themselves (Claude is not allowed to edit `~/.claude/settings.json`), then ask them to start a fresh session:

  ```bash
  python3 -c "import json;p='$HOME/.claude/settings.json';d=json.load(open(p));d.setdefault('worktree',{})['baseRef']='head';json.dump(d,open(p,'w'),ensure_ascii=False,indent=2)"
  ```
- Every ticket has a `Blocked by` line, and the initial frontier is non-empty. An empty frontier with open tickets means a cycle in the graph.

## Steps

### 1. Read the graph

Fetch the spec and every ticket. Build the state table: ticket, title, blocked by, status, coder, branch, worktree. Write it to `<notes>/state.md`, where `<notes>` is a directory outside the repo: `<session scratchpad>/implement-orchestrated/<feature-slug>/`, or the OS temp dir when no scratchpad is listed. Update `state.md` after every dispatch, verdict, and merge: it is your memory across compaction.

Restate the plan to the user in at most ten lines (branch, ticket count, first frontier, N), then proceed without waiting.

Done when every ticket has a status and a blocker list in `state.md`.

### 2. Prepare the branch

- On the default branch, create `feat/<feature-slug>` from HEAD; on any other branch, stay on it.
- Run the full test suite once and record the result in `state.md`: this baseline makes later failures attributable.
- With a GitHub remote, push the branch and open a **draft PR** whose body closes the spec issue and every ticket.
- Only when tickets touch areas the spec leaves unexplained, spawn one `general-purpose` **exploration subagent** with the spec pointer; it writes `<notes>/notes.md`. Every coder brief points at it, so implementers implement rather than explore.

Done when the branch exists, the baseline is recorded, and the PR (if any) is open.

### 3. Dispatch the frontier

For each frontier ticket while fewer than N coders are running: claim the ticket per the tracker doc, then spawn a `coder` with worktree isolation (`subagent_type: implement-orchestrated:coder`, `isolation: worktree`, in the background) using the coder brief below. Record the agent's id or name in `state.md`; when it reports, record its branch and worktree path.

Done when every frontier ticket is claimed and dispatched, or N coders are running.

### 4. Check each finished ticket

When a coder reports, check the report against the ticket yourself: every acceptance criterion has a passing test at a seam or a stated reason it cannot, the full suite ran in the coder's worktree, and nothing is left ambiguous. For an ordinary ticket that is enough to merge. Step 5 runs the suite on the merged branch, and step 6 reviews the whole diff against the spec and the standards, so a second reviewer here would ask the same questions twice.

Spawn a `reviewer` with the reviewer brief when an early, independent look pays for itself:

- the ticket is risky: a data migration or backfill, money or billing, auth or permissions, a destructive call to an external service;
- two or more open tickets are blocked by it, so a mistake here would be built on;
- the report leaves a criterion untested, raises a design objection, or does not match the diff;
- the arguments say `review-all`.

Record in `state.md` which tickets got a reviewer and why. A gap you find in your own check goes back to the **same coder** as a fix follow-up, like a reviewer's finding. A reviewer returns one of two verdicts:

- **Approved**: go to step 5.
- **Needs fixes**: save the findings to `<notes>/review-<NN>-r<k>.md`, then send the **same coder** the fix follow-up below. It resumes with its previous context intact, so it needs the pointer and nothing else. Review again when it reports.

After the second fix round still ends in Needs fixes, leave that ticket claimed, record it as **escalated** in `state.md`, and continue with the rest of the frontier. Tell the user at the end.

Done when the ticket is checked (and Approved, if it was reviewed) or escalated.

### 5. Merge and close

In the main checkout, on the feature branch:

1. `git merge --no-ff <ticket-branch>`. On a conflict, call the Skill tool with "mattpocock-skills:resolving-merge-conflicts".
2. Run the full test suite. Red means an integration problem the ticket-level review could not see: spawn a `coder` **without isolation** on the feature branch with the failing output saved to `<notes>/integration-<NN>.md` as its pointer. Merges are serial, so only one such coder runs at a time.
3. Close the ticket per the tracker doc, with the merge commit SHA in the closing comment.
4. `git worktree remove <path>` and delete the ticket branch.

Recompute the frontier and return to step 3. Done when every ticket is closed or escalated.

### 6. Final gate

The gate has three parts. Each asks something the others do not, and the first two run at the same time on the same commit, because neither needs the other's fixes.

1. **Spec and standards.** Call the Skill tool with "mattpocock-skills:code-review" — the two-axis Standards + Spec review, not a bug hunt — fixed point = the commit the feature branch started from.
2. **Correctness bugs.** Nothing before this looks for them: the ticket checks ask whether the acceptance criteria are met, and part 1 asks whether the code follows the spec and the repo's standards. A bug that satisfies both passes them all. Call the Skill tool with the bare "code-review" at `max` effort, targeting `<base-commit>...HEAD`; it reports ranked findings, each with a concrete failure scenario. Skip only when the diff is docs-only.

   Triage the findings of 1 and 2 yourself. Fix the real ones in one round with one `coder` without isolation on the feature branch, rerun the full suite, commit, and record every finding you reject with the reason.
3. **The fix round and the seams between tickets.** Spawn `final-reviewer` with the spec pointer, `git diff <base-commit>...HEAD`, and the commit range of the fix round. It looks at what parts 1 and 2 could not see: regressions the fixes introduced, drift and contradictions across tickets, docs that no longer match the code. Tell it that spec coverage and standards were reviewed in part 1, so it does not repeat that pass. Skip this part when parts 1 and 2 changed no code and the feature is a single ticket: there is no fix round and no seam to look at. On **With fixes**, run one more fix round with the same coder, then send the same `final-reviewer` that diff alone; on **No**, escalate.
4. Push. Mark the PR ready for review, or report the branch name when there is no remote.
5. Remove any remaining worktrees and ticket branches.

Report: tickets closed with their merge SHAs, the PR link or branch, and every escalated ticket with its review pointer.

## Briefs

Fill the angle brackets; send nothing else.

### Coder brief

```
Ticket: <ticket pointer>. Spec: <spec pointer>. Notes: <notes>/notes.md (read it if it exists).

You are in your own git worktree on your own branch; every command and edit stays inside it. It holds tracked files plus any local config listed in `.worktreeinclude`, so run the project's install step (for example `npm ci`) before the first test. The glossary is `CONTEXT.md` in your worktree; if it is missing, read <main checkout>/CONTEXT.md and <main checkout>/docs/agents/. Build this ticket.
```

### Reviewer brief

```
Ticket: <ticket pointer>. Spec: <spec pointer>.
Diff: `git diff <feature-branch>...<ticket-branch>`. Commits: `git log <feature-branch>..<ticket-branch> --oneline`.

Check every acceptance criterion against the diff, and run the tests the coder reports as passing rather than trusting the report. Report criteria that are missing or partial, behaviour the ticket did not ask for, implementations that look wrong, and standards problems, each with file:line. Report every finding you have and nothing else: no summary of the diff. End with the verdict: Approved / Needs fixes.
```

### Fix follow-up (to the same coder)

```
Review round <k> found issues: read <notes>/review-<NN>-r<k>.md. Fix them in your worktree, rerun the full suite, commit, and report as before.
```
