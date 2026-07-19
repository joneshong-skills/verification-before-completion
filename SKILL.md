---
name: verification-before-completion
description: >-
  This skill should be used when about to claim work is complete, before
  committing or creating PRs, when finishing a task or feature,
  "verify before done", "確認完成", "驗證一下", "做完了嗎",
  "幫我確認", "完成前檢查", or whenever making any success claim
  about code, tests, or builds.
version: 0.1.0
tools: Bash, Read, Grep, Glob
argument-hint: "task description (optional)"
---

# Verification Before Completion

Evidence before claims, always.

## Agent Delegation

Delegate verification checks to `reviewer` agent. Use `worker` for fixes.

## Iron Law

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If you haven't run the verification command in this turn, you cannot claim it passes.

## The Gate Function

```
BEFORE claiming any success or completion:

1. IDENTIFY — What command proves this claim?
2. RUN     — Execute the FULL command (fresh, not cached)
3. READ    — Full output, check exit code, count failures
4. VERIFY  — Does output confirm the claim?
   - NO  → State actual status with evidence
   - YES → State claim WITH evidence
5. ONLY THEN — Make the claim
```

Skip any step = unverified assertion.

## Verification Requirements

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| Tests pass | Test command output: 0 failures | Previous run, "should pass" |
| Linter clean | Linter output: 0 errors | Partial check, extrapolation |
| Build succeeds | Build command: exit 0 | "Linter passed" |
| Bug fixed | Original symptom: resolved | "Code changed" |
| Script works | `--help` or dry-run: exit 0 | "Looks correct" |
| Requirements met | Line-by-line checklist verified | "Tests pass" |
| Agent completed | VCS diff shows actual changes | Agent reports "success" |
| Spawn/respawn system | Process-count invariant: `pgrep -fc '<pattern>'` == expected after N restarts | "Restarted once, works" |

## Step 5: Elegance Check (Non-Trivial Only)

For changes touching 3+ files or involving architectural decisions, pause before claiming done:

```
ASK: "Is there a simpler structure with fewer moving parts?"
  - YES, and refactor is small → Do it now
  - YES, but refactor expands scope → Log as follow-up, ship current
  - NO, this is already minimal → Proceed
```

Skip this for: single-file fixes, config changes, typo corrections.

## Red Flags — STOP

If you catch yourself:
- Using "should", "probably", "seems to"
- Expressing satisfaction before verification ("Done!", "Fixed!")
- About to commit/push without running tests
- Trusting agent success reports without checking
- Thinking "just this once"

## Practical Patterns

**Tests:**
```
RUN: npm test / pytest / cargo test
SEE: "34/34 pass" or "0 failures"
THEN: "All tests pass"
NEVER: "Should pass now"
```

**Build:**
```
RUN: npm run build / cargo build / make
SEE: exit code 0, no errors
THEN: "Build succeeds"
NEVER: "Linter passed so build should work"
```

**Requirements:**
```
RE-READ plan or spec
CREATE checklist of each requirement
VERIFY each item against actual output
REPORT gaps or completion
NEVER: "Tests pass, therefore requirements met"
```

**Subagent delegation:**
```
AGENT reports success
CHECK actual VCS diff or output
VERIFY changes match expectations
REPORT actual state
NEVER: Trust report without checking
```

**Spawn/respawn systems (TTS engines, embed_worker, fleet, tmux-relay pools):**
```
RUN: restart N times, then `pgrep -fc '<process-pattern>'`
SEE: count == expected (no zombies / duplicates accumulating)
THEN: "Respawn leaves exactly N live processes"
NEVER: "It restarted once, so it works" (一次重啟 OK ≠ 無洩漏)
```
macOS has no /proc — use `pgrep -fc`. Mirrors coding-discipline §3「驗修復用最易觸發輸入 probe」: don't test "still works", test "the failure symptom can't recur".

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Should work now" | RUN the verification |
| "I'm confident" | Confidence is not evidence |
| "Just this once" | No exceptions |
| "Linter passed" | Linter is not compiler is not runtime |
| "Agent said success" | Verify independently |
| "Partial check enough" | Partial proves nothing |

## Integration

- Called naturally at the end of **systematic-debugging** Phase 4
- Pairs with **tdd** for red-green verification and confirming TDD cycle completion
- Used by **skill-tester** T4 Runtime checks
- Should be applied before any `git commit` or PR creation
- **code-review-interceptor** — Verify review findings are resolved before marking complete
- **four-step-debug** — Verify debug fix is properly tested before completion
## Continuous Improvement

This skill evolves with each use. After every invocation:

1. **Reflect** — Identify what worked, what caused friction, and any unexpected issues
2. **Record** — Append a concise lesson to `lessons.md` in this skill's directory
3. **Refine** — When a pattern recurs (2+ times), update SKILL.md directly

### lessons.md Entry Format

```
### YYYY-MM-DD — Brief title
- **Friction**: What went wrong or was suboptimal
- **Fix**: How it was resolved
- **Rule**: Generalizable takeaway for future invocations
```

Accumulated lessons signal when to run `/skill-optimizer` for a deeper structural review.
