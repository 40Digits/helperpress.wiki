# The `build_dist_assets` Task
Like the majority of Grunt scripts out there, HelperPress comes prepped with tasks that will optimize assets upon a distribution build. Building for dev (see the `watch` task) foregoes several of these steps in the interest of speed and debuggability.

It affects files in the `wp-theme/assets/_src` directory. Any files that do not need optimization can go directly in the `wp-theme/assets/` directory. Note that several of this directory's generated subdirectories (like `images`) are .gitgnore'd, so you'll need to add those manually or use a different directory.

```js
grunt.registerTask( 'build_dist_assets', [

	// CSS
	'sass:dist',
	'cmq:sass',
	'autoprefixer:cmq',

	// JS
	'browserifyBower',
	'browserify',
	'uglify:browserify',

	// Images
	'imagemin:assets_dist'
	
]);
```

# CSS
### sass:dist
Source: `/grunt/configs/css/sass.js`

Sass will be compiled in a compressed style.

### cmq:sass
Source: `/grunt/configs/css/cmq.js`

[Combine Media Queries](https://github.com/buildingblocks/grunt-combine-media-queries) optimizes media queries by putting them all inside of consolidated media query blocks.

### autoprefixer:cmq
Source: `/grunt/configs/css/autoprefixer.js`

[Autoprefixer](https://github.com/nDmitry/grunt-autoprefixer) runs through the CSS file and adds the appropriate prefixes to make sure CSS3 will work in legacy browsers.

# Javascript
### browserifyBower
Source: `/grunt/configs/js/browserifyBower.js`

[BrowserifyBower](https://www.npmjs.org/package/grunt-browserify-bower) will wrap up your Bower packages and prep them for use in other Browserify modules.

### browserify
Source: `/grunt/configs/js/browserify.js`

Browserify browserifies.

### uglify:browserify
Source: `/grunt/configs/js/uglify.js`

[Uglify](https://github.com/gruntjs/grunt-contrib-uglify) minifies the final JS file.


# Images
### imagemin:assets_dist
Source: `/grunt/configs/imagemin.js`

[Imagemin](https://github.com/gruntjs/grunt-contrib-imagemin) will optimize your images.
