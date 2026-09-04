<div align="center">
  <img src="./assets/icon.svg" width="128" alt="project logo">
</div>

# pSite

WordPress plugin to provide functionality for the pfeifferNet website.

## Description

This plugin supports the GP-pfeifferNet theme without being dependent upon it.

### Features

* Post series functionality. Allows associated posts to be grouped into sets.
* Self service member functionality.
	- A member is a direct family member. A page with their name is created as their web presence.
	- Maintain contact details.
	- Maintain preferred image.

## Upgrades

Some upgrades may require changes to the contents of the database.
If such an upgrade is needed, there is a file in the plugin root folder which will handle the required changes.
You are advised to create a backup before running the script.
The script only runs if an upgrade is required.

The script will delete itself if the run was successful, preventing multiple iterations.

The script may require to be run as a WordPress user. The release notes will specify the user.

The script must be run on a staging site. The script will abort if used on a production site.

### Upgrade script instructions

Go to the pSite plugin root folder and run the script from the command line, using the command:

```
wp eval-file upgrade-db.php [--user={user_name}]
```

## Dependencies

* [pNet plugin](https://github.com/krpfeiffer/pnet)
