# Summary of Changes

## react-magma-dom
1. Updates all components to use [new color palette](https://next--upbeat-sinoussi-f675aa.netlify.app/design-intro/colors/) and [font](https://next--upbeat-sinoussi-f675aa.netlify.app/design-intro/typography/) (Work Sans)
2. Focus states changed from dotted to solid outlines

## react-magma-docs
1. Face lift! New logo, home page and sidebar to match new colors
2. All design pages and guidelines have been updated
3. Updated many examples to fix the CodeSandboxes

## @react-magma/dropzone
1. Updates with new colors

# List of all Changes

## Breaking Changes
* Alert / Banner / Toast: variant `muted` has been removed
* Buttons: variant `outline` and color `success` have been removed
* ProgressBar: `ProgressBarColor` `pop` and `pop02` have been removed
* Tag: variants `success` and `danger` have been removed


## How to resolve breaking changes
**TODO**

## New
* ButtonGroup: new component
* Spinner: Adds `isInverse` support
* Badge: Adds `isInverse` support
* Modal: Adds `isInverse` support
* Card: Adds a `cardCalloutType` of `info`
* DatePicker: Adds `isInverse` support
* Heading: `expressive` has a new size of `heading2XLarge`
* Table: sortable tables have the pointer cursor

## Changed
* Toast: fixes misalignment with closing X
* Tooltip: fixes z-index bug