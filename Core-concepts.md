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

Elements can't depend on other element.

## Modules
It's place for complex UI parts, which use already created elements and custom code to connect it together.

Module can't depend on other module.

## Views
Designed to be a preview of already created elements and modules. You shouldn't write any custom code here.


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


If you need some inspiration how to name your component check one of these lib:
* https://semantic-ui.com/introduction/integrations.html
* https://v4-alpha.getbootstrap.com/components/alerts/
* http://demo.patternlab.io/
