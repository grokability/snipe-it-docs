---
title: Upgrading to v3
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: installation-issues
      title: Installation/Upgrading Issues
---
Updating Snipe-IT should normally be pretty straightforward, but the upgrade to v3.0 from earlier versions is a little different, since we upgraded the core framework (Laravel) on which Snipe-IT is built, and some things changed inside of Laravel that we have had to change as a result.  

This means that your initial upgrade to v3 will be a little more work than usual (boo!), but upgrades after v3.0 should be much easier than they used to be (yay!). 
[block:callout]
{
  "type": "warning",
  "title": "NOTE:",
  "body": "You should not have to make any web server changes or direct database changes to handle this upgrade. All of those settings should stay exactly as they are. You're simply swapping out the files, and copying over your configuration settings into the new `.env` file."
}
[/block]
Please follow these steps in order, as some steps rely on previous steps having been completed before they can finish correctly.

**Please make sure you've checked the [requirements page](doc:requirements) before attempting this upgrade. * 
[block:api-header]
{
  "type": "basic",
  "title": "Step 1: Backup your database"
}
[/block]
While logged in, go to Admin > Backups and generate a new backup. Download that file and keep it somewhere safe, in case you need to restore back to that version if something goes wrong with your upgrade.

[block:callout]
{
  "type": "danger",
  "body": "We try very hard to make sure that all database changes are non-destructive, but you should always backup beforehand anyway. You will never regret backing up your database. You may regret not doing so, so it’s just better to get into the habit.",
  "title": "Always backup your database before upgrading, not just this time"
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Step 2: Backup your old version"
}
[/block]
The easiest way to do this will be to just rename your old Snipe-IT install directory and create a new, empty directory that uses the old directory name, but you can handle this any way that works for you.

For example, if your Snipe-IT was installed in `/var/www/snipe-it`, you could rename that directory to `/var/www/snipe-it-backup` and then create a new directory `/var/www/snipe-it`. 
[block:callout]
{
  "type": "danger",
  "title": "ALWAYS have a backup of your APP_KEY",
  "body": "You can find this in `app/config/production/app.php` as `key`, or after v3.0 in your `.env` file as `APP_KEY`. Losing this app key could lock you out of your application."
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Step 3: Download/clone the new release"
}
[/block]
Do this the same way you did when you originally set Snipe-IT up. If you used `git clone`, you should clone the repo again from scratch, since so many files have moved or been renamed.
[block:api-header]
{
  "type": "basic",
  "title": "Step 4: Update dependencies"
}
[/block]
Whenever you pull down a new version, you should update the dependencies via Composer and dump the autoloader.  

*NOTE: Never run composer as a super-user or Administrator. Always run it as the user that owns the Snipe-IT files. Running composer as a super-user will break things in ways that will be difficult to debug later. Just don't do it.*

1st you'll need to install composer into the directory **if you don't have it installed globally**:
[block:code]
{
  "codes": [
    {
      "code": "cd <install-dir>\ncurl -sS https://getcomposer.org/installer | php",
      "language": "shell",
      "name": null
    }
  ]
}
[/block]
Noq update dependencies and dump the auto-loader.
[block:code]
{
  "codes": [
    {
      "code": "php composer.phar install --no-dev --prefer-source\nphp composer.phar dump-autoload",
      "language": "shell"
    }
  ]
}
[/block]
(Developers should remove the `--no-dev` flag, so they have unit test frameworks and debugging tools.)
[block:api-header]
{
  "type": "basic",
  "title": "Step 5: Copy over your configuration settings"
}
[/block]

[block:callout]
{
  "type": "warning",
  "title": "IMPORTANT:",
  "body": "This step will only need to be done once, while upgrading to v3.0. Once you've upgraded to v3.0, you won't ever have to do this part again."
}
[/block]
Open up your `.env` file in your new Snipe-IT install directory, and [update the configuration placeholders](doc:configuration) you see there with the values you were previously using in your individual config files. 

If you don't have a `.env` file, just copy the existing `.env.example` over to `.env` and use that:
[block:code]
{
  "codes": [
    {
      "code": "cp .env.example .env",
      "language": "shell"
    }
  ]
}
[/block]
The files you'll be copying from are:

- `app/config/app.php`
- `app/config/production/app.php`
- `app/config/production/database.php`
- `app/config/production/mail.php`
- `app/config/production/session.php`

[block:parameters]
{
  "data": {
    "h-0": "New .env Setting",
    "h-1": "Old Config File",
    "h-2": "Old Config File Key",
    "0-0": "`APP_ENV`",
    "0-1": "N/A",
    "0-2": "N/A",
    "1-0": "`APP_DEBUG`",
    "1-1": "`/app/config/production/app.php`",
    "1-2": "`debug`",
    "h-3": "Notes",
    "0-3": "Set to `production`",
    "2-0": "`APP_KEY`",
    "2-1": "`/app/config/production/app.php`",
    "2-2": "`key`",
    "2-3": "Make SURE you keep this app key the same from your old version.",
    "3-0": "`APP_URL`",
    "3-1": "`/app/config/production/app.php`",
    "3-2": "`url`",
    "4-0": "`APP_TIMEZONE`",
    "4-1": "`/app/config/app.php`",
    "4-2": "`timezone`",
    "5-0": "`APP_LOCALE`",
    "5-1": "`/app/config/app.php`",
    "5-2": "`locale`",
    "6-0": "`DB_CONNECTION`",
    "6-1": "`/app/config/production/database.php`",
    "6-2": "`default`",
    "6-3": "This should be `mysql`",
    "7-0": "`DB_HOST`",
    "8-0": "`DB_DATABASE`",
    "9-0": "`DB_USERNAME`",
    "7-1": "`/app/config/production/database.php`",
    "8-1": "`/app/config/production/database.php`",
    "9-1": "`/app/config/production/database.php`",
    "10-0": "`DB_PASSWORD`",
    "10-1": "`/app/config/production/database.php`",
    "7-2": "connections-> mysql-> `host`",
    "8-2": "connections-> mysql-> `database`",
    "9-2": "connections-> mysql-> `username`",
    "10-2": "connections-> mysql-> `password`",
    "11-0": "`DB_PREFIX`",
    "11-1": "`/app/config/production/database.php`",
    "11-2": "connections-> mysql-> `prefix`",
    "13-0": "`MAIL_DRIVER`",
    "14-0": "`MAIL_HOST`",
    "15-0": "`MAIL_PORT`",
    "16-0": "`MAIL_USERNAME`",
    "17-0": "`MAIL_PASSWORD`",
    "18-0": "`MAIL_ENCRYPTION`",
    "19-0": "`MAIL_FROM_ADDR`",
    "20-0": "`MAIL_FROM_NAME`",
    "21-0": "`IMAGE_LIB`",
    "22-0": "`SESSION_LIFETIME`",
    "23-0": "`EXPIRE_ON_CLOSE`",
    "24-0": "`ENCRYPT`",
    "25-0": "`COOKIE_NAME`",
    "26-0": "`COOKIE_DOMAIN`",
    "27-0": "`SECURE_COOKIES`",
    "13-1": "`/app/config/production/mail.php`",
    "14-1": "`/app/config/production/mail.php`",
    "15-1": "`/app/config/production/mail.php`",
    "16-1": "`/app/config/production/mail.php`",
    "17-1": "`/app/config/production/mail.php`",
    "18-1": "`/app/config/production/mail.php`",
    "19-1": "`/app/config/production/mail.php`",
    "20-1": "`/app/config/production/mail.php`",
    "13-2": "`driver`",
    "14-2": "`host`",
    "15-2": "`port `",
    "16-2": "`username`",
    "17-2": "`password`",
    "18-2": "`encryption`",
    "19-2": "from->`address`",
    "20-2": "from->`name`",
    "21-1": "N/A",
    "21-2": "N/A",
    "21-3": "Should be set to `gd` or `imagick`, depending on which library you have on your server.",
    "22-1": "`/app/config/production/session.php`",
    "23-1": "`/app/config/production/session.php`",
    "24-1": "N/A",
    "25-1": "`/app/config/production/session.php`",
    "26-1": "`/app/config/production/session.php`",
    "27-1": "`/app/config/production/session.php`",
    "22-2": "`lifetime`",
    "23-2": "`expire_on_close`",
    "24-2": "N/A",
    "24-3": "Should be set to `true` if you wish to encrypt your cookies.",
    "25-2": "`cookie`",
    "26-2": "`domain`",
    "27-2": "`secure`",
    "12-0": "`DB_DUMP_PATH`",
    "12-1": "N/A",
    "12-2": "N/A",
    "12-3": "Path to your dabase dump binary (such as mysqldump)\ne.g. '/usr/local/bin'"
  },
  "cols": 4,
  "rows": 28
}
[/block]
Everything else in your `.env` can be left alone, as they are more advanced settings that are not commonly used.
[block:api-header]
{
  "type": "basic",
  "title": "Step 6: Move uploaded files and check permissions"
}
[/block]
Since Laravel's file structure has changed, you're going to need to move a few files around to make sure your uploaded files (logo, uploaded asset files, asset model files, etc) are in their new location. 
[block:code]
{
  "codes": [
    {
      "code": "cp ../snipe-it-backup/app/storage/dumps/* snipe-it/storage/app/backups/\ncp ../snipe-it-backup/app/private_uploads/* snipe-it/storage/private_uploads/\ncp ../snipe-it-backup/public/uploads/* snipe-it/public/uploads/",
      "language": "shell"
    }
  ]
}
[/block]
Also confirm that your entire `storage` directory (and subdirectories) is writable by the web server.
[block:api-header]
{
  "type": "basic",
  "title": "Step 7: Migrate the database"
}
[/block]
Always run your database migrations on any upgrade, as this will make sure your database schema is up to date with what the new code expected. 
[block:code]
{
  "codes": [
    {
      "code": "php artisan migrate",
      "language": "shell"
    }
  ]
}
[/block]
Forgetting to run these commands can mean your DB might end up out of sync with the new files you just pulled, or you may have some funky cached autoloader values.

It’s a good idea to get into the habit of running these every time you pull anything new down. If there are no database changes to migrate, it won't hurt anything to run migrations anyway, you’ll just see "Nothing to migrate".
[block:api-header]
{
  "type": "basic",
  "title": "Step 8: Launch Snipe-IT in a browser"
}
[/block]
You should be all set now, so just go to your old Snipe-IT URL and make sure everything is working. 
[block:api-header]
{
  "type": "basic",
  "title": "Troubleshooting"
}
[/block]
If you have any issues upgrading, check the [Common Issues](doc:common-issues) page for a fix. If you don’t see your issue listed there, open an issue on Github and we’ll try to get you sorted out. Be sure to provide the information outlined in the [Getting Help](doc:getting-help) section of this site so that we have the info we need to assist you.