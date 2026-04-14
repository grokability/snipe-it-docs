---
title: Upgrading
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
---
Updating Snipe-IT should be pretty straightforward. Simply pull down the newest release, copy the files over, and run whatever commands the release notes specify. Your configuration won’t be overwritten, since the `.env` file isn't checked into version control.

Always backup your database and configuration files before upgrading. We try very hard to make sure that all database changes are non-destructive, but you should always backup beforehand anyway. You will never regret backing up your database. You may regret not doing so, so it’s just better to get into the habit.

Whenever you pull down a new version from master or develop, or when you grab the latest official release, make sure to run the following commands via command line:

```
php composer.phar install --no-dev --prefer-source
php composer.phar dump-autoload
php artisan migrate
php artisan config:clear
php artisan config:cache
```

(Developers should remove the `--no-dev` flag, so they have unit test frameworks and debugging tools.)

Forgetting to run these commands can mean your DB might end up out of sync with the new files you just pulled, or you may have some funky cached autoloader values.

It’s a good idea to get into the habit of running these every time you pull anything new down. If there are no database changes to migrate, it won't hurt anything to run migrations anyway, you’ll just see "Nothing to migrate".

If you have any issues upgrading, check the [Common Issues](doc:common-issues) page for a fix. If you don’t see your issue listed there, [open an issue on Github](https://github.com/snipe/snipe-it/issues) and we’ll try to get you sorted out. Be sure to provide the information outlined in the [Getting Help](doc:getting-help) section of this site so that we have the info we need to assist you.
