Many languages. Many styles.

# Common Styles
### Tabs, not spaces
Unless it's Markdown, prefer tabs not spaces. Each tab is 4 spaces wide.

### K&R Brackets
```
if ( statement ) {
    do_thing();
}
```

### Function Naming
```
function ns_SubjectTheAction() {
}
```
* `ns` - One word (or abbreviation) namespace
* `Subject` - One word Subject, the thing we're doing something about. Optional if the namespace is specific enough that we only need to describe the action.
* `TheAction` - Specifically what we're doing.

#### On Reading Order
##### Users
* `user_Get()`
* `user_GetByMail()`
* `user_Set()`
* `user_Add()`
* `user_Remove()`

##### User Passwords
* `user_PasswordHash()`
* `user_PasswordVerify()`

##### User Strikes
* `user_StrikeGet()`
* `user_StrikeGetByUserId()`
* `user_StrikeAdd()`
* `user_StrikeRemove()`

The only exception are questions. Questions **must** return a boolean.
* `IsSubjectQuestion` - If it has something, or something is true.
* `HasSubject` - If it has something (member, status).
* `DoesSubjectQuestion` - If something needs to happen.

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

Things to consider:
* https://google.github.io/styleguide/javascriptguide.xml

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
  * `.search-form {}  .search-form .-variant {}  .search-form > .button {}  ._helper {}`
  * http://rscss.io/
    * http://rscss.io/pitfalls.html
  * https://github.com/rstacruz/rscss 
* ECSS
  * `.ns-ModuleName_Component-variant {}`
  * http://ecss.io/slides1
  * https://benfrain.com/blog/
* ITCSS
  * https://speakerdeck.com/dafed/managing-css-projects-with-itcss#49

Desired Featueres:
* Variables
  * CSS 4: `--myvariable: value; var(--myvariable)`
    * https://developers.google.com/web/updates/2016/02/css-variables-why-should-you-care?hl=en
  * Less: `@myvariable: value; @myvariable`
    * http://lesscss.org/
    * Variables can be declared **anywhere** in a file. 
    * If the same name is used multiple times, the last value in a scope is used.
      * http://lesscss.org/features/#variables-feature-lazy-loading
      * https://getcrunch.co/2015/10/08/less-the-worlds-most-misunderstood-css-pre-processor/
    * Made in JS, so can literally be included in your web code and run live right in the browser
  * Sass: `$myvariable: value; $myvariable`
    * http://sass-lang.com/
    * Variables must be declared before they are used
  * PHP: `$myvariable = "value"; <?=$myvariable?>`
    * Variables must be declared before they are used
* Nesting
  * http://tabatkins.github.io/specs/css-nesting/
  * The & selector (parent)
* Mixins?
  * Undecided how actually important this is, given that CSS is easier to understand if everything you care about is in one place (i.e. what nesting would allow).

References:
* Sass vs. Less: https://gist.github.com/chriseppstein/674726
  * NOTE: This _was_ a decent comparison, but it's years out-of-date. Claims some features are unsupported by Less, which is not the case.