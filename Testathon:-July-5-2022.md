# Areas of focus for Testathon

## Components that have been updated recently:

### Buttons
* Margin has been removed from buttons. We should look at different components and examples that use buttons to ensure they have the appropriate visual styles

### ButtonGroup
* NEW component. Ensure it behaves as expected and examples are properly documented

### TimePicker
* Bug fix: onChange should be called when the Backspace key is pressed

### Input
* When using the `isClearable` prop and an icon, they should be aligned appropriately

### Toasts
* Should have dropshadows

### Table
* Supports isInverse
* Sortable tables should have the pointer cursor 
* Has a new prop `hasOuterBorder`

### Dropdown
* Supports isInverse

### Badge
* Supports isInverse. Has correct styles (hover/focus)

### Tooltip
* Tooltips should have the correct positioning and have the highest z-index

### Documentation pages recently updated
* Pagination
* Spinner
* Table
* Tabs
* Tags
* All docs pages should display the props table at the bottom


## Issues from Perkins that have been addressed:
* Alert Component: text and background colors used for Danger and Danger Dismissible alerts do not have enough contrast.
* Banner Component: text and background colors used for Default (danger) banner does not have enough contrast.
* The light blue color (#B3DBFC) that is used for the focus border for various components with an inverse color scheme will not have sufficient contrast when placed on a white background.
* Badge Component: The light blue color (#B3DBFC) that is used for the focus border for the inverse Badge component does not have sufficient contrast when placed on a purple background (#2A2F77). Current contrast ratio is 2.36:1.
* Badge Component: text color (#742219) and background color (#E78484) used when the Clickable Danger badge has focus does not have enough contrast. Current contrast is 4.04:1
* Container Component: the component includes a hyperlink that is not underlined and uses the same color as static text in the component.
* Container Component: text and background colors used when the link inside the success alert has focus does not have enough contrast. The focus ring also does not have enough contrast.
* Container Component: text and background colors used for both the selected and unselected tabs as well as static text in the Inverse version of the component do not have enough contrast.
* Container Component (Inverted): text and background colors used when the link inside the warning alert has focus does not have enough contrast. The focus ring also does not have enough contrast.
* Dropdown Component: the dropdown with custom icon button has a light version where the light blue focus indicator does not have enough contrast against a white background.
* Dropdown Component: the dropdown with split button has a light version where the light blue focus indicator does not have enough contrast against a white background.
* Dropdown (With Form) Component: when bringing focus to the password text field, a focus border displays. Then when pressing the Tab key to bring focus to the Show Password button, a focus border displays on the button but is still visible on the text field.
* Modal Component (Inverse): the light blue color (#B3DBFC) that is used for the focus border on the Show Modal button with an inverse color scheme does not have sufficient contrast on a white background.
* Tabs (Background Color) Component: text and background colors used for unselected tab does not have enough contrast.
* Pagination Component: The light blue color (#B3DBFC) that is used for the focus border for the inverse Pagination component does not have sufficient contrast when placed on a purple background (#2A2F77). Current contrast ratio is 2.36:1.
