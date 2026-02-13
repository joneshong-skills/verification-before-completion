# Verification Before Completion

Evidence before claims, always.

## Iron Law

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If you haven't run the verification command in this turn, you cannot claim it passes.

## Overview

This skill ensures that all success claims are backed by fresh, concrete evidence. Before claiming that code works, tests pass, builds succeed, or requirements are met, verify with actual output.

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

## Red Flags — STOP

If you catch yourself:
- Using "should", "probably", "seems to"
- Expressing satisfaction before verification
- About to commit/push without running tests
- Trusting agent success reports without checking
- Thinking "just this once"

## Integration

- Called naturally at the end of **systematic-debugging** Phase 4
- Pairs with **test-driven-development** red-green verification
- Used by **skill-tester** T4 Runtime checks
- Should be applied before any `git commit` or PR creation

---

**Version:** 0.1.0
**Tools:** Bash, Read, Grep, Glob
**License:** Standard usage rights
