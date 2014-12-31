### Editor config
In Sassquatch2, we use real tabs instead of spaces. To be sure your editor is using the correct settings when working with this repo, you can make use of the `.editorconfig` [file](https://github.com/meetup/sassquatch2/blob/master/.editorconfig) in the root directory. 
Many editors support editorconfig by default, but if yours does not, you can download a plugin [here](http://editorconfig.org/#download).

### PCV class name convention
```sass
.base { }
.parent-child { }
.base--variant { }
.parent-child--variant { }
```

```html
<ul class="specialList specialList--blue">
    <li class="specialList-item">...</li>
    <li class="specialList-item--specialVariant">...</li>
</ul>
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