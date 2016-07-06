This is a rough exploration of when certain browser features became available.

http://caniuse.com/#compare=ie+11,edge+13,firefox+47,chrome+51,safari+9,ios_saf+9.0-9.2,android+50

#### Browser Stats:
NOTE: Opera 15+ is webkit based.
##### Worldwide
* http://gs.statcounter.com/#browser_version_partially_combined-ww-monthly-201604-201606-bar
  * Nearly 92% of all users in the past 3 months use a modern Webkit, Firefox, or IE11+ browser
  * 1.5% use IE9 or IE10 (roughly half each).
  * 1.3% use IE8
  * 1.36% use Android Browser, and not Chrome

##### North America
* http://gs.statcounter.com/#browser_version_partially_combined-na-monthly-201604-201606-bar
  * Also 92%, but certain browsers skew higher (IE11, iOS Safari)
  * Nearly 2% use IE9 or IE10 (roughly half each).
  * 1.15% use IE8
  * 1.44% use Android Browser, and not Chrome

# Microsoft
### Internet Explorer 8
Windows XP+, ships with Windows 7
* **Buggy** `console.log` (requires dev tools open)
* Can use `<!--[if IE]>something<![endif]-->`
* **WebStorage**
* `JSON.parse` (required 'standards' mode on IE8 only)
* Hashchange event (`url.com#foo` to `url.com#bar`)- http://caniuse.com/#feat=hashchange
* `data-*` attributes (partial support for dataset spec) - http://caniuse.com/#feat=dataset
* `innerHTML` only - http://caniuse.com/#feat=xml-serializer
* `innerText` - http://caniuse.com/#feat=innertext
  * Widely supported, but only recently added to Firefox
  * Prefer `textContent` ?

### Internet Explorer 9
Windows Vista+
* **Buggy** `console.log` (requires dev tools open)
* Can use `<!--[if IE]>something<![endif]-->`
* Canvas 2D
* **Ecmascript 5** (without Strict Mode) - http://caniuse.com/#feat=es5
* **CSS3 Selectors** - http://caniuse.com/#feat=css-sel3
* CSS @font-face
* SVG - http://caniuse.com/#feat=svg
  * IE has a non-standard scaling behaviour worth knowing about (see link)
* `<video>` and `<audio>` elements. MP3 and MP4 support.
* AAC audio support
  * Limited Firefox support. Inside MP4 container, and requires codec installed.
* `Element.getBoundingClientRect()`
* Navigation Timing (Profiling?) Support - http://caniuse.com/#feat=nav-timing
* DOMParser, Serialization, `outerHTML`, `adjacentHTML` - http://caniuse.com/#feat=xml-serializer
  * IE9 and some older Webkit browsers are missing `DOMParser.parseFromString`
* Input Events - http://caniuse.com/#feat=input-event
  * NOTE: IE9 doesn't fire events when deleting
  * All IE and Edge versions have more bugs, see above
* `getElementsByClassName`
* `document.head`
* Manually call events `EventTarget.dispatchEvent()` - http://caniuse.com/#feat=dispatchevent
  * https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/dispatchEvent
* `KeyboardEvent.charCode` - http://caniuse.com/#feat=keyboardevent-charcode
* `.addEventListener()` - http://caniuse.com/#feat=addeventlistener
* `querySelector` and `querySelectorAll` - http://caniuse.com/#feat=queryselector
* `.textContent` - http://caniuse.com/#feat=textcontent
* KeyboardEvent
* DOMContentLoaded event
* `getComputedStyle` - http://caniuse.com/#feat=getcomputedstyle
* `rem` units - http://caniuse.com/#feat=rem
  * Unsupported on IE9 and IE10 in font property, and in pseudo elements

### Internet Explorer 10
Windows 7+, ships with Windows 8 and Windows Phone 8
* **Good** `console.log`
  * http://caniuse.com/#feat=console-basic
* **Can't use** `<!--[if IE]>nope<![endif]-->`
  * Alternative (user agent CSS3 selector): https://css-tricks.com/ie-10-specific-styles/
* IndexedDB (Partial Support)
  * Some features missing in all IE/Edge versions
  * Was buggy in Safari until just recently (Safari 10)
* Ecmascript 5 Strict Mode
* SVG Filters
* TypedArrays - http://caniuse.com/#feat=typedarrays
  * `U8intClampedArray` added in IE11, but not on IE mobile
* Blobs
* WebWorkers
* `requestAnimationFrame`
* MessageChannel (talking to iFrames) - http://caniuse.com/#feat=channel-messaging
  * https://developer.mozilla.org/en-US/docs/Web/API/MessageChannel
* High resolution timer `performance.now()`
  * https://developer.mozilla.org/en-US/docs/Web/API/Performance/now
* Base64 encode/decode `window.atob()` and `window.btoa()`
* Input Placeholder Attribute - http://caniuse.com/#feat=input-placeholder
  * https://www.zachleat.com/web/placeholder/
* **Session History Management** - http://caniuse.com/#feat=history
  * https://developer.mozilla.org/en-US/docs/Web/API/History_API
* `<iframe>` sandboxing - http://caniuse.com/#feat=iframe-sandbox
* Multiple file selection support in file picker - http://caniuse.com/#feat=input-file-multiple
* Built-in E-Mail, Telephone, URL validation - http://caniuse.com/#feat=input-email-tel-url
* Deprecated Offline Spec - http://caniuse.com/#feat=offline-apps
* `maxlength` limit on text areas - http://caniuse.com/#feat=maxlength
* Media Query Testing Functions - http://caniuse.com/#feat=matchmedia
  * https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Testing_media_queries
* Control when external JavaScript scripts are run
  * Asynchronously - http://caniuse.com/#feat=script-async
  * Deferred - http://caniuse.com/#feat=script-defer
    * NOTE: support in earlier IE versions, but you can't guarantee order
* **WebSockets**
* CSS `user-select: none` (i.e. disable text selection by users) - http://caniuse.com/#feat=user-select-none
  * requires prefixes everywhere
* **postMessage** - http://caniuse.com/#feat=x-doc-messaging
  * Limited support in IE10 and IE11
    * http://stackoverflow.com/questions/16226924/is-cross-origin-postmessage-broken-in-ie10
  * Available for `<iframe>` in IE9
  * Fixed in Edge
* CSS 3D Transformations - http://caniuse.com/#feat=transforms3d
  * Missing support for `transform-style: preserve-3d` in IE10 and IE11

### Internet Explorer 11
Windows 7+, ships with Windows 8.1 and Windows Phone 8.1
* **Variables** `const` and `let`
* webGL
  * Firefox support requires graphics drivers
* HTTP Strict Transport Security (always require site be accessed via HTTPS) - https://www.chromium.org/hsts
  * Was an autoupdate. Did not come stock.
* CORS - http://caniuse.com/#feat=cors
  * Limited support as of IE9
* PageTransitionEvent. `pageshow` and `pagehide`
* HTML 'hidden' attribute. i.e. `<div hidden>can't see me</div>`
  * https://davidwalsh.name/html5-hidden
  * Might be able to polyfill with CSS (IE9+): `*[hidden] { display: none !important; }`
* `dataset` support (and `data-*` attributes) - http://caniuse.com/#feat=dataset
* Mutation Events. Observe DOM changes - http://caniuse.com/#feat=mutationobserver
* Window.devicePixelRatio (i.e. zoom level of browser)
* **Web Cryptography** - http://caniuse.com/#feat=cryptography
  * IE11 is based on older spec
* `Crypto.getRandomValues()` - http://caniuse.com/#feat=getrandomvalues
  - Requires `ms` prefix (?) on IE11. No prefixes on Edge.

### Edge 12
Ships with Windows 10 and Windows Phone 10
* Gamepad API

### Edge 13
Current version

# Unsupported
### webGL 2.0 (OpenGL ES 3.0)
* Experimental in both Chrome and Firefox


# Notes
Consider looking in to these.
* Something to do with cut/copy/paste?? http://caniuse.com/#feat=document-execcommand
* Editable attribute for anything? http://caniuse.com/#feat=contenteditable
* Ranges? Might not be useful: https://developer.mozilla.org/en-US/docs/Web/API/Range