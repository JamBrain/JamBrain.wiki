Many languages. Many styles.

# Common Styles
### Tabs, not spaces
Unless it's Markdown, prefer tabs not spaces.

### K&R Brackets
```
if ( statement ) {
    do_thing();
}
```

# PHP Style
We're using PHP 7 on the live server, but at the moment the toolchain only supports PHP 5.6.

### Use const (where possible)
```
const MY_CONSTANT = 10;

if ( defined("MY_CONSTANT") ) {
}

// TODO: Other Examples
```

# JavaScript Style

# CSS Style

* CSS 3 and/or 4 (via a preprocessor)
  * https://en.wikipedia.org/wiki/Comparison_of_layout_engines_(Cascading_Style_Sheets)
* PostCSS: https://github.com/postcss/postcss
  * AutoPrefixer

Things to consider:
* http://codeguide.co/#css
* BEM
  * `.btn {}  .btn--element {}  .btn--modifier {}`
  * http://getbem.com/naming/
  * https://css-tricks.com/bem-101/
* RSCSS :+1: 
  * `.search-form {}  .search-form .-variant {}  ._helper {}`
  * https://github.com/rstacruz/rscss 
* ECSS
  * `.ns-ModuleName_Component-variant {}`
  * http://ecss.io/slides1
  * https://benfrain.com/blog/

Desired Featueres:
* Variables
  * CSS 4: `--myvariable: value; var(--myvariable)`
  * Less: `@myvariable: value; @myvariable`
    * http://lesscss.org/
  * Sass: `$myvariable: value; $myvariable`
    * http://sass-lang.com/
  * PHP: `$myvariable = "value"; <?=$myvariable?>`
* Nesting
* Mixins?
  * Undecided how actually important this is, given that CSS is easier to understand if everything you care about is in one place (i.e. what nesting would allow).