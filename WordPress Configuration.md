```js
"wp": {
	"version": "3.9",
	"theme": {
		"slug": "wp-theme",
		"name": "Client's Site",
		"decription": "",
		"author": "",
		"author_uri": "",
		"version": "",
		"uri": "",
		"tags": "",
		"license": "",
		"license_uri": ""
	},
	"plugins": [
		"akismet",
		"advanced-custom-fields"
	]
}
```
*Required*

These settings are related to the project's WordPress needs.

### WordPress Version
```js
"wp": {
	"version": "3.9"
}
```
Default: *empty*

Omitting this setting will always use the most recent version of WP. Note that WP-CLI is only compatible with 3.5.2 or later, therefore HelperPress will also not work correctly on earler versions.

### Theme Settings
```js
"wp": {
	"theme": {
		"slug": "wp-theme",
		"name": "Client's Site",
		"decription": "",
		"author": "",
		"author_uri": "",
		"version": "",
		"uri": "",
		"tags": "",
		"license": "",
		"license_uri": ""
	}
}
```
*Required*

This setting is generated during the `init_repo` task based on responses to the prompt. It is used in placing the theme definition banner in `style.css`. Each setting is fairly self-explanatory, but more informatin can be found on [the theme development WordPress Codex page](http://codex.wordpress.org/Theme_Development#Theme_Stylesheet).

### WordPress Plugins
```js
"wp": {
	"plugins": [
		"akismet",
		"advanced-custom-fields"
	]
}
```
*Required*

This array contains all plugins for the repository.

Each item in the array should be one of the following:

- The slug of the plugin as it is listing in the [WordPress Plugin Directory](https://wordpress.org/plugins/)
- A path to a local zip file (this should be rarely used as it is not good practice to put zip files in Git repos)
- A URL to a remote zip file. 

Additionally, all files in the `custom_plugins` directory are copied/symlinked to builds, so custom plugins or altered plguins can live in there under source control. *Under no circumnstances should the WordPress Plugins page be used in the administration side.*
