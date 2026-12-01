# Prune comments

- Delete narration that repeats the code and stale claims after checking what the code does today.
- When a comment excuses a workaround, trace the constraint before touching either. Remove empty
  justification. Keep or rewrite the explanation if a real constraint still applies. Report any
  fix that needs a broader behavior change.
- Keep concise explanations of surprising local invariants, ordering constraints, and compatibility
  requirements. Use an existing decision record for broader rationale when it covers the decision,
  and leave a pointer where a maintainer will need it.
- Preserve comments consumed by tools, required notices, and documentation that conveys a public
  contract. Check how a directive is used before editing it.

Inspired by [Matt Pocock's comment audit prompt][comment-audit].

[comment-audit]: https://x.com/mattpocockuk/status/2123798388227403983
