---
title: Configuration
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
  pages:
    - type: basic
      slug: install-dependencies
      title: Install Dependencies
    - type: basic
      slug: installation-issues
      title: Installation/Upgrading Issues
    - type: basic
      slug: getting-help
      title: Getting Help
---
This section is where you edit the Snipe-IT configuration file to reflect your own settings, such as your database credentials, mail server, preferred language, timezone, and so on. Some of the settings are optional, some are required. 

**Don't be intimidated by the length of this page**. The configuration options are pretty straightforward, we just like to explain what each of them do. :grinning: 

## Your Environmental Config File

> 🚧 IMPORTANT!
>
> Snipe-IT caches these variables for you to speed things up. If you make subsequent changes to this file, make sure you run `php artisan config:clear` to clear the compiled version to see your changes.

All system configuration variables are stored in a single `.env` file in your project's root. To get started, copy over the `.env.example` file to a new `.env` file:

```shell Shell (Linux)
cp .env.example .env
```

([Click here](http://stackoverflow.com/questions/5004633/how-to-manually-create-a-file-with-a-dot-prefix-in-windows-for-example-htacce) for information on renaming files that begin with a dot in Windows.)

When you first get started, your `.env` file looks like this:

```shell .env
# --------------------------------------------
# REQUIRED: BASIC APP SETTINGS
# --------------------------------------------
APP_ENV=production
APP_DEBUG=false
APP_KEY=ChangeMe
APP_URL=null
APP_TIMEZONE='UTC'
APP_LOCALE=en
MAX_RESULTS=500

# --------------------------------------------
# REQUIRED: UPLOADED FILE STORAGE SETTINGS
# --------------------------------------------
PRIVATE_FILESYSTEM_DISK=local
PUBLIC_FILESYSTEM_DISK=local_public

#PRIVATE_FILESYSTEM_DISK=s3_private
#PUBLIC_FILESYSTEM_DISK=s3_public


# --------------------------------------------
# REQUIRED: DATABASE SETTINGS
# --------------------------------------------
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=null
DB_USERNAME=null
DB_PASSWORD=null
DB_PREFIX=null
DB_DUMP_PATH='/usr/bin'
DB_CHARSET=utf8mb4
DB_COLLATION=utf8mb4_unicode_ci

# --------------------------------------------
# OPTIONAL: SSL DATABASE SETTINGS
# --------------------------------------------
DB_SSL=false
DB_SSL_IS_PAAS=false
DB_SSL_KEY_PATH=null
DB_SSL_CERT_PATH=null
DB_SSL_CA_PATH=null
DB_SSL_CIPHER=null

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
MAIL_FROM_NAME='Snipe-IT'
MAIL_REPLYTO_ADDR=you@example.com
MAIL_REPLYTO_NAME='Snipe-IT'
MAIL_AUTO_EMBED_METHOD='attachment'

# --------------------------------------------
# REQUIRED: IMAGE LIBRARY
# This should be gd or imagick
# --------------------------------------------
IMAGE_LIB=gd


# --------------------------------------------
# OPTIONAL: BACKUP SETTINGS
# --------------------------------------------
MAIL_BACKUP_NOTIFICATION_DRIVER=null
MAIL_BACKUP_NOTIFICATION_ADDRESS=null
BACKUP_ENV=true
ALLOW_BACKUP_DELETE=false
ALLOW_DATA_PURGE=false

# --------------------------------------------
# OPTIONAL: SESSION SETTINGS
# --------------------------------------------
SESSION_DRIVER=file
SESSION_LIFETIME=12000
EXPIRE_ON_CLOSE=false
ENCRYPT=false
COOKIE_NAME=snipeit_session
COOKIE_DOMAIN=null
SECURE_COOKIES=false
API_TOKEN_EXPIRATION_YEARS=15

# --------------------------------------------
# OPTIONAL: SECURITY HEADER SETTINGS
# --------------------------------------------
APP_TRUSTED_PROXIES=192.168.1.1,10.0.0.1
ALLOW_IFRAMING=false
REFERRER_POLICY=same-origin
ENABLE_CSP=false
CORS_ALLOWED_ORIGINS=null
ENABLE_HSTS=false

# --------------------------------------------
# OPTIONAL: CACHE SETTINGS
# --------------------------------------------
CACHE_DRIVER=file
QUEUE_DRIVER=sync
CACHE_PREFIX=snipeit

# --------------------------------------------
# OPTIONAL: REDIS SETTINGS
# --------------------------------------------
REDIS_HOST=null
REDIS_PASSWORD=null
REDIS_PORT=null

# --------------------------------------------
# OPTIONAL: MEMCACHED SETTINGS
# --------------------------------------------
MEMCACHED_HOST=null
MEMCACHED_PORT=null

# --------------------------------------------
# OPTIONAL: PUBLIC S3 Settings
# --------------------------------------------
PUBLIC_AWS_SECRET_ACCESS_KEY=null
PUBLIC_AWS_ACCESS_KEY_ID=null
PUBLIC_AWS_DEFAULT_REGION=null
PUBLIC_AWS_BUCKET=null
PUBLIC_AWS_URL=null
PUBLIC_AWS_BUCKET_ROOT=null

# --------------------------------------------
# OPTIONAL: PRIVATE S3 Settings
# --------------------------------------------
PRIVATE_AWS_ACCESS_KEY_ID=null
PRIVATE_AWS_SECRET_ACCESS_KEY=null
PRIVATE_AWS_DEFAULT_REGION=null
PRIVATE_AWS_BUCKET=null
PRIVATE_AWS_URL=null
PRIVATE_AWS_BUCKET_ROOT=null

# --------------------------------------------
# OPTIONAL: AWS Settings
# --------------------------------------------
AWS_ACCESS_KEY_ID=null
AWS_SECRET_ACCESS_KEY=null
AWS_DEFAULT_REGION=null

# --------------------------------------------
# OPTIONAL: LOGIN THROTTLING
# --------------------------------------------
LOGIN_MAX_ATTEMPTS=5
LOGIN_LOCKOUT_DURATION=60

# --------------------------------------------
# OPTIONAL: FORGOTTEN PASSWORD SETTINGS
# --------------------------------------------
RESET_PASSWORD_LINK_EXPIRES=15
PASSWORD_CONFIRM_TIMEOUT=10800
PASSWORD_RESET_MAX_ATTEMPTS_PER_MIN=50

# --------------------------------------------
# OPTIONAL: MISC
# --------------------------------------------
APP_LOG=single
APP_LOG_MAX_FILES=10
APP_LOG_LEVEL=warning
APP_LOCKED=false
APP_CIPHER=AES-256-CBC
APP_FORCE_TLS=false
APP_ALLOW_INSECURE_HOSTS=false
GOOGLE_MAPS_API=
LDAP_MEM_LIM=500M
LDAP_TIME_LIM=600
IMPORT_TIME_LIMIT=600
IMPORT_MEMORY_LIMIT=500M
REPORT_TIME_LIMIT=12000
REQUIRE_SAML=false
API_THROTTLE_PER_MINUTE=120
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
APP_TIMEZONE='America/Los_Angeles'
APP_LOCALE=en
MAX_RESULTS=500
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

        **Make sure you keep a backup of this value somewhere safe (password manager, etc).** 
      </td>
    </tr>

    <tr>
      <td>
        `APP_URL`
      </td>

      <td>
        This is the url to your application, beginning with `http://` or `https://` (if you're running Snipe-IT over SSL). **This should not have a trailing slash, should not be left as`null`, and you should not have `public` in the URL.**

        Images and javascript will not load correctly if this is not set to EXACTLY the URL you access your Snipe-IT app from.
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

    <tr>
      <td>
        `MAX_RESULTS`
      </td>

      <td>
        Maximum number of results returned in paginated results. Default is 500.
      </td>
    </tr>
  </tbody>
</Table>

> ❗️ IMPORTANT:
>
> Make sure you keep a backup of your `APP_KEY` somewhere safe.

### Setting a Language

If you wish to use one of the other available languages, simply replace the default value of `locale` from `en` to one of the values listed below.

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Language
      </th>

      <th>
        Value
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        English (US)
      </td>

      <td>
        `en`
      </td>
    </tr>

    <tr>
      <td>
        English (UK)
      </td>

      <td>
        `en-GB`
      </td>
    </tr>

    <tr>
      <td>
        Afrikaans
      </td>

      <td>
        `af`
      </td>
    </tr>

    <tr>
      <td>
        Arabic
      </td>

      <td>
        `ar`
      </td>
    </tr>

    <tr>
      <td>
        Bulgarian
      </td>

      <td>
        `bg`
      </td>
    </tr>

    <tr>
      <td>
        Chinese Simplified
      </td>

      <td>
        `zh-CN`
      </td>
    </tr>

    <tr>
      <td>
        Chinese Traditional
      </td>

      <td>
        `zh-TW`
      </td>
    </tr>

    <tr>
      <td>
        Croatian
      </td>

      <td>
        `hr`
      </td>
    </tr>

    <tr>
      <td>
        Czech
      </td>

      <td>
        `cs`
      </td>
    </tr>

    <tr>
      <td>
        Danish
      </td>

      <td>
        `da`
      </td>
    </tr>

    <tr>
      <td>
        Dutch
      </td>

      <td>
        `nl`
      </td>
    </tr>

    <tr>
      <td>
        Estonian
      </td>

      <td>
        `et`
      </td>
    </tr>

    <tr>
      <td>
        Finnish
      </td>

      <td>
        `fi`
      </td>
    </tr>

    <tr>
      <td>
        French
      </td>

      <td>
        `fr`
      </td>
    </tr>

    <tr>
      <td>
        German
      </td>

      <td>
        `de`
      </td>
    </tr>

    <tr>
      <td>
        Greek
      </td>

      <td>
        `el`
      </td>
    </tr>

    <tr>
      <td>
        Hebrew
      </td>

      <td>
        `he`
      </td>
    </tr>

    <tr>
      <td>
        Hungarian
      </td>

      <td>
        `hu`
      </td>
    </tr>

    <tr>
      <td>
        Indonesian
      </td>

      <td>
        `id`
      </td>
    </tr>

    <tr>
      <td>
        English, Indonesia
      </td>

      <td>
        `en-ID`
      </td>
    </tr>

    <tr>
      <td>
        Irish
      </td>

      <td>
        `ga-IE`
      </td>
    </tr>

    <tr>
      <td>
        Italian
      </td>

      <td>
        `it`
      </td>
    </tr>

    <tr>
      <td>
        Japanese
      </td>

      <td>
        `ja`
      </td>
    </tr>

    <tr>
      <td>
        Korean
      </td>

      <td>
        `ko`
      </td>
    </tr>

    <tr>
      <td>
        Latvian
      </td>

      <td>
        `lv`
      </td>
    </tr>

    <tr>
      <td>
        Lithuanian
      </td>

      <td>
        `lt`
      </td>
    </tr>

    <tr>
      <td>
        Malay
      </td>

      <td>
        `ms`
      </td>
    </tr>

    <tr>
      <td>
        Maori
      </td>

      <td>
        `mi`
      </td>
    </tr>

    <tr>
      <td>
        Mongolian
      </td>

      <td>
        `mn`
      </td>
    </tr>

    <tr>
      <td>
        Norwegian
      </td>

      <td>
        `no`
      </td>
    </tr>

    <tr>
      <td>
        Persian
      </td>

      <td>
        `fa`
      </td>
    </tr>

    <tr>
      <td>
        Polish
      </td>

      <td>
        `pl`
      </td>
    </tr>

    <tr>
      <td>
        Portuguese
      </td>

      <td>
        `pt-PT`
      </td>
    </tr>

    <tr>
      <td>
        Portuguese, Brazilian
      </td>

      <td>
        `pt-BR`
      </td>
    </tr>

    <tr>
      <td>
        Romanian
      </td>

      <td>
        `ro`
      </td>
    </tr>

    <tr>
      <td>
        Russian
      </td>

      <td>
        `ru`
      </td>
    </tr>

    <tr>
      <td>
        Spanish
      </td>

      <td>
        `es-ES`
      </td>
    </tr>

    <tr>
      <td>
        Spanish, Colombia
      </td>

      <td>
        `es-CO`
      </td>
    </tr>

    <tr>
      <td>
        Swedish
      </td>

      <td>
        `sv-SE`
      </td>
    </tr>

    <tr>
      <td>
        Tamil
      </td>

      <td>
        `ta`
      </td>
    </tr>

    <tr>
      <td>
        Turkish
      </td>

      <td>
        `tr`
      </td>
    </tr>

    <tr>
      <td>
        Vietnamese
      </td>

      <td>
        `vi`
      </td>
    </tr>

    <tr>
      <td>
        Zulu
      </td>

      <td>
        `zu`
      </td>
    </tr>
  </tbody>
</Table>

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
> You must create the database yourself if you did a manual installation (meaning you didn't use install.sh, or docker). Snipe-IT does not create the database or database users for you.  [Click here](doc:creating-a-database-and-user) to learn more about creating a database and database user.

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

    <tr>
      <td>
        `DB_SOCKET`
      </td>

      <td>
        Path to the unix socket if you are connecting via socket instead. This field is optional and should only be used if you are connecting via socket.
      </td>
    </tr>

    <tr>
      <td>
        `DB_PORT`
      </td>

      <td>
        (Optional) If you wish to use a non-standard database port, specify it here.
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
MAIL_REPLYTO_ADDR=you@example.com
MAIL_REPLYTO_NAME=Snipe-IT
MAIL_AUTO_EMBED=true
MAIL_AUTO_EMBED_METHOD=base64
```

When you've completed the configuration setup and get to the [Pre-Flight & Setup](doc:pre-flight-setup) page, you will be able to test yout mail settings. 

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
        Specify the driver you would like to use. On most installations, you can leave this as `smtp`. Other options include `mail` to use the system's PHP mail function, or `sendmail` if you wish to use your server's sendmail. If you do not wish to send any email from the system, you can set this to `log`.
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

    <tr>
      <td>
        `MAIL_REPLYTO_ADDR`
      </td>

      <td>
        Specify the address that should be the reply:to on emails from your Snipe-IT instance. This can be the same as your `MAIL_FROM_ADDR`, but it is required.
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_REPLYTO_NAME`
      </td>

      <td>
        Specify the name that should be the reply:to on emails from your Snipe-IT instance. This can be the same as your `MAIL_FROM_NAME `, but it is required.
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_AUTO_EMBED`
      </td>

      <td>
        Whether or not to embed images in emails (via CID or base64) versus linking to them. This can be helpful when your Snipe-IT installation is behind a private network, as employees not currently logged into that network would show broken images.
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_AUTO_EMBED_METHOD`
      </td>

      <td>
        Method that should be used for attaching inline images. Options are `attachment` (for CID) or `base64`.
      </td>
    </tr>
  </tbody>
</Table>

### GoDaddy Email

If you're using GoDaddy for hosting, you will need to set your mail server to use `relay-hosting.secureserver.net` on port `25`, with `username` and `password` left as null values. See the [GoDaddy relay server documentation](https://www.godaddy.com/help/what-is-the-name-of-my-hosting-accounts-relay-server-953) for more specifics.

### Using Gmail

If you're using Gmail to send your emails, you'll want to use the settings below (in addition to filling out the from address and name in the config file):

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>

      </th>

      <th>

      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `driver`
      </td>

      <td>
        `smtp`
      </td>
    </tr>

    <tr>
      <td>
        `host`
      </td>

      <td>
        `smtp.gmail.com`
      </td>
    </tr>

    <tr>
      <td>
        `port`
      </td>

      <td>
        `587`
      </td>
    </tr>

    <tr>
      <td>
        `encryption`
      </td>

      <td>
        `tls`
      </td>
    </tr>

    <tr>
      <td>
        `username`
      </td>

      <td>
        `your_gmail_username`
      </td>
    </tr>

    <tr>
      <td>
        `password`
      </td>

      <td>
        `your_gmail_password`
      </td>
    </tr>
  </tbody>
</Table>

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

## OPTIONAL: Backup Settings

```text
# --------------------------------------------
# OPTIONAL: BACKUP SETTINGS
# --------------------------------------------
MAIL_BACKUP_NOTIFICATION_DRIVER=null
MAIL_BACKUP_NOTIFICATION_ADDRESS=null
BACKUP_ENV=true
ALLOW_BACKUP_DELETE=false
ALLOW_DATA_PURGE=false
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
        `MAIL_BACKUP_NOTIFICATION_DRIVER`
      </td>

      <td>
        This should be the same as your `MAIL_DRIVER` above.
      </td>
    </tr>

    <tr>
      <td>
        `MAIL_BACKUP_NOTIFICATION_ADDRESS`
      </td>

      <td>
        Optional email address to send backup notifications to.
      </td>
    </tr>

    <tr>
      <td>
        `BACKUP_ENV`
      </td>

      <td>
        Whether to backup your `.env` file
      </td>
    </tr>

    <tr>
      <td>
        `ALLOW_BACKUP_DELETE`
      </td>

      <td>
        Enables the option to delete backups in the UI. These backups will normally rotate out, so there isn't usually a need to enable this. Defaults to `false`.
      </td>
    </tr>

    <tr>
      <td>
        `ALLOW_DATA_PURGE`
      </td>

      <td>
        Enabled the option to purge deleted data in the UI. Defaults to `false`.
      </td>
    </tr>
  </tbody>
</Table>

## OPTIONAL: Session Settings

These settings can usually be left as their defaults, however we'll walk through what each of the options do.

```shell .env
# --------------------------------------------
# OPTIONAL: SESSION SETTINGS
# --------------------------------------------
SESSION_DRIVER=file
SESSION_LIFETIME=12000
EXPIRE_ON_CLOSE=false
ENCRYPT=false
COOKIE_NAME=snipeit_session
COOKIE_DOMAIN=null
SECURE_COOKIES=false
API_TOKEN_EXPIRATION_YEARS=15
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
        `SESSION_DRIVER`
      </td>

      <td>
        The driver you wish to use for session handling. Supported: `cookie`, `database`, `apc`,\
        `memcached`, `redis`. Default is `file`.
      </td>
    </tr>

    <tr>
      <td>
        `SESSION_LIFETIME`
      </td>

      <td>
        Specify the time in **minutes** that the session should remain valid.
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

    <tr>
      <td>
        `API_TOKEN_EXPIRATION_YEARS`
      </td>

      <td>
        This sets how long the API tokens should be valid for. The default is 40 years if no value is given, however if you're running 32-bit PHP, you should manually set this to something lower like 15 years, otherwise you may get a 401 Unauthorized error on API requests.
      </td>
    </tr>
  </tbody>
</Table>

> ❗️ IMPORTANT:
>
> If you are NOT running Snipe-IT over SSL and you enable `SECURE_COOKIES`, your users will not be able to login to the site. Only use this option if you are running Snipe-IT over SSL.

## Optional: Cache Settings

```text
# --------------------------------------------
# OPTIONAL: CACHE SETTINGS
# --------------------------------------------
CACHE_DRIVER=file
QUEUE_DRIVER=sync
CACHE_PREFIX=snipeit
```

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Default Value
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `CACHE_DRIVER`
      </td>

      <td>
        `file`
      </td>

      <td>
        The driver you wish to use for caching. This is usually `file`. Supported drivers: `apc`, `database`, `memcached`, `redis`, `dynamodb`, `null`.
      </td>
    </tr>

    <tr>
      <td>
        `QUEUE_DRIVER`
      </td>

      <td>
        `sync`
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        `CACHE_PREFIX`
      </td>

      <td>

      </td>

      <td>
        When utilizing a RAM based store such as APC or Memcached, there might be other applications utilizing the same cache. So, we'll specify a value to get prefixed to all our keys so we can avoid collisions.
      </td>
    </tr>
  </tbody>
</Table>

## Optional: Login Throttling

Snipe-IT utilizes brute force prevention to prevent attackers from attempting to brute-force logins to your installation. There is no way to disable brute force detection, but you can configure the maximum allowed attempts and the duration a user is locked out when they exceed that number.

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Default Value
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `LOGIN_MAX_ATTEMPTS`
      </td>

      <td>
        5
      </td>

      <td>
        The maximum number of failed attempts allowed before the user is throttled.
      </td>
    </tr>

    <tr>
      <td>
        `LOGIN_LOCKOUT_DURATION`
      </td>

      <td>
        60
      </td>

      <td>
        The duration (in seconds) that the user should be blocked from attempting to authenticate again.
      </td>
    </tr>
  </tbody>
</Table>

## Optional: Amazon S3 Settings

These should be used if you wish to store your file uploads on Amazon S3. **All of the fields below are required if you want to use this option.** 

```text .env
# --------------------------------------------
# OPTIONAL: PUBLIC S3 Settings
# --------------------------------------------
PUBLIC_AWS_SECRET_ACCESS_KEY=null
PUBLIC_AWS_ACCESS_KEY_ID=null
PUBLIC_AWS_DEFAULT_REGION=null
PUBLIC_AWS_BUCKET=null
PUBLIC_AWS_URL=null
PUBLIC_AWS_BUCKET_ROOT=null

# --------------------------------------------
# OPTIONAL: PRIVATE S3 Settings
# --------------------------------------------
PRIVATE_AWS_ACCESS_KEY_ID=null
PRIVATE_AWS_SECRET_ACCESS_KEY=null
PRIVATE_AWS_DEFAULT_REGION=null
PRIVATE_AWS_BUCKET=null
PRIVATE_AWS_URL=null
PRIVATE_AWS_BUCKET_ROOT=null
```

## Optional: AWS SES Settings

If you want to use Amazon's Simple Email Service instead of regular SMTP, you can fill out the settings below in your `.env` instead of the settings in the mail section.

```text .env
# --------------------------------------------
# OPTIONAL: AWS SES Settings
# --------------------------------------------
AWS_ACCESS_KEY_ID=null
AWS_SECRET_ACCESS_KEY=null
AWS_DEFAULT_REGION=null
```

## Optional: Misc

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Default Value
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `LOG`
      </td>

      <td>
        `single`
      </td>

      <td>
        Whether to use a single log file, or multiple date-based log files for your app error logs. Set to `daily` for logs broken down into daily files.
      </td>
    </tr>

    <tr>
      <td>
        `APP_LOG_MAX_FILES`
      </td>

      <td>
        `10`
      </td>

      <td>
        Max number of daily app log files to retain.
      </td>
    </tr>

    <tr>
      <td>
        `LOG_LEVEL`
      </td>

      <td>
        `warning`
      </td>

      <td>
        Level of logging that should be sent to the `storage/logs/laravel.log` file.
      </td>
    </tr>

    <tr>
      <td>
        `FILESYSTEM_DISK`
      </td>

      <td>
        `local`
      </td>

      <td>
        Snipe-IT only supports local disks at this time, so this setting should be left isn is.
      </td>
    </tr>

    <tr>
      <td>
        `APP_TRUSTED_PROXIES`
      </td>

      <td>
        `192.168.1.1,10.0.0.1`
      </td>

      <td>
        Enter your host IP address if you use a reverse proxy.
      </td>
    </tr>

    <tr>
      <td>
        `ALLOW_IFRAMING`
      </td>

      <td>
        `false`
      </td>

      <td>
        Set this to true if you need to run Snipe-IT within an iframe. This is an uncommon scenario, so you can leave this out or set it to false in most cases.
      </td>
    </tr>

    <tr>
      <td>
        `APP_ALLOW_INSECURE_HOSTS`
      </td>

      <td>
        `false`
      </td>

      <td>
        Set this to this to true ONLY if you if you can’t make your `APP_URL` match the actual URL of your application, and your hosting environment is secure and not accessible to the outside world. (This can be useful in some situations where proxies are used.)
      </td>
    </tr>

    <tr>
      <td>
        `APP_CIPHER`
      </td>

      <td>
        `AES-256-CBC`
      </td>

      <td>
        You should not change this unless you know what you're doing.
      </td>
    </tr>

    <tr>
      <td>
        `GOOGLE_MAPS_API`
      </td>

      <td>

      </td>

      <td>
        Include your Google Maps API key here if you'd like Snipe-IT to load maps from Google on your locations and suppliers pages. For more information on setting this up, see our [common issues](doc:common-issues#section-google-maps-not-loading).
      </td>
    </tr>

    <tr>
      <td>
        `BACKUP_ENV`
      </td>

      <td>
        `true`
      </td>

      <td>
        Set this to true if you wish to backup your .env file in your Admin > Backups process. Set it to false to disable backing up `.env` files.
      </td>
    </tr>

    <tr>
      <td>
        `LDAP_MEM_LIM`
      </td>

      <td>
        `500M`
      </td>

      <td>
        Memory limit for LDAP execution
      </td>
    </tr>

    <tr>
      <td>
        `LDAP_TIME_LIM`
      </td>

      <td>
        `600`
      </td>

      <td>
        Time limit for LDAP execution
      </td>
    </tr>

    <tr>
      <td>
        `ENABLE_HSTS`
      </td>

      <td>
        `false`
      </td>

      <td>
        [HTTP Strict Transport Security (HSTS) is a web security policy mechanism](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) that helps to protect websites against man-in-the-middle attacks such as protocol downgrade attacks and cookie hijacking. It allows web servers to declare that web browsers (or other complying user agents) should automatically interact with it using only HTTPS connections, which provide Transport Layer Security (TLS/SSL), unlike the insecure HTTP used alone. 

        The HSTS Policy is communicated by the server to the user agent via an HTTPS response header field named "Strict-Transport-Security". HSTS Policy specifies a period of time during which the user agent should only access the server in a secure fashion. 

        Websites using HSTS often do not accept clear text HTTP, either by rejecting connections over HTTP or systematically redirecting users to HTTPS (though this is not required by the specification). The consequence of this is that a user-agent not capable of doing TLS will not be able to connect to the site.
      </td>
    </tr>
  </tbody>
</Table>

## REQUIRED: Set Directory Permissions

You’ll need to make sure that the `storage` directory and its subdirectories, as well as the `uploads` directory within `public` are writable by your web server, since caches, log files, and uploaded files get written there. 

The easiest way to handle permissions is to have your non-privileged user that owns your snipe-it project root set as belonging to the same group that the web server runs as.  

```shell
useradd -g apache snipeit
```

The above creates a new linux user `snipeit` and adds them to the `apache` group. This is just an example though, and if you have experience running web servers, you probably already know how to manage this.  

For more info on linux users and groups, [click here](https://www.cyberciti.biz/faq/howto-linux-add-user-to-group/).

You should use the minimum permissions available for writing, based on how you’ve got your web server configured. 

```shell
chown -R snipeit storage public/uploads bootstrap/cache
```

Next, you'll want to ensure that this user has write permissions to those directories.

On Linux/OS X, you would do something like this:

```shell
chmod -R 775 storage
chmod -R 775 public/uploads
chmod -R 775 bootstrap/cache
```

For help fixing permissions on IIS, see the [Windows/IIS Installation Guide](doc:windowsiis).

If you still run into a permissions error, you may need to increase the permissions to 775, or twiddle your user/group permissions on your server so that the web server (Apache, IIS, etc) can write to those directories.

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
