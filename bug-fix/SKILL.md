---
name: bug-fix
description: >
  Structured bug-fixing workflow for Swift iOS/macOS projects. Guides you through clarifying the
  problem, investigating root causes, writing a failing test, fixing the defect, and verifying the
  fix. Use when the user reports a crash, unexpected behavior, UI glitch, data loss, wrong output,
  performance issue, or any defect in existing code.
---

# Bug Fix — Swift iOS/macOS

This skill turns bug reports into verified fixes through a disciplined workflow: clarify the problem, find the root cause, prove the bug with a failing test, fix it, and confirm nothing else broke. The goal is permanent fixes — no band-aids, no workarounds that paper over the real issue.

## Why this workflow matters

Jumping straight to code changes when a bug report is ambiguous leads to fixes that address symptoms rather than causes. Asking questions up front — even when you think you know the answer — prevents wasted effort and ensures you and the user share the same understanding of what "fixed" looks like.

---

## Phase 1: Understand the bug

Before touching any code, build a clear mental model of the problem. Read the user's description carefully and identify what you know, what you assume, and what is ambiguous.

### Calibrate your depth

Not every bug report needs the same level of questioning. Match your response to the clarity of the report:

- **Vague report** ("it crashes sometimes", "the UI looks wrong") — ask for reproduction steps, expected vs actual behavior, and environment before investigating anything.
- **Partial report** (specific symptom but missing steps or context) — ask targeted questions about the gaps, then begin investigation in parallel where you can.
- **Detailed report** (exact steps, file/line reference, stack trace, expected vs actual) — acknowledge the report, state any assumptions you're making, and move directly to Phase 2. Don't ask questions the user has already answered.

The goal is to avoid two failure modes: asking so many questions that you slow down a user who gave you everything, or charging ahead on a vague report and fixing the wrong thing.

### Gather reproduction steps

If the report is vague or partial, ask the user for concrete steps to reproduce the bug. Vague descriptions like "it crashes sometimes" or "the UI looks wrong" are not actionable — you need specifics.

What you need to know:
- **Exact steps** to trigger the bug (screen, action, input, sequence)
- **Expected behavior** — what should happen
- **Actual behavior** — what happens instead (crash, wrong output, UI glitch, etc.)
- **Environment** — iOS or macOS, OS version, device/simulator, relevant settings
- **Frequency** — always, sometimes, only under certain conditions

If the reproduction steps contain any ambiguity, ask immediately — do not proceed with assumptions. For example:
- "Tap the button" — which button? Which screen?
- "Enter some text" — what text exactly? Does content matter?
- "It shows the wrong value" — what value appears, and what should appear?

### Clarify assumptions

As you read the bug report, you will form assumptions about the intended behavior. State these assumptions explicitly and ask the user to confirm before continuing. This is especially important when:
- The correct behavior is not obvious from the code alone
- Business logic is involved (validation rules, display formatting, state transitions)
- The bug could be interpreted as "working as designed" by someone unfamiliar with the requirements
- Multiple behaviors could be considered "correct"

**Example:** "I see the view reloads when the user backgrounds the app. I'm assuming the expected behavior is that it should preserve its state — is that right, or should it intentionally reload?"

### Flag related issues

During investigation, you may discover code that looks problematic but is not directly described in the bug report. Do not silently fix these. Instead, mention them to the user and ask whether they should be addressed now or separately.

**Example:** "While looking at the crash in `FeedViewModel`, I noticed `ProfileViewModel` has a similar force-unwrap pattern that could also crash under the same conditions. Want me to fix that too, or should we track it separately?"

---

## Phase 2: Investigate

Once you have clear reproduction steps and confirmed assumptions, dig into the code to find the root cause.

### Investigation approach

1. **Start from the symptom.** Locate the code path that produces the incorrect behavior — the view, the view model, the service call, whatever is closest to where the user sees the bug.
2. **Trace backwards.** Follow the data flow and control flow from the symptom toward the source. Read the relevant files; don't guess from names alone.
3. **Identify the root cause.** The root cause is the earliest point in the chain where the code diverges from correct behavior. A crash in a view model caused by a nil value from a repository means the root cause is likely in the repository or the data layer — not in the view model's force-unwrap (though that's also bad practice).
4. **Verify your theory.** Before writing a fix, confirm your theory explains all the symptoms the user described. If it doesn't, keep investigating.

### Confirm assumptions discovered during investigation

Clarification is not a one-time upfront step — it continues throughout investigation. As you read the code you will form new assumptions about what the code is supposed to do, which path the user's scenario takes, and what "correct" looks like in context. These assumptions are just as dangerous as the upfront ones.

Before committing to a root cause, state what you believe is happening and ask the user to confirm. This is especially important when:

- You find code that *looks* like the bug, but you're not certain the user's scenario actually hits that path — ask whether their steps would reach it
- The code has multiple branches or modes and you're assuming which one applies — state your assumption
- You're inferring intended behavior from the code structure rather than from what the user told you — the code might be intentionally written that way, or it might be the bug itself
- You find something that could be the cause but could also be unrelated — present your reasoning and ask

**Example:** "I see that `fetchProfile()` caches the result and only refreshes on a pull-to-refresh. I'm assuming the edit screen should invalidate this cache when the user saves — but the code doesn't do that. Is that the behavior you're expecting, or is the cache-on-save intentional?"

The cost of one extra question is far lower than the cost of fixing the wrong thing.

### When to ask more questions (general)

If during investigation you find something that could be the cause but you're not certain, ask the user rather than guessing. Specifically:

- If the cause could be in the data (server response, persisted state) rather than the code — ask the user what data they're working with
- If you find multiple potential causes — present them and ask the user which matches their experience

---

## Phase 3: Write a failing test

Before writing the fix, write a test that reproduces the bug and fails. This proves you've correctly identified the problem and protects against regressions.

### Test requirements

- The test must fail with the current (buggy) code
- The test name should describe the bug scenario, not the implementation detail
- Follow the project's existing test patterns — look at neighboring test files for conventions around setup helpers, assertion styles, naming, and directory structure. The project's established patterns take precedence over any defaults here.
- Use the project's test framework (XCTest or Swift Testing — check existing tests to determine which)
- If the project has testing-related skills available (e.g., TDD, testing framework skills), consult them for guidance on test structure and patterns

### Test naming

Name the test after the behavior being fixed:

```swift
// Good — describes the scenario
func test_loadFeed_deliversErrorOnNetworkFailure() { }

// Bad — describes the implementation
func test_fixNilCrash() { }
```

### Run the test to confirm it fails

After writing the test, run it. It must fail. If it passes, your test doesn't actually capture the bug — revisit your understanding of the problem.

---

## Phase 4: Fix the root cause

Now write the minimal code change that makes the failing test pass while preserving all other behavior.

### Fix guidelines

- **Fix the root cause, not the symptom.** If a nil value crashes the UI, don't just add a nil-coalescing operator — find out why the value is nil and fix that. A guard or fallback is acceptable only when nil is a legitimate state.
- **Minimal change.** Don't refactor surrounding code, rename variables, or "improve" things that aren't broken. Keep the diff focused on the bug.
- **Preserve existing behavior.** The fix should change only the broken behavior. If you're unsure whether a change might affect other flows, ask the user.

---

## Phase 5: Verify

### Run the new test

Run the test you wrote in Phase 3. It must now pass.

### Run the full test suite

Run the project's entire test suite to confirm nothing else broke. Use whatever test runner the project already uses — check for a `Makefile`, `fastlane`, or scripts directory first. If Xcode MCP tools are available, prefer them over command-line tools.

If any tests fail:
- Determine whether the failures are related to your change or pre-existing
- If related to your change, fix them before declaring the bug fixed
- If pre-existing, mention them to the user but don't block on them

---

## Phase 6: Summary

After the fix is verified, provide a short summary:

- **Root cause**: One sentence explaining why the bug happened
- **Fix**: One sentence explaining what you changed
- **Test added**: Name of the test that guards against regression
- **Test suite**: Whether the full suite passes (and any pre-existing failures noted)

---

## Quick reference: When to ask vs. when to proceed

| Situation | Action |
|-----------|--------|
| Repro steps are vague or incomplete | Ask immediately |
| You assume what "correct" behavior is | State assumption, ask to confirm |
| You find a suspicious but unmentioned issue | Mention it, ask if it should be fixed |
| You find multiple potential root causes | Present them, ask which matches |
| The cause is clearly in the code and matches the report exactly | Proceed to write the failing test |
| Your failing test passes unexpectedly | Revisit your understanding, ask if needed |
| Your fix breaks other tests | Investigate and fix before declaring done |
