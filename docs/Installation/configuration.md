---
title: Configuration
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
---
This section is where you edit the Snipe-IT configuration file to reflect your own settings, such as your database credentials, mail server, preferred language, timezone, and so on. Some of the settings are optional, some are required. 

**Don't be intimidated by the length of this page**. The configuration options are pretty straightforward, we just like to explain what each of them do. :grinning: 

## Your Environmental Config File

All system configuration variables are stored in a single `.env` file in your project's root. To get started, copy over the `.env.example` file to a new `.env` file.\
In Windows, Explorer will not allow you to save a file without a filename. You'll have to do this by opening an elevated Command Prompt, then navigate to c:\inetpub\wwwroot\snipe-it and type\
ren .env.example .env

```shell
cp .env.example .env
```

When you first get started, your `.env` file looks like this:

```shell .env
# --------------------------------------------
# REQUIRED: BASIC APP SETTINGS
# --------------------------------------------
APP_ENV=production
APP_DEBUG=false
APP_KEY=ChangeMe
APP_URL=null
APP_TIMEZONE=US/Pacific
APP_LOCALE=en


# --------------------------------------------
# REQUIRED: DATABASE SETTINGS
# --------------------------------------------
DB_CONNECTION=mysql
DB_HOST=localhost
DB_DATABASE=null
DB_USERNAME=null
DB_PASSWORD=null
DB_PREFIX=null
DB_DUMP_PATH='/usr/local/bin'


# --------------------------------------------
# REQUIRED: OUTGOING MAIL SERVER SETTINGS
# --------------------------------------------
MAIL_DRIVER=smtp
MAIL_HOST=email-smtp.us-west-2.amazonaws.com
MAIL_PORT=587
MAIL_USERNAME=YOURUSERNAME
MAIL_PASSWORD=YOURPASSWORD
MAIL_ENCRYPTION=null
MAIL_FROM_ADDR=you@example.com
MAIL_FROM_NAME=Snipe-IT


# --------------------------------------------
# REQUIRED: IMAGE LIBRARY
# This should be gd or imagick
# --------------------------------------------
IMAGE_LIB=gd


# --------------------------------------------
# OPTIONAL: SESSION SETTINGS
# --------------------------------------------
SESSION_LIFETIME=12000
EXPIRE_ON_CLOSE=false
ENCRYPT=false
COOKIE_NAME=snipeit_session
COOKIE_DOMAIN=null
SECURE_COOKIES=false


# --------------------------------------------
# OPTIONAL: CACHE SETTINGS
# --------------------------------------------
CACHE_DRIVER=file
SESSION_DRIVER=file
QUEUE_DRIVER=sync
```

We'll spend some time breaking down these options so you're clear on what should go where.

> 🚧 NOTE:
>
> Make sure there are no trailing spaces after the values you add in your `.env` file, as that can sometimes cause unexpected results.

## REQUIRED: Basic App Settings

The first part of your `.env` file covers basic application settings. 

```shell .env
# --------------------------------------------
# REQUIRED: BASIC APP SETTINGS
# --------------------------------------------
APP_ENV=production
APP_DEBUG=false
APP_KEY=ChangeMe
APP_URL=null
APP_TIMEZONE='US/Pacific'
APP_LOCALE=en
```

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `APP_ENV`
      </td>

      <td>
        This should always be set to `production` unless you are a developer who is editing code within snipe-IT.
      </td>
    </tr>

    <tr>
      <td>
        `APP_DEBUG`
      </td>

      <td>
        Setting this to `true` will turn on debugging in your Snipe-IT installation. This can be very useful for debugging, but should NEVER be left to `true` in a production environment.
      </td>
    </tr>

    <tr>
      <td>
        `APP_KEY`
      </td>

      <td>
        This is a randomly generated key that your system will use to store encrypted data. It's best not to change this manually, but to run `php artisan key:generate` to create a new key that is the right length. (You'll complete this step after you [Install Dependencies](doc:install-dependencies) - See [Step 5](doc:generate-your-app-key) in the installation overview.)

        Make sure you keep a backup of this value somewhere safe (password manager, etc).
      </td>
    </tr>

    <tr>
      <td>
        `APP_URL`
      </td>

      <td>
        This is the url to your application, beginning with `http://` or `https://` (if you're running Snipe-IT over SSL). Images and javascript will not load correctly if this is not set to EXACTLY the URL you access your Snipe-IT app from.
      </td>
    </tr>

    <tr>
      <td>
        `APP_TIMEZONE`
      </td>

      <td>
        Set this to be the timezone you wish your Snipe-IT installation to use. This should use a [PHP-supported timezone](http://php.net/manual/en/timezones.php), and should be enclosed in single quotes.
      </td>
    </tr>

    <tr>
      <td>
        `APP_LOCALE`
      </td>

      <td>
        Set this to reflect the two-letter or 5-letter abbreviation for the language you'd like to use for Snipe-IT. The default language is US English (`en`), however we have additional language translations available, thanks to a great community of people [helping us translate Snipe-IT](doc:translations)
      </td>
    </tr>
  </tbody>
</Table>

> ❗️ IMPORTANT:
>
> Make sure you keep a backup of your `APP_KEY` somewhere safe.

### Setting a Language

If you wish to use one of the other available languages, simply replace the default value of `locale` from `en` to one of the values listed below.

| Language              | Value   |
| --------------------- | ------- |
| Arabic                | `ar`    |
| Chinese Simplified    | `zh-CN` |
| Czech                 | `cs`    |
| Danish                | `nl`    |
| Dutch                 | `nl`    |
| English               | `en`    |
| English, UK           | `en-GB` |
| Finnish               | `fi`    |
| French                | `fr`    |
| German                | `de`    |
| Hungarian             | `hu`    |
| Indonesian            | `id`    |
| Italian               | `it`    |
| Japanese              | `ja`    |
| Korean                | `ko`    |
| Malay                 | `ms`    |
| Norwegian             | `no`    |
| Polish                | `pl`    |
| Portuguese            | `pt-PT` |
| Portuguese, Brazilian | `pt-BR` |
| Romanian              | `ro`    |
| Russian               | `ru`    |
| Spanish               | `es-ES` |
| Swedish               | `sv-SE` |
| Thai                  | `th`    |
| Turkish               | `tr`    |
| Vietnamese            | `vi`    |

If you're interested in additional languages, or would like to help us translate some of the incomplete existing languages, please see the [Translations](doc:translations) page. Check out [the Snipe-IT CrowdIn translation project here](https://crowdin.com/project/snipe-it/) to see current translation progress and all available languages.

## REQUIRED: Database Settings

The next section in the `.env` asks you about your database settings:

```shell .env
# --------------------------------------------
# REQUIRED: DATABASE SETTINGS
# --------------------------------------------
DB_CONNECTION=mysql
DB_HOST=localhost
DB_DATABASE=null
DB_USERNAME=null
DB_PASSWORD=null
DB_PREFIX=null
DB_DUMP_PATH='/usr/local/bin'
```

> ❗️ IMPORTANT:
>
> You must create the database yourself if you did a manual installation (meaning you didn't use install.sh, or docker). Snipe-IT does not create the database or database users for you.  [Click here](doc:creating-a-database-and-db-user) to learn more about creating a database and database user.

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `DB_CONNECTION`
      </td>

      <td>
        Leave this as `mysql`. Snipe-IT currently only supports MySQL/MariaDB.
      </td>
    </tr>

    <tr>
      <td>
        `DB_HOST`
      </td>

      <td>
        The host for your database. On most installations, you can leave this as `localhost`.
      </td>
    </tr>

    <tr>
      <td>
        `DB_DATABASE`
      </td>

      <td>
        The name of your Snipe-IT database.
      </td>
    </tr>

    <tr>
      <td>
        `DB_USERNAME`
      </td>

      <td>
        The MySQL username you set up to access the database.
      </td>
    </tr>

    <tr>
      <td>
        `DB_PASSWORD`
      </td>

      <td>
        Your database password for the user you specified above.
      </td>
    </tr>

    <tr>
      <td>
        `DB_PREFIX`
      </td>

      <td>
        Only required if you wish to use a prefix for your database tables. (Most installations can leave this set to `null`.)
      </td>
    </tr>

    <tr>
      <td>
        `DB_DUMP_PATH`
      </td>

      <td>
        Path to the directory that contains mysqldump on your machine. **This should point to the directory, not the binary itself.**

        This is often something like `'/usr/bin'` on linux systems. 

        Windows users should use something like: `'C:\\PROGRA~1\\MARIAD~1.0\\bin'` or `'C:\\PROGRA~1\\MARIAD~1.1\\bin'`, depending your version (note the double-slashes).

        If you're not sure what the path is to mysqldump, linux users can run `which mysqldump` and Windows users can use `cmd /c for %A in ("C:\Program Files\MariaDB 10.1\bin") do @echo %~sA` via command line to reveal the path information.
      </td>
    </tr>
  </tbody>
</Table>

## REQUIRED: Outgoing Mail Settings

Outgoing mail settings are required in order for your Snipe-IT installation to send email. If you do not configure your mail settings, users will not be able to request a password reset if they get locked out, your email alerts for expiring licenses and assets (etc) will not work, and you cannot use asset acceptance/EULA requirements on your system.

```shell .env
# --------------------------------------------
# REQUIRED: OUTGOING MAIL SERVER SETTINGS
# --------------------------------------------
MAIL_DRIVER=smtp
MAIL_HOST=email-smtp.us-west-2.amazonaws.com
MAIL_PORT=587
MAIL_USERNAME=YOURUSERNAME
MAIL_PASSWORD=YOURPASSWORD
MAIL_ENCRYPTION=null
MAIL_FROM_ADDR=you@example.com
MAIL_FROM_NAME=Snipe-IT
```

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `MAIL_DRIVER`
      </td>

      <td>
        Specify the driver you would like to use. On most installations, you can leave this as `smtp`. Other options include `mail` to use the system's PHP mail function, or `sendmail` if you wish to use your server's sendmail.
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_HOST`
      </td>

      <td>
        Specify the hostname for your outgoing mail server. Keep in mind that this server must be accessible from the server you're running Snipe-IT on.
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_PORT`
      </td>

      <td>
        Set the port number that your mail server expects to send from. Some common port numbers are:

        * `25` for unencrypted connections
        * `587` for encrypted connections
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_USERNAME`
      </td>

      <td>
        Set the username of the authenticated user you'll be sending email as.
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_PASSWORD`
      </td>

      <td>
        Set the password for the authenticated user you'll be sending as.
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_ENCRYPTION`
      </td>

      <td>
        Here you may specify the encryption protocol that should be used when the application sends e-mail messages. A sensible default using the transport layer security protocol should provide great security, however if your server doesn't support TLS or any other encryption (shame!), you can use `null`.
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_FROM_ADDR`
      </td>

      <td>
        Specify an email address that is used globally for all e-mails that are sent by your application.
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_FROM_NAME`
      </td>

      <td>
        Specify the name that should show up in the recipient's inbox when they receive email from your Snipe-IT instance.
      </td>
    </tr>
  </tbody>
</Table>

### GoDaddy Email

If you're using GoDaddy for hosting, you will need to set your mail server to use `relay-hosting.secureserver.net` on port `25`, with `username` and `password` left as null values. See the [GoDaddy relay server documentation](https://www.godaddy.com/help/what-is-the-name-of-my-hosting-accounts-relay-server-953) for more specifics.

### Using Gmail

If you're using Gmail to send your emails, you'll want to use the settings below (in addition to filling out the from address and name in the config file):

| Setting      | Value                 |
| ------------ | --------------------- |
| `driver`     | `smtp`                |
| `host`       | `smtp.gmail.com`      |
| `port`       | `587`                 |
| `encryption` | `tls`                 |
| `username`   | `your_gmail_username` |
| `password`   | `your_gmail_password` |

Additionally, you may need to tweak a few settings in your Gmail account to handle Google's security that can kick in if Google doesn't recognize the system you're trying to access it through.

* Sign into the Gmail account in a browser
* Go [here](https://www.google.com/settings/security/lesssecureapps) and enable access for "less secure" apps:
* Then go [here](https://accounts.google.com/b/0/DisplayUnlockCaptcha) and click Continue.
* If you're still getting errors, try [this solution on StackOverflow](http://stackoverflow.com/a/26041277/200021).

(More info on sending email through Laravel and Gmail is [available here](http://code.tutsplus.com/tutorials/sending-emails-with-laravel-4-gmail--net-36105), and more info on why Google makes you jump through these hoops is [available here](https://googleonlinesecurity.blogspot.co.uk/2014/04/new-security-measures-will-affect-older.html).)

### If you're still having problems

If you don’t have easy access to a mail server (or you can't get your settings to work for some reason), we suggest signing up for [Mandrill](http://mandrillapp.com).

## REQUIRED: Image Library Settings

GD Library or Imagemagick are required to generate barcodes for Snipe-IT, and to resize uploaded images associated with assets, asset models, etc. Specify which one you have available on your server.

```shell .env
# --------------------------------------------
# REQUIRED: IMAGE LIBRARY
# This should be gd or imagick
# --------------------------------------------
IMAGE_LIB=gd
```

## OPTIONAL: Session Settings

These settings can usually be left as their defaults, however we'll walk through what each of the options do.

```shell .env
# --------------------------------------------
# OPTIONAL: SESSION SETTINGS
# --------------------------------------------
SESSION_LIFETIME=12000
EXPIRE_ON_CLOSE=false
ENCRYPT=false
COOKIE_NAME=snipeit_session
COOKIE_DOMAIN=null
SECURE_COOKIES=false
```

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `SESSION_LIFETIME`
      </td>

      <td>
        Specify the time in seconds that the session should remain valid.
      </td>
    </tr>

    <tr>
      <td>
        `EXPIRE_ON_CLOSE`
      </td>

      <td>
        Specify whether or not the logged in session should be expired when the user closes their browser window.
      </td>
    </tr>

    <tr>
      <td>
        `ENCRYPT`
      </td>

      <td>
        Specify whether you wish to use encrypted cookies for your Snipe-IT sessions.
      </td>
    </tr>

    <tr>
      <td>
        `COOKIE_NAME`
      </td>

      <td>
        Unless you're running multiple instances of Snipe-IT, you should be able to leave this as the default. If you are running multiple Snipe-IT installs, you should probably set this to a unique name for each one so that your browser doesn't get sessions confused.
      </td>
    </tr>

    <tr>
      <td>
        `COOKIE_DOMAIN`
      </td>

      <td>
        Specify what domain name Snipe-IT should honor cookies from. This provides enhanced security, and should be set to whatever the domain name is of your Snipe-IT installation if you choose to use it. If you are having problems logging into your Snipe-IT instance, check and make sure this setting is correct.
      </td>
    </tr>

    <tr>
      <td>
        `SECURE_COOKIES`
      </td>

      <td>
        By setting this option to `true`, session cookies will only be sent back to the server if the browser has a HTTPS connection. This will keep the cookie from being sent to you if it can not be done securely. If you are not running your Snipe-IT over SSL, you should leave this as `false`.
      </td>
    </tr>
  </tbody>
</Table>

> ❗️ IMPORTANT:
>
> If you are NOT running Snipe-IT over SSL and you enable `SECURE_COOKIES`, your users will not be able to login to the site. Only use this option if you are running Snipe-IT over SSL.

## REQUIRED: Set Directory Permissions

You’ll need to make sure that the `storage` directory and its subdirectories, as well as the `uploads` directory within `public` are writable by your web server, since caches, log files, and uploaded files get written there. You should use the minimum permissions available for writing, based on how you’ve got your web server configured. You also need to change permissions for your `uploads` directory for user avatars and model images.

First, you'll need to figure out which user your webserver is running under. On Linux/OS X systems, it's usually something like "nobody", "apache", "httpd", "www", or "\_www" Determine that by using `ps auxwww` - then you can see who the server is running as.

Once you've determined your webserver's user, you will want to make sure your webserver has ownership of the appropriate directories:

```shell
chown -R that_username storage public/uploads
```

Next, you'll want to ensure that this user has write permissions to those directories.

On Linux/OS X, you would do something like this:

```shell
chmod -R 755 storage
chmod -R 755 public/uploads
```

For help fixing permissions on IIS, see the [Windows/IIS Installation Guide](doc:windowsiis).

If you still run into a permissions error, you may need to increase the permissions to 775, or twiddle your user/group permissions on your server so that the web server itself (Apache, IIS, etc) can write to files owned by the Snipe-IT user.

> ❗️ IMPORTANT:
>
> Make sure the Snipe-IT project directory is not owned by root. Your webserver should be running as your webserver’s user (often apache, nobody, or www-data). But never, ever root. Ever.

## OPTIONAL: Set Your .htaccess to Redirect to SSL

If you are running Snipe-IT over HTTPS and wish to automatically redirect the user to the HTTPS version if they accidentally go to the HTTP version, uncomment the following lines from the `public/.htaccess` file:

```c public/.htaccess
RewriteCond %{HTTPS} off
RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
```

> ❗️ IMPORTANT:
>
> If you are NOT running Snipe-IT over SSL and you enable this feature, your users will not be able to access the site. Only use this option if you are running Snipe-IT over SSL.
