# Configuration

## Overview 
Before Grunt is initialized, four configuration files are loaded and combined into one giant config JSON object. The files in order of precedence (i.e. early files' settings will override latter ones):

1. helperpress.local.json
2. helperpress.json
3. ~/.helperpress
4. package.json

For example, this means that if "uploads_sync" is defined in your global config file (`~/.helperpress`) and not defined in the project's config file, it will use the setting from the global config file. However, if it is set in both places, the project's setting will override the global setting.

### Guide for Settings Definition Placement

- If the information is unique to this repository, it'll go in helperpress.json or helperpress.local.json
- Never commit usernames and passwords (i.e. keep them out of package.json and helperpress.json)
- If a setting gets reused across multiple sites, such as your local environment setup or development environment creds, it'll go in ~/.helperpress


*Where should the setting apply?*          | This Repo              | All Repos
-------------------------------------------|------------------------|-------------------
  **This Environment**                     | helperpress.local.json | ~/.helperpress
  **All Environments**                     | helperpress.json       | package.json*

######* *package.json "config" object should really only be edited in the boilerplate.*



## Configuration Properties

### Environments Overview
```
"environments": {
	"local" : { ... }
	"staging" : { ... }
	"production" : { ... }
}
```
Default: *none*

The environments setting contains objects within it defining each environment. Currently, each environment should match a branch of the repository.

There are several other environment-related settings that exist outside of the `"environments"` object:

#### DB Master
```
"db_master": "development"
```
Default: *none*

The environment whose uploads and database should be treated as master. This value gets used for shorthand migration tasks in which the environment is not explicitly stated.

#### Uploads Sync Method
```
"uploads_sync": "copy"
```
Default: *none*

The method of uploading/downloading WP uploads

##### `"copy"`
Use each environments' `"migrate_uploads_method"` to move files up and down.

##### `"rewrite"`
Inserts a rewrite rule in WP's .htaccess file to rewrite all requests to the local uploads folder to `"db_master"`'s uploads directory

#### Local Environment Alias
```
"alias_local_env": "production"
```
Default: *none*

This setting is useful on build servers in which the local environment is one of the shared environments (i.e. "development" or "production"). Upon starting Grunt, all settings inside of this specified environment are copied into the "local" environment configuration. Note that any defined properties within the "local" environment will override those in the aliased environment.



### Individual Environments
Each individual environment should be defined within the `"environments"` setting.

**The following settings should go within an individual environment definition.**

#### Title
```
"title": "Client Dev Server"
```
*required*

A human-readable title that get's logged sometimes.

#### Server SSH Settings (and SFTP)
```
"ssh": {
	"host": "dev01.40digits.net",
	"port": 22,
	"user": "kewld00d69"
	"pass": "password1234"
	"keyfile": "~/.ssh/customkey.rsa"
	"passphrase": "myKeysPassphrase"
}
```
*required*

SSH information used for any `rsync` or `sftp` tasks. All fields besides `"host"` are optional. Omitted properties will (should) be inferred by the software. If not, please report a bug.

#### Database Settings
```
"db": {
	"host": "127.0.0.1",
	"pass": "password",
	"user": "db-user"
	"database": "my-wp"
}
```
*required*

These credentials are used in the generated `wp-config.php` file as well as in database operations that take place over SSH. Therefore the host address should be relative to the server.

#### WordPress Path
```
"wp_path": "/var/www/my-wp-install"
```
*required*

The absolute path to your WordPress root folder. This value is used for the Search & Replace functionality as well as SSH tasks that reference the install directory.

#### (S)FTP WordPress Path
```
"ftp_wp_path": "public_html"
```
Default: *value of "wp_path"*

The base directory of your FTP or SFTP user. In other words, it's what your FTP editor considers to be "/". This value is used in FTP tasks. If your public html folder is the root of your SFTP user's directory (i.e. you are dumped into the public folder upon logging in via FTP), use `"."` as this value.

#### Home URL
```
"home_url": "my-project.staging.ourcompany.net"
```
*required*

The home URL of your WP site. It is used to determine how to access the HelperPress WP Plugin as well as in the database migration search and replace.

#### Deploy Method
```
"deploy_method": "rsync"
```

The method HelperPress should use when running the deploy task.

##### `"rsync"`
Use rsync over SSH to deploy WP core, plugins, and the theme.

##### `"wpe"`
Clone the current repository from WPEngine, copy build files on top of it, commit the differences, and push. Note that this method required `"remote"` to be defined (see below.)

##### `"none"`
Prevent `deploy` task from running.

#### WPEngine Git Remote
```
"remote": "git@git.wpengine.com:production/sitename.git"
```
*optional, unless `"deploy_method"` is set to "wpe"*

The remote repository tracked by WPEngine.


#### Uploads Migration Method
```
"migrate_uploads_method": "rsync"
```
Default: `"none"`

How HelperPress should migrate uploads to and from this environment.

##### `"rsync"`
Use rsync over SSH.

##### `"sftp"`
Copy every file every time over SFTP.

##### `"none"`
Prevent `migrate_uploads` task from running.

#### Database Migration Method
```
"migrate_db_method": "ssh"
```
Default: `"none"`

How HelperPress should migrate the database to and from this environment.

##### `"ssh"`
Use `mysqldump` over SSH.

##### `"plugin"`
Use a combination of SFTP and WP Plugin to move data.

##### `"none"`
Prevent `migrate_db` task from running.

#### HelperPress WordPress Plugin API Key
```
"hp_wp_api_key": "260e31ca38cfaa782666d16293ff9a9845e3a9271666"
```
Default: *none*

This is the API key used to communicate with teh WordPress plugin. It gets set automatically via SFTP, so you should never need to set/unset this.


### WordPress Settings
```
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
	},
	"plugins": [
		"akismet",
		"advanced-custom-fields"
	]
}
```
*Required*

These settings are related to the project's WordPress needs.

#### Theme Settings
```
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

#### WordPress Plugins
```
"wp": {
	"plugins": [
		"akismet",
		"advanced-custom-fields"
	]
}
```
*Required*

This array contains all plugins for the repository. Each item in the array should be one of the following:

- The slug of the plugin as it is listing in the [WordPress Plugin Directory](https://wordpress.org/plugins/)
- A path to a local zip file (this should be rarely used as it is not good practice to put zip files in Git repos)
- A URL to a remote zip file. 

Additionally, all files in the `custom_plugins` directory are copied/symlinked to builds, so custom plugins or altered plguins can live in there under source control. *Under no circumnstances should the WordPress Plugins page be used in the administration side.*


### Apache Settings
```
"apache": {
	"scheme": "vhost",
	"vhost_dir": "/etc/apache2/extra/vhosts"
	"sites_dir": "/User/me/Sites",
	"logs_dir": "/my-sites/logs"
	"a2ensite": false
	"as_service": false
	"url_scheme": "*.local"
}
```
*Required*

HelperPress configures your Apache and hosts settings so that your local environment is ready to go for you as soon as you install the project. Since this is probably the same for all projects, this settings should go in your global config file (`~/.helperpress`).

#### Scheme
```
"scheme": "vhost"
```
*Required*
Do you use vhosts for each individual site or a subdirectory?

##### `"vhost"`
HelperPress will setup a vhost configuration file & host entry for you.

##### `"subdir"`
HelperPress will setup a symlink in your localhost root to your dev build.


#### Virtual Host Directory
```
"vhost_dir": "/etc/apache2/extra/vhosts"
```
*Required only if `"scheme"` is set to `"vhost"`*

HelperPress assumes you use a directory in which each vhost gets its own configuration file. It will automatically generate a vhost configuration file and place it in that directory. To set this up, add `Include /private/etc/apache2/extra/vhosts/*.conf` the end of your current vhost config file, and then create the directory you are including.


#### Sites Directory
```
"sites_dir": "/User/me/Sites"
```
*Required only if `"scheme"` is set to `"subdir"`*

The directory that you localhost root domain serves sites from. A symlink will be placed in here to your dev build.

#### Logs Directory
```
"logs_dir": "/my-sites/logs"
```
*required, and the directory must already exist*

A logfile will be placed in here for your site's PHP logs.

#### Use `a2ensite`
```
"a2ensite": false
```
Default: `false`

Indicate whether the `a2ensite` command should be run to enable vhost configurations like on Ubuntu

#### Run Apache as a Service
```
"as_service": false
```
Default: `false`

Indicate whether Apache is being run as a service and should be reloaded that way. If false, `apache2ctl` will be used to restart Apache.

#### URL Scheme
```
"url_scheme": "*.local"
```
*Required*

The scheme you use for local Virtual Hosts. The asterisk will be replaced with the slug of the project.


### Browser Support
```
"browser_support": ["last 2 version", "ie 9"] 
```
*Required*

What browsers should the project be expected to support? This is currently only used in the CSS Autoprefixer and uses its [Browsers syntax](https://github.com/postcss/autoprefixer#browsers).
