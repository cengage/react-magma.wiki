**NOTE: react-magma-dom version 3.0.0 was an accidental release. Please use ^3.1.x.**

# Summary of Changes

## react-magma-dom
* Updates all components to use a [new color palette](https://next--upbeat-sinoussi-f675aa.netlify.app/design-intro/colors/) and [font](https://next--upbeat-sinoussi-f675aa.netlify.app/design-intro/typography/) (Work Sans)
* Focus states changed from dotted to solid outlines

## react-magma-docs
* Face lift! New logo, home page and sidebar to match new colors
* All design pages and guidelines have been updated
* All components should display their props table
* Updated many examples to fix the broken CodeSandboxes

## @react-magma/dropzone
* Updates with new colors

## @react-magma/header
* Updates with new colors

## @react-magma/schema-renderer
* Updates with new colors, uses ButtonGroup.
* _NOTE: this package is still in BETA._

## @react-magma/charts
* This is the only component that doesn't support `isInverse` at this time

***


# List of all Changes

## Breaking Changes
#### Alert / Banner / Toast
* variant `muted` has been removed => Check with your team's designer to determine replacement

#### Buttons
* Margins from buttons have been removed => Use `ButtonGroup` component to wrap multiple buttons or dropdowns together
* Variant `outline` and color `success` have been removed => Replace with `primary` or `secondary`

#### ProgressBar
* `ProgressBarColor` `pop` and `pop02` have been removed => Replace with `primary`

#### Tag
* variants `success` and `danger` have been removed => Replace with `default` or `primary`

## New
* Badge: Adds `isInverse` support. No longer has hover/focus styles.
* Banner: Adds `isInverse` support
* ButtonGroup: New component. Should be used to wrap more than one Button or Dropdown.
* Card: Adds a `cardCalloutType` of `info`
* DatePicker: Adds `isInverse` support
* Heading: `expressive` has a new size, `heading2XLarge`
* Modal: Adds `isInverse` support
* TablePagination: Adds `isInverse` support
* Spinner: Adds `isInverse` support

## Bug Fixes
* Input: Fixes position overlap when `isClearable={true}` && `iconPosition="top"`
* Table: Sortable tables have the pointer cursor
* TimePicker: onChange is now called on `Backspace` key press
* Toast: Fixes misalignment with closing X
* Tooltip: Fixes z-index bug

## Removed Deprecations
* Dropdown: `onBeforeShiftFocus` prop