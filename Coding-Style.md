### Example code
```javascript
app.hello = {
   // Hello module
   selector: '.help-me',  //this is an end-of-line comment
   show: function(event) {
      function hello() { console.log('Hello!'); }
      var map = { code: 'account-name', displayLabel: 'Account Name' };  //example map
      var prices = [7.95, 12.95, 7.95];  //example array
      var msg = $(event.target).data('msg');
      $('#msg').text(msg).show().fadeOut(2000);
      },
   setup: function() {
      $(app.help.selector).click(app.help.show);
      }
   };
```

Objective:
Compact up to the points where it diminishes readability or aesthetics.

### No unnamed callbacks
It's not immediately obvious what the callback does for the click event below:
```javascript
$('.maps').click(function() {
  $(this).closest('.maps').find('.map:hidden:first').slideDown();
  });
```
A named function makes the callback self-documenting (and is more pleasing on the eyes):
```javascript
function revealNextMap() {
   $(this).closest('.maps').find('.map:hidden:first').slideDown();
   }
$('.maps').click(revealNextMap);
```

| Style | Code | Details |
|-------|------|---------|
| *URL* | `http://dnajs.org/rest/book/list?author-name=Sue` | URLs are visible to all, so path and parameter keys are all lowercase to look more natural (camelCase and underscores are unfamiliar creatures to non-developers).  Likewise, the word "index" is taboo in URLs. |
| *Indentation* | 3 spaces | It's optimal (see note #1). |
| *Line length* | Max 100 characters | Seems reasonable - not a hard limit. |
| *Function* | `function hi() { console.log('Hi'); }` | Single line function definitions are ok. |
| *Array* | `[3, 7, 21]` | Compact, yet readable. |
| *Map or object* | `{ code: 'book-title', displayLabel: 'Book Title' }` | Spaces inside curly braces for consistency with functions.  Keys are unquoted, camelCase. |

### Note #1: Indentation
The tab character is clearly better than spaces for indentation.  A tab is semantically correct since one tab represents one level of logical indentation.  Spaces, on the other hand, are misleading and arbitrary since multiple spaces correspond to a single level of indentation.  Tabs also enable developers to configure their IDEs to display indentation size for their personal preference.  However, tabs are problematic in practice for two stubborn tactical reasons.

Problems with tabs:

* Many developers will still try to use spaces for indentation (wrong!) and tabs for alignment (wrong!)
* Tools, such as browsers and debuggers, typically display tabs as eight spaces, which wastes valuable screen real estate

As a practical matter, unfortunately, spaces are the way to go.

The number of spaces should be:

1. The minimum number of spaces possible in order to conserve screen real estate
2. At least enough space to make the indentation obvious enough that no extra cognitive brain power has to be wasted figuring out the indentation level for a block of code.

| Indentation | Trivial Nesting | Normal Nesting  | Crazy Nesting   | Result        |
|-------------|-----------------|-----------------|-----------------|---------------|
| 1 space     | Difficult       | Get out a ruler | Get out a ruler | Fails rule #2 |
| 2 spaces    | Easy            | Difficult       | Get out a ruler | Fails rule #2 |
| 3 spaces    | Easy            | Easy            | Difficult       | *Correct*     |
| 4 spaces    | Easy            | Easy            | Refactor!       | Fails rule #1 |
| 5 spaces    | Easy            | Easy            | Refactor!       | Fails rule #1 |