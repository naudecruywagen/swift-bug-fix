# Swift Bug Fix — Claude Code Skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that provides a structured bug-fixing workflow for Swift iOS/macOS projects. It guides Claude through clarifying the problem, investigating root causes, writing a failing test, fixing the defect, and verifying the fix.

## Why this skill exists

Claude Code is highly capable at investigating and fixing bugs out of the box. However, without structured guidance it tends to:

- **Jump straight to a fix** without confirming the root cause with the user — leading to symptom-level patches that don't address the real problem
- **Skip clarification questions** even when the bug report is ambiguous, making assumptions that waste effort when they turn out to be wrong
- **Skip writing a regression test** before or after the fix, leaving the bug unguarded against reintroduction
- **Silently fix adjacent issues** it notices during investigation, rather than flagging them for the user to decide on

This skill fills those gaps by providing a phased workflow that gates progress on user confirmation and test coverage.

## Installation

### Claude Code (terminal & Mac app)

Copy the `swift-bug-fix` directory into your Claude Code skills directory:

```bash
cp -r swift-bug-fix ~/.claude/skills/swift-bug-fix
```

### Xcode 26.3+

Xcode's Claude agent looks for skills in a separate directory:

```bash
mkdir -p ~/Library/Developer/Xcode/CodingAssistant/ClaudeAgentConfig/skills
cp -r swift-bug-fix ~/Library/Developer/Xcode/CodingAssistant/ClaudeAgentConfig/skills/swift-bug-fix
```

Restart Xcode after installing.

### Using the skill everywhere (symlink)

If you want a single copy that works in both Claude Code and Xcode, install to one location and symlink from the other:

```bash
# Install to Claude Code
cp -r swift-bug-fix ~/.claude/skills/swift-bug-fix

# Symlink into Xcode
mkdir -p ~/Library/Developer/Xcode/CodingAssistant/ClaudeAgentConfig/skills
ln -s ~/.claude/skills/swift-bug-fix ~/Library/Developer/Xcode/CodingAssistant/ClaudeAgentConfig/skills/swift-bug-fix
```

## Usage

This skill is designed for explicit invocation. Use it when a user reports a crash, unexpected behavior, UI glitch, data loss, wrong output, performance issue, or any defect in existing code.

**Slash command:**
```
/swift-bug-fix
```

**Explicit instruction:**
```
Use the swift-bug-fix skill to investigate this issue.
```

> **Note on auto-triggering:** Claude Code considers bug fixing something it can handle directly without consulting a skill. During development, this skill's auto-trigger rate was consistently low (~10-15%) regardless of description wording — Claude prefers to jump straight into investigation. For reliable use, invoke the skill explicitly using the methods above.

## What the skill does

The workflow has six phases:

1. **Understand** — Gather reproduction steps, clarify assumptions, flag related issues
2. **Investigate** — Trace from symptom to root cause, confirming assumptions along the way
3. **Write a failing test** — Prove the bug exists before attempting a fix
4. **Fix the root cause** — Minimal change that addresses the cause, not the symptom
5. **Verify** — Run the new test and the full test suite
6. **Summarize** — Root cause, fix, test added, suite status

The key differentiator is **clarification gating** — the skill instructs Claude to state assumptions explicitly and ask the user to confirm before proceeding, both during initial understanding and during investigation. This prevents the most common failure mode: fixing the wrong thing.

## License

MIT
