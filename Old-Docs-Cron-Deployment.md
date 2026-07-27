# Old Docs Cron Deployment

## Purpose

`.github/workflows/deploy-old-docs.yml` keeps old versioned React Magma
documentation deploys available and retrofits the durable client-side
CodeSandbox fix onto releases that predate it.

The design is **build once, redeploy from archive**:

1. Discover old stable versions from git tags.
2. Restore a prebuilt static site from the `docs-archive` GitHub Release.
3. Build from the immutable release tag only when no archive exists or a rebuild
   is explicitly forced.
4. Deploy each version to its Netlify alias.

This avoids asking aging Gatsby/Lerna dependency trees to rebuild every month.

Current workflow:
[deploy-old-docs.yml](https://github.com/cengage/react-magma/blob/dev/.github/workflows/deploy-old-docs.yml)

## Schedule and triggers

The production schedule is:

```yaml
schedule:
  - cron: '0 6 1 * *'
```

That is **06:00 UTC on the first day of every month**.

The file must remain on the repository's default branch, currently `dev`.
GitHub evaluates scheduled workflows from the default branch. A copy that exists
only on another branch will not receive the cron trigger.

The workflow also supports manual `workflow_dispatch` with:

| Input           | Default | Meaning                                                                          |
| --------------- | ------- | -------------------------------------------------------------------------------- |
| `only_version`  | empty   | Deploy a single exact stable `X.Y.Z` tag instead of the computed set.            |
| `force_rebuild` | `false` | Ignore an existing archive, rebuild from the tag, and replace the archive asset. |

Concurrency is grouped as `deploy-old-docs` with
`cancel-in-progress: false`, so a later invocation does not kill an active
refresh.

## Which versions are deployed

The `discover` job reads stable tags matching:

```text
react-magma-dom@X.Y.Z
```

Prereleases do not match and are excluded.

The selection rule is:

- majors 2 and 3: deploy only the latest stable version in each major;
- majors 4 and above: deploy every stable version except the latest in that
  major.

The current cutoff is controlled by:

```yaml
LEGACY_LATEST_ONLY_MAX: '3'
```

The latest active version is excluded because the normal publish workflow owns
current documentation. When a newer stable version is tagged, the previous
latest automatically joins the old-docs set on the next run.

The workflow refuses a full run if fewer than three versions are discovered.
That guard is deliberate: a tag-format change should fail loudly rather than
silently deploy nothing.

`only_version` is strictly validated as `X.Y.Z` and must have an existing
`react-magma-dom@X.Y.Z` tag before it can flow into checkout.

## Job layout

```mermaid
flowchart TD
  A["Monthly/manual trigger"] --> B["Discover stable tags"]
  B --> C["Ensure docs-archive Release"]
  C --> D["Version matrix, max 4 parallel"]
  D --> E{"Archive asset exists?"}
  E -- Yes --> F["Download and extract static site"]
  E -- No / forced --> G["Checkout release tag"]
  G --> H["Apply compatibility overlay if needed"]
  H --> I["Build docs once"]
  I --> J["Upload public-X.Y.Z.tar.gz"]
  F --> K["Deploy version alias to Netlify"]
  J --> K
```

### `discover`

- 10-minute timeout.
- Full git checkout so all tags are available.
- Creates the `docs-archive` GitHub Release if it does not exist.
- Emits the selected versions as JSON for the matrix.

### `deploy`

- One matrix entry per version.
- 40-minute timeout per entry.
- `fail-fast: false`: one broken legacy version does not cancel the rest.
- `max-parallel: 4`: limits runner and Netlify API pressure.

## Archive design

The workflow uses a GitHub Release tagged/named:

```text
docs-archive
```

Each static build is stored as:

```text
public-X.Y.Z.tar.gz
```

On a normal monthly run, an existing asset is downloaded, extracted into
`./site`, and deployed. No checkout of the old tag, dependency install, or
Gatsby build occurs.

Do not delete the `docs-archive` release or its assets as normal cleanup.
Deleting an asset forces the next run to exercise an old toolchain again.

If a known-good archive must be replaced, use a single-version manual run with
`force_rebuild: true`; the upload uses `--clobber`.

## Cache-miss build path

When an asset does not exist or rebuilding is forced, the workflow:

1. Checks out `react-magma-dom@X.Y.Z`.
2. Checks out only `patches/codesandbox` from the default-branch commit that
   triggered the run into `._patches`.
3. Inspects the old docs `package.json`.
4. Chooses the CodeSandbox patch family and Emotion compatibility behavior.
5. Uses Node 22.
6. Sets `engine-strict=false`.
7. Runs `npm install --legacy-peer-deps`.
8. Applies the Emotion 10 `_styled` import shim only if required and not already
   declared.
9. Builds docs with the version path prefix and OpenSSL legacy provider.
10. Copies the static `public/` output into `./site`.
11. Archives and uploads it.

### Why Node 22 is used for old tags

The tags' original Node 14/16/18 toolchains no longer reliably install the
currently resolved transitive dependency tree; some dependencies require
Node 20+'s global `File`. Node 22 was selected as a common build environment.

The workflow disables strict engine rejection because old manifests naturally
declare older engine ranges.

### Why `npm install --legacy-peer-deps` is used

These are historical dependency graphs and lockfiles, not today's workspace.
The compatibility install is intentional. Replacing it with the current
repository's `npm ci` policy should be tested across every selected version
before changing the workflow.

### Gatsby/OpenSSL compatibility

The build uses:

```yaml
PATH_PREFIX: /version/X.Y.Z
NODE_OPTIONS: --openssl-legacy-provider
```

The path prefix makes the static output work at the versioned docs route. The
OpenSSL option supports old webpack/Gatsby MD4 hashing under modern Node.

## CodeSandbox compatibility overlay

Old docs used `react-codesandboxer`, whose API request no longer works. PR #2495
replaced it with a client-side launch flow that compresses sandbox files with
`lz-string` and opens CodeSandbox's Define API.

Release tags are immutable, so the workflow overlays the fix while building old
source instead of rewriting tag history.

Files:

```text
patches/codesandbox/
├── README.md
├── actions-v2.tsx
├── actions-emotion-core.tsx
├── actions-emotion-react.tsx
└── update-package.js
```

Selection is automatic:

- if the tag no longer contains `react-codesandboxer`, skip the patch;
- major 2 uses `actions-v2.tsx`;
- otherwise, tags with `@emotion/react` use
  `actions-emotion-react.tsx`;
- remaining Emotion 10 tags use `actions-emotion-core.tsx`.

`update-package.js` removes `react-codesandboxer` and adds
`lz-string@^1.5.0`.

The variants preserve imports, theme palette names, and dependencies needed by
their historical package families. If the canonical CodeSandbox implementation
changes, update all applicable variants carefully; do not copy the newest file
over old tags without restoring their Emotion and dependency differences.

## Emotion 10 build shim

Some old Emotion 10 builds produce
`packages/react-magma-dom/dist/esm/index.js` that references `_styled` without
declaring it. The workflow prepends:

```js
import _styled from '@emotion/styled';
```

only when the old docs use the Emotion 10 family and the built file does not
already declare `_styled`.

The declaration check is required. Some old builds already import `_styled`
from `@emotion/styled-base`; adding a second declaration would break the build.

## Netlify deployment

Both the cache-hit and cache-miss paths deploy `./site` with:

```yaml
alias: X.Y.Z
```

Do **not** add `production-deploy: true` to this step. The workflow comment
records that doing so drops the version alias, which is the behavior this job
needs.

Required repository secrets:

- `NETLIFY_AUTH_TOKEN`;
- `NETLIFY_SITE_ID`.

Required GitHub token permissions:

- `contents: write` for the archive release and assets;
- `deployments: write` for deployment records;
- `statuses: write` for deployment status updates.

## Manual operations

### Redeploy one version from its archive

In GitHub Actions:

1. Open **Deploy Old Docs**.
2. Select **Run workflow** from `dev`.
3. Set `only_version` to an exact version, for example `4.5.0`.
4. Leave `force_rebuild` false.
5. Run and verify the version's Netlify deployment.

CLI equivalent:

```bash
gh workflow run deploy-old-docs.yml \
  --ref dev \
  -f only_version=4.5.0 \
  -f force_rebuild=false
```

### Rebuild and replace one archive

Use the same process with:

```text
only_version: 4.5.0
force_rebuild: true
```

Do this only when the overlay/build output itself must change. A normal
deployment retry should use the existing archive.

### Refresh the full set

Run manually with `only_version` empty and `force_rebuild` false. This follows
the same path as the monthly schedule.

## Validation after a run

Check:

1. `discover` printed the expected version JSON.
2. The matrix contains no prereleases and omits the latest active stable.
3. Cache hits skipped checkout/install/build.
4. Cache misses uploaded exactly one `public-X.Y.Z.tar.gz` asset.
5. Failed versions did not cancel successful matrix entries.
6. Netlify recorded each version alias.
7. The versioned docs page loads assets under `/version/X.Y.Z`.
8. "Edit in CodeSandbox" works on a patched legacy page.
9. A version that already ships the fix was not patched again.

## Troubleshooting

### The monthly run never started

- Confirm the workflow exists on the default branch `dev`.
- Confirm Actions are enabled.
- Check whether GitHub auto-disabled the scheduled workflow after a long period
  of repository inactivity.
- Re-enable it if necessary:

```bash
gh workflow enable deploy-old-docs.yml
```

- Run a single-version manual dispatch before waiting for the next month.

### Discovery returns too few or no versions

- Confirm checkout still uses `fetch-depth: 0`.
- Inspect the current tag naming convention.
- Confirm tags still use `react-magma-dom@X.Y.Z`.
- Do not simply lower the minimum-count guard. Update discovery only after
  understanding the new tag scheme.

### `docs-archive` cannot be created or read

- Check `contents: write`.
- Check the repository `GITHUB_TOKEN` policy.
- Confirm the `docs-archive` tag/release was not replaced with an incompatible
  object.
- Confirm the asset follows `public-X.Y.Z.tar.gz`.

### A cached deployment fails

The legacy build is not involved. Check:

- archive download/extraction;
- whether the asset is corrupt;
- Netlify credentials and permissions;
- Netlify service/API status.

Use `force_rebuild` only if the archived site is actually bad.

### A legacy build fails during install

- Reproduce with `only_version` and `force_rebuild: true`.
- Confirm Node 22 and `engine-strict=false`.
- Confirm `--legacy-peer-deps` was not removed.
- Identify dependency-registry or removed-package failures.
- Avoid changing every version to fix one tag; add a narrowly detected
  compatibility path where possible.

### The build reports `File is not defined`

The old Node version is being used. Restore the explicit Node 22 setup rather
than trusting the release tag's `.nvmrc`.

### Gatsby fails with an OpenSSL/MD4 error

Confirm `NODE_OPTIONS=--openssl-legacy-provider` is present on the build step.

### `_styled` is missing or declared twice

- Missing: confirm the Emotion 10 detection and built artifact path.
- Declared twice: confirm the guard checks for an existing `_styled` import
  before prepending the shim.

### CodeSandbox still fails

- Confirm the checked-out tag contains `react-codesandboxer`; that controls
  whether the overlay applies.
- Confirm the selected variant matches major and Emotion family.
- Confirm `update-package.js` added `lz-string` and removed the old package.
- Rebuild that single version and replace the archive.

### Netlify deploys but the version URL/assets are wrong

- Confirm `PATH_PREFIX` was `/version/X.Y.Z` during the build.
- Confirm the Netlify alias is exactly `X.Y.Z`.
- Confirm `production-deploy` was not enabled.
- Check the landing/version page link and Netlify routing separately.

## What must not be removed casually

- `.github/workflows/deploy-old-docs.yml` from `dev`;
- the monthly schedule and manual-dispatch recovery path;
- full tag history in `discover`;
- the minimum discovery guard;
- the `docs-archive` GitHub Release and assets;
- `patches/codesandbox/`;
- the Node, peer-dependency, OpenSSL, and Emotion compatibility steps;
- `fail-fast: false`;
- the version-specific Netlify alias behavior.

## Change procedure

1. Test the change with one representative version per dependency family:
   v2, Emotion 10, and Emotion 11.
2. Use `only_version`; do not start with the full matrix.
3. Validate both cache-hit and forced cache-miss paths when changing archive
   logic.
4. Confirm the CodeSandbox button and versioned assets in the deployed result.
5. Confirm a full discovery dry view contains the expected versions.
6. Keep the workflow on `dev`.
7. Add a `react-magma-docs` patch changeset.

## Key history

- PR #2495 — durable client-side CodeSandbox fix used by the overlay.
- `39ae11175` — initial unified, build-once old-docs workflow.
- PR #2522 / `80535d337` / `ea78d1c50` — merged unified workflow and removed
  the previous v2/per-version jobs.
- `1acba65d5` — added Netlify deployment/status permissions and v2.6.2 links.
- `0943e7883` — changed the workflow from test triggering to the production
  monthly cron and simplified comments.
