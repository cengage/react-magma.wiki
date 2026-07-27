# Theming and Design Tokens

## Status

As of July 27, 2026, this work is on
`feat/theme-css-var-bridge` and is **not merged into `dev`**.

The branch introduces a validated design-token pipeline and a public runtime
CSS-variable API while preserving the existing `ThemeContext` contract.
Alert and selected Button styles are proof migrations, not a claim that every
component is tokenized.

The branch is not currently green: `npm run check:tokens` reports
`packages/react-magma-dom/src/theme/tokenContract.ts` as stale. Before review or
merge, run `npm run generate:tokens`, inspect the generated contract diff, and
then run the full repository definition of done. Do not update the generated
file by hand.

Relevant branch:
[feat/theme-css-var-bridge](https://github.com/cengage/react-magma/tree/feat/theme-css-var-bridge)

## Why this work exists

React Magma historically reads values directly from an Emotion theme. That
supports custom themes, but it has three limitations:

- applications cannot override styling with normal scoped CSS;
- component code is coupled to the shape of the legacy theme;
- a future Figma token export could accidentally expose Figma's organization
  as React Magma's public API.

The new system separates those concerns:

```mermaid
flowchart LR
  A["Figma / DTCG source"] --> B["Magma path adapter"]
  B --> C["Validator and generator"]
  C --> D["Typed runtime contract"]
  D --> E["token.var(...)"]
  E --> F["Component CSS"]
  G["ThemeContext"] --> E
  H["Consumer --magma-* override"] --> F
```

The key design statement is:

> Figma owns design data, React Magma owns the stable public token paths, CSS
> custom properties provide runtime overrides, and `ThemeContext` remains the
> backward-compatible fallback.

## Goals and non-goals

### Goals

- Provide stable `--magma-*` custom properties.
- Preserve existing custom `ThemeContext` themes during gradual migration.
- Give component authors typed token paths.
- Support primitive, semantic, and component-specific override levels.
- Validate aliases, types, values, mappings, and generated files in CI.
- Keep Figma/DTCG source paths behind a React Magma compatibility mapping.

### Non-goals in the current branch

- Migrating every component in one release.
- Removing `ThemeContext` or the existing `magma` theme.
- Publishing `@react-magma/design-tokens` as a supported consumer package.
- Supporting arbitrary CSS-variable prefixes. The `--magma-` prefix is the
  stable contract.
- Inventing semantic tokens for interaction colors still computed in
  JavaScript. Those need design ownership first.

## Token layers

The source demonstrates three layers:

| Layer     | Example                              | Use                               |
| --------- | ------------------------------------ | --------------------------------- |
| Primitive | `color.info.500`                     | Raw palette or scale value.       |
| Semantic  | `semanticColors.status.info.surface` | Meaning shared across components. |
| Component | `components.alert.info.background`   | A specific component decision.    |

An Alert background can alias the semantic info surface, which can alias a
primitive info color. `token.var(...)` preserves that chain:

```css
var(
  --magma-components-alert-info-background,
  var(
    --magma-semantic-colors-status-info-surface,
    var(--magma-color-info-100, #e8f5fc)
  )
)
```

A consumer can therefore override only Alert, every info surface, or the
underlying palette.

## File ownership

### Source and generation

- `packages/design-tokens/src/magma.tokens.json`
  - DTCG-style token source.
  - Contains primitives, semantic aliases, and proof component tokens.
- `packages/design-tokens/config/magma-paths.json`
  - Maps source paths to stable React Magma paths.
  - This is the compatibility firewall between Figma organization and the
    public API.
- `packages/design-tokens/scripts/generate.mjs`
  - Validates the source and mapping.
  - Generates runtime data, type declarations, CSS, and a token reference.
- `packages/design-tokens/package.json`
  - Defines the private `@react-magma/design-tokens` workspace and its build,
    generate, and check scripts.

### Generated files

- `packages/react-magma-dom/src/theme/tokenPaths.ts`
  - Generated `TokenPath` string union.
  - Kept as a plain union so the library remains compatible with the older
    TypeScript/tsdx toolchain.
- `packages/react-magma-dom/src/theme/tokenContract.ts`
  - Generated runtime metadata: alias, default CSS value, legacy theme path,
    source path, and token type.

Do not edit either file by hand. Change the JSON source or mapping and run the
generator.

### Runtime

- `packages/react-magma-dom/src/theme/tokens.ts`
  - Implements the public helper and fallback resolution.
- `packages/react-magma-dom/src/theme/GlobalStyles/index.tsx`
  - Uses token variables for global styles and can emit the complete active
    token set.
- `packages/react-magma-dom/src/theme/utils/cssVar.ts`
  - Re-exports the stable path-to-variable-name helper.
- `packages/react-magma-dom/src/index.ts`
  - Exports `token`, `TokenPath`, `TokenVarOptions`, `GlobalStyles`, and
    `GlobalStylesProps`.

### Proof migrations

- `packages/react-magma-dom/src/components/AlertBase/index.tsx`
  - Complete semantic lookup for info, success, warning, and danger in normal
    and inverse modes.
- `packages/react-magma-dom/src/components/StyledButton/styles.ts`
  - Demonstrates structural component tokens such as height, padding,
    typography, and border radius.
  - It is intentionally partial where colors still use calculations such as
    `transparentize(...)`.

## Generator behavior

Run:

```bash
npm run generate:tokens
npm run check:tokens
```

`generate:tokens` rewrites generated output. `check:tokens` validates without
rewriting committed files and fails if generated contracts are stale.

The validator rejects:

- tokens without a declared or inherited supported type;
- malformed colors, dimensions, durations, fonts, numbers, or stroke styles;
- missing aliases, cross-type aliases, and alias cycles;
- missing compatibility mappings;
- duplicate public paths;
- mappings that point to missing source tokens;
- unsupported DTCG features such as `$extends`;
- stale committed `tokenPaths.ts` or `tokenContract.ts`.

`check:tokens` is included in root `compiler-checks`. The repository's tests and
build already invoke compiler checks, so stale token output should fail CI.

## Runtime API

### `token.var(path, options?)`

Use this in Emotion or any CSS-valued property:

```ts
token.var('components.alert.info.background', {
  theme: props.theme,
});
```

The active Emotion theme should be supplied while authoring component styles.
Its value becomes the final fallback, preserving existing custom themes.

Options:

- `theme`: theme used to resolve legacy fallbacks;
- `fallback`: explicit string or number fallback;
- `fallback: false`: emit `var(--magma-...)` with no fallback.

`token(path, options)` is callable shorthand for `token.var(path, options)`.

### `token.raw(path, theme?)`

Returns the resolved primitive value for a JavaScript-only consumer:

```ts
token.raw('colors.info500');
```

It follows aliases and theme overrides, but it **cannot react to CSS variable
overrides**. Use it only when the target API cannot accept a `var(...)`
expression.

### `token.cssVarName(path)`

Returns only the stable variable name:

```ts
token.cssVarName('components.alert.info.background');
// --magma-components-alert-info-background
```

Renaming an existing path or changing the prefix is a breaking consumer change.

## `GlobalStyles`

`GlobalStyles` uses token variables for body typography, surfaces, text, links,
hover states, focus outlines, and inverse styles.

Complete variable emission is opt-in:

```tsx
<GlobalStyles emitCssVariables />
```

| Prop               | Default                | Meaning                              |
| ------------------ | ---------------------- | ------------------------------------ |
| `emitCssVariables` | `false`                | Emit the complete active token set.  |
| `cssVarsRoot`      | `:where(:root, :host)` | Selector that receives declarations. |

Scoped example:

```tsx
<section data-site="acme">
  <GlobalStyles emitCssVariables cssVarsRoot='[data-site="acme"]' />
  {children}
</section>
```

Emission defaults to `false` so nested legacy `ThemeContext` providers keep
using component-level fallback values. Changing that default would require a
careful compatibility review.

## Backward-compatibility decisions

- Existing `ThemeContext` values remain valid fallbacks.
- An explicit component-level theme override takes priority over an alias.
- Overridden primitive values are followed through aliases.
- Numeric zero is preserved as a real token value.
- Unknown paths and circular references fail with useful errors.
- The `--magma-` prefix is fixed.
- Public token paths are mapped, not copied blindly from Figma.
- Component migration is gradual and additive.

Treat changes to token paths, fallback ordering, `GlobalStyles` defaults, or
emitted selectors as public API changes.

## Adding or changing a token

1. Add or update the DTCG token in
   `packages/design-tokens/src/magma.tokens.json`.
2. Add or update its stable mapping in
   `packages/design-tokens/config/magma-paths.json`.
3. Run `npm run generate:tokens`.
4. Review generated `tokenPaths.ts` and `tokenContract.ts`; do not hand-edit
   them.
5. Add generator/runtime tests for new behavior, not only snapshots.
6. Migrate component styles through a typed lookup when the component has
   variants or inverse states.
7. Pass the active Emotion theme to `token.var`.
8. Update consumer docs and Storybook examples.
9. Run `npm run compiler-checks`, `npm run lint`, `npm test`, and
   `npm run build`.
10. Perform the repository's breaking-change audit and add a changeset.

## Component migration pattern

Prefer a typed table that states design intent:

```ts
const ALERT_TOKEN_PATHS = {
  info: {
    background: 'components.alert.info.background',
    border: 'components.alert.info.border',
    icon: 'components.alert.info.icon',
  },
} as const;
```

Then resolve the selected path with `token.var(path, { theme })`.

Avoid:

- hard-coding a new palette shade directly in component CSS;
- using the default `magma` object instead of the active theme;
- creating a new semantic name only to avoid a color calculation;
- using `token.raw` in CSS-capable destinations;
- editing generated contracts;
- exposing an unreviewed Figma path directly to consumers.

## Tests already covered

The branch tests:

- path-to-variable-name conversion;
- alias fallback chains;
- `ThemeContext` overrides;
- raw alias resolution;
- zero handling;
- unknown-token and circular-reference errors;
- full CSS-variable emission and opt-out;
- custom root selectors;
- Alert variant/inverse output;
- selected Button structural and color output.

Snapshot churn is expected because Emotion now sees `var(...)` expressions.
Review those diffs for semantic and selector changes; do not accept them
mechanically.

## Remaining rollout work

1. Obtain design-system agreement on public token names and which layers
   consumers may depend on.
2. Decide how the real Figma export enters
   `packages/design-tokens/src/magma.tokens.json`.
3. Confirm whether the private token workspace remains internal.
4. Review bundle-size and generated-contract impact.
5. Validate nested themes, shadow DOM/`:host`, server rendering, and multiple
   scoped `GlobalStyles` instances in representative consumer applications.
6. Migrate components by family, starting with components whose semantics are
   already clear.
7. Add deprecation guidance only after enough coverage exists; do not remove
   `ThemeContext` as part of the initial rollout.

## Troubleshooting

### Generated artifacts are stale

Run:

```bash
npm run generate:tokens
git diff -- packages/react-magma-dom/src/theme/tokenPaths.ts
git diff -- packages/react-magma-dom/src/theme/tokenContract.ts
```

If unexpected paths changed, inspect the source-to-Magma mapping before
committing.

### A CSS override has no effect

Check, in order:

1. the component has actually migrated to `token.var`;
2. the CSS variable name matches `token.cssVarName(path)`;
3. the declaration is in scope for the rendered component;
4. another more-specific component or semantic variable is winning;
5. the destination is not using `token.raw`.

### A custom theme stopped working

Verify that component code passes the active `props.theme` to `token.var`.
Calling it without the active theme falls back to the default `magma` object.

### An alias uses the wrong fallback

Check whether the override was applied at the component, semantic, or primitive
legacy theme path. Then add a focused runtime test; alias priority is subtle and
should not be debugged only through snapshots.

## Key history

- `7e3951178` — initial `--magma-*` bridge and Alert proof.
- `a89b3a847` — DTCG/tokenized architecture and Button proof.
- `0e1a03d6c` — TypeScript 3.x-compatible path typing.
- `2cda37c8d` — strict generator, mapping adapter, CI check scripts, and docs.
- Changeset: `.changeset/feat-theme-css-var-bridge-alert.md`.

See also the branch-local `THEMING_PR_CODE_WALKTHROUGH.md` for a
file-by-file review narrative.
