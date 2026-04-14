---
title: Common Issues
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
      slug: getting-help
      title: Getting Help
---
While installation should be pretty simple, here are some of the more common questions/issues people have.

[block:api-header]
{
  "type": "basic",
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
  "type": "basic",
  "title": "Fatal error: Uncaught exception 'ReflectionException' with message 'Class log does not exist'"
}
[/block]
Check your `.env` file and **make sure there are no extra spaces on any of the lines of your config**, and that any multi-word config options (or options with special characters) are enclosed in single-quotes.

For example, if you want your `MAIL_FROM_NAME` to be "Snipe-IT Asset Management", it should look like this in the `.env` file:
[block:code]
{
  "codes": [
    {
      "code": "MAIL_FROM_NAME='Snipe-IT Asset Management'",
      "language": "shell",
      "name": ".env"
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Warning: require(/bootstrap/../vendor/autoload.php): failed to open stream: No such file or directory"
}
[/block]
When you see this error, it means that you either forgot to install or run composer, or you did and it failed somewhere and didn't complete, so the dependencies Snipe-IT needs were not installed. See the docs on [installing and running composer](doc:install-dependencies), and check for any errors composer might return when you attempt to run `composer install`.

Once your composer errors are resolved, you can continue with the installation.
[block:api-header]
{
  "type": "basic",
  "title": "Error message: mcrypt_encrypt(): Size of key is too large for this algorithm"
}
[/block]
If this is a new install, you can run

```
php artisan key:generate
```

to auto-generate a key for you. 

If it is an upgrade to v4 or later from an earlier version, you'll need to follow the [recrypter instructions in the upgrade guide](https://snipe-it.readme.io/docs/upgrading-to-v4#section-step-10-recrypt-any-encrypted-fields).
[block:api-header]
{
  "type": "basic",
  "title": "Error message: mcrypt_encrypt(): Key size not supported by this algorithm. Only keys of sizes 16, 24 or 32 supported."
}
[/block]
If this is a new install, you can run

```
php artisan key:generate
```

to auto-generate a key for you. 

If it is an upgrade to v4 or later from an earlier version, you'll need to follow the [recrypter instructions in the upgrade guide](https://snipe-it.readme.io/docs/upgrading-to-v4#section-step-10-recrypt-any-encrypted-fields).
[block:api-header]
{
  "title": "Permission error while running composer install"
}
[/block]
This will usually happen if composer install was run as root (which you should never do) at some point.

For more information on how Composer works, and how to fix it if you ran it as root, [click here](https://snipe.net/2017/11/15/so-you-ran-composer-as-root/).
[block:api-header]
{
  "type": "basic",
  "title": "During install or running migrations - SQLSTATE[HY000]: General error: 1005 Can't create table 'snipeit.#sql-3626_1c6' (errno: 150)"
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
  "title": "Class 'Aws\\Laravel\\AwsServiceProvider' not found or Class 'Log' not found"
}
[/block]
This typically happens when you have a config file left over from an upgrade that was previously deleted. 

- delete the files (not the directory) in `bootstrap/cache`
- run `composer dump-autoload`
-  remove `config/aws.php` if it exists
[block:api-header]
{
  "type": "basic",
  "title": "Call to undefined function Controllers\\Admin\\ldap_connect()"
}
[/block]
The PHP LDAP extension is not installed on your server. While this extension is not required for all Snipe-IT installations, it must be installed if you wish to use any of the LDAP functionality.

[block:api-header]
{
  "type": "basic",
  "title": "White page with error: Error in exception handler."
}
[/block]
Make sure you've changed the permissions on the `storage` directory and all of the directories within to be writable by the web server.

[block:api-header]
{
  "type": "basic",
  "title": "FatalErrorException. Syntax error, unexpected '[', expecting ')'"
}
[/block]
The version of PHP you're using is too old to run Snipe-IT, which [requires](doc:requirements)  PHP 5.5.9 or later.

After upgrading PHP, you should also delete the contents of the cached views in `storage/framework/views` once you upgrade PHP, to resolve any cached issues.
[block:api-header]
{
  "type": "basic",
  "title": "Error message: Error Output: PHP Fatal error: Call to undefined method IlluminateFoundationApplication::registerCoreContainerAliases() in ../src/Illuminate/Foundation/start.php on line 106"
}
[/block]
Remove `bootstrap/compiled.php` and your vendors dir, and try running `php composer.phar update`.

[block:api-header]
{
  "type": "basic",
  "title": "Image Source not readable"
}
[/block]
This usually means that the temporary directory is not writable by the web server. Check the permissions section of the documentation for your server OS and make sure you've granted the user the ability to write to the temp directory.

[block:api-header]
{
  "type": "basic",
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
  "type": "basic",
  "title": "During composer install, it's asking me for my Github credentials"
}
[/block]
This is an artifact of Github having a very low API rate limit for unauthenticated accounts. Make sure you're using the `--prefer-source` flag when doing your composer installs and updates.

[block:api-header]
{
  "type": "basic",
  "title": "PHP Fatal error: Class 'Patchwork\\Utf8\\Bootup' not found in \\bootstrap\\autoload.php on line 43"
}
[/block]
This happens sometimes with composer, though we don't really know why, as it's not specific to Snipe-IT. If you run into this error after running `php composer.phar install --no-dev --prefer-source`, try the following:
[block:api-header]
{}
[/block]

[block:api-header]
{}
[/block]
- delete your `composer.lock` file
- run `php composer.phar dump-autoload`
- run `php composer.phar update --no-dev --prefer-source`

[block:api-header]
{
  "type": "basic",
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
  "type": "basic",
  "title": "ErrorException thrown with message \"Undefined index: fields\""
}
[/block]
This happens when the URL you've set in your configuration is not the actual URL your installation is using, for example if you had `http://snipe.local` as your URL in your configuration, but you are accessing the page from `http://snipe-it.local`. 
[block:callout]
{
  "type": "warning",
  "body": "The URL in your configuration must be the exact URL you use to access the site, or else you'll run into a CORS/domain policy error or a 404 on critical pieces.",
  "title": "IMPORTANT:"
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Browser redirects to /login, but page is blank with a 500 error"
}
[/block]
Check the permissions of your `storage` directory. Normally when we see the framework fail so hard that it can’t even give you a framework-level error, it’s because of permissions issues. 

Your storage directory and all subdirectories within should be writable by the web server.
[block:api-header]
{
  "type": "basic",
  "title": "PHP Parse error: syntax error, unexpected 'class' (T_CLASS), expecting identifier (T_STRING) or variable (T_VARIABLE) or '{' or '$' in public/index.php on line 51"
}
[/block]
The version of PHP you're using is too old to run Snipe-IT, which [requires](doc:requirements)  PHP 5.6.4 or later.

After upgrading PHP, you should also delete the contents of the cached views in `storage/framework/views` once you upgrade PHP, to resolve any cached issues.
[block:api-header]
{
  "title": "PHP Parse error: syntax error, unexpected '.', expecting '&' or variable (T_VARIABLE)"
}
[/block]
The version of PHP you're using is too old to run Snipe-IT, which [requires](doc:requirements) PHP 5.6.4 or later.

After upgrading PHP, you should also delete the contents of the cached views in `storage/framework/views` once you upgrade PHP, to resolve any cached issues.
[block:api-header]
{
  "type": "basic",
  "title": "Error when LDAP syncing: ldap_control_paged_result_response(): No server controls in result"
}
[/block]
This unhelpful error happens when your connection didn't trigger any other errors, but it's not able to get any results. This can sometimes happen if your AD/LDAP server will only send results over TLS, and you don't have the "Use TLS" checkbox checked in Admin > Settings.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/b2c4ded-Update_Settings____Snipe-IT_Asset_Management.png",
        "Update_Settings____Snipe-IT_Asset_Management.png",
        1016,
        134,
        "#ece8e9"
      ]
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Changes to my .env file don't seem to be updating"
}
[/block]
Some web servers requires that you restart the web server after making changes to the `.env` file, so try restarting Apache/IIS/etc. 

Also, if you ran the artisan command to cache your environmental variables for faster performance, run:
[block:code]
{
  "codes": [
    {
      "code": "php artisan config:clear",
      "language": "shell"
    }
  ]
}
[/block]
to clear out your old cached values.
[block:api-header]
{
  "type": "basic",
  "title": "Exception in BaseEncrypter.php on line 44 getJsonPayload() -> throw new DecryptException('The payload is invalid.')"
}
[/block]
Disable Xdebug.
[block:api-header]
{
  "title": "Broken Barcodes"
}
[/block]
If your barcodes are not showing up properly, there can be a few different explanations:

- Check the permissions on your `public/uploads/barcodes` directory and make sure that directory is writable by the server.
- Confirm that the barcode type you've selected is compatible with your asset tags. For example, if you have selected EAN5 barcodes need 5 characters, numbers only. If your asset tags are a combination of numbers and letters, that won't be compatible. That's just a limitation on the barcode specifications, not something specific to Snipe-IT.
[block:api-header]
{
  "title": "\"Whoops\" error on checkin/checkout"
}
[/block]
If the item is correctly checked in or out in the database, but instead of returning you to the previous page, you see a "Whoops" error, the cause of this is usually that your email or your slack web hook is misconfigured. Check your settings and try again.
[block:api-header]
{
  "title": "openssl_decrypt(): IV passed is 32 bytes long which is longer than the 16 expected by selected cipher, truncating"
}
[/block]
If you don't have any encrypted custom fields, this can be easily solved by simply regenerating your app key using:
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
If you have encrypted custom fields, or if you have a stored LDAP password in your LDAP settings, you'll need to [run the recrypter](/docs/upgrading-to-v4#section-step-10-recrypt-any-encrypted-fields) to decrypt and re-encrypt using the newer, more secure cipher.
[block:api-header]
{
  "title": "Permission Denied error when trying to send a test mail on CentOS or RHEL"
}
[/block]
If you are using CentOS, RHEL or some other SELinux enabled distribution, SELinux may be preventing Apache from opening any outgoing sockets.

In order to allow it, run the following command:

[block:code]
{
  "codes": [
    {
      "code": "setsebool -P httpd_can_network_connect on",
      "language": "text"
    }
  ]
}
[/block]