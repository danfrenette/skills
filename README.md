# skills

My agent skills catalog, following the [Agent Skills](https://agentskills.io) convention. Works with
the generic [`skills`](https://github.com/vercel-labs/skills) CLI and any agent that supports the
convention, including OpenCode.

## Install

```bash
npx skills@latest add danfrenette/skills
# or
pnpm dlx skills add danfrenette/skills
```

The installer lets you choose which skills to install and select a target agent.

## Skills

- **[`bro`](bro/SKILL.md):** Restates the assistant's last reply in plain, concise English.

- **`commit-writer`:** Generates conventional git commit messages from staged or unstaged changes.

- **[`deslop`](deslop/SKILL.md):** Prunes redundant tests, misleading comments, premature
  abstractions, and unnecessary defensive code while preserving behavior.

- **`periodic-work`:** Runs daily, weekly, or monthly project instructions from an editable
  registry, with one subagent per project.

- **`ticket-writer`:** Turns requirements, bugs, chores, or diffs into Linear tickets.

- **`yesterday`:** Assembles an ephemeral standup update from the prior workday.

- **`today`:** Assembles an ephemeral daily plan of to-dos, goals, and starting prompts.

Every skill lives at `<skill-name>/SKILL.md`, including the five Anaphor skills.

Invoke `anaphor`, `bro`, `deslop`, `ticket-writer`, `today`, and `yesterday` by name.
These workflows use [explicit-invocation frontmatter][explicit-invocation] and the
[Codex invocation policy](https://learn.chatgpt.com/docs/build-skills). Scheduled work and
Anaphor's standalone skills remain discoverable so their callers can load them.

[explicit-invocation]: https://code.claude.com/docs/en/skills#control-who-invokes-a-skill

See [Skill credits](ATTRIBUTION.md) for the published skills that informed this catalog.

## Anaphor

Anaphor is a software-delivery workflow for agents. Give it an accepted product spec and a working
repository; it implements the change, reviews it from separate perspectives, verifies real behavior,
and delivers a draft PR with an inspected local Anaphor tour.

Product decisions stay in the accepted spec. Workspace provisioning stays in the project's own
instructions. The workflow uses the host's tools and selected model, with parallel workers where
available and sequential review passes when capacity is limited.

### Install the family

Install all five skills together so their sibling references resolve:

```bash
npx skills@latest add danfrenette/skills --skill \
  anaphor cross-examine walkthrough \
  create-feature-map audit-feature-map
npx skills@latest add mattpocock/skills --skill \
  tdd code-review handoff writing-for-agents domain-modeling
```

Choose your target agent and installation scope when prompted. The first command installs from the
repository's default branch; to try unmerged work, install from that branch's GitHub URL instead.
The [family guide](anaphor/README.md) explains source resolution and conditional dependencies.

### Start a run

Invoke `anaphor` explicitly with a spec path or issue reference and the owning repository paths. For
example, in a harness with skill mentions:

```text
$anaphor Implement docs/specs/saved-searches.md in this repository.
Use the testing boundaries already agreed in the spec and the setup instructions in AGENTS.md.
```

A spec from Matt Pocock's `to-spec` is the expected input. Include accepted behavior and confirmed
test boundaries; the workflow does not repeat product discovery. Missing product decisions pause the
affected work while independent work can continue.

### How work moves through the factory

1. Establish observable acceptance criteria, repository baselines, testing boundaries, and
   verification routes. Confirm project readiness evidence covers the accepted spec before
   implementation begins.
2. Implement the smallest verifiable change with TDD, or organize larger work into dependent slices.
   Compare alternatives when an implementation decision remains unresolved.
3. Review the complete change through Standards, Spec, and Principles. Add execution, security,
   concurrency, migration, and performance passes when their triggers apply.
4. Run repository checks and real user flows. Update affected feature-map recipes and execute them
   against the delivered behavior.
5. Reconcile affected product, domain, setup, and tracker records against decisions and evidence.
6. Open draft PRs and link an inspected tour for every PR, connecting problem/value, vertical
   implementation slices, and verification evidence. Use the local Anaphor app without
   authentication or publication; host the same content only when requested. Ready-for-review,
   merge, and deployment remain user decisions.

Required verification cannot be replaced with reviewer agreement. Product failures return to
implementation. If a required browser or environment prerequisite remains unavailable after one safe
recovery attempt, the run stops and reports the block before PR delivery.

### The skills

- **[anaphor][anaphor]:** Own the accepted spec through verified delivery.
- **[cross-examine][cross-examine]:** Run separate review perspectives with sourced language and
  interface guidance.
- **[create-feature-map][create-feature-map]:** Add missing verification recipes for affected
  behavior, or bootstrap an explicitly requested project's initial coverage, and prove they work.
- **[audit-feature-map][audit-feature-map]:** Audit an entire existing map when broader coverage is
  explicitly needed; maintenance mode delivers proven corrections in one draft PR.
- **[walkthrough][walkthrough]:** Create or update an evidence-linked PR tour, using the same local
  and hosted reader with captures where they help prove behavior.

`anaphor` loads its delivery-only procedures from `anaphor/references/` when a run reaches them:

- **[Compare designs][compare-designs]:** Explore alternatives with distinct goals and compare their
  constraints, callers, tradeoffs, and evidence.
- **[Implement slices][implement-slices]:** Sequence dependent slices and verify the integrated
  result before dispatching dependent work.
- **[Verify][verify]:** Execute tests and real flows, retain evidence, and distinguish defects from
  unavailable prerequisites.
- **[Reconcile][reconcile]:** Update affected project records after accepted decisions or
  verification, using clear human-facing language and linked evidence.

[reconcile]: anaphor/references/reconcile/README.md
[anaphor]: anaphor/SKILL.md
[compare-designs]: anaphor/references/compare-designs/README.md
[implement-slices]: anaphor/references/implement-slices/README.md
[cross-examine]: cross-examine/SKILL.md
[verify]: anaphor/references/verify/README.md
[create-feature-map]: create-feature-map/SKILL.md
[audit-feature-map]: audit-feature-map/SKILL.md
[walkthrough]: walkthrough/SKILL.md

### Review guidance loads by concern

The Principles reviewer selects language profiles from changed behavior. Ruby/Rails draws on
thoughtbot and Sandi Metz; JavaScript/TypeScript draws on Kent C. Dodds and Matt Pocock. Frontend
changes can add Vercel guidance. UI concerns select Emil Kowalski's aiforui skills, with Refactoring
UI for visual hierarchy and layout. Motion reaches component recipes and interruption checks only
when relevant. The legacy local `emil-unslop-code` lens can also apply outside UI when available.

The [Principles profiles][principles-profiles] own these triggers and source-specific adaptations.
Installed dependencies are available references, not instructions to load every skill into every
review. Install Emil's collection separately on each machine using the authenticated installer
below; the public dependency lock does not reproduce that collection.

[principles-profiles]: cross-examine/references/principles/README.md

### Project setup and ongoing use

Point project instructions to the existing environment setup, test commands, browser access, and
feature maps. Anaphor uses those procedures without requiring a particular tracker, database,
package manager, or model roster. Matt's `handoff` handles user-requested continuation in a fresh
session; it does not replace the inspected PR tour. Keep reusable recipes in repositories and
persistent tours, captures, and receipts outside implementation worktrees. Local links serve review
on the current machine; external readers need requested hosting and appropriate owner access. Retain
original tested revisions as PRs evolve and flag stale evidence before claiming readiness.

For project onboarding, explicitly request `create-feature-map` bootstrap with the owning repository
and desired coverage. Between delivery runs, use `audit-feature-map` maintenance mode. Its
[maintenance contract][maintenance] defines run inputs, publication authorization, and project-owned
periodic instructions. Ordinary spec delivery continues to verify affected behavior.

[maintenance]: audit-feature-map/references/maintenance.md

For frequent development, keep a Git checkout on each machine and link the five Anaphor directories
into that harness's supported skill directory. Pulling the checkout then updates those links. Copy
installations need an explicit update or reinstall; the source checkout alone does not update them.
External and user-supplied skills have their own installation lifecycle.

Anaphor is inspired by **Lauren Tan's pstack** and **Matt Pocock's skills**.
[Attribution](anaphor/ATTRIBUTION.md) records sources, deliberate adaptations, and license notices.
Structural checks have passed; end-to-end agent reliability has not yet been established through
live implementation trials. Change-specific verification belongs in the PR that introduces it.

## Project dependencies

[skills-lock.json](skills-lock.json) records the project-local external skills used to develop and
review Anaphor. Restore them from this repository's root:

```bash
npx --yes skills@1.7.0 experimental_install
npx --yes skills@1.7.0 list --json
```

The CLI installs into `.agents/skills/`, which is ignored by Git and Prettier. Its catalog discovery
excludes locked dependencies there, so they are not republished as this repository's own skills.
Commit the generated lock; keep local adaptations in the Anaphor references and profiles.

The repository also includes Matt Pocock's upstream `retro` and its `writing-for-agents` dependency
for explicitly requested retrospectives on skill-development sessions. Supply session evidence and,
when relevant, Anaphor's implementation brief and verification receipts. This is a repository
development tool, not a required phase or transitive dependency of the Anaphor family.

The lock records sources and content hashes. With floating upstream references, restore can fetch
newer content; review resulting lock changes before adoption. It is not a frozen package restore,
and installing Anaphor elsewhere does not automatically install these dependencies.

### Emil's aiforui collection

UI design and review use [Emil's official collection](https://aiforui.dev/learn/skills). Install or
update it globally with the token from your signed-in Skills page:

```bash
npx --yes @aiforui/install@0.1.7 --global --token="<your install token>"
```

Choose the agents and skills interactively, keeping their `emil-*` names. Add `--yes` to install all
skills your account can access into every detected agent. Installer 0.1.7 downloads nested support
files as well as Markdown. On 2026-11-20 this account had access to all 28 listed skills, including
`emil-get-creative`. Rerun the installer to update; the pinned installer version does not pin the
server-provided skill content.

The paid collection stays in each agent's global skill directory, outside this public repository.
Each machine needs its own authenticated installation. Keep account tokens and downloaded content
out of Git; `skills experimental_install` restores only the public dependencies, and installing this
repository's skills elsewhere does not grant access to Emil's collection. The generic skills CLI
does not implement aiforui's token-gated installation protocol, so the public lock contains no
placeholder GitHub sources or token-bearing URLs for these skills.

The dependency migration replaces:

- `better-accessibility` with `emil-touch-and-accessibility` and `emil-forms-and-inputs`.
- `better-colors` with `emil-color`.
- `better-layout` with the hierarchy and spacing guidance in `emil-ui-review`, plus
  `emil-unslop-design` for design critique.
- `better-typography` with `emil-typography`.
- `better-ui` with `emil-ui-polish` and `emil-surfaces`.
- `better-writing` with `emil-unslop-writing` and form-specific guidance in `emil-forms-and-inputs`.
- The older public `emil-design-eng` with the matching component, form, interaction, and polish
  specialists.
- `review-animations` with `emil-ui-review` and `emil-animations`.
- `web-design-guidelines` with `emil-ui-review` and the matching interface specialists.

Matt's `prototype` remains for logic and state-model experiments; UI alternatives use
`emil-prototype`. `writing-for-agents` remains for agent-facing documentation and retrospective
work; `emil-writing-skills` covers skill authoring and `emil-design-system-docs` covers
design-system documentation. Vercel's React performance skill remains for framework-specific checks.
The Principles profiles own concern-specific routing and disclose missing optional source coverage.
Legacy global skills outside this project's lock are managed separately.

Management and review of this skillset belong to the external review mechanism. The source
attribution records design provenance; this repository does not maintain an upstream-review loop.

## License

MIT. See [LICENSE](LICENSE).
