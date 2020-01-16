Unescapes [RegExp] string for readability.

```javascript
require('extra-regexp');

RegExp.unescape('break\\. fix\\.');
// 'break. fix.'
/* note : double backslashes represent a single backslash */

RegExp.unescape('\\(\\*\\.\\*\\)');
// '(*.*)'

RegExp.unescape('\\\\d \\\\D \\(\\?:\\)');
// '\\d \\D (?:)'
```
<br>
<br>

## reference

```javascript
RegExp.unescape(string);
// string: string to unescape
// return -> string 'unescaped string'
```
<br>
<br>

## references

- [Is there a RegExp.escape function in Javascript? by Andrew Clover](https://stackoverflow.com/a/3561711/1413259)
- [RegExp.escape Proposal by Benjamin Gruenbaum](https://github.com/benjamingr/RegExp.escape)
- [Polyfill for RegExp.escape ES7 proposal by Jordan Harband](https://github.com/es-shims/regexp.escape)
- [escape-string-regexp by Sindre Sorhus](https://github.com/sindresorhus/escape-string-regexp)
- [XRegExp.escape(str) by Steven Levithan](http://xregexp.com/api/#escape)
- [lodash.escaperegexp by John-David Dalton, Mathias Bynens](https://www.npmjs.com/package/lodash.escaperegexp)
- [RegExp - JavaScript by MDN contributors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)


[RegExp]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp