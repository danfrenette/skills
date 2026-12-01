# Simplify defensive code

For a guard, fallback, retry, lock, or catch block, trace the affected path. Identify the failure it
handles, what makes that failure reachable, and what callers observe when it happens. Remove a
duplicate check when the owning boundary already guarantees the invariant for every supported
caller. Preserve protections required by security, data integrity, compatibility, or the caller's
error contract.

If the cleanup surfaces a speculative race or security edge case, explain the specific failure,
its likelihood given the evidence, and the cost of addressing it. Get the user's agreement before
expanding scope to add protection for that case.

Inspired by [Dave Kiss on OpenCode's rule for speculative hardening][dave-kiss].

[dave-kiss]: https://x.com/davekiss/status/2113363042247512161
