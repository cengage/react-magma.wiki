# AI Agent Documentation and Release Skill

## What was added

The repository now has three complementary layers for AI-assisted engineering:

1. `AGENTS.md` — terse, authoritative repository rules.
2. `openwiki/` — architecture and workflow context for humans and agents.
3. `.agents/skills/release-react-magma/` — a task-specific release procedure,
   references, and executable audits.

These are not interchangeable. `AGENTS.md` defines how all repository work must
be done; OpenWiki explains the system; the release skill activates a specialized
workflow for release requests.

## Repository guide: `AGENTS.md`

`AGENTS.md` tells coding agents:

- repository structure and package ownership;
- supported Node/npm versions and commands;
- React, TypeScript, Emotion, inverse-theme, ID, and i18n conventions;
- test expectations;
- branch, commit, PR, and changeset rules;
- the definition of done;
- the mandatory breaking-change review.

It is intentionally concise. Keep exact commands and non-negotiable rules there,
not in a long narrative page.

The most important maintenance rule is that `AGENTS.md` must match the current
repository. If Node, npm, branch names, package names, build commands, or
changeset policy changes, update it in the same PR.

Source:
[AGENTS.md](https://github.com/cengage/react-magma/blob/dev/AGENTS.md)

## OpenWiki

`openwiki/quickstart.md` is the entry point. It links to:

- component-library architecture;
- satellite package architecture;
- documentation-site architecture;
- contributing, tooling, CI, and release workflows;
- testing.

OpenWiki explains why the repository is arranged as it is and where a change
belongs. It should not silently duplicate command lists from `AGENTS.md`.

Start here:
[OpenWiki quickstart](https://github.com/cengage/react-magma/blob/dev/openwiki/quickstart.md)

## Release skill structure

```text
.agents/skills/release-react-magma/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── release-checklist.md
│   └── slack-message.md
└── scripts/
    ├── audit-cross-track-fixes.sh
    └── dry-run-release.sh
```

### `SKILL.md`

The YAML frontmatter name and description tell a compatible agent when the skill
applies. The body contains the release workflow and safety boundaries.

The skill supports:

- v5: `dev` to `main`;
- v4: `v4/dev` to `v4/main`.

It covers cross-track fix parity, release-branch construction, Changesets
prerelease state, adopter-facing changelogs, lockfiles, dry runs, publishing
verification, Slack announcement drafting, and stable-to-integration sync.

### `agents/openai.yaml`

Provides UI metadata:

- display name;
- short description;
- default prompt.

It does not contain release logic.

### References

`release-checklist.md` is the detailed operator checklist.

`slack-message.md` defines the post-release announcement format. The skill
drafts a message only after verifying published artifacts and does not send it
unless a user explicitly requests that action.

### Scripts

The scripts turn important release assumptions into repeatable checks. They are
supporting evidence, not a replacement for human review.

## How to invoke the skill

Ask the agent explicitly, for example:

```text
Use $release-react-magma to audit and prepare the next v5 stable release.
```

or:

```text
Use $release-react-magma to compare v5 and v4 fixes before the v4 release.
```

An agent may also select it automatically when the request clearly matches its
frontmatter description. Explicit invocation is preferable for release work
because it makes the intended procedure visible.

## Source priority

The skill defines this order:

1. Current `.github/workflows/publish.yml`, package scripts, Changesets
   configuration, and branch contents.
2. `AGENTS.md` and checked-in OpenWiki.
3. GitHub Wiki pages.

This guards against an old wiki description causing a real publishing mistake.

## Release workflow encoded by the skill

### 1. Establish the release track

- Fetch current remote refs.
- Select exactly one track.
- Inspect the real publish workflow, scripts, Changesets state, and Lerna
  configuration.
- Run the two-way fix audit.
- For v4, confirm the intended npm stable dist-tag before continuing.

### 2. Build the release branch correctly

Create `build/releaseX.Y.Z` from the stable branch and merge the integration
branch into it.

Do not reconstruct the release by copying selected files. Both stable and
integration refs must be ancestors of the release branch.

### 3. Reconcile release metadata

- Keep the release branch in Changesets prerelease mode.
- Align `pre.json.initialVersions` with stable package versions.
- Preserve the track's prerelease tag (`rc` for current v5, `next` for current
  v4; always inspect rather than assume).
- Keep every unconsumed changeset.
- Rewrite unclear changeset summaries as adopter-facing release notes.
- Clean pending prerelease sections from changelogs while preserving stable
  history.
- Keep manifests and lockfile synchronized.

### 4. Dry run the stable result

The dry run exits prerelease mode and versions packages only inside a temporary
clone. It prints predicted versions, compatibility checks, changelog order, and
generated files without modifying the working tree or publishing.

### 5. Validate, merge, and verify

- Run the full repository definition of done.
- Complete the breaking-change audit.
- Open a PR to the stable branch.
- After merge, verify npm versions and tags, git tags, changelogs, docs, and
  Storybook.
- Draft the release announcement from verified published artifacts.

### 6. Sync stable back

Manually merge:

- `main` back to `dev` for v5;
- `v4/main` back to `v4/dev` for v4.

The skill treats synchronization as part of the release and keeps new
integration work blocked until the stable commit is an ancestor of the
integration branch and prerelease mode is restored.

## Cross-track fix audit

Run:

```bash
.agents/skills/release-react-magma/scripts/audit-cross-track-fixes.sh
```

Options:

```text
--v5-ref REF
--v4-ref REF
--since YYYY-MM-DD
--include-matched
```

The script:

- finds the common base of the v5 and v4 integration branches;
- uses `git cherry` to compare patch identity in both directions;
- selects fix-like commits;
- recognizes likely equivalents by patch identity, shared PR number, or
  normalized subject;
- prints unmatched review candidates.

Every unmatched candidate must be classified in the release PR as:

- required;
- already ported;
- superseded;
- track-specific.

The matching is heuristic. An unmatched commit is not proof that a port is
needed, and a match is not proof that the behavior is appropriate on both
tracks. Read the diff, tests, changeset, and linked PR.

The default full-divergence audit is the release gate. `--since` is only a
focused supplementary view.

## Stable dry run

Run from a clean, committed release branch:

```bash
.agents/skills/release-react-magma/scripts/dry-run-release.sh v5
.agents/skills/release-react-magma/scripts/dry-run-release.sh v4
```

Optional second argument: a release ref instead of `HEAD`.

Prerequisites:

- fetched stable and integration refs;
- clean worktree;
- committed release preparation;
- installed `node_modules`;
- valid `.changeset/pre.json`.

The script:

1. verifies stable and integration ancestry;
2. verifies the prerelease tag and stable baselines;
3. checks package source differences from integration;
4. clones the committed state into `/tmp`;
5. links the existing `node_modules`;
6. exits prerelease mode and runs Changesets versioning in the clone;
7. prints predicted package versions;
8. applies v4 major, React peer, and prerelease-dependency checks;
9. verifies stable changelog ordering and duplicate headings;
10. prints generated release files.

Set `KEEP_DRY_RUN=1` only when the temporary clone is needed for investigation.

## V4 dist-tag guard and branch difference

The v4 dry-run script requires the selected publish workflow to contain an
explicit:

```bash
npm run release -- --tag v4-latest
```

The current `v4/main` and `v4/dev` workflows contain this protection. It was
added while preparing v4.15.0 and synchronized back to the v4 integration
branch. A release branch constructed correctly from the current v4 refs should
therefore pass the guard.

The `dev` branch's unified workflow does not show the v4-only flag, so inspecting
only `dev` gives a misleading answer about the maintenance track. The dry-run
script intentionally reads `publish.yml` from the actual release commit. Always
verify the selected v4 release ref still contains the guard.

If a future v4 release fails this check, do not delete the guard merely to make
the script pass. Restore or formally replace the publishing protection before
merging to `v4/main`; otherwise a v4 package could move npm's default `latest`
tag backward.

## Safety boundaries

- A push to `main` or `v4/main` is a production publishing action.
- Never push directly to a stable branch as part of release preparation.
- Never infer dist-tags from branch names.
- Do not commit the output of stable Changesets versioning on the release branch;
  the stable workflow performs it.
- Do not delete a changeset only because it is absent from `pre.json`.
- Do not trust an automated sync without verifying ancestry and prerelease
  state.
- Do not send the Slack announcement without explicit user authorization.
- Scripts report and validate; they do not replace release approval.

## Maintaining the skill

Update the skill whenever any of these change:

- integration or stable branch names;
- prerelease tags;
- npm stable dist-tags;
- package names or compatibility majors;
- React peer requirements;
- Changesets commands or file structure;
- publish workflow behavior;
- release PR or stable-sync process;
- required validation commands;
- preferred release announcement structure.

Maintenance sequence:

1. Change the real repository workflow/configuration first.
2. Update `AGENTS.md` if a general rule changed.
3. Update OpenWiki if architecture or workflow context changed.
4. Update `SKILL.md`, checklist, scripts, and UI metadata together.
5. Test script help and failure paths.
6. Run the scripts against both tracks without publishing.
7. Add a `react-magma-docs` patch changeset.

## Common failure modes

### Missing refs

Both scripts expect remote-tracking refs:

```bash
git fetch origin
```

Then confirm `origin/dev`, `origin/main`, `origin/v4/dev`, and
`origin/v4/main` as needed.

### Dirty worktree

The dry run intentionally refuses a dirty tree because it clones committed
state. Commit the release preparation or use a separate clean release branch.

### Wrong version prediction

Read every changeset and `pre.json.initialVersions`. Changesets combine multiple
bumps for the same package using the highest requested semver level, and
packages version independently.

### Changelog order failure

Before the dry run, remove only unreleased prerelease sections. Preserve stable
history. After generation, the new stable heading must be directly above the
previous stable heading.

### Lockfile `EUSAGE`

Use the repository-pinned Node/npm version, update only the lockfile with
`npm install --package-lock-only --legacy-peer-deps`, review the diff, and rerun
the exact clean install.

### Too many cross-track candidates

Do not suppress them by shortening the release-gate date range. Classify the
full-divergence output, improve the heuristic only with tests/evidence, and
record each disposition in the release PR.

## Key history

- PR #2572 / `fb9973481` — added the repository `AGENTS.md`.
- PR #2581 / `448e299c1` — corrected agent/OpenWiki guidance.
- `9cee4f085` and `a844177a7` — introduced the release skill.
- PR #2597 / `8b7dd8bdc` — added the v4 copy/track support.
- PR #2596 / `a18b90d22` — added the two-way cross-track fix audit and refined
  release safety.
- PR #2599 / `3f22c5b3e` — added the explicit `v4-latest` stable publish guard
  while preparing v4.15.0.
- PR #2604 / `0f86a050a` — synchronized v4.15.0 and the dist-tag protection
  back to `v4/dev`.

Current track copies:

- [v5/general skill on `dev`](https://github.com/cengage/react-magma/tree/dev/.agents/skills/release-react-magma)
- [v4 skill on `v4/dev`](https://github.com/cengage/react-magma/tree/v4/dev/.agents/skills/release-react-magma)
