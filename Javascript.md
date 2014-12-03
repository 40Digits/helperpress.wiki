# Overview

HelperPress comes with a framework of sorts for managing the variety of JS a typical custom theme can require. It has a separate configuration file for defining the pages on which scripts should show up. For example, if there is only a slider on the homepage, it isn't necessary to call that initialization function on every page load. This allows you to work as if each template has its own script while still deliverying a single JS file.

To accomplish this, we use a custom JS loader found in `_main.js` and Browserify.

All JS to be processed should live in `/wp-theme/assets/_src/js`. Any JS placed in `/wp-theme/assets/_src/js` will be ignored by Grunt.

# Selector Configuration

# Browserify