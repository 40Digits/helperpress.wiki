# Requirements
*This has only been tested on OS X. It will not work as-is on Windows.*

1. Node.js & npm (via [Homebrew](http://brew.sh/#install): `brew install node`)
2. [Composer](https://getcomposer.org/doc/00-intro.md#globally-on-osx-via-homebrew-)
3. `mysql` CLI command (seriously, open up a console and run `mysql` to make sure it's there)
4. grunt-cli (`npm install -g grunt-cli`)


# Installation Overview
(after making sure you have the requirements setup)

## Method 1
1. Run `npm install` in the repo directory.
2. Run `grunt init_project` for setup options.

## Method 2
1. Setup your global HelperPress config file (`~\.helperpress`)
2. Run `npm install` in the repo directory.
3. Run `grunt`


## Initializing a New Project
When starting a project from HelperPress, you should fork this repository. Then when running the installation steps above, HelperPress will recognize that this is a new project and run the `init_project` task in which you will be prompted for information about your project. This initializes the `helperpress.json` file, which stores configuration information about your project that will be committed to the repository. For more information about this and other configuration files, see [[Configuration]].

Upon initializing your repository, WP will create a default user and save the credentials to `wp-default-user-creds.txt`.

## Setting Up Your Local Dev Environment
If `helperpress.json` exists in the directory (or was just created in the previous step) the script jumps in to the `build_dev` task, which will ask for your sudo password in order to have proper access to configure your hosts file and Apache. If you have not configured your apache settings in your `~/.helperpress` file, HelperPress will not be able to complete this step.

The output of this step is a `helperpress.local.json` file in which settings that are unique to your machine will be stored. This is where you should store all project-specific credentials. Again, see [[Configuration]] for more information.