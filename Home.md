HelperPress is a tool for automating much of the WordPress development workflow.

- **[[Environment Management]]** - Manages syncing data & wp-content between environments
- **[[Asset Optimization]]** - Comes loaded with Grunt tasks that optimize CSS, Javascript, and Images.
- **[[Dependency Management]]** - Automates working with WP-CLI, Bower, and Composer to minimize extraneous committed code and simplify update process
- **[[Automatically Configure Apache & Hosts|Apache]]** Automagically configures Apache virtualhosts and hosts for local development
- **[[Deployment]]** - Build & Deploy via rsync or WPE Git Push
- **Automatic Versioning** *(coming soon)* - pushes and merges become versioned automatically.


# Requirements
*This has only been tested on OS X. It will not work as-is on Windows. It will maybe work on \*nix OSes*

1. Node.js & npm (via [Homebrew](http://brew.sh/#install): `brew install node`)
2. [Composer](https://getcomposer.org/doc/00-intro.md#globally-on-osx-via-homebrew-)
3. `mysql` CLI command (seriously, open up a console and run `mysql` to make sure it's in your $PATH)
4. grunt-cli (`npm install -g grunt-cli`)

# [[Installation]]
(after making sure you have the requirements setup)

1. Setup your [[global HelperPress config file|Configuration]] (`~\.helperpress`)
1. Run `npm install` in the repo directory.
1. Run `grunt`

For more information, see full [[Installation]]