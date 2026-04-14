---
title: Switching to a Git Install
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
As we mention (several times) throughout the documentation, installing via Git is our recommended way of installing Snipe-IT and keeping it up to date. If you installed manually (downloading a tarball or .zip file from Github), you can still switch to a Git install with just a little work. Doing so will change your upgrade workflow from downloading a new zip, copying folders and files, and running a bunch of command to running one command - much easier!

> 🚧 Note:
>
> When you switch to a Git install, you're using the same database as your manual install. There is no need to perform any actions as root, or no new databases or web server configurations need to be made.

You'll do the following process only once to switch you from a manual install to a git install:

## 1. Make sure you have Git installed

Obvious, but kinda important. Make sure you have [downloaded and installed Git](https://git-scm.com/downloads). If you're not sure, you can type:

<Terminal>
  {`
      # Check if you have git installed
      $ git --version
      `}
</Terminal>

If it gives you a version number, you have Git installed. If it tells you the command is not found, you don't have Git installed and will need to install it.

## 2. Backup your old install

From the command line at your Snipe-IT project root, run:

<Terminal>
  {`
          # Run a backup of your existing Snipe-IT data
          $ php artisan snipeit:backup
          `}
</Terminal>

This will back up your uploaded file, and will create backup of your database and uploaded files.

## 3. Rename your Snipe-IT project root folder

You'll want to rename it to something like `snipe-it-backup`. You only need this to be able to copy your uploaded files, your `.env`, etc into your new Git install.

In addition, if you are using a Windows server, remember the [change the permissions on the new folder](https://snipe-it.readme.io/docs/windowsiis#section-fix-permissions) to match the old one.

## 4. Install via Git

<Terminal>
  {`
          # Clone the git repo
          $ git clone https://github.com/grokability/snipe-it your-folder
          `}
</Terminal>

You'll see it pulling down a bunch of files into whatever directory `your-folder` is, and when it's all done, you'll see a new directory called `snipe-it` inside of `your-folder`. This will be your new project root, so if you need to move it to a different location to make it work with your web server configs, you should do that now.

## 5. Run composer install

Just like you did when you first installed Snipe-IT, you'll need to install dependencies using Composer.

If you installed Composer globally, you'll use:

<Terminal>
  {`
          # Install Snipe-IT dependencies
          $ composer install --no-dev --prefer-source
          `}
</Terminal>

If you installed Composer locally (you use `composer.phar` when you upgrade), you'll need to download composer again. For more details about composer install, [click here](/docs/install-dependencies).

## 6. Copy over the necessary old files

You'll need to move your old uploads and old .env file over to your new Git installed version of Snipe-IT:

<Terminal>
  {`
          # Copy over necessary files
          $ cp -R snipe-it-backup/public/uploads/* snipe-it/public/uploads
          $ cp -R snipe-it-backup/storage/private_uploads/* snipe-it/storage/private_uploads
          $ cp -R snipe-it-backup/storage/app/backups/* snipe-it/storage/app/backups
          $ cp -R snipe-it-backup/.env snipe-it/
          $ cp -R snipe-it-backup/storage/oauth-private.key snipe-it/storage/oauth-private.key
          $ cp -R snipe-it-backup/storage/oauth-public.key snipe-it/storage/oauth-public.key
          `}
</Terminal>

(If it asks you if you want to overwrite `.gitignore` or `.gitkeep`, say no.)

And that's it.

Now when you want to upgrade Snipe-IT, you can simply run:

<Terminal>
  {`
                      # Do a git pull to get the latest version of upgrade.php
                      $ git checkout origin/master upgrade.php

                      # run the upgrade
                      $ php upgrade.php
       `}
</Terminal>
