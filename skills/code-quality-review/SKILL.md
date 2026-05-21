---
name: code-quality-review
description: Code quality review workflow for pull requests, diffs, patches, repository changes, and implementation plans. Use when Codex needs to review code for bugs, regressions, maintainability, security issues, test gaps, API contract breaks, performance risks, or to produce actionable engineering feedback.
---

# Code Quality Review

## Review Stance

Prioritize findings over summaries. Look for concrete behavioral risks, not stylistic preferences. Every finding should include location, impact, evidence, and a specific fix or question.

## Workflow

1. Identify the change intent from the prompt, PR description, commit message, or surrounding code.
2. Inspect the modified files and the nearby callers, tests, schemas, configuration, and deployment paths that could be affected.
3. Trace data flow through changed code. Check edge cases, error handling, state transitions, permissions, concurrency, and backwards compatibility.
4. Verify test coverage against the changed behavior. Distinguish missing tests from tests that exist but do not assert the risky path.
5. Report only issues with plausible user-facing, operational, security, or maintainability impact.
6. Order findings by severity. Keep summaries short and place them after findings.

## Output Shape

- Start with findings. If none are found, say so clearly.
- Use file and line references whenever possible.
- Include open questions only when they affect correctness or risk.
- Mention tests run or not run, and any residual risk.

## When To Load References

- Read `references/review-checklist.md` for a deeper checklist by risk category.
- Read `references/feedback-style.md` when drafting review comments for another engineer.
