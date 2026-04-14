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
> 🚧 Problem Installing/Upgrading?
>
> We've moved the the most common installation/upgrade issues to their own page. If you're having an issue installing or upgrading Snipe-IT, **please check the[Installation/Upgrading Issues page](doc:installation-issues) before opening a ticket on Github**.

## Quick Tip: Handy Commands

> 👍 Many issues can be resolved if you remember to run the following commands when you encounter weird errors:

These commands should be run from your Snipe-IT project root, just like every other cli command we mention. They should not need to be run as root/sudo/admin.

<br />

<Terminal>
  {`
                                                    # Clear app caches and views
                                                    $ composer dump-autoload
                                                    $ php artisan cache:clear 
                                                    $ php artisan config:clear
                                                    $ php artisan route:clear
                                                    $ php artisan debugbar:clear
                                                    $ php artisan event:clear
                                                    $ php artisan view:clear
                                                    $ php artisan optimize:clear
                                                    $ php artisan clear-compiled
                                                    `}
</Terminal>

Or to run them as a one-liner all at once:

<Terminal>
  {`
                                                # Clear app caches and views
                                                $ composer dump-autoload; php artisan cache:clear; php artisan config:clear; php artisan route:clear; php artisan debugbar:clear; php artisan event:clear; php artisan view:clear; php artisan optimize:clear; php artisan clear-compiled
                                                `}
</Terminal>

<br />

**Also be sure to delete the following files if they exist:**

<Terminal>
  {`
                                                        # Delete cached files
                                                        $ rm bootstrap/cache/compiled.php
                                                        $ rm bootstrap/cache/services.php
                                                        $ rm bootstrap/cache/config.php
                                                      `}
</Terminal>

Deleting these files won't cause any harm.

# Use Composer 2

Composer 2 has been out for some time now, and tends to be more stable than Composer 1. To upgrade composer, run:

<Terminal>
  {`
                    	# Update composer
                    	$ composer self-update --2
                    `}
</Terminal>

If you should need to rollback to Composer v1 (which you probably shouldn't), you can run:

<Terminal>
  {`
                    	# Update composer
                    	$ composer self-update --1
                    `}
</Terminal>

<br />

# Check your server dependencies and versions

To check that your system has all of the extensions required by composer, try running:

<Terminal>
  {`
                                            # Check composer dependencies
                                            $ composer check-platform-reqs
                                            `}
</Terminal>

You should see output like:

<br />

<Terminal>
  {`
                                            # Check composer dependencies
                                            $ composer check-platform-reqs
                                            Checking platform requirements for packages in the vendor dir
                                            ext-bcmath     7.4.12      success
                                            ext-ctype      7.4.12      success
                                            ext-curl       7.4.12      success
                                            ext-date       7.4.12      success
                                            ext-dom        20031129    success
                                            ext-fileinfo   7.4.12      success
                                            ext-filter     7.4.12      success
                                            ext-gd         7.4.12      success
                                            ext-iconv      7.4.12      success
                                            ext-json       7.4.12      success
                                            ext-ldap       7.4.12      success
                                            ext-libxml     7.4.12      success
                                            ext-mbstring   7.4.12      success
                                            ext-openssl    7.4.12      success
                                            ext-pcre       7.4.12      success
                                            ext-pdo        7.4.12      success
                                            ext-phar       7.4.12      success
                                            ext-simplexml  7.4.12      success
                                            ext-tokenizer  7.4.12      success
                                            ext-xml        7.4.12      success
                                            ext-xmlwriter  7.4.12      success
                                            ext-zip        1.15.6      success
                                            lib-pcre       10.35       success
                                            php            8.2         success
                                            `}
</Terminal>

(The above is just an example of potential output, and will change over time, but it should at least tell you if the basic libraries are installed and are in a compatible version.)

# Error 500 when saving asset models or importing

If you check your logs, you're likely to find an error like

```text Error Message from storage/logs/laravel.log
The /var/www/snipe-it/bootstrap/cache directory must be present and writable.
```

Check that the storage/cache directory exists and is writable by the web server.

# Call to undefined function Controllers\Admin\ldap_connect()

The PHP LDAP extension is not installed on your server. While this extension is not required for all Snipe-IT installations, it must be installed if you wish to use any of the LDAP functionality.

# Call to undefined method IlluminateFoundationApplication::registerCoreContainerAliases()

Remove `bootstrap/compiled.php` and your vendors dir, and try running `php composer update --no-dev`.

# Error message: Image Source not readable

This usually means that the temporary directory is not writable by the web server. Check the permissions section of the documentation for your server OS and make sure you've granted the user the ability to write to the temp directory.

# ErrorException thrown with message "Undefined index: fields"

This happens when the URL you've set in your configuration is not the actual URL your installation is using, for example if you had `http://snipe.local` as your URL in your configuration, but you are accessing the page from `http://snipe-it.local`.

> 🚧 IMPORTANT:
>
> The URL in your configuration must be the exact URL you use to access the site, or else you'll run into a CORS/domain policy error or a 404 on critical pieces.

# 404 Errors on Javascript, CSS or Image Files

This happens when the URL you've set in your configuration is not the actual URL your installation is using, for example if you had `http://snipe.local` as your URL in your configuration, but you are accessing the page from `http://snipe-it.local`.

> 🚧 IMPORTANT:
>
> The URL in your configuration must be the exact URL you use to access the site.

# Error when LDAP syncing: ldap_control_paged_result_response(): No server controls in result

This unhelpful error happens when your connection didn't trigger any other errors, but it's not able to get any results. This can sometimes happen if your AD/LDAP server will only send results over TLS, and you don't have the "Use TLS" checkbox checked in Admin > LDAP.

<Image border={false} src="https://files.readme.io/b2c4ded-Update_Settings____Snipe-IT_Asset_Management.png" title="Update_Settings____Snipe-IT_Asset_Management.png" />

# Changes to my .env file don't seem to be updating

Some web servers requires that you restart the web server after making changes to the `.env` file, so try restarting Apache/IIS/etc.

Also, if you ran the artisan command to cache your environmental variables for faster performance, run:

<Terminal>
  {`
                                    # Clear configuration cache
                                    $ php artisan config:clear
                                    `}
</Terminal>

to clear out your old cached values.

# Exception in BaseEncrypter.php on line 44 getJsonPayload() -> throw new DecryptException('The payload is invalid.')

Disable Xdebug.

# 401 Unauthorized Error on API calls

There are a few different reasons why you might see this.

API tokens default to being valid for 40 years. If you run into this issue, you are most likely running a 32-bit version of PHP (which, why?). To work around this, in your `.env`, set `API_TOKEN_EXPIRATION_YEARS` to a smaller number, like 10 years, and clear your config cache by running `php artisan config:clear`.

Also be sure you're sending both the `Accept` header _and_ the `Content-Type` header along with your Bearer token in your request.

Additionally, if you're using Apache, [make sure your htaccess file is readable](https://github.com/snipe/snipe-it/issues/10351#issuecomment-997871756) via the web server by setting the `AllowOverride None` to `AllowOverride All`.

# Broken Barcodes

If your barcodes are not showing up properly, either as broken images or with the words "invalid barcode" on them, there can be a few different explanations:

* Check the permissions on your `public/uploads/barcodes` directory and make sure that directory is writable by the server.
* **Confirm that the barcode type you've selected is compatible with your asset tags**. For example, if you have selected EAN5 barcodes need 5 characters, numbers only. If your asset tags are a combination of numbers and letters, that won't be compatible. That's just a  limitation on the barcode specifications]([https://github.com/tecnickcom/tc-lib-barcode](https://github.com/tecnickcom/tc-lib-barcode)), not something specific to Snipe-IT. We will generate a label with the "Invalid barcode" text on it to help you figure out what's going on.

# "Whoops" error on checkin/checkout

If the item is correctly checked in or out in the database, but instead of returning you to the previous page, you see a "Whoops" error, the cause of this is usually that your email or your slack web hook is misconfigured. Check your settings and try again.

# Permission Denied error when trying to send a test mail on CentOS or RHEL

If you are using CentOS, RHEL or some other SELinux enabled distribution, SELinux may be preventing Apache from opening any outgoing sockets.

In order to allow it, run the following command:

<Terminal>
  {`
                                    # Allow SELinux to open outgoing sockets
                                    $ setsebool -P httpd_can_network_connect on
                                    `}
</Terminal>

# 500 Error on Creating API Tokens

Run the following to [create your personal access client](/reference/generating-api-tokens):

<br />

<Terminal>
  {`
                                    # Create personal passport client
                                    $ php artisan passport:client --personal
                                    `}
</Terminal>

# Google Maps not loading

If your set your Google Maps API so you can display maps on locations and suppliers pages in v4.1.7+ and your maps aren't showing up, this usually means you haven't authorized your Google API key to use the Maps APIs. (It's a long, convoluted process that Google makes far more confusing than it should be.)

The easiest way to verify if this is what's happening is to view the map image url in a browser directly. You'll probably see something like `The Google Maps API server rejected your request. This API project is not authorized to use this API. Please ensure this API is activated in the Google Developers Console: https://console.developers.google.com/apis/api/static_maps_backend?project=_`

In the [Google Developers console](https://console.developers.google.com), go to Library, search for Maps and enable the Maps APIs. (If you want to limit it to just the ones we need, I think it's the Maps Simple Embed API or Static Maps API.)

It can take a minute or two after enabling those APIs for google to recognize that it’s authorized now.

# Error creating API token: Trying to get property of non-object ClientRepository.php#81

Run:

<Terminal>
  {`
                                    # Install passport
                                    $ php artisan passport:install
                                    `}
</Terminal>

# Unable to send email using Gmail

If you you encounter errors like `ErrorException in StreamBuffer.php line 94:  
stream_socket_enable_crypto(): SSL operation failed with code 1. OpenSSL Error messages:  
error:14090086:SSL routines:ssl3_get_server_certificate:certificate verify failed` when trying to send mail (via forgotten password, asset checkout confirmation, etc) and you're using email, there are a few possibilities. First, make sure you've followed all of the steps outlined in the [Gmail configuration section](https://snipe-it.readme.io/docs/configuration#section-using-gmail).

If you're still having trouble, this most often happens when you have an invalid or missing SSL root bundle with a self-signed SSL certificate.

First, make sure your `php.ini` has `curl.cainfo`, `openssl.cafile` and `openssl.capath` point to the right `cacert.pem` file.

If you don't have it. you can download it from [https://curl.haxx.se/ca/cacert.pem](https://curl.haxx.se/ca/cacert.pem) and place it anywhere you want.

More information available [here](https://akrabat.com/ssl-certificate-verification-on-php-5-6/), [here](http://gagravarr.org/writing/openssl-certs/others.shtml#ca-openssl) and [here](http://google.com).

If none of those things work, you can try using `mail` as your `MAIL_DRIVER` in your `.env` to send emails locally from the server without dealing with an SMTP server.

# Swift_TransportException Connection could not be established with host [Permission denied #13]

On Linux systems, we usually see this with servers that have SELinux enabled, but have not enabled the networking protocols for the web server.

To allow the web server to make Network Socket connections:

<Terminal>
  {`
                                    # Allow SELinux to make network connections
                                    $ setsebool -P httpd_can_network_connect on
                                    `}
</Terminal>

To allow for the web server to send out mail:

<Terminal>
  {`
                                    # Allow SELinux to send email
                                    $ setsebool -P httpd_can_sendmail on
                                    `}
</Terminal>

See the [documentation on sending email with SELInux enabled](doc:linuxosx#section-send-email-with-selinux-enabled) for more information.

# SVG images will not upload

If the upload of a SVG files fails, make sure that the following two lines are include on top of the SVG file, _before_ the `<svg>` section starts:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
```

# Two-Factor Authentication Codes Won't Work

Check your server's time. The most common reason for this is that your server's time is out of sync or off by a few moments.

# Can't find images uploaded during audit

Images uploaded during an asset audit can be found by adding the "Download" hidden column on the Asset History tab.

# Blank Tables / 400 Error: Header too large

This generally happens with systems that have a very large number of custom fields. The issue is caused because the listing pages use a browser cookie to store your table preferences - what columns you have shown/hidden, search input on list pages, etc - and if you have quite a lot of custom fields, that cookie can get too large and the browser won't handle it well. (This is a browser limitation, not a limitation in Snipe-IT.)

If you end up seeing this error more than once after clearing your cookies, change the following value in your `.env` from:

```
BS_TABLE_STORAGE="cookieStorage"
```

to:

```
BS_TABLE_STORAGE="localStorage"
```

You will lose your last stored column/table preferences, but once you've selected them again, you should not have any issues, since that information will no longer be stored in a cookie, but instead in your browser's local storage, which has a much higher data capacity. (It can often speed things up quite a bit as well.)

If you are using cached configs, you should clear your cookies one last time and run `php artisan config:clear` to make sure Snipe-IT has your latest changes.

# TypeError: Spatie\DbDumper\DbDumper::setPort(): Argument #1 ($port) must be of type int, string given

Check your `.env` file and make sure you have something set for `DB_PORT`. Even if you use a local mysql socket, `DB_PORT` needs to be set to some integer, such as 0.

# Unable to connect with STARTTLS: stream_socket_enable_crypto(): SSL operation failed with code 1

This usually means the TLS certificate of your mail server is invalid, misconfigured or self-signed. You can try adding this line to your .env:

```
MAIL_TLS_VERIFY_PEER=false
```

Then clear your config cache and try again. If that doesn't work, see <Anchor label="other suggestions posted here" target="_blank" href="https://medium.com/@erlandmuchasaj/starttls-stream-socket-enable-crypto-error-de7dea4e1a">other suggestions posted here</Anchor>.

# Only partial information saved on some forms

This is generally due to trying to send more form fields than PHP is configured to accept. (This can be deceptive, because in forms where multiple selections in a list box are allowed, each selection gets passed through as if it were a separate field, so if you select 1000 users in a listbox, you're sending 1000 fields through as far as PHP is concerned.)

Check your `php.ini` file and increase the values of these settings:

```
max_input_vars = 3000
max_multipart_body_parts = 3000
```

<br />
