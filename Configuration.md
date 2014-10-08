# Overview 
Before Grunt is initialized, four configuration files are loaded and combined into one giant config JSON object. The files in order of precedence (i.e. early files' settings will override latter ones):

1. helperpress.local.json
2. helperpress.json
3. ~/.helperpress
4. package.json

For example, this means that if "uploads_sync" is defined in your global config file (`~/.helperpress`) and not defined in the project's config file, it will use the setting from the global config file. However, if it is set in both places, the project's setting will override the global setting.

# Guide for Settings Definition Placement

- If the information is unique to this repository, it'll go in helperpress.json or helperpress.local.json
- Never commit usernames and passwords (i.e. keep them out of package.json and helperpress.json)
- If a setting gets reused across multiple sites, such as your local environment setup or development environment creds, it'll go in ~/.helperpress


*Where should the setting apply?*          | This Repo              | All Repos
-------------------------------------------|------------------------|-------------------
  **This Environment**                     | helperpress.local.json | ~/.helperpress
  **All Environments**                     | helperpress.json       | package.json*

###### *package.json "config" object should really only be edited in the boilerplate.*



# Configuration Properties
- [[Environment Management]]
- [[WP Theme And Plugins]]
- [[Apache]]
- [[Browser Support]]