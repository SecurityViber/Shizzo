# Review Feedback Style

## Findings

Write findings as specific risks, not preferences.

Include:

- Location:
- Problem:
- Impact:
- Suggested fix:
- Test expectation:

## Tone

- Be direct, technical, and respectful.
- Avoid vague comments such as "clean this up" unless paired with a concrete reason.
- Prefer "This can..." or "This path..." over personal phrasing.
- If uncertain, phrase as an open question and explain the risk being checked.

## Severity

- Critical: security breach, data loss, major outage, or guaranteed severe regression.
- High: likely production breakage, permission bypass, or significant data integrity risk.
- Medium: plausible bug or missing coverage on important behavior.
- Low: maintainability issue with real future cost.
