### Core Branches

| Branch      | Purpose                        | NPM Tag     |
|------------|--------------------------------|-------------|
| `main`     | Current stable release (V5.x)  | `latest`    |
| `dev`      | Next minor/patch release V5.x  | `next`      |
| `v4/main`  | Stable V4.x release            | `v4-latest` |
| `v4/dev`   | Development branch for V4.x    | `v4-next`   |

### Feature and Fix Branches

| Branch Pattern     | Purpose                  | Base Branch |
|-------------------|--------------------------|-------------|
| `feature/*`       | New features for V5.x    | `dev`       |
| `v4/feature/*`    | New features for V4.x    | `v4/dev`    |
| `fix/*`           | Bug fixes for V5.x       | `dev`       |
| `v4/fix/*`        | Bug fixes for V4.x       | `v4/dev`    |
| `patch-v5/*`      | Critical patches for V5.x| `main`      |
| `patch-v4/*`      | Critical patches for V4.x| `v4/main`   |

## Workflow for Different Change Types

### Bug Fixes

#### V5.x-Only Bug Fix

1. Create branch `fix/issue-description` from `dev`
2. Fix the issue and create a PR to `dev`
3. After merge, changes will be included in the next V5.x release

#### V4.x-Only Bug Fix

1. Create branch `v4/fix/issue-description` from `v4/dev`
2. Fix the issue and create a PR to `v4/dev`
3. After merge, changes will be included in the next V4.x release

#### Bug Fix for Both Versions

1. Create branch `fix/issue-description` from `dev`
2. Fix the issue and create a PR to `dev`
3. After merge, create a new branch `v4/fix/issue-description` from `v4/dev`
4. Apply the same fix (with any V4-specific adjustments) and create a PR to `v4/dev`

### New Features

#### V5.x Feature

1. Create branch `feature/feature-name` from `dev`
2. Implement the feature and create a PR to `dev`
3. After merge, changes will be included in the next V5.x release

#### V4.x Feature

1. Create branch `v4/feature/feature-name` from `v4/dev`
2. Implement the feature and create a PR to `v4/dev`
3. After merge, changes will be included in the next V4.x release

### Critical Patches

For urgent fixes that need to be released immediately:

1. Create a branch `patch-v5/issue-description` from `main`
2. Fix the issue and create a PR to `main`
3. After merge, changes will be published in a patch release

Similar process for V4.x patches using `patch-v4/issue-description` from `v4/main`.

## CI/CD Configuration

### GitHub Workflows

| Workflow                | Trigger Branches | Purpose                                 |
|-------------------------|------------------|-----------------------------------------|
| `publish-latest.yml`    | `main`           | Publish V5.x releases with `latest` tag |
| `publish-next.yml`      | `dev`            | Publish V5.x pre-releases with `next` tag |
| `publish-v4-latest.yml` | `v4/main`        | Publish V4.x releases with `v4-latest` tag |
| `publish-v4-next.yml`   | `v4/dev`         | Publish V4.x pre-releases with `v4-next` tag |
| `publish-patch-v5.yml`  | `patch-v5/*`     | Publish V5.x patch releases             |
| `publish-patch-v4.yml`  | `patch-v4/*`     | Publish V4.x patch releases             |

### Version Bumping

- Both V5.x and V4.x versions will continue using changesets for version management
- Each package will maintain independent versioning across both version lines

## Release Process

### V5.x Releases

1. Features and fixes are merged into `dev`
2. When ready for release, changes are merged from `dev` to `main`
3. GitHub Actions workflow builds and publishes to NPM with the `latest` tag
4. Documentation is deployed to `/version/latest` and specific version URL

### V4.x Releases

1. Features and fixes are merged into `v4/dev`
2. When ready for release, changes are merged from `v4/dev` to `v4/main`
3. GitHub Actions workflow builds and publishes to NPM with the `v4-latest` tag
4. Documentation is deployed to `/version/v4-latest` and specific version URL
