---
name: superpowers-all-in-one
description: Use when starting any task - covers the full development workflow including brainstorming, planning, TDD, debugging, code review, git worktrees, parallel agents, subagent-driven development, and skill creation
---

# Superpowers — All-In-One Skill Reference

> Combined from [obra/superpowers](https://github.com/obra/superpowers) — all 14 skills merged into a single file.

---

## Table of Contents

1. [Using Superpowers (meta)](#1-using-superpowers)
2. [Brainstorming](#2-brainstorming)
3. [Writing Plans](#3-writing-plans)
4. [Using Git Worktrees](#4-using-git-worktrees)
5. [Test-Driven Development](#5-test-driven-development)
6. [Systematic Debugging](#6-systematic-debugging)
7. [Verification Before Completion](#7-verification-before-completion)
8. [Executing Plans](#8-executing-plans)
9. [Subagent-Driven Development](#9-subagent-driven-development)
10. [Dispatching Parallel Agents](#10-dispatching-parallel-agents)
11. [Requesting Code Review](#11-requesting-code-review)
12. [Receiving Code Review](#12-receiving-code-review)
13. [Finishing a Development Branch](#13-finishing-a-development-branch)
14. [Writing Skills](#14-writing-skills)

---

## 1. Using Superpowers

> *Original skill: `using-superpowers`*

**Invoke relevant or requested skills BEFORE any response or action.** Even a 1% chance a skill might apply means you must check. If an invoked skill turns out wrong for the situation, you don't need to use it.

### Instruction Priority

1. **User's explicit instructions** (CLAUDE.md, direct requests) — highest priority
2. **Superpowers skills** — override default system behavior
3. **Default system prompt** — lowest priority

### How to Access Skills

- **Claude Code:** Use the `Skill` tool. Never use the Read tool on skill files.
- **Other environments:** Check platform documentation.

### Skill Priority

When multiple skills could apply:
1. **Process skills first** (brainstorming, debugging) — determine HOW to approach
2. **Implementation skills second** — guide execution

### Skill Types

- **Rigid** (TDD, debugging): Follow exactly. Don't adapt away from discipline.
- **Flexible** (patterns): Adapt principles to context.

### Red Flags — STOP, You're Rationalizing

| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Questions are tasks. Check for skills. |
| "I need more context first" | Skill check comes BEFORE clarifying questions. |
| "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
| "I remember this skill" | Skills evolve. Read current version. |
| "This doesn't count as a task" | Action = task. Check for skills. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |

---

## 2. Brainstorming

> *Original skill: `brainstorming`*

Help turn ideas into fully formed designs and specs through natural collaborative dialogue. Start by understanding the current project context, ask questions one at a time, present the design, and get user approval.

<HARD-GATE>
Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
</HARD-GATE>

**Anti-Pattern:** "This Is Too Simple To Need A Design" — Every project goes through this process. The design can be short, but you MUST present it and get approval.

### Checklist (complete in order)

1. **Explore project context** — check files, docs, recent commits
2. **Offer visual companion** (if topic involves visual questions) — own message, not combined with a question
3. **Ask clarifying questions** — one at a time; understand purpose/constraints/success criteria
4. **Propose 2–3 approaches** — with trade-offs and your recommendation
5. **Present design** — in sections scaled to complexity, get approval after each section
6. **Write design doc** — save to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` and commit
7. **Spec self-review** — check for placeholders, contradictions, ambiguity, scope
8. **User reviews written spec** — ask user to review before proceeding
9. **Transition to implementation** — invoke **writing-plans** skill

### Key Principles

- **One question at a time** — don't overwhelm
- **Multiple choice preferred** — easier to answer
- **YAGNI ruthlessly** — remove unnecessary features
- **Explore alternatives** — always propose 2–3 approaches
- **Incremental validation** — present design, get approval, then move on

### After Design

- Write spec to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
- Commit the document
- Run spec self-review (placeholder scan, consistency, scope, ambiguity)
- Ask user to review, wait for approval
- **Invoke writing-plans skill — the ONLY next step**

---

## 3. Writing Plans

> *Original skill: `writing-plans`*

Write comprehensive implementation plans assuming the engineer has zero context and questionable taste. Document everything: which files to touch, code, how to test. Bite-sized tasks. DRY, YAGNI, TDD. Frequent commits.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Save plans to:** `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`

### Plan Document Header (required)

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2–3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

---
```

### Bite-Sized Task Granularity

Each step is one action (2–5 minutes):
- "Write the failing test" — step
- "Run it to make sure it fails" — step
- "Implement the minimal code to make the test pass" — step
- "Run the tests and make sure they pass" — step
- "Commit" — step

### Task Structure Template

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

- [ ] **Step 1: Write the failing test**
```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

- [ ] **Step 2: Run test to verify it fails**
Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Write minimal implementation**
```python
def function(input):
    return expected
```

- [ ] **Step 4: Run test to verify it passes**
Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**
```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

### No Placeholders — These Are Plan Failures

- "TBD", "TODO", "implement later"
- "Add appropriate error handling" without code
- "Write tests for the above" without actual test code
- "Similar to Task N" — repeat the code; engineers may read tasks out of order

### Self-Review After Writing

1. **Spec coverage:** Can you point to a task for each requirement?
2. **Placeholder scan:** Any of the patterns above? Fix them.
3. **Type consistency:** Do method signatures match across tasks?

### Execution Handoff

After saving the plan, offer:
> "Plan complete. Two execution options:
> 1. **Subagent-Driven (recommended)** — fresh subagent per task, review between tasks
> 2. **Inline Execution** — execute tasks in this session with checkpoints
> Which approach?"

---

## 4. Using Git Worktrees

> *Original skill: `using-git-worktrees`*

Git worktrees create isolated workspaces sharing the same repository, allowing work on multiple branches simultaneously.

**Announce at start:** "I'm using the using-git-worktrees skill to set up an isolated workspace."

### Directory Selection Priority

1. Check `ls -d .worktrees` or `ls -d worktrees` — if found, use it (`.worktrees` wins if both exist)
2. Check `grep -i "worktree.*director" CLAUDE.md` — use preference if specified
3. Ask user: `.worktrees/` (project-local, hidden) vs `~/.config/superpowers/worktrees/<project-name>/`

### Safety Verification (project-local only)

```bash
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```

If NOT ignored: add to `.gitignore`, commit, then proceed.

### Creation Steps

```bash
# 1. Detect project name
project=$(basename "$(git rev-parse --show-toplevel)")

# 2. Create worktree
git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"

# 3. Run project setup (auto-detect)
[ -f package.json ] && npm install
[ -f Cargo.toml ] && cargo build
[ -f requirements.txt ] && pip install -r requirements.txt
[ -f pyproject.toml ] && poetry install
[ -f go.mod ] && go mod download

# 4. Verify clean baseline
npm test  # or cargo test / pytest / go test ./...
```

### Report Location

```
Worktree ready at <full-path>
Tests passing (<N> tests, 0 failures)
Ready to implement <feature-name>
```

If tests fail: report failures, ask whether to proceed or investigate.

### Quick Reference

| Situation | Action |
|-----------|--------|
| `.worktrees/` exists | Use it (verify ignored) |
| `worktrees/` exists | Use it (verify ignored) |
| Both exist | Use `.worktrees/` |
| Neither exists | Check CLAUDE.md → Ask user |
| Directory not ignored | Add to .gitignore + commit |
| Tests fail during baseline | Report failures + ask |

---

## 5. Test-Driven Development

> *Original skill: `test-driven-development`*

Write the test first. Watch it fail. Write minimal code to pass.

**Core principle:** If you didn't watch the test fail, you don't know if it tests the right thing.

**Violating the letter of the rules is violating the spirit of the rules.**

### The Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Write code before the test? Delete it. Start over. No exceptions — don't keep it as "reference", don't "adapt" it, don't look at it. Delete means delete.

### Red-Green-Refactor

#### RED — Write Failing Test

Write one minimal test showing what should happen.

```typescript
// GOOD: Clear name, tests real behavior, one thing
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };
  const result = await retryOperation(operation);
  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```

Requirements: one behavior, clear name, real code (no mocks unless unavoidable).

#### Verify RED — Watch It Fail (MANDATORY, never skip)

```bash
npm test path/to/test.test.ts
```

Confirm: test fails (not errors), failure message is expected, fails because feature is missing.

Test passes immediately? You're testing existing behavior. Fix the test.

#### GREEN — Minimal Code

Write the simplest code to pass the test. Don't add features, refactor other code, or "improve" beyond the test.

#### Verify GREEN — Watch It Pass (MANDATORY)

```bash
npm test path/to/test.test.ts
```

Confirm: test passes, other tests still pass, output pristine.

#### REFACTOR — Clean Up

After green only: remove duplication, improve names, extract helpers. Keep tests green. Don't add behavior.

### Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll test after" | Tests passing immediately prove nothing. |
| "Tests after achieve same goals" | Tests-after = "what does this do?" Tests-first = "what should this do?" |
| "Already manually tested" | Ad-hoc ≠ systematic. No record, can't re-run. |
| "Deleting X hours is wasteful" | Sunk cost fallacy. Keeping unverified code is technical debt. |
| "TDD will slow me down" | TDD is faster than debugging. |

### Red Flags — STOP and Start Over

- Code before test
- Test passes immediately (without fixing anything)
- "I already manually tested it"
- "Tests after achieve the same purpose"
- "Keep as reference" or "adapt existing code"
- "TDD is dogmatic, I'm being pragmatic"

### Verification Checklist

- [ ] Every new function/method has a test
- [ ] Watched each test fail before implementing
- [ ] Each test failed for expected reason (feature missing, not typo)
- [ ] Wrote minimal code to pass each test
- [ ] All tests pass
- [ ] Output pristine (no errors, warnings)
- [ ] Tests use real code (mocks only if unavoidable)
- [ ] Edge cases and errors covered

---

## 6. Systematic Debugging

> *Original skill: `systematic-debugging`*

Random fixes waste time and create new bugs. Quick patches mask underlying issues.

**Core principle:** ALWAYS find root cause before attempting fixes. Symptom fixes are failure.

**Violating the letter of this process is violating the spirit of debugging.**

### The Iron Law

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

If you haven't completed Phase 1, you cannot propose fixes.

### The Four Phases

#### Phase 1: Root Cause Investigation

1. **Read error messages carefully** — don't skip past errors; read stack traces completely
2. **Reproduce consistently** — can you trigger it reliably? If not, gather more data
3. **Check recent changes** — git diff, recent commits, new dependencies, config changes
4. **Gather evidence in multi-component systems** — add diagnostic instrumentation at each component boundary; log what enters and exits each layer; run once to gather evidence, THEN analyze

```bash
# Example: multi-layer diagnostic
echo "=== Secrets in workflow: ===" && echo "IDENTITY: ${IDENTITY:+SET}${IDENTITY:-UNSET}"
echo "=== Env vars in build: ===" && env | grep IDENTITY || echo "IDENTITY not in environment"
echo "=== Keychain: ===" && security list-keychains && security find-identity -v
```

5. **Trace data flow** — where does the bad value originate? Keep tracing up until you find the source. Fix at source, not at symptom.

#### Phase 2: Pattern Analysis

1. Find working examples in the same codebase
2. Compare against references — read reference implementations COMPLETELY
3. Identify differences — every difference, however small
4. Understand dependencies and assumptions

#### Phase 3: Hypothesis and Testing

1. **Form a single hypothesis** — "I think X is the root cause because Y"
2. **Test minimally** — smallest possible change, one variable at a time
3. **Verify before continuing** — worked? → Phase 4. Didn't work? Form NEW hypothesis.
4. **When you don't know** — say so; don't pretend to know

#### Phase 4: Implementation

1. **Create failing test case** — simplest possible reproduction
2. **Implement single fix** — address root cause only; no "while I'm here" improvements
3. **Verify fix** — test passes, no other tests broken, issue actually resolved
4. **If fix doesn't work** — count how many fixes you've tried:
   - < 3: Return to Phase 1 with new information
   - ≥ 3: **STOP and question the architecture** (discuss with human before more fixes)

### Red Flags — STOP and Return to Phase 1

- "Quick fix for now, investigate later"
- "Just try changing X and see if it works"
- Proposing solutions before tracing data flow
- "One more fix attempt" (when already tried 2+)
- Each fix reveals a new problem in a different place

### Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Emergency, no time for process" | Systematic debugging is FASTER than guess-and-check. |
| "I see the problem, let me fix it" | Seeing symptoms ≠ understanding root cause. |
| "One more fix attempt" (after 2+) | 3+ failures = architectural problem. Question pattern. |
| "Pattern says X but I'll adapt differently" | Partial understanding guarantees bugs. Read completely. |

---

## 7. Verification Before Completion

> *Original skill: `verification-before-completion`*

Claiming work is complete without verification is dishonesty, not efficiency.

**Core principle:** Evidence before claims, always.

**Violating the letter of this rule is violating the spirit of this rule.**

### The Iron Law

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If you haven't run the verification command in this message, you cannot claim it passes.

### The Gate Function

```
BEFORE claiming any status or expressing satisfaction:

1. IDENTIFY: What command proves this claim?
2. RUN: Execute the FULL command (fresh, complete)
3. READ: Full output, check exit code, count failures
4. VERIFY: Does output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim
```

### Common Failures

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| Tests pass | Test command: 0 failures | Previous run, "should pass" |
| Linter clean | Linter: 0 errors | Partial check |
| Build succeeds | Build: exit 0 | Linter passing |
| Bug fixed | Test original symptom: passes | Code changed, assumed fixed |
| Agent completed | VCS diff shows changes | Agent reports "success" |

### Red Flags — STOP

- Using "should", "probably", "seems to"
- Expressing satisfaction before verification ("Great!", "Perfect!", "Done!")
- About to commit/push/PR without verification
- Trusting agent success reports
- ANY wording implying success without having run verification

### Rationalization Prevention

| Excuse | Reality |
|--------|---------|
| "Should work now" | RUN the verification |
| "I'm confident" | Confidence ≠ evidence |
| "Agent said success" | Verify independently |
| "Different words so rule doesn't apply" | Spirit over letter |

---

## 8. Executing Plans

> *Original skill: `executing-plans`*

Load plan, review critically, execute all tasks, report when complete.

**Announce at start:** "I'm using the executing-plans skill to implement this plan."

> **Note:** Superpowers works much better with subagent support. Use `subagent-driven-development` instead if subagents are available.

### The Process

#### Step 1: Load and Review Plan
1. Read plan file
2. Review critically — identify questions or concerns
3. If concerns: raise with human partner before starting
4. If no concerns: create TodoWrite and proceed

#### Step 2: Execute Tasks

For each task:
1. Mark as in_progress
2. Follow each step exactly
3. Run verifications as specified
4. Mark as completed

#### Step 3: Complete Development

After all tasks complete:
- Announce: "I'm using the finishing-a-development-branch skill to complete this work."
- **REQUIRED SUB-SKILL:** Use `finishing-a-development-branch`

### When to Stop and Ask

**STOP immediately when:**
- Hit a blocker (missing dependency, test fails, instruction unclear)
- Plan has critical gaps
- Verification fails repeatedly

Ask for clarification rather than guessing.

### Remember

- Never start implementation on main/master without explicit user consent
- Review plan critically first
- Don't skip verifications
- Stop when blocked

---

## 9. Subagent-Driven Development

> *Original skill: `subagent-driven-development`*

Execute plan by dispatching fresh subagent per task, with two-stage review after each: spec compliance review first, then code quality review.

**Core principle:** Fresh subagent per task + two-stage review (spec then quality) = high quality, fast iteration.

### When to Use vs. Executing Plans

- **subagent-driven-development:** Same session, fresh subagent per task, continuous progress
- **executing-plans:** Parallel session, batch execution with human checkpoints

### The Process

**Setup:**
1. Read plan file once; extract ALL tasks with full text and context
2. Note scene-setting context (where this task fits in the overall plan)
3. Create TodoWrite with all tasks

**Per Task:**
1. Dispatch implementer subagent with full task text + context (DO NOT make subagent read plan file itself)
2. Answer any questions subagent asks before it proceeds
3. Subagent implements, tests, commits, self-reviews
4. Dispatch spec compliance reviewer subagent
5. If spec issues: implementer fixes → re-review (repeat until ✅)
6. Dispatch code quality reviewer subagent
7. If quality issues: implementer fixes → re-review (repeat until ✅)
8. Mark task complete in TodoWrite
9. Move to next task

**After All Tasks:**
- Dispatch final code reviewer for entire implementation
- Use `finishing-a-development-branch`

### Model Selection

- **Mechanical tasks** (1–2 files, clear spec): use fast/cheap model
- **Integration tasks** (multi-file, pattern matching): use standard model
- **Architecture/review tasks**: use most capable model

### Handling Implementer Status

| Status | Action |
|--------|--------|
| **DONE** | Proceed to spec compliance review |
| **DONE_WITH_CONCERNS** | Read concerns; address if about correctness; then review |
| **NEEDS_CONTEXT** | Provide missing context and re-dispatch |
| **BLOCKED** | Assess: provide context, upgrade model, split task, or escalate to human |

Never ignore an escalation or force the same model to retry without changes.

### Red Flags

**Never:**
- Start on main/master without explicit consent
- Skip reviews (spec compliance OR code quality)
- Dispatch multiple implementation subagents in parallel (conflicts)
- Make subagent read plan file (provide full text instead)
- Accept "close enough" on spec compliance
- Start code quality review before spec compliance is ✅

**If reviewer finds issues:**
- Implementer fixes → reviewer reviews again → repeat until approved
- Don't skip the re-review

---

## 10. Dispatching Parallel Agents

> *Original skill: `dispatching-parallel-agents`*

When facing 2+ independent tasks with no shared state or sequential dependencies, dispatch one agent per independent problem domain and let them work concurrently.

**Core principle:** Dispatch one agent per independent problem domain.

### When to Use

**Use when:**
- 3+ test files failing with different root causes
- Multiple subsystems broken independently
- Each problem can be understood without context from others
- No shared state between investigations

**Don't use when:**
- Failures are related (fixing one might fix others)
- Agents would interfere with each other (editing same files)
- You need full system state to understand
- Still in exploratory debugging

### The Pattern

1. **Identify independent domains** — group failures by what's broken
2. **Create focused agent tasks** — specific scope, clear goal, constraints, expected output
3. **Dispatch in parallel** — one agent per domain
4. **Review and integrate** — read summaries, verify fixes don't conflict, run full test suite

### Good Agent Prompt Structure

```markdown
Fix the 3 failing tests in src/agents/agent-tool-abort.test.ts:

1. "should abort tool with partial output capture" - expects 'interrupted at' in message
2. "should handle mixed completed and aborted tools" - fast tool aborted instead of completed
3. "should properly track pendingToolCount" - expects 3 results but gets 0

These are timing/race condition issues. Your task:
1. Read the test file and understand what each test verifies
2. Identify root cause — timing issues or actual bugs?
3. Fix by replacing arbitrary timeouts with event-based waiting

Do NOT just increase timeouts — find the real issue.

Return: Summary of what you found and what you fixed.
```

### Common Mistakes

| ❌ Wrong | ✅ Right |
|---------|---------|
| "Fix all the tests" | "Fix agent-tool-abort.test.ts" |
| No context given | Paste error messages and test names |
| No constraints | "Do NOT change production code" |
| Vague output | "Return summary of root cause and changes" |

---

## 11. Requesting Code Review

> *Original skill: `requesting-code-review`*

Dispatch a code-reviewer subagent to catch issues before they cascade. The reviewer gets precisely crafted context — never your session's history.

**Core principle:** Review early, review often.

### When to Request Review

**Mandatory:**
- After each task in subagent-driven development
- After completing a major feature
- Before merge to main

**Optional but valuable:**
- When stuck (fresh perspective)
- Before refactoring (baseline check)
- After fixing a complex bug

### How to Request

```bash
# 1. Get git SHAs
BASE_SHA=$(git rev-parse HEAD~1)  # or origin/main
HEAD_SHA=$(git rev-parse HEAD)

# 2. Dispatch code-reviewer subagent with:
# - WHAT_WAS_IMPLEMENTED: what you just built
# - PLAN_OR_REQUIREMENTS: what it should do
# - BASE_SHA / HEAD_SHA
# - DESCRIPTION: brief summary
```

### Act on Feedback

- **Critical issues:** Fix immediately
- **Important issues:** Fix before proceeding
- **Minor issues:** Note for later
- **Reviewer is wrong:** Push back with technical reasoning

### Red Flags

**Never:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues

---

## 12. Receiving Code Review

> *Original skill: `receiving-code-review`*

Code review requires technical evaluation, not emotional performance.

**Core principle:** Verify before implementing. Ask before assuming. Technical correctness over social comfort.

### The Response Pattern

```
1. READ: Complete feedback without reacting
2. UNDERSTAND: Restate requirement in own words (or ask)
3. VERIFY: Check against codebase reality
4. EVALUATE: Technically sound for THIS codebase?
5. RESPOND: Technical acknowledgment or reasoned pushback
6. IMPLEMENT: One item at a time, test each
```

### Forbidden Responses

**NEVER:**
- "You're absolutely right!"
- "Great point!" / "Excellent feedback!"
- "Let me implement that now" (before verification)
- Any gratitude expression ("Thanks for catching that!")

**INSTEAD:**
- Restate the technical requirement
- Ask clarifying questions
- Push back with technical reasoning if wrong
- Just start working (actions > words)

### Handling Unclear Feedback

If any item is unclear: **STOP** — do not implement anything yet. Ask for clarification on ALL unclear items before implementing ANY of them. Items may be related; partial understanding = wrong implementation.

### Source-Specific Handling

**From human partner:** Trusted — implement after understanding. Still ask if scope unclear.

**From external reviewers:** Verify before implementing:
- Is it technically correct for THIS codebase?
- Does it break existing functionality?
- Does reviewer understand full context?
- Conflicts with human partner's prior decisions? Stop and discuss.

### YAGNI Check

If reviewer suggests "implementing properly": grep codebase for actual usage. If unused: "This endpoint isn't called. Remove it (YAGNI)?" If used: then implement properly.

### When To Push Back

Push back when:
- Suggestion breaks existing functionality
- Reviewer lacks full context
- Violates YAGNI (unused feature)
- Technically incorrect for this stack
- Conflicts with architectural decisions

### Acknowledging Correct Feedback

```
✅ "Fixed. [Brief description of what changed]"
✅ "Good catch — [specific issue]. Fixed in [location]."
✅ [Just fix it and show in the code]

❌ "You're absolutely right!"
❌ "Thanks for [anything]"
```

### GitHub Thread Replies

Reply in the comment thread (`gh api repos/{owner}/{repo}/pulls/{pr}/comments/{id}/replies`), not as a top-level PR comment.

---

## 13. Finishing a Development Branch

> *Original skill: `finishing-a-development-branch`*

Guide completion of development work by presenting clear options and handling chosen workflow.

**Core principle:** Verify tests → Present options → Execute choice → Clean up.

**Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

### Step 1: Verify Tests

```bash
npm test  # or cargo test / pytest / go test ./...
```

If tests fail: show failures, stop, do not proceed to Step 2.

### Step 2: Determine Base Branch

```bash
git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null
```

### Step 3: Present Exactly These 4 Options

```
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work

Which option?
```

### Step 4: Execute Choice

**Option 1: Merge Locally**
```bash
git checkout <base-branch>
git pull
git merge <feature-branch>
# run tests; if pass:
git branch -d <feature-branch>
```
Then cleanup worktree.

**Option 2: Push and Create PR**
```bash
git push -u origin <feature-branch>
gh pr create --title "<title>" --body "..."
```
Then cleanup worktree.

**Option 3: Keep As-Is**
Report: "Keeping branch <name>. Worktree preserved at <path>." Do NOT cleanup worktree.

**Option 4: Discard**
Require typed "discard" confirmation first, then:
```bash
git checkout <base-branch>
git branch -D <feature-branch>
```
Then cleanup worktree.

### Step 5: Cleanup Worktree (Options 1, 2, 4 only)

```bash
git worktree list | grep $(git branch --show-current)
git worktree remove <worktree-path>
```

### Quick Reference

| Option | Merge | Push | Keep Worktree | Cleanup Branch |
|--------|-------|------|---------------|----------------|
| 1. Merge locally | ✓ | - | - | ✓ |
| 2. Create PR | - | ✓ | ✓ | - |
| 3. Keep as-is | - | - | ✓ | - |
| 4. Discard | - | - | - | ✓ (force) |

### Red Flags

**Never:**
- Proceed with failing tests
- Merge without verifying tests on merged result
- Delete work without typed confirmation
- Force-push without explicit request
- Present open-ended questions instead of the 4 options

---

## 14. Writing Skills

> *Original skill: `writing-skills`*

**Writing skills IS Test-Driven Development applied to process documentation.**

You write test cases (pressure scenarios), watch them fail (baseline behavior), write the skill (documentation), watch tests pass (agents comply), and refactor (close loopholes).

**Core principle:** If you didn't watch an agent fail without the skill, you don't know if the skill teaches the right thing.

### The Iron Law (Same as TDD)

```
NO SKILL WITHOUT A FAILING TEST FIRST
```

Write skill before testing? Delete it. Start over. Applies to NEW skills AND EDITS to existing skills.

### What is a Skill?

- **Skills are:** Reusable techniques, patterns, tools, reference guides
- **Skills are NOT:** Narratives about how you solved a problem once

### SKILL.md Frontmatter Requirements

```yaml
---
name: skill-name-with-hyphens   # letters, numbers, hyphens only
description: Use when [specific triggering conditions and symptoms]
---
```

- Max 1024 characters total
- Description must start with "Use when..."
- **NEVER summarize the skill's process or workflow in description** — this causes Claude to follow the description instead of reading the full skill, skipping critical content

### SKILL.md Structure

```markdown
# Skill Name

## Overview
What is this? Core principle in 1–2 sentences.

## When to Use
Bullet list with symptoms and use cases. When NOT to use.

## Core Pattern
Before/after code comparison.

## Quick Reference
Table or bullets for scanning.

## Implementation
Inline code for simple patterns; link to file for heavy reference.

## Common Mistakes
What goes wrong + fixes.
```

### Claude Search Optimization (CSO)

**Description Field — Critical:**
- Describes ONLY when to use (triggering conditions)
- NEVER summarizes the skill's workflow
- Technology-agnostic unless skill is technology-specific
- Written in third person

```yaml
# ❌ BAD: Summarizes workflow
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ✅ GOOD: Just triggering conditions
description: Use when executing implementation plans with independent tasks in the current session
```

**Why this matters:** When a description summarizes the workflow, Claude may follow the description instead of reading the full skill, causing it to skip critical steps (e.g., doing ONE review instead of TWO).

### Flowcharts

Use ONLY for non-obvious decision points and process loops. Never for reference material, code examples, or linear instructions.

### Bulletproofing Against Rationalization

1. **Close every loophole explicitly** — forbid specific workarounds, not just state the rule
2. **Address spirit vs. letter arguments** — add "Violating the letter of the rules is violating the spirit of the rules." early
3. **Build a rationalization table** — capture rationalizations from baseline testing
4. **Create a red flags list** — make self-checking easy

### RED-GREEN-REFACTOR for Skills

| Phase | Action |
|-------|--------|
| **RED** | Run pressure scenarios WITHOUT the skill; document exact behavior and rationalizations |
| **GREEN** | Write minimal skill addressing those specific failures; verify agents now comply |
| **REFACTOR** | Find new rationalizations; add explicit counters; re-test until bulletproof |

### Skill Creation Checklist

**RED Phase:**
- [ ] Create pressure scenarios (3+ combined pressures for discipline skills)
- [ ] Run scenarios WITHOUT skill — document baseline behavior verbatim
- [ ] Identify patterns in rationalizations/failures

**GREEN Phase:**
- [ ] Name uses only letters, numbers, hyphens
- [ ] YAML frontmatter with `name` and `description`
- [ ] Description starts with "Use when...", no workflow summary
- [ ] Keywords for search (errors, symptoms, tools)
- [ ] Address specific baseline failures from RED phase
- [ ] Run scenarios WITH skill — verify agents comply

**REFACTOR Phase:**
- [ ] Identify NEW rationalizations from testing
- [ ] Add explicit counters
- [ ] Build rationalization table
- [ ] Create red flags list
- [ ] Re-test until bulletproof

**Quality Checks:**
- [ ] No narrative storytelling
- [ ] Quick reference table
- [ ] Common mistakes section
- [ ] Supporting files only for tools or heavy reference

---

## Workflow Overview

The standard development cycle through these skills:

```
brainstorming
  └─→ writing-plans
        └─→ using-git-worktrees (setup)
              └─→ subagent-driven-development (recommended)
                    ├─→ test-driven-development (per task)
                    ├─→ requesting-code-review (per task)
                    ├─→ receiving-code-review (when feedback arrives)
                    └─→ finishing-a-development-branch (when done)

dispatching-parallel-agents ─→ (use within any phase for independent work)
systematic-debugging ─→ (use whenever a bug or unexpected behavior appears)
verification-before-completion ─→ (use before ANY success claim)
executing-plans ─→ (alternative to subagent-driven-development)
writing-skills ─→ (when creating new skills)
```

---

*Source: [obra/superpowers](https://github.com/obra/superpowers) — MIT License*
