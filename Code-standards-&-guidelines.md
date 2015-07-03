### Editor config
In Sassquatch2, we use real tabs instead of spaces. To be sure your editor is using the correct settings when working with this repo, you can make use of the `.editorconfig` [file](https://github.com/meetup/sassquatch2/blob/master/.editorconfig) in the root directory. 
Many editors support editorconfig by default, but if yours does not, you can download a plugin [here](http://editorconfig.org/#download).

### PCV class name convention
In Sassquatch 2, hyphens carry meaning. Single and double hyphens form a grammar used to explicitly describe the meaning of a class. Double dashes (`--`) denote a variant or modification of a base class. Single dashes (`-`) describe a parent-child relationship.

__Avoid location-dependent styles as much as possible__; components should aim to look the same regardless of where they live in the DOM. When ancestry can not be avoided, show the relationship of elements explicitly with the `parent-child` single hyphen pattern.

While sometimes verbose, this should help developers roughly understand the intention of a class without looking it up in documentation.

```sass
.base { }
.parent-child { }
.base--variant { }
.parent-child--variant { }
.parent--variant-child { }

// Deduction through naming convention:
//
// We can tell that "head" is a child of "view"
// the "transparent" variant probably makes the view-head element transparent
.view-head--transparent { }
```

```html
<ul class="specialList specialList--blue">
    <li class="specialList-item">...</li>
    <li class="specialList-item specialList-item--specialVariant">...</li>
</ul>
```

`property--value` and `noun--verb` are also acceptable uses of the double hyphen:

```sass
.property--value { }
.valign--center { }
.button--primary { }
// etc.
```

__Do/Don't Examples:__

```sass
.vertical-align { } // DON'T separate words with hyphens when they describe a single concept
.verticalAlign { }  // DO use camelCase for multi-word concepts

.margin-bottom { } // DON'T use a single hyphen to mark property from value, subject from verb, or base from variant
.margin--bottom { } // DO use double hyphens for that.
```

__Conditional classes (underscores)__
We only use underscores in class names that conditionally apply styles. At the time of writing, that means javascript-conditional classes and media-conditional classes.

```Sass
.atLarge_base--variant { "styles only applied to base class in large viewports" }
.atMedium_gridList--has2 { "use 2 columns in gridList at medium breakpoint" }

.hasJS_display--none { "hides element only in browsers with javascript" }
.hasJS_display--block { "element will be hidden unless javascript is available" }
```

### @extend and @mixin
Better guidelines TK, but in the meantime, [Idiomatic Sass](https://github.com/anthonyshort/idiomatic-sass) covers this pretty well.

- do/don't list TK
    - cascade mangling
    - selector garbage
    - cascade insertion with extends
    - single point of truth
    - never extend a non-silent placeholder

### Documentation
We generate docs from structured code comments using [hologram](https://github.com/trulia/hologram). Pull requests should include relevant documentation updates.

Please see [these examples](https://github.com/trulia/hologram#documenting-your-styles-and-components) for more details.

### Browser Support
TK

### il8n
Please use the [i18n mixins](http://meetup.github.io/sassquatch2/sass_utils_%7C_mixins_&_placeholders.html#i18n) when to filter styles to language when appropriate.