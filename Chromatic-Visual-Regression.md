# Chromatic Visual Regression

## Purpose

Chromatic publishes the already-built Storybook and compares rendered stories
against branch baselines. It complements Jest and Playwright:

- Jest checks component logic, accessibility assertions, and snapshots.
- Playwright checks browser interactions against Storybook.
- Chromatic checks visual output across Storybook stories.

It is not a substitute for interaction or accessibility tests.

## Current status

Chromatic is connected to:

- `.github/workflows/preview.yml` for pull requests targeting `dev` or `main`;
- `.github/workflows/publish.yml` for pushes to `dev` or `main`.

It does **not** currently run for `v4/dev` or `v4/main`, even though those
branches use the same preview and publish workflow files.

Both Chromatic steps currently have:

```yaml
continue-on-error: true
```

That was added as a temporary measure. It means visual changes and operational
failures such as authentication, upload, or Chromatic service errors do not
fail the containing GitHub Actions job. The owning team should decide when and
how to restore enforcement.

## Pull-request behavior

After tests, Playwright, docs, and Storybook build:

```yaml
- name: Chromatic
  if: github.base_ref == 'dev' || github.base_ref == 'main'
  continue-on-error: true
  uses: chromaui/action@v16
  with:
    projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
    storybookBuildDir: storybook-static
    onlyChanged: true
    exitZeroOnChanges: true
```

Important details:

- `storybook-static` is produced once by `npm run build-storybook`.
- `onlyChanged: true` uses git history to reduce the tested story set.
- Checkout uses `fetch-depth: 0`; shallow history previously caused problems
  for Chromatic's change detection.
- `exitZeroOnChanges: true` makes detected visual changes advisory.
- `continue-on-error: true` additionally makes the whole step advisory,
  including non-visual operational errors.
- The workflow listens to pull-request `opened` and `synchronize` events.

The normal Netlify Storybook preview still deploys after Chromatic and is useful
for manual interaction review.

## Baseline update behavior

On pushes to `dev` or `main`, the publish workflow runs:

```yaml
- name: Chromatic (update baseline)
  if: github.ref_name == 'dev' || github.ref_name == 'main'
  continue-on-error: true
  uses: chromaui/action@v16
  with:
    projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
    storybookBuildDir: storybook-static
    autoAcceptChanges: true
```

`autoAcceptChanges: true` accepts the build as the new baseline on the branch.
That is why the pull-request step should be reviewed before a change merges:
after merge, the accepted branch build becomes the reference for later work.

## Required configuration

- Repository Actions secret: `CHROMATIC_PROJECT_TOKEN`.
- Full checkout history in workflows that use `onlyChanged`.
- Successful `npm run build-storybook`.
- Output directory: `storybook-static`.
- Chromatic GitHub integration/project access for the repository.

Do not print or copy the project token into logs, documentation, or local
configuration committed to the repository.

## Local use

The root command is:

```bash
npm run chromatic
```

For a meaningful comparison, run from a branch with committed changes and
working git history. Local execution needs access to the project token through
the supported environment or CLI authentication mechanism.

For local Storybook-only verification:

```bash
npm run build-storybook
npm run storybook
```

The first command catches static build problems. The second is better for
interactive investigation.

## How to review a Chromatic result

1. Separate intentional visual changes from regressions.
2. Check all affected variants, sizes, inverse states, responsive viewports,
   focus states, and disabled states represented by stories.
3. Confirm that story data is deterministic.
4. For intentional changes, ensure the PR explains the user-visible change.
5. For regressions, fix the component or story rather than accepting noise.
6. Re-run the workflow and verify the final build before merging.

Story IDs and arguments are part of the visual-test surface. Renaming or
removing stories can make history harder to compare.

## Why full git history matters

Chromatic's `onlyChanged` optimization needs enough history to find the
comparison point and determine affected stories. The workflows therefore use:

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

Do not remove this only to speed up checkout without testing Chromatic and the
release/tagging behavior that also relies on history.

## Advisory-mode decision

There are two separate controls:

| Control                   | Effect                                                   |
| ------------------------- | -------------------------------------------------------- |
| `exitZeroOnChanges: true` | Visual differences do not produce a failing exit code.   |
| `continue-on-error: true` | Any failure in the Chromatic step is ignored by the job. |

A reasonable staged hardening path is:

1. Keep visual differences advisory while the baseline is being stabilized.
2. Remove `continue-on-error` so authentication, upload, configuration, and
   service failures are visible.
3. Decide whether visual differences should become a required review/check.
4. Document who can accept baselines and how v4 should be handled.

Do not remove both controls without first checking repository branch protection
and the team's review workflow; doing so can suddenly block every PR with
existing visual debt.

## Troubleshooting

### The step is skipped

Check the target/ref:

- PRs must target `dev` or `main`.
- Pushes must be on `dev` or `main`.
- v4 branches are intentionally excluded by the current `if` expressions.

### Chromatic cannot find a baseline or changed stories

- Confirm checkout still uses `fetch-depth: 0`.
- Confirm the branch and base branch exist in the Chromatic project.
- Check whether story IDs were renamed.
- Re-run without relying on changed-story optimization only when investigating;
  do not permanently remove the optimization without measuring cost.

### Upload or authentication fails

- Confirm `CHROMATIC_PROJECT_TOKEN` exists in repository Actions secrets.
- Confirm the workflow is allowed to receive the secret. Fork pull requests do
  not receive normal repository secrets.
- Confirm the project token belongs to the correct Chromatic project.
- Check Chromatic service status and action/CLI compatibility.

Because `continue-on-error` is enabled, the overall job may still appear green.
Open the Chromatic step and inspect its log.

### `storybook-static` is missing

The failure is upstream. Run:

```bash
npm run build-storybook
```

Fix Storybook compilation before investigating Chromatic.

### Visual results are noisy

- Remove dates, random IDs, unstable network data, and animations from stories.
- Use deterministic fixtures.
- Confirm fonts and assets load in the static build.
- Add explicit story states rather than relying on timing.
- Check whether a global Storybook decorator or `GlobalStyles` change affected
  every story.

### A merged regression became the baseline

`autoAcceptChanges: true` on `dev`/`main` means a merged build can become the
new reference. Fix the regression in a new PR; do not treat an accepted
baseline as proof that the visual change was correct.

## Maintenance checklist

When updating Storybook, Chromatic CLI, or `chromaui/action`:

1. Read the action's migration notes.
2. Keep `storybookBuildDir` aligned with the build script.
3. Test a PR build and a baseline-update build.
4. Confirm full git history is still available.
5. Confirm the secret name and project connection.
6. Review whether v4 should remain excluded.
7. Review whether advisory mode is still necessary.
8. Add a `react-magma-docs` patch changeset.

## Key history

- `9332e7bcf` — added Chromatic to preview and publish CI.
- `02ee99ded` — aligned workflow use with `build-storybook`.
- `7979856ce` — changed checkout to full history for Chromatic.
- `937a80173` — upgraded `chromaui/action` from v11 to v16.
- `9410c9869` / PR #2585 — temporarily allowed Chromatic step failures.

Current files:

- [preview.yml](https://github.com/cengage/react-magma/blob/dev/.github/workflows/preview.yml)
- [publish.yml](https://github.com/cengage/react-magma/blob/dev/.github/workflows/publish.yml)
- [Storybook configuration](https://github.com/cengage/react-magma/tree/dev/.storybook)
