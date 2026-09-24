# Breaking changes


1. 40 theme color tokens removed from Colors interface / magma.colors (e.g. primary100–700, secondary500–700, tertiary500–700, info100–700, danger100–400/600/700, warning100–400/600/700, success100–400/600/700). TS consumers referencing these fail to compile; JS consumers get undefined → silently broken styles.
3. Button/Tab/NavTab default textTransform flipped from uppercase → none. Every consumer not explicitly setting this prop gets a silent visual regression (labels switch from ALL CAPS to normal case).
4. Card default rendering changed: calloutType now renders as a full 2px border instead of a left accent-bar (old :before/padding removed), and new default props borderRadius/cornerTreatment give every Card a 16px radius with one square corner instead of the previous uniform rounded corners — affects all existing <Card> usage by default.
4. TooltipArrow export removed from react-magma-dom/src/index.ts — any consumer importing it will fail to build.
1. neutral100 semantically changes from white (#FFFFFF) to near-white gray (#F7F9FC); the whole neutral scale is renumbered (pure white/black moved to new neutral0/neutral1200). Key still exists (compiles fine) but silently changes rendered colors for anyone referencing it directly.
2. TablePagination DOM structure substantially restructured (new wrapper elements, icon swap) — only impacts consumers doing fragile CSS-selector overrides into internal markup.


No breaking changes in @react-magma/charts or @react-magma/dropzone (color-only changes; internal-only type changes).
No removed aria-/roles, data-testid hooks, or element-tag swaps.

# Additions

Publicly documented new props:
• Card: borderRadius (CardBorderRadius, default medium) and cornerTreatment (CardCornerTreatment, default squareTopLeft) — plus two new exported enums CardBorderRadius and CardCornerTreatment.
• NavTabs: hasBorder?: boolean (default false) — controls the divider border.
• Tabs: hasBorder?: boolean (default true) — controls the divider border.
• DateFieldInputProps: disabled?: boolean (now wired through to each segment input, the divider, and aria-disabled).
• UseTimePickerProps/TimePickerProps: disabled?: boolean (default false).


Internal (@internal-tagged) styling override props — not intended for public consumption but technically part of the typed public interfaces:
• FormFieldContainerBaseProps: errorMessageColor, errorIconColor, labelColor, labelFontWeight, messageColor
• InputMessageProps: messageColor
• InputBaseProps: iconColor, placeholderColor, textColor
• InputWrapperStylesProps: backgroundColor, borderColor, errorBorderColor
• LabelProps: fontWeight, textColor
• CharacterCounterProps: messageColor
• StyledLabelProps (internal styled component): textColor

Also a new exported helper getInputFormFieldColors(theme, isInverse) in FormFieldContainer that returns the internal color-override props for consumers building custom inputs (e.g., used by DateFieldInput).
All of these are additive/optional and don't remove or retype existing props, so they're safe — though the @internal ones suggest the team intends them as implementation details for the rebrand rather than a stable public API (worth flagging in the PR/changeset if they're meant to stay unexported from docs).