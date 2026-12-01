---
name: deslop
description: Remove code clutter from a diff or path while preserving behavior.
disable-model-invocation: true
---

# Deslop

Use the requested path or revision range. By default, review changes since the branch's merge base
with its target branch, including relevant working-tree changes. Use neighboring code, callers, and
tests as evidence. Limit edits to the requested scope and preserve the user's intent.

## Review by candidate

Scan the scope for candidates. Read each reference when you encounter its trigger.

- **Tests.** For in-scope tests, read [prune tests](references/tests.md).
- **Comments.** For in-scope code comments, read [prune comments](references/comments.md).
- **Abstractions.** For forwarding wrappers or unused extension points, read
  [simplify abstractions](references/abstractions.md).
- **Defensive code.** For checks that repeat an upstream guarantee or error paths with no clear
  trigger, read [simplify defensive code](references/defensive-code.md).

Apply the matching guidance to each candidate. Make the smallest edit supported by the evidence.
Keep candidates whose purpose or behavior you cannot establish.

## Verify

Confirm that each edit has evidence for preserving the affected behavior. Run the checks that
exercise those paths. Report what changed, which checks ran, and any material uncertainty or
verification gaps.
