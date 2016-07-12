This document is divided in to multiple sections

1. [Common Styles](#common-styles)
1. [PHP Coding Style](#php-coding-style)
1. [JS Coding Style](#js-coding-style)
1. [CSS Coding Style](#css-coding-style)

# Common Styles
Where applicable, these style rules are shared across all used languages.

### Tabs, not spaces
Unless it's Markdown, prefer tabs not spaces. Each tab is 4 spaces wide.

##### Tab multi-lines
In certain circumstances, assignments can read nicer if they're tabbed.

```js
var less_files      = ['src/**/*.less','!src/**/_*.less'];
var css_files       = ['src/**/*.css','!src/**/_*.css','!src/**/*.min.css'];
var es6_in_files    = ['src/**/*.es6','!src/**/_*.es6'];
var js_in_files     = ['src/**/*.js','!src/**/_*.js','!src/**/*.min.js'];
```

### K&R style brackets, Stroustrup variant

```js
if ( statement ) {
    thing_Do();
}
else {
    thing_DoOther( 25 );
}
```

https://en.wikipedia.org/wiki/Indent_style#Variant:_Stroustrup

### Breakouts
Occasionally, a line gets too long (over 100 characters).


### Function Naming
```js
function ns_SubjectTheAction() {
}
```
* `ns` - One word (or abbreviation) namespace
* `Subject` - One word Subject, the thing we're doing something about. Optional if the namespace is specific enough that we only need to describe the action.
* `TheAction` - Specifically what we're doing.

### On Reading Order
Calls containing the words `Get`, `Set`, `Add`, and `Remove` are expected to operate on data. Other calls will not.

##### ID centric operations
These calls operate on live data.
* `user_Get(...)` - Get by UserID. In rare cases, UserID can be implied (current user)
* `user_GetByMail(...)` - Get by Mail (no UserID required)
* `user_GetIdByMail(...)` - Lookup the UserID by Mail
* `user_Set(...)` - Overwrite by UserID
* `user_Add(...)` - Add new. Returns UserID
* `user_Remove(...)` - Remove by UserID

##### ID-less child operations
Subject is Passwords (User Passwords). These **DO NOT** operate on live data.
* `user_PasswordHash(...)` - Hash a password (no DB or ID required)
* `user_PasswordVerify(...)` - Verify a password against a hash.

##### ID centric child operations
Subject is Strikes (User Strikes). These calls operate on live data.
* `user_StrikeGet(...)` - Get Strike by StrikeID
* `user_StrikeGetByUserId(...)` - Get Strike(s) by UserID
* `user_StrikeAdd(...)` - Add new. Returns StrikeID
* `user_StrikeRemove(...)` - Remove by StrikeID

##### Questions
Questions **must** return a boolean.
* `IsSubjectQuestion` - If it has something, or something is true.
* `HasSubject` - If it has something (member, status).
* `DoesSubjectQuestion` - If something needs to happen.

### Object overuse
Contrary to popular belief, everything doesn't need to be an object. Often you only every need one of something (i.e. a singleton). Some tasks are only ever run once. Why is it necessary to construct an object, run the action, then destroy it? Sometimes it is necessary, due to libraries used. But whenever possible, consider simplifying an action to a simple function call.



# PHP Style
We're using PHP 7 on the live server, but at the moment the toolchain only supports PHP 5.6.

### Don't close <?php
If a file contains PHP code, don't close the last PHP tag.

```php
<?php
// Welcome to PHP

```

Notice the lack of `?>` and the end of this file. This prevents included files from accidentally emitting whitespace.

### "Short echo" tags encouraged
These are standard in PHP since 5.4, so don't be afraid to use them.
```php
<div><?=$VARIABLE?></div>
```
This is the equivalent of:
```php
<div><?php echo $VARIABLE?></div>
```

### Use const (where possible)
```js
const MY_CONSTANT = 10;

if ( defined("MY_CONSTANT") ) {
}

// TODO: Other Examples
```

# JavaScript Style
For JS development we're using:
* **Bublé** (for ES2015 compiling and JSX) - https://buble.surge.sh/guide/
* **Rollup.js** (for flattening Import/Exports) - http://rollupjs.org/
* **Preact.js** (for component authoring, JSX) - https://preactjs.com/
* **When.js** (for Promise, compatible with spec) - https://github.com/cujojs/when

This means you can use many modern JavaScript features like _the arrow_ (`var myfunc = () => { return 10; };`), Classes, and modern variable scope command `let`. For more details, see the Bublé documentation.

### Use let and const instead of var
Javascript's `var`, like the variables in PHP, are function scoped. That means this is legal.

```js
{
    var MyVar = "hello";
}
console.log(MyVar);
// outputs "hello"
```
Using `let` fixes this.

```js
{
    let MyVar = "uh oh";
}
console.log(MyVar);
// fail
```

And if a variable is a constant, use const.

```js
const MY_CONSTANT = 25;
```

### Use Semicolons
For consistency with other languages, use semicolons.

If you're not sure what I'm talking about, semicolons in JavaScript are actually optional.

### Use classList for adding/removing classes
https://developer.mozilla.org/en-US/docs/Web/API/Element/classList

```
el.classList.add('my-class');
el.classList.remove('my-class');
el.classList.toggle('my-class');
...
```

We're using a polyfill for legacy browser support.

### getElementsByClassName, querySelector, querySelectorAll are okay
Go ahead and use them.

TODO: Performance/optimization notes on these functions.

### Promises are encouraged
https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise

```js
// TODO: some promising example... lol
```

We're using a polyfill based on **when.js** ( https://github.com/cujojs/when ), but it's preferred that you stick to features outlined in the Promise spec.

Benchmarks (2nd fastest lib, much smaller): http://bluebirdjs.com/docs/benchmarks.html

### Async and Await

Currently not available, but maybe in the future.

I was considering [Nodent](https://github.com/MatAtBread/nodent), but it's going to require writing a plugin wrapper for Gulp (or Rollup) to get it working. Alternatively, just wait for Bublé to do it (it's on the TODO list).

## Why Bublé and not Babel?
A variety of reasons (huge 30k+ bootsrap, faster compile times), but this sums it up well:

https://gist.github.com/angus-c/feea4e4cd0b853dc04c71fa4e7d2f83f

It's not as full featured as Babel, but it's more about having a better language to work with than legacy JavaScript. Every simpler semantic that translates in to more code is covered here.

Benchmarks (pretty close): https://kpdecker.github.io/six-speed/

***

Benchmarks: http://bluebirdjs.com/docs/benchmarks.html

* BlueBird JS
  * http://bluebirdjs.com/
  * Larger (~22k GZIP), Core Only (~16k GZIP)
* Promises (Ecmascript 6)
  * https://github.com/stefanpenner/es6-promise (shim)
  * Smaller (~7k GZIP)
  * NOTE: Syntax is wonky in IE versions before 9, but apparently a minifier can work around this issue for you. That said, IE9 will be unsupported anyway.


Things to consider:
* https://google.github.io/styleguide/javascriptguide.xml

### Framework?

Benchmarks: http://www.stefankrause.net/wp/?p=283

Incremental DOM: https://auth0.com/blog/2015/11/20/face-off-virtual-dom-vs-incremental-dom-vs-glimmer/

* Don't need MVC...?
* JSX is interesting (i.e. mixed XML (HTML) in JS code)
  * Created by Facebook for ReactJS: https://facebook.github.io/react/
  * Preact: http://www.jasonformat.com/wtf-is-jsx/
* Mythril: I like the brevity (m.command), and small size: ~7k GZIP. Slow though. http://mithril.js.org/
* Preact: "ES6". Good performance. **3k GZIP** - https://github.com/developit/preact
  * Requires Babel? JSX comes standard.
  * http://www.jasonformat.com/wtf-is-jsx/
* Vidom: IE9+. High performance. **~10k GZIP** - https://github.com/dfilatov/vidom
  * JSX: Babel Plugin: https://github.com/dfilatov/vidom/wiki/JSX
* Vue: IE9+. Fulltime Dev. ~26.5k GZIP - https://github.com/vuejs/vue
  * JSX: Babel Plugin: https://github.com/vuejs/babel-plugin-transform-vue-jsx
* Incremental DOM: Google. IE9+. **~2.5k GZIP** - https://github.com/google/incremental-dom
  * JSX: Babel Plugin: https://github.com/jridgewell/babel-plugin-incremental-dom

##### Other?

* Babel vs Buble
* ES2015 Benchmarks vs Native: https://kpdecker.github.io/six-speed/

RollupJS is interesting.

* http://rollupjs.org
* https://github.com/rollup/rollup

Investigate: AMD vs. CommonJS vs. ES2015 vs. Globals vs. UMD. Determine which style is ideal.

***

ES6 tends to be called ES2015 now. Tools like Babel refer to it as such.

https://themeteorchef.com/blog/what-is-es2015/


# CSS Coding Style
The following tools are used for CSS authoring.
* **LESS** - Many [QOL](https://en.wikipedia.org/wiki/Quality_of_life) features. @ is used for variables. **DOCS:** http://lesscss.org/
* **AutoPrefixer** - Prefixes like `-webkit-` and `-moz-` are added automatically.

The CSS coding style should follow the **RSCSS** style guidelines.

http://rscss.io/

**RSCSS** is a nicer alternative to [BEM](https://css-tricks.com/bem-101/). 

You should try to avoid being too clever **LESS** features (i.e. recursion). **LESS** should primarily be used to author shorter, simpler, easier to understand style sheets.

The toolchain is configured to automatically process all `.less` files in the `/src/` folder, and merge them all together as a single `.css` file, which is included in the HTML.

## RSCSS Style Addendum
#### Upper-case variables
Like constants in other languages, variable names should be in upper case, with underscores.

```css
@DEFAULT_COLOR: #FD8;

.search-form {
    > .button {
        color: @DEFAULT_COLOR;
    }
}
```

#### Namespaces
Like function namespaces, CSS class namespaces should be added via a prefix and an underscore (i.e. `myns_big-button`). In practice this may not be common, but when creating a standalone style-sheet for use elsewhere, prefix all components and elements with a namespace like so:

```css
.jtv_search-form {
    > .jtv_field { /* ... */ }
    > .jtv_action { /* ... */ }
}
```

With the exception of helpers, this is the only other time underscores are used.

## Why LESS and not SASS (SCSS)?
LESS and SASS are functionally the same. 

#### LESS variables are lazy-loaded
For some background on this, check out this article.

https://getcrunch.co/2015/10/08/less-the-worlds-most-misunderstood-css-pre-processor/

Ultimately all the output CSS files will be concatenated together as one uber stylesheet. With lazy-loading, as long as there are no naming conflicts, the order of variables in the uber stylesheet doesn't matter. Without lazy-loading (i.e. imperative), care needs to be taken so that the files are concatenated is a specific order. Any files containing dependencies required by later files must come first. With lazy-loading, this is a non-issue.

#### Something?

Loops not very common. Better syntax in SASS.

Conditionals in LESS, they look and act a bit like how media queries work.

***
Ignore this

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