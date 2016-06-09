Web Storage is the HTML5 way to store data locally in the browser. It 

### Limitations
* Two storage types:
  * Local Storage - Data is preserved. It will be available next time you open the browser
  * Session Storage - Data is lost when you close the browser
* Roughly 5 MegaBytes per storage type (i.e. the limit includes key names, string lengths, etc). Some browsers do have more space, but in practice you should not expect more than this.
* It's worth mentioning strings aren't necessarily 1 byte per character. So while the limit is quoted as 5 MB, it's better to assume the limit is roughly 2.5 MB instead.

### Resources
* W3 Spec: https://www.w3.org/TR/webstorage/
* Wikipedia's Summary: https://en.wikipedia.org/wiki/Web_storage
* Mozilla's Docs: https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API

# Local Storage
* Arguably the better of the two.
* Data is written to disk, so it's persistent.
* Technically speaking, Local Storage may incur a slight cost to read or write, since a copy of the data needs to be saved to disk. But with modern computers and devices, it's unlikely one would even notice. In practice, it's still way quicker to read a local data versus data from the internet.

# Session Storage
* Data exists only in RAM.
* Data is lost after the browser (tab?) is closed.

TODO: Figure out the true lifetime of session storage on mobile. i.e. on mobile, you don't necessarily close your tabs, or your browser. It could stay open for days.

# When is Storage forcefully purged?

# What happens when Storage runs out?