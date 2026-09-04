<div align="center">
  <img src="./assets/icon.svg" width="128" alt="project logo">
</div>

# pfic

WordPress plugin to provide functionality for the pfeiffer cookbook website.

## Description

This plugin supports the GP-Cookbook theme without being dependent upon it.

It integrates WP Recipe Maker to deliver recipe-related functionality.

### Features

* Chapter taxonomy to organise recipes for printed cookbook.
* Ingredient custom post type.
* Cookbook printing:
	- Print all recipes in chapter sequence.
	- Print a table of contents.
	- Print post content, including recipe, for a chapter.
	- Print post content, including recipe, within a date range.
	- Print an editor version of the post content, including the WPRM content.
* WP Recipe Maker taxonomy enablement and extension.
* Custom RSS feeds for automatic social media posting using IFTTT.

## Upgrades

Some upgrades may require changes to the contents of the database.
If such an upgrade is needed, there is a file in the plugin root folder which will handle the required changes.
You are advised to create a backup before running the script.
The script only runs if an upgrade is required.

The script will delete itself if the run was successful, preventing multiple iterations.

The script may require to be run as a WordPress user. The release notes will specify the user.

The script must be run on a staging site. The script will abort if used on a production site.

### Upgrade script instructions

Go to the pfic plugin root folder and run the script from the command line, using the command:

```
wp eval-file upgrade-db.php [--user={user_name}]
```

## Dependencies

* WP Recipe Maker plugin
* WP Recipe Maker Premium plugin (Pro Bundle)
* [pNet plugin](https://github.com/krpfeiffer/pnet)
