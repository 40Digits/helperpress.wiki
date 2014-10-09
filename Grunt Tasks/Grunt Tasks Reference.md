# Main HelperPress Tasks
The following are the primary HelperPress-centric tasks that will be most used.

- [[default]]
- [[build_dev]]
- [[build_dist]]
- [[build_dist_assets]]
- [[update]]
- [[migrate_uploads]]
- [[migrate_db]]
- [[deploy]]
- [[wp_uploads_rewrite]]

# Task & Config Auto-loading
Under the hood, our Gruntfile intelligently loads Grunt tasks by parsing `package.json`'s `dependencies` and `dev-dependencies` settings for any package beginning with "grunt-".

# Config Autoloading
It will also load every JS file in the `/grunt/configs` directory and its subdirectories. Any edits to default task configurations should take place there. The name of the config file (minus its extension) is the config property to which the exported object will be set.