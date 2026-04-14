---
title: Installation/Upgrading Issues
excerpt: Common installation/upgrading issues and solutions
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
[block:api-header]
{
  "title": "Blank page with no error OR \"Error in exception handler.\""
}
[/block]
Check the permissions of your `storage` directory. Normally when we see the framework fail so hard that it can’t even give you a framework-level error, it’s because of permissions issues. 

Your `storage` directory **and all subdirectories within** should be writable by the web server.

If you're running Linux and you're SURE permissions look correct, check to see if you're running SELinux, and make sure you [handle your security contexts correctly](doc:linuxosx#section-notes-on-selinux).  ([SELinux is a security feature of the Linux kernel](https://www.cyberciti.biz/faq/what-is-selinux/), not a particular OS or version of Linux.)
[block:api-header]
{
  "title": "The requested URL /setup was not found on this server"
}
[/block]
**Linux/OSX:**

Chances are that `mod_rewrite` is either not installed on your system, or has not been configured correctly for your virtualhost using AllowOverride.

Troubleshooting:
Add garbage text into the `public/.htaccess` file on your local install and hit the homepage again. If it bombs out (it should), then mod_rewrite is probably working. If it doesn't, it means your webserver isn't even looking for the .htaccess rules and you'll need to check your virtualhost config.

(Make sure to take the garbage out of the .htaccess file once you've gotten it sorted!)

**Windows:**

The `URL Rewrite` module is most likely not installed on your system. Please install it, restart your server, and try again.

[block:api-header]
{
  "title": "Failed to download psy/psysh from source"
}
[/block]
When running `composer install` on slower internet connections, you might run into an error like this:

```
Failed to download psy/psysh from source: The process "git clone --no-checkout 'https://github.com/bobthecow/psysh.git' '/var/www/html/snipeit/vendor/psy/psysh' && cd '/var/www/html/sni
peit/vendor/psy/psysh' && git remote add composer 'https://github.com/bobthecow/psysh.git' && git fetch composer" exceeded the timeout of 300 seconds. Now trying to download from dist
```

To resolve this, simply change the composer timeout limit. You can do this each time you run `composer install`, by adding `COMPOSER_PROCESS_TIMEOUT=3000` to your `composer install` command, like this:
[block:code]
{
  "codes": [
    {
      "code": "COMPOSER_PROCESS_TIMEOUT=3000 composer install --no-dev --prefer-source",
      "language": "shell"
    }
  ]
}
[/block]
Or change the timeout for composer globally (if you have composer installed globally), you can run:


[block:code]
{
  "codes": [
    {
      "code": "composer --global config process-timeout 3000",
      "language": "shell"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Permission error while running composer install"
}
[/block]
This will usually happen if composer install was run as root (which we state in multiple places throughout the documentation you should never do).

For more information on how Composer works, and how to fix it if you ran it as root, [click here](https://snipe.net/2017/11/15/so-you-ran-composer-as-root/).
[block:api-header]
{
  "title": "While running composer: intervention/image dev-master requires ext-fileinfo * -> the requested PHP extension fileinfo is missing or not enabled on your system."
}
[/block]
As the error states, your server is missing the `fileinfo` extension, which is one of the requirements for running Snipe-IT.

Windows users must include the bundled `php_fileinfo.dll `DLL file in `php.ini` to enable this extension. To enable Fileinfo, add or uncomment this line in your php.ini:

```
extension=php_fileinfo.dll
```

and restart the web server.

Linux users need to add or uncomment the following in their `php.ini`:

```
extension=fileinfo.so
```

and restart the web server.

[block:api-header]
{
  "title": "Warning: require(/bootstrap/../vendor/autoload.php): failed to open stream: No such file or directory"
}
[/block]
When you see this error, it means that you either forgot to install or run composer, or you did and it failed somewhere and didn't complete, so the dependencies Snipe-IT needs were not installed. See the docs on [installing and running composer](doc:install-dependencies), and check for any errors composer might return when you attempt to run `composer install`.

Once your composer errors are resolved, you can continue with the installation.
[block:api-header]
{
  "title": "PHP version issues"
}
[/block]
**If you see any of these errors, the version of PHP you're using is too old to run Snipe-IT, which [requires](doc:requirements) PHP 5.6.4 or later.**

- `FatalErrorException. Syntax error, unexpected '[', expecting ')'`
- `PHP Parse error: syntax error, unexpected 'class' (T_CLASS), expecting identifier (T_STRING) or variable (T_VARIABLE) or '{' or '$' in public/index.php on line 51`
- `PHP Parse error: syntax error, unexpected '.', expecting '&' or variable (T_VARIABLE)`

After upgrading PHP, you should also delete the contents of the cached views in `storage/framework/views` once you upgrade PHP, to resolve any cached issues.
[block:api-header]
{
  "title": "Base table or view not found: 1146 Table 'oauth_clients' doesn't exist"
}
[/block]
Run migrations again to create the tables:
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

[block:api-header]
{
  "title": "Mcrypt/OpenSSL Issues"
}
[/block]
There are a few different errors messages you might encounter that relate to mcrypt.

- `mcrypt_encrypt(): Size of key is too large for this algorithm`
- `mcrypt_encrypt(): Key size not supported by this algorithm. Only keys of sizes 16, 24 or 32 supported.`
- `openssl_decrypt(): IV passed is 32 bytes long which is longer than the 16 expected by selected cipher, truncating`
- `The only supported ciphers are AES-128-CBC and AES-256-CBC with the correct key lengths.`

If you don't have any encrypted custom fields or if this is a new install, this can be easily solved by simply regenerating your app key using:
[block:code]
{
  "codes": [
    {
      "code": "php artisan key:generate",
      "language": "shell"
    }
  ]
}
[/block]
If it is an upgrade to v4 or later from an earlier version, you'll need to follow the [recrypter instructions in the upgrade guide](https://snipe-it.readme.io/docs/upgrading-to-v4#section-step-10-recrypt-any-encrypted-fields).
[block:api-header]
{
  "title": "Fatal error: Uncaught exception 'ReflectionException' with message 'Class log does not exist'"
}
[/block]
**1. Check your `.env` file and make sure there are no extra spaces on any of the lines of your config**, and that any multi-word config options (or options with special characters) are enclosed in single-quotes.

For example, if you want your `MAIL_FROM_NAME` to be "Snipe-IT Asset Management", it should look like this in the `.env` file:
[block:code]
{
  "codes": [
    {
      "code": "MAIL_FROM_NAME='Snipe-IT Asset Management'",
      "language": "text",
      "name": ".env"
    }
  ]
}
[/block]
**2. Check that you don't have any old config files that are no longer used.** 

- delete the files (not the directory) in `bootstrap/cache`
- run `composer dump-autoload`
-  remove `config/aws.php` if it exists
[block:api-header]
{
  "title": "Class 'Aws\\Laravel\\AwsServiceProvider' not found"
}
[/block]
This typically happens when you have a config file left over from an upgrade that was previously deleted. 

- delete the files (not the directory) in `bootstrap/cache`
- run `composer dump-autoload`
-  remove `config/aws.php` if it exists
[block:api-header]
{
  "title": "During composer install, it's asking me for my Github credentials"
}
[/block]
This is an artifact of Github having a very low API rate limit for unauthenticated accounts. Make sure you're using the `--prefer-source` flag when doing your composer installs and updates.

[block:api-header]
{
  "title": "PHP Fatal error: Class 'Patchwork\\Utf8\\Bootup' not found in \\bootstrap\\autoload.php on line 43"
}
[/block]
This happens sometimes with composer, though we don't really know why, as it's not specific to Snipe-IT. If you run into this error after running `php composer.phar install --no-dev --prefer-source`, try the following:

- delete your `composer.lock` file
- run `php composer.phar dump-autoload`
- run `php composer.phar update --no-dev --prefer-source`
[block:api-header]
{
  "title": "SQLSTATE[HY000]: General error: 1005 Can't create table 'snipeit.#sql-3626_1c6' (errno: 150)"
}
[/block]
This happens when your default table engine is set to MyISAM (which in general is weird. InnoDB has been the default table engine in MySQL for quite some time).  

If you see this error:

```
Illuminate\Database\QueryException]
SQLSTATE[HY000]: General error: 1005 Can't create table 'snipeit.#sql-3626_1c6' (errno: 150) (SQL: alter table users add constraint users_company
_id_foreign foreign key (company_id) references companies (id))

[PDOException]
SQLSTATE[HY000]: General error: 1005 Can't create table 'snipeit.#sql-3626_1c6' (errno: 150)
```

Try running:

```
ALTER TABLE companies ENGINE = InnoDB;
```

on your MySQL database and then re-run migrations.

[block:api-header]
{
  "title": "Error: Insufficient permissions! after upgrading"
}
[/block]
While older versions of Snipe can be updated rather painlessly by simply using `php artisan migrate`, when upgrading from ancient versions (i.e. v1.1) to newer versions you may experience issues with user deletion, viewing backups etc.

This is due to the fact that migrations will not automatically add "Admin" users to the new "Super User" permission group.

To resolve (without raw SQL/db queries) try the following:

- login as an admin user
- create a new (throw away) admin user with Super User permissions
- log out and log back in as new user
- elevate all the users who need Super User
- log out and back into your regular admin account that has just been elevated
- delete the throw away user you created earlier to ensure elevation worked
[block:api-header]
{
  "title": "Specified key was too long - max key length is 1000 bytes"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/968d315-40343682-aa07a1f2-5dae-11e8-8919-caf795f06323.png",
        "40343682-aa07a1f2-5dae-11e8-8919-caf795f06323.png",
        659,
        431,
        "#262525"
      ],
      "sizing": "full"
    }
  ]
}
[/block]
If your MySQL defaults to MyISAM as a storage engine (which it shouldn't, since InnoDB has been the default since MySQL 5.6), you will have to run the following on your database before running migrations:
[block:code]
{
  "codes": [
    {
      "code": "ALTER TABLE action_logs ENGINE = InnoDB\nALTER TABLE assets ENGINE = InnoDB",
      "language": "sql"
    }
  ]
}
[/block]
If you miss this step and run migrations, you can run these commands and then re-run migrations.