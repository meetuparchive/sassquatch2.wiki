### Editor config
- tabs, not spaces
- use .editorconfig with your editor of choice (links TK)

### PCV class name convention
- page TK

```sass
.base { }
.parent-child { }
.base--variant { }
.parent-child--variant { }
```

```html
<div class="marginBottom--half" />
```

### @extend and @mixin
- do/don't list TK
    - cascade mangling
    - selector garbage
    - cascade insertion with extends
    - single point of truth
    - never extend a non-silent placeholder

### Documentation
- hologram doc TK
    - all new outputting AND silent scss (functions, mixins, etc) must be documented
    - doc structure

### Browser Support
- TK