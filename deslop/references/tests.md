# Prune tests

For each candidate, identify what would make the test fail and whether that failure would reveal a
regression in supported behavior.

- Delete a test when it only confirms a mock, a language or framework guarantee, or the absence of
  a retired implementation. Keep checks for absence when it is part of a supported contract, such
  as a response that must omit private data.
- Delete a duplicate only after finding the surviving assertion and checking that it covers the
  same conditions and failure. Similar test names or overlapping line coverage are weak evidence.
- Rewrite brittle assertions that protect a real regression. Exercise it through a supported
  interface and use an expected result independent of the implementation. Keep assertions about
  interactions when the interaction itself is part of the contract.
- Remove helpers made obsolete by the cleanup after checking for remaining callers, including
  consumers of exported code.

When removing an assertion that catches a real regression, report the surviving or replacement
assertion. When practical, confirm it fails against that regression in an isolated copy.

Inspired by [Caldo AI's prune-tests skill][prune-tests].

[prune-tests]: https://github.com/caldoai/skills/blob/main/skills/prune-tests/SKILL.md
