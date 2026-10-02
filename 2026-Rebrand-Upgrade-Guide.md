The 2026 Magma theme is a major release (v6 & v7) that replaces the legacy color ramps, updates the neutral scale and expands the border radius scale. Applications that reference theme tokens directly should review those references when upgrading.

No breaking changes in @react-magma/charts or @react-magma/dropzone (color-only changes).
No removed aria-/roles, data-testid hooks, or element-tag swaps.

# What version should I upgrade to?

## Currently using v4.x
* Upgrade to react-magma-dom v6.0.0
* Upgrade to charts 16.0.0
* Upgrade to dropzone 16.0.0
* No change to icons

## Currently using v5.x
* Upgrade to react-magma-dom v7.0.0
* Upgrade to charts 15.0.0
* Upgrade to dropzone 15.0.0
* No change to icons

## Meaning of different versions 
* v4.x: blurple theme + React 17 support
* v5.x: blurple theme + React 18 support
* v6.x: new rebranded blue theme + React 17 support
* v7.x: new rebranded blue theme + React 18 support

# Breaking changes

1. **40 theme color tokens removed** from Colors interface / magma.colors (e.g. primary100–700, secondary500–700, tertiary500–700, info100–700, danger100–400/600/700, warning100–400/600/700, success100–400/600/700).
    - TS consumers referencing these fail to compile; JS consumers get undefined → silently broken styles.
3. **Button/Tab/NavTab** default **textTransform** flipped from uppercase → none. 
    - Every consumer not explicitly setting this prop gets a silent visual regression (labels switch from ALL CAPS to normal case).
4. **Card** default rendering changed: **calloutType** now renders as a full 2px border instead of a left accent-bar (old :before/padding removed), and new default props **borderRadius**/**cornerTreatment** give every Card a 16px radius with one square corner instead of the previous uniform rounded corners
    - Affects all existing <Card> usage by default.
1. **neutral100 semantically changes** from white (#FFFFFF) to near-white gray (#F7F9FC).
    - The whole neutral scale is renumbered (pure white/black moved to new neutral0/neutral1200). Key still exists (compiles fine) but silently changes rendered colors for anyone referencing it directly.
2. **TablePagination** DOM structure substantially restructured (new wrapper elements, icon swap)
    - Only impacts consumers doing fragile CSS-selector overrides into internal markup.

# New props

- **Card**: **borderRadius** (CardBorderRadius, default medium) and **cornerTreatment** (CardCornerTreatment, default squareTopLeft) — plus two new exported enums CardBorderRadius and CardCornerTreatment.
- **NavTabs**: **hasBorder**?: boolean (default false) — controls the divider border.
- **Tabs**: **hasBorder**?: boolean (default true) — controls the divider border.
- **DateFieldInputProps**: disabled?: boolean (now wired through to each segment input, the divider, and aria-disabled).
- **UseTimePickerProps/TimePickerProps**: disabled?: boolean (default false).


# Color Tokens

The base semantic tokens `primary`, `secondary`, `tertiary`, `info`, `danger`,
`warning` and `success` remain available. Their numbered legacy ramps were
removed in favor of the new brand and primitive palettes.

- **`primary100`–`primary700`:** Choose the appropriate `brand`, `blue`,
  `cyan` or `indigo` token for the color's role. Use `primary` when the
  semantic primary color is intended.
- **`secondary500`–`secondary700`:** Choose the appropriate `brand`,
  `tangerine` or `yellow` token. Use `secondary` when the semantic secondary
  color is intended.
- **`tertiary500`–`tertiary700`:** Choose the appropriate `brand`, `blue` or
  `cyan` token. Use `tertiary` when the semantic tertiary color is intended.
- **`info100`–`info700`:** Use the corresponding `blue100`–`blue1000`
  primitive, or `info` for the base semantic color.
- **`danger100`–`danger700`:** Use the corresponding `red100`–`red1000`
  primitive, or `danger` for the base semantic color.
- **`warning100`–`warning700`:** Use the appropriate `yellow100`–`yellow1000`
  or `tangerine100`–`tangerine1000` primitive, or `warning` for the base
  semantic color.
- **`success100`–`success700`:** Use the corresponding `green100`–`green1000`
  primitive, or `success` for the base semantic color.

The neutral scale has also been redefined. In the previous theme,
`neutral100` represented white. Use `neutral0` when white is intended. Because
the values assigned to the remaining neutral stops have changed, review each
neutral token according to its visual purpose instead of retaining the same
stop number automatically.

For example, replace `magma.colors.neutral100` with
`magma.colors.neutral0` when white is intended, and replace a reference such
as `magma.colors.danger600` with the new `magma.colors.red600` primitive.

# Border Radius Tokens

`borderRadiusSmall` changed from `4px` to `8px`. To preserve the previous
4px appearance, replace it with `borderRadiusExtraSmall`.

- `borderRadiusNone`: `0px`
- `borderRadiusExtraSmall`: `4px`
- `borderRadius`: `8px`
- `borderRadiusSmall`: `8px`
- `borderRadiusMedium`: `16px`
- `borderRadiusLarge`: `24px`
- `borderRadiusExtraLarge`: `40px`

# Typography Tokens

The default body and heading font changed from Work Sans to Inter. Some larger
type-scale line heights changed, `size15` now represents a 64px font and
`size16` was added for the 72px font size. Review layouts that reference these
larger type-scale tokens directly.
