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

- [Regex.Unescape(String) Method by Microsoft docs team](https://docs.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex.unescape?view=netframework-4.8)
- [RegExp - JavaScript by MDN contributors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)


[RegExp]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp