Source: `/grunt/tasks/default.js`

When running `grunt` on the command line without any arguments, HelperPress will try to determine what is the most sensical task to run based on the HelperPress workflow. It will be one of the following:

- **[[init_project]]** - If no helperpress.json file is found, it will assume the current repo is a fresh fork of HelperPress and run `init_project` followed by `build_dev`
- **[[build_dev]]** - If no helperpress.local.json file is found, it will assume we're in a fresh clone of an initialized HelperPress project, running `build_dev` to setup the local stuff.
- **[[watch]]** - If everything else is there, it will watch assets and theme files for changes.