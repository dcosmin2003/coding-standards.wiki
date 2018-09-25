1. [Formatting](#formatting)
2. [Comments](#comments)
3. [OOCSS and BEM](#oocs-bem)

# Formatting
* Use soft tabs (2 spaces) for indentation
* Prefer dashes over camelCasing in class names. 

`    Good: .component--top-hero-panel<br />`
    `Bad:  .componentTopHeroPanel<br />`
    `Bad:  .component_top_hero_panel<br />`

* Underscores and PascalCasing are okay if you are using BEM (see OOCSS and BEM below).
* Do not use ID selectors
* When using multiple selectors in a rule declaration, give each selector its own line.
* Put a space before the opening brace { in rule declarations
* In properties, put a space after, but not before, the : character.
* Put closing braces } of rule declarations on a new line
* Put blank lines between rule declarations