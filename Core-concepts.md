# Grouping

## Globals
Globals contains code that other components can inherit and modify, but is not designed to be directly included in other elements, modules or views.
* Fonts
* Icons
* Libraries - 3rd party CSS / JS
* Mixins
* Typography
* Variables

## Elements
Smallest UI parts should be added to this group.

Elements can't depend on another element.

## Modules
It's the place for complex UI parts, which use already created elements and custom code to connect it together.

Module can't depend on another module.

## Views
Designed to be a preview of already created elements and modules.

***

# Naming

* Group name needs to be plural
* Component name needs to be singular
* Follow Single Responsibility Principle
* Component name shouldn't be related to any project or place in layout

   Bad: `filters`

   Good: `dropdown-list` or `collapsible-list`
* Avoid using `box`, `block`, `item`, `info`, `text`, `cms` in component names
* Avoid generous names like `info-box`, `new-label`
* Avoid naming two components in similar way i.e. `cms-subcategories` and `cms-subcategory`
* By default alpaca components uses up to 7 step grayscale

***
# SASS Variables naming

* Follow BEM-like naming convention i.e. when you component name is `button` and you are creating a variable for a `padding` it should be `$button__padding`.

Same as in BEM, you are not allowed to build construction like `$button__icon__padding`, it should be `$button__icon-padding`.

Variables related to the pseudo-classes and pseudo-selectors should be treated as a BEM elements `$button__color-hover`.

Also, BEM modificators are allowed in variables `$button__padding--secondary`, you can even stack them like this `$button__padding--secondary--dark`.

To target variable to specific breakpoint adding `\@breakpoint` at the end of the variable name `$button__padding\@medium`. Always use `small`, `medium`, `large` etc. to describe the breakpoint.

Examples of proper variables names:
```scss
$swatch__option-border
$swatch__option-border-color-hover

$swatch__option-image-height\@large

$swatch__option-size--small
$swatch__option-image-width--small
$swatch__option-image-width--small\@large
```

***

If you need some inspiration how to name your component check one of these libs:
* https://semantic-ui.com/introduction/integrations.html
* https://v4-alpha.getbootstrap.com/components/alerts/
* http://demo.patternlab.io/
