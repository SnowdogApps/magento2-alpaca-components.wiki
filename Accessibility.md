# Accessibility

## `aria-label` for buttons

We should add `aria-label` attribute to button if:
* the button doesn't have a label text - it contains an icon or image instead
* if we want that the information about button action was different than label text, 
ex. label text is `Go` or `Ok` (it doesn't explain what is the action for this button) we should implement in `aria-label` text like `Show product details` or `Click to accept conditions`.
* if label text of button is invisible/hidden
