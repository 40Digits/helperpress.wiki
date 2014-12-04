# Overview

HelperPress comes with a framework of sorts for managing the variety of JS a typical custom theme can require. It has a separate configuration file for defining the pages on which scripts should show up. For example, if there is only a slider on the homepage, it isn't necessary to call that initialization function on every page load. This allows you to work as if each template has its own script while still deliverying a single JS file.

To accomplish this, we use a custom JS loader found in `_main.js` and Browserify.

All JS to be processed should live in `/wp-theme/assets/_src/js`. Any JS placed in `/wp-theme/assets/js` will be ignored by Grunt. This might be useful if you have scripts such as Modernizr that should be loaded as its own script in the header, or an IE shim that is loaded conditionally with HTML tags.

**A note on jQuery:**
HelperPress assumes jQuery is included separately by WordPress. This is to simplify compatibility with plugins and typical WordPress practices that require jQuery.

# Browserify Overview
[Browserify](http://browserify.org/) lets you `require('modules')` in the browser by bundling up all of your dependencies. See the official site for a quick rundown.

# Selector Configuration

Inside of `_config.js`, you will find an object that defines the relationship between each JS file you add and the pages on which it should be loaded. For each property of `selectors`, the key should be a jQuery selector, and it's value should be an array of relative filepaths (w/o the extension) to the JS file to include when that selector is found.

## Tips

- Start all	files with ./ to indicate their path relative to this file.
- Leave off the file extension.
- Overqualify your selectors for performance optimization! Well, kinda. See [jQuery's advice on selectors](http://learn.jquery.com/performance/optimize-selectors/)
- Prepending a ! in front of the name will make sure the file is not included when that selector is found. A negation will always override other rules regardless of order.

## An Example

```js
selectors: {

	'html': ['./global-stuff', './vendor/some-ui-thing'],
	/*
	Using "html" as a selector will load the defined files on every page. In
	this case, it looks like a file full of custom global stuff and a ui plugin
	that runs itself automatically (meaning we don't have to intialize it
	manually. Since that's not a custom file, we put it in a vendor subdirectory.
	See the note in the next section about vendor scripts.
	*/

	'body.template-home': ['./sweet-slider'],
	/*
	Here we are targeting a WP template for the homepage and loading our slider
	code.
	*/

	'html.lt-ie9': ['!./vendor/some-ui-thing']
	/*
	This is an example of the negation rule. Let's assume we're using a
	conditional IE tag to add this class to the html element. In this case, our
	ui thing isn't compatible with IE8 and lower, so we make sure it is not
	loaded for those browsers.
	*/
}
```

# Inside Your JS Modules

When JS modules are loaded after the selector is found, the script will execute the function returned by `module.exports`. Any code outside of that function, however, will be executed on every page regardless of the corresponding selector being found.

**Note on vendor scripts:** In general, unless a vendor script initializes itself, it shouldn't go in the configuration object. Instead, it should be `require`'d by each of your scripts that need it.
