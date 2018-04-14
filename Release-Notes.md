**v1.3.8** &mdash; April 15, 2018
* Support for multiple unwrapped templates ([issue #61](/dnajs/dna.js/issues/61))
<br><br>

**v1.3.7** &mdash; March 20, 2018
<br><br>

**v1.3.6** &mdash; March 13, 2018
<br><br>

**v1.3.5** &mdash; March 6, 2018
<br><br>

**v1.3.4** &mdash; November 22, 2017
<br><br>

**v1.3.3** &mdash; October 22, 2017
* `data-input` attribute support for input event callbacks
* `getParams()` renamed to more descriptive `getUrlParams()`
<br><br>

**v1.3.2** &mdash; October 14, 2017
* Option to control delay for smooth height animation
<br><br>

**v1.3.1** &mdash; October 11, 2017
* `clones` options to clone data multiple times
* `dna.ui.smoothHeightAnimate()` for container animation
<br><br>

**v1.3.0** &mdash; August 25, 2017
* `data-href` links now open in same window on iOS
<br><br>

**v1.2.9** &mdash; May 28, 2017
* Support for `transform` callback option
* Auto hide `<select>` if it contains a template
<br><br>

**v1.2.8** &mdash; April 23, 2017
* `dna-hide` class to initially hide [containers](http://dnajs.org/docs/#structure-hide)
<br><br>

**v1.2.7** &mdash; April 20, 2017
* Component element now passed to event callbacks
* `dna.cloneSubTemplate()` renamed to `dna.cloneSub()`
<br><br>

**v1.2.6** &mdash; April 17, 2017
* Plugin support for sub-cloning
* More flexible tagging for navigation panels
<br><br>

**v1.2.5** &mdash; April 12, 2017
* Fix for drop-down panel selector not remembering user's selection
<br><br>

**v1.2.4** &mdash; April 11, 2017
* Support for drop-down panel navigation ([issue #39](/dnajs/dna.js/issues/39))
<br><br>

**v1.2.3** &mdash; February 18, 2017
* Support for webpack, see [dnajs-webpack-to-do-app](/dnajs/dnajs-webpack-to-do-app)
<br><br>

**v1.2.2** &mdash; January 29, 2017
* Support for Node.js module loading ([issue #29](/dnajs/dna.js/issues/29)): `const dna = require('dna.js')(window, $);`
<br><br>

**v1.2.1** &mdash; January 18, 2017
<br><br>

**v1.2.0** &mdash; January 1, 2017
* Dual license simplified to just MIT
<br><br>

**v1.1.0** &mdash; November 25, 2016
<br><br>

**v1.0.0** &mdash; November 3, 2016
<br><br>

**v0.4.5** &mdash; November 2, 2016
<br><br>

**v0.4.4** &mdash; September 3, 2016
<br><br>

**v0.4.3** &mdash; January 15, 2015
<br><br>

**v0.4.2** &mdash; November 12, 2015
* Live editing for additional form elements
* Improved support for HTML5 attributes on input elements
<br><br>

**v0.4.1** &mdash; August 31, 2015
* Support for `input` tags inside array loops
* Auto-focus with `<input data-on-load=dna.ui.focus>`
<br><br>

**v0.4.0** &mdash; August 2, 2015
* Smart update feature for live editing
<br><br>

**v0.3.9** &mdash; July 31, 2015
* Placeholder feature ([issue #8](/dnajs/dna.js/issues/8))
* Attribute `data-href` to jump to a url
<br><br>

**v0.3.8** &mdash; March 29, 2015
* Panels support for tree structure menu items
<br><br>

**v0.3.7** &mdash; March 29, 2015
* Support for REST loaded templates
<br><br>

**v0.3.6** &mdash; March 24, 2015
* Panels feature (UI tabs)
<br><br>

**v0.3.5** &mdash; February 17, 2015
* Transformers!
* `dna.mutate()` renamed to `dna.refresh()`
<br><br>

**v0.3.4** &mdash; February 2, 2015
* `data-setup` replaced with `data-callback` and `data-on-load`
<br><br>

**v0.3.3** &mdash; December 6, 2014
* User interaction now live updates data model 
* Fix for error in getModel(clone) when clone not found
<br><br>

**v0.3.2** &mdash; November 16, 2014
* Support for sibling elements above or below template
<br><br>

**v0.3.1** &mdash; November 2, 2014
* Support for primitive types in attribute values
* Support for separators defined with data attributes
* Option for `dna.getClone()` to skip sub-clones
<br><br>

**v0.3.0** &mdash; September 24, 2014
* Shorter data attribute names (`data-dna-click` &rarr; `data-click` )
* Support for separators, such as "," and "and"
* Fix for error when adding a clone to an empty sub-template
<br><br>

**v0.2.9 (beta)** &mdash; September 3, 2014
* Fix for overriding `display` CSS of `span` templates
<br><br>

**v0.2.8 (beta)** &mdash; September 1, 2014
* Attribute `data-dna-init` renamed to `data-dna-setup`
<br><br>

**v0.2.7 (beta)** &mdash; August 28, 2014
* Functions for `data-dna-init` added to `runInitializers()`
<br><br>

**v0.2.6 (beta)** &mdash; August 26, 2014
* Support for jQuery methods in initializers
<br><br>

**v0.2.5 (beta)** &mdash; August 24, 2014
* Fix to not double apply initializers on template before cloning
<br><br>

**v0.2.4 (beta)** &mdash; August 21, 2014
* Support for initialization callback functions
<br><br>

**v0.2.3 (beta)** &mdash; August 18, 2014
* New method `dna.cloneSubTemplate()` to push onto an array loop
* Initialization callback feature (`data-dna-init=func`)
* Support for events: keyup, keydown, keypress, and enter key
* Fix to update data model for `dna.destroy()` of a sub-template (array loop)
<br><br>

**v0.2.2 (beta)** &mdash; August 10, 2014
* Rewrite of processing to replace various classes with a single map
* Support for using data to set node properties (`selected`, `disabled`, `checked`)
<br><br>

**v0.2.1 (beta)** &mdash; July 21, 2014
* New method `dna.mutateAll()` to refresh all clones
* New method `dna.bye()` to remove clone on click event
<br><br>

**v0.2.0 (beta)** &mdash; July 14, 2014
* New method `dna.getModel()` to retrieve data for clone
* Velvety smooth slide fade effect
<br><br>

**v0.1.6 (beta)** &mdash; July 7, 2014
* Support for mutating values in sub-templates (array loops)
<br><br>

**v0.1.5 (beta)** &mdash; June 3, 2014
* Support for simple arrays (arrays of literals)
* Support numeric and boolean fields
<br><br>

**v0.1.4 (beta)** &mdash; February 6, 2014
* Support for sub-templates (array loops)
<br><br>

**v0.1.3 (beta)** &mdash; October 6, 2013
* More explicit attribute name for adding css classes
<br><br>

**v0.1.2 (beta)** &mdash; September 23, 2013
* Information added for jQuery plugin catalog
<br><br>

**v0.1.1 (beta)** &mdash; September 11, 2013
* Convert to `id` for template name
<br><br>

**v0.1.0 (beta)** &mdash; September 4, 2013
* Initial beta release