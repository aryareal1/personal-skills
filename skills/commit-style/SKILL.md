---
name: commit-style
description: Git commit message conventions using lowercase Conventional Commits. Use when writing, drafting, amending, or reviewing Git commit messages.
---

Personal Git commit message conventions. Apply every rule below unless the target repository enforces a stricter commit convention.

## Rules

- **Format**: Follow Conventional Commits: `<type>(<optional-scope>): <short description>`.
- **Subject line**: Write in **all lowercase**, keep it short and concise, and omit any trailing period.
- **Body (optional)**: When details or rationale help explain the change, add one blank line after the subject and write the explanation in the body.

## Examples

```text
# Good: subject only
feat(posts): add pagination query support

# Good: subject with body
fix(db): use partial unique index for equipped badges

allow multiple unequipped badges per user while enforcing a single
equipped badge at the database level.

# Bad: capitalized subject, trailing period, missing type
Feat(Posts): Added pagination query support.

# Bad: body without blank line separator
fix(db): update badge constraint
allow multiple unequipped badges per user
```
