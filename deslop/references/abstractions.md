# Simplify abstractions

Look for forwarding wrappers, interfaces with one implementation, and options or extension points
with no current caller. Trace where each is used, including configuration, indirect wiring, and
public consumers. Identify what the layer owns today.

- Inline a private wrapper that only forwards arguments when the direct call makes the caller
  easier to read. Check defaults, error propagation, and evaluation order.
- Collapse an extension point built for hypothetical variants when every supported caller uses the
  same path. Remove the unused option and wiring together after checking configuration and exports.
- Keep abstractions that name a domain operation, enforce an invariant, or isolate a real boundary.
  A single caller can still benefit from a helper that does one of those jobs.

Compare the call site before and after. Prefer the version that makes the current behavior easier to
follow while preserving supported contracts.
