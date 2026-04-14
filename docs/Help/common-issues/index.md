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
    - type: basic
      slug: installation-issues
      title: Installation/Upgrading Issues
---
[block:callout]
{
  "type": "warning",
  "title": "Problem Installing/Upgrading?",
  "body": "We've moved the the most common installation/upgrade issues to their own page. If you're having an issue installing or upgrading Snipe-IT, **please check the [Installation/Upgrading Issues page](doc:installation-issues) before opening a ticket on Github**."
}
[/block]

[block:api-header]
{
  "title": "Quick Tip: Handy Commands"
}
[/block]

[block:callout]
{
  "type": "success",
  "title": "Many issues can be resolved if you remember to run the following commands when you encounter weird errors:",
  "body": ""
}
[/block]
These commands should be run from your Snipe-IT project root, just like every other cli command we mention. They should not need to be run as root/sudo/admin.
[block:code]
{
  "codes": [
    {
      "code": "composer dump-autoload\nphp artisan cache:clear \nphp artisan config:clear\nphp artisan route:clear\nphp artisan debugbar:clear\nphp artisan event:clear\nphp artisan view:clear\nphp artisan optimize:clear\nphp artisan clear-compiled",
      "language": "text"
    }
  ]
}
[/block]
Or to run them as a one-liner all at once:
[block:code]
{
  "codes": [
    {
      "code": "composer dump-autoload; php artisan cache:clear; php artisan config:clear; php artisan route:clear; php artisan debugbar:clear; php artisan event:clear; php artisan view:clear; php artisan optimize:clear; php artisan clear-compiled",
      "language": "text"
    }
  ]
}
[/block]
These commands clear out cached service files that help speed up modern PHP applications but can also very occasionally be out of date, resulting in odd errors. These caches will be regenerated normally, so they can be cleared without repercussion. (You can also run `php update.php` from the Snipe-IT project directory to run these commands and other helpful clean-up commands all at once.)

**Also be sure to delete the following files if they exist:**

- `bootstrap/cache/compiled.php`
- `bootstrap/cache/services.php`
- `bootstrap/cache/config.php`

Deleting these files won't cause any harm.
[block:api-header]
{
  "title": "Use Composer 2"
}
[/block]
Composer 2 has been out for some time now, and tends to be more stable than Composer 1. To upgrade composer, run `composer self-update --2`. If you should need to rollback to Composer v1, you can just run `composer self-update --1`.

[block:api-header]
{
  "title": "Check your server dependencies and versions"
}
[/block]
To check that your system has all of the extensions required by composer, try running:
[block:code]
{
  "codes": [
    {
      "code": "composer check-platform-reqs",
      "language": "shell"
    }
  ]
}
[/block]
You should see output like:
[block:code]
{
  "codes": [
    {
      "code": "✨snipe@deepthought✨ snipe-it  (develop) $ composer check-platform-reqs\nChecking platform requirements for packages in the vendor dir\next-bcmath     7.4.12      success\next-ctype      7.4.12      success\next-curl       7.4.12      success\next-date       7.4.12      success\next-dom        20031129    success\next-fileinfo   7.4.12      success\next-filter     7.4.12      success\next-gd         7.4.12      success\next-iconv      7.4.12      success\next-json       7.4.12      success\next-ldap       7.4.12      success\next-libxml     7.4.12      success\next-mbstring   7.4.12      success\next-openssl    7.4.12      success\next-pcre       7.4.12      success\next-pdo        7.4.12      success\next-phar       7.4.12      success\next-simplexml  7.4.12      success\next-tokenizer  7.4.12      success\next-xml        7.4.12      success\next-xmlwriter  7.4.12      success\next-zip        1.15.6      success\nlib-pcre       10.35       success\nphp            7.4.12      success",
      "language": "shell"
    }
  ]
}
[/block]
(The above is just an example of potential output, and will change over time, but it should at least tell you if the basic libraries are installed and are in a compatible version.)
[block:api-header]
{
  "title": "Error 500 on saving assets with custom fields in v6"
}
[/block]
If you look in the logs, you'll likely see an error like "column not found" when you try to save an asset with custom fields. What we suspect happened is that PHP's transliteration changed slightly between PHP versions, and therefore the custom field *column name* it's expecting is not the same as the one on your assets table. 


[block:api-header]
{
  "title": "Call to undefined function Controllers\\Admin\\ldap_connect()"
}
[/block]
The PHP LDAP extension is not installed on your server. While this extension is not required for all Snipe-IT installations, it must be installed if you wish to use any of the LDAP functionality.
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
  "title": "Error message: Image Source not readable"
}
[/block]
This usually means that the temporary directory is not writable by the web server. Check the permissions section of the documentation for your server OS and make sure you've granted the user the ability to write to the temp directory.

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
  "title": "404 Errors on Javascript, CSS or Image Files"
}
[/block]
This happens when the URL you've set in your configuration is not the actual URL your installation is using, for example if you had `http://snipe.local` as your URL in your configuration, but you are accessing the page from `http://snipe-it.local`. 
[block:callout]
{
  "type": "warning",
  "body": "The URL in your configuration must be the exact URL you use to access the site.",
  "title": "IMPORTANT:"
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Error when LDAP syncing: ldap_control_paged_result_response(): No server controls in result"
}
[/block]
This unhelpful error happens when your connection didn't trigger any other errors, but it's not able to get any results. This can sometimes happen if your AD/LDAP server will only send results over TLS, and you don't have the "Use TLS" checkbox checked in Admin > LDAP.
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
  "title": "401 Unauthorized Error on API calls"
}
[/block]
There are a few different reasons why you might see this.

API tokens default to being valid for 40 years. If you run into this issue, you are most likely running a 32-bit version of PHP (which, why?). To work around this, in your `.env`, set `API_TOKEN_EXPIRATION_YEARS` to a smaller number, like 10 years, and clear your config cache by running `php artisan config:clear`.

Also be sure you're sending both the `Accept` header *and* the `Content-Type` header along with your Bearer token in your request.

Additionally, if you're using Apache, [make sure your htaccess file is readable](https://github.com/snipe/snipe-it/issues/10351#issuecomment-997871756) via the web server by setting the `AllowOverride None` to `AllowOverride All`.
[block:api-header]
{
  "title": "Broken Barcodes"
}
[/block]
If your barcodes are not showing up properly, either as broken images or with the words "invalid barcode" on them, there can be a few different explanations:

- Check the permissions on your `public/uploads/barcodes` directory and make sure that directory is writable by the server.
- **Confirm that the barcode type you've selected is compatible with your asset tags**. For example, if you have selected EAN5 barcodes need 5 characters, numbers only. If your asset tags are a combination of numbers and letters, that won't be compatible. That's just a  limitation on the barcode specifications](https://github.com/tecnickcom/tc-lib-barcode), not something specific to Snipe-IT. We will generate a label with the "Invalid barcode" text on it to help you figure out what's going on. 
[block:api-header]
{
  "title": "\"Whoops\" error on checkin/checkout"
}
[/block]
If the item is correctly checked in or out in the database, but instead of returning you to the previous page, you see a "Whoops" error, the cause of this is usually that your email or your slack web hook is misconfigured. Check your settings and try again.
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

[block:api-header]
{
  "title": "500 Error on Creating API Tokens"
}
[/block]
Run the following to [create your personal access client](/reference/generating-api-tokens):
[block:code]
{
  "codes": [
    {
      "code": "php artisan passport:client --personal",
      "language": "text",
      "name": null
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Google Maps not loading"
}
[/block]
If your set your Google Maps API so you can display maps on locations and suppliers pages in v4.1.7+ and your maps aren't showing up, this usually means you haven't authorized your Google API key to use the Maps APIs. (It's a long, convoluted process that Google makes far more confusing than it should be.)

The easiest way to verify if this is what's happening is to view the map image url in a browser directly. You'll probably see something like `The Google Maps API server rejected your request. This API project is not authorized to use this API. Please ensure this API is activated in the Google Developers Console: https://console.developers.google.com/apis/api/static_maps_backend?project=_`

In the [Google Developers console](https://console.developers.google.com), go to Library, search for Maps and enable the Maps APIs. (If you want to limit it to just the ones we need, I think it's the Maps Simple Embed API or Static Maps API.)

It can take a minute or two after enabling those APIs for google to recognize that it’s authorized now.
[block:api-header]
{
  "title": "Error creating API token: Trying to get property of non-object ClientRepository.php#81"
}
[/block]
Run `php artisan passport:install`.


[block:api-header]
{
  "title": "Unable to send email using Gmail"
}
[/block]
If you you encounter errors like `ErrorException in StreamBuffer.php line 94:
stream_socket_enable_crypto(): SSL operation failed with code 1. OpenSSL Error messages:
error:14090086:SSL routines:ssl3_get_server_certificate:certificate verify failed` when trying to send mail (via forgotten password, asset checkout confirmation, etc) and you're using email, there are a few possibilities. First, make sure you've followed all of the steps outlined in the [Gmail configuration section](https://snipe-it.readme.io/docs/configuration#section-using-gmail). 

If you're still having trouble, this most often happens when you have an invalid or missing SSL root bundle with a self-signed SSL certificate.

First, make sure your `php.ini` has `curl.cainfo`, `openssl.cafile` and `openssl.capath` point to the right `cacert.pem` file.

If you don't have it. you can download it from https://curl.haxx.se/ca/cacert.pem and place it anywhere you want.

More information available [here](https://akrabat.com/ssl-certificate-verification-on-php-5-6/), [here](http://gagravarr.org/writing/openssl-certs/others.shtml#ca-openssl) and [here](http://google.com).

If none of those things work, you can try using `mail` as your `MAIL_DRIVER` in your `.env` to send emails locally from the server without dealing with an SMTP server.
[block:api-header]
{
  "title": "Cannot Delete Import Files"
}
[/block]
If you're running on IIS and you've already confirmed that the uploaded import files do actually exist on the server, make sure you've configured your server to [use the additional HTTP verbs required](doc:windowsiis#section-set-additional-handler-mappings).
[block:api-header]
{
  "title": "Swift_TransportException Connection could not be established with host [Permission denied #13]"
}
[/block]
On Linux systems, we usually see this with servers that have SELinux enabled, but have not enabled the networking protocols for the web server. 

To allow the web server to make Network Socket connections:
[block:code]
{
  "codes": [
    {
      "code": "setsebool -P httpd_can_network_connect on",
      "language": "shell"
    }
  ]
}
[/block]

To allow for the web server to send out mail:
[block:code]
{
  "codes": [
    {
      "code": "setsebool -P httpd_can_sendmail on",
      "language": "shell"
    }
  ]
}
[/block]
See the [documentation on sending email with SELInux enabled](doc:linuxosx#section-send-email-with-selinux-enabled) for more information.
[block:api-header]
{
  "title": "SVG images will not upload"
}
[/block]
If the upload of a SVG files fails, make sure that the following two lines are include on top of the SVG file, *before* the `<svg>` section starts:
[block:code]
{
  "codes": [
    {
      "code": "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"no\"?>\n<!DOCTYPE svg PUBLIC \"-//W3C//DTD SVG 1.1//EN\" \"http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd\">",
      "language": "xml"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Two-Factor Authentication Codes Won't Work"
}
[/block]
Check your server's time. The most common reason for this is that your server's time is out of sync or off by a few moments.
[block:api-header]
{
  "title": "Can't find images uploaded during audit/Asset Audit Image Location"
}
[/block]
Images uploaded during an asset audit can be found by adding the "Download" hidden column on the Asset History tab.
[block:api-header]
{
  "title": "Column not found"
}
[/block]
Whenever you see a "Column not found" error, it means that database migrations need to be run, or did not run successfully. Try running `php artisan migrate`.