---
title: Env Configuration
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  pages:
    - slug: install-dependencies
      title: Install Dependencies
      type: basic
    - slug: installation-issues
      title: Installation/Upgrading Issues
      type: basic
    - slug: getting-help
      title: Getting Help
      type: basic
    - slug: issues-sending-mail
      title: Issues Sending Mail
      type: basic
---
This section is where you edit the Snipe-IT configuration file to reflect your own settings, such as your database credentials, mail server, preferred language, timezone, and so on. Some of the settings are optional, some are required.

**Don't be intimidated by the length of this page**. The configuration options are pretty straightforward, we just like to explain what each of them do. :grinning:

## Your Environmental Config File

<Callout icon="🚧" theme="warn">
  ### IMPORTANT!

  Snipe-IT caches these variables for you to speed things up. If you make subsequent changes to this file, make sure you run `php artisan config:clear` to clear the compiled version to see your changes.
</Callout>

All system configuration variables are stored in a single `.env` file in your project's root. To get started, copy over the `.env.example` file to a new `.env` file:

```shell
# Copy the example config file if it doesn't exist
$ cp .env.example .env 
```

<Callout icon="🚧" theme="warn">
  ### NOTE:

  Make sure there are no trailing spaces after the values you add in your `.env` file, as that can sometimes cause unexpected results, and **any values that contain special characters like**`#`**,&#x20;**`$,`**&#x20;etc should be enclosed in quotes**.
</Callout>

([Click here](http://stackoverflow.com/questions/5004633/how-to-manually-create-a-file-with-a-dot-prefix-in-windows-for-example-htacce) for information on renaming files that begin with a dot in Windows.)

The [Snipe-IT 8.8.4 example configuration](https://github.com/grokability/snipe-it/blob/v8.8.4/.env.example) includes these settings:

```shell .env
# --------------------------------------------
# REQUIRED: BASIC APP SETTINGS
# --------------------------------------------
APP_ENV=production
APP_DEBUG=false
APP_KEY=ChangeMe
APP_URL=null
APP_TIMEZONE='UTC'
APP_LOCALE='en-US'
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
# Set DB_CONNECTION=mariadb if your server is MariaDB. This makes the
# backup/restore tooling invoke mariadb / mariadb-dump instead of the
# deprecated mysql / mysqldump symlinks.
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_SOCKET=null
DB_PORT=3306
DB_DATABASE=null
DB_USERNAME=null
DB_PASSWORD=null
DB_PREFIX=null
DB_DUMP_PATH='/usr/bin'
DB_DUMP_SKIP_SSL=false
DB_DUMP_SINGLE_TRANSACTION=false
DB_CHARSET=utf8mb4
DB_COLLATION=utf8mb4_unicode_ci
DB_SANITIZE_BY_DEFAULT=false

# --------------------------------------------
# OPTIONAL: SSL DATABASE SETTINGS
# --------------------------------------------
# Enable SSL connection to database (true/false)
DB_SSL=false

# Set to true for cloud databases like AWS RDS, Azure Database, Google Cloud SQL
# Set to false for self-hosted databases with client certificates
DB_SSL_IS_PAAS=false

# Required when DB_SSL_IS_PAAS=false (client certificate authentication)
DB_SSL_KEY_PATH=null
DB_SSL_CERT_PATH=null

# Path to CA certificate bundle (required for SSL connections)
# For AWS RDS, download from: https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
DB_SSL_CA_PATH=null

# SSL cipher (optional, leave null for default)
DB_SSL_CIPHER=null

# Verify server certificate (true/false, defaults to false if not set)
# Set to false for development or when using self-signed certificates
DB_SSL_VERIFY_SERVER=null

# --------------------------------------------
# REQUIRED: OUTGOING MAIL SERVER SETTINGS
# --------------------------------------------
MAIL_MAILER=smtp
MAIL_HOST=email-smtp.us-west-2.amazonaws.com
MAIL_PORT=587
MAIL_USERNAME=YOURUSERNAME
MAIL_PASSWORD=YOURPASSWORD
MAIL_FROM_ADDR=you@example.com
MAIL_FROM_NAME='Snipe-IT'
MAIL_REPLYTO_ADDR=you@example.com
MAIL_REPLYTO_NAME='Snipe-IT'
MAIL_AUTO_EMBED_METHOD='attachment'
MAIL_TLS_VERIFY_PEER=true

# --------------------------------------------
# OPTIONAL: MICROSOFT GRAPH MAIL SETTINGS
#
# Set MAIL_MAILER=microsoft-graph to use Microsoft Graph.
#
# Required Microsoft Graph Application Permission:
# Mail.Send
#
# Admin consent is required.
#
# MAIL_FROM_ADDR in the block above should be the primary
# SMTP address of an existing mailbox.
# --------------------------------------------
MICROSOFT_GRAPH_CLIENT_ID=null
MICROSOFT_GRAPH_CLIENT_SECRET=null
MICROSOFT_GRAPH_TENANT_ID=null
MICROSOFT_GRAPH_SAVE_TO_SENT_ITEMS=false

# MAIL_ENCRYPTION is no longer supported. Symfony Mailer uses TLS when the
# SMTP server advertises it.

# --------------------------------------------
# REQUIRED: IMAGE LIBRARY
# This should be gd or imagick
# --------------------------------------------
IMAGE_LIB=gd

# --------------------------------------------
# OPTIONAL: BACKUP SETTINGS
# Backup filesystem configuration
# - BACKUP_FILESYSTEM_DRIVER: Driver to use (local, s3, etc.)
#   Default: local (backward compatible)
#   Set to s3 to use S3 for backups (requires PRIVATE_AWS_* credentials)
# - BACKUP_FILESYSTEM_ROOT: Root path/prefix
#   For local driver: leave commented for default to storage_path("app")
#   For S3 driver: leave commented for bucket root (recommended). If
#   you set a prefix, do NOT include a leading slash. The S3 Flysystem
#   adapter strips leading slashes on list operations but not on
#   writes, so "/foo" makes writes land at "/foo/*" while listings
#   look at "foo/*" and never find them. Use "foo/" instead.
#--------------------------------------------
BACKUP_FILESYSTEM_DRIVER=local
#BACKUP_FILESYSTEM_ROOT=
MAIL_BACKUP_NOTIFICATION_DRIVER=null
MAIL_BACKUP_NOTIFICATION_ADDRESS=null
BACKUP_ENV=true
ALLOW_BACKUP_DELETE=false
ALLOW_DATA_PURGE=false
ALL_BACKUP_KEEP_DAYS=7
DAILY_BACKUP_KEEP_DAYS=16
WEEKLY_BACKUP_KEEP_WEEKS=8
MONTHLY_BACKUP_KEEP_MONTHS=4
YEARLY_BACKUP_KEEP_YEARS=2
BACKUP_PURGE_OLDEST_AT_MEGS=5000

# --------------------------------------------
# OPTIONAL: SESSION SETTINGS
# --------------------------------------------
SESSION_DRIVER=file
SESSION_LIFETIME=12000
EXPIRE_ON_CLOSE=false
ENCRYPT=false
COOKIE_NAME=snipeit_session
PASSPORT_COOKIE_NAME='snipeit_passport_token'
COOKIE_DOMAIN=null
SECURE_COOKIES=false
API_TOKEN_EXPIRATION_YEARS=15
BS_TABLE_STORAGE=localStorage
BS_TABLE_DEEPLINK=true

# --------------------------------------------
# OPTIONAL: SECURITY HEADER SETTINGS
# --------------------------------------------

ALLOW_IFRAMING=false
REFERRER_POLICY=same-origin
ENABLE_CSP=true
ADDITIONAL_CSP_URLS=null
CORS_ALLOWED_ORIGINS=null
ENABLE_HSTS=false

# -------------------------------------------
# TRUSTED PROXY SETTINGS
# -------------------------------------------
# (See config/trustedproxy.php for details)
APP_TRUSTED_PROXIES=192.168.1.1,10.0.0.1
APP_TRUSTED_HEADERS=""

# --------------------------------------------
# OPTIONAL: CACHE SETTINGS
# --------------------------------------------
CACHE_DRIVER=file
QUEUE_CONNECTION=sync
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
# OPTIONAL: S3 PROXY
# When enabled, public uploads (images, logos, avatars) are served through
# the application instead of directly from S3. This allows using a single
# fully private S3 bucket for all storage.
# --------------------------------------------
PUBLIC_S3_PROXY=false

# --------------------------------------------
# OPTIONAL: PUBLIC S3 Settings
# --------------------------------------------
PUBLIC_AWS_SECRET_ACCESS_KEY=null
PUBLIC_AWS_SESSION_TOKEN=null
PUBLIC_AWS_ACCESS_KEY_ID=null
PUBLIC_AWS_DEFAULT_REGION=null
PUBLIC_AWS_BUCKET=null
PUBLIC_AWS_URL=null
PUBLIC_AWS_ENDPOINT=null
PUBLIC_AWS_PATH_STYLE=null
PUBLIC_AWS_BUCKET_ROOT=null

# --------------------------------------------
# OPTIONAL: PRIVATE S3 Settings
# --------------------------------------------
PRIVATE_AWS_ACCESS_KEY_ID=null
PRIVATE_AWS_SECRET_ACCESS_KEY=null
PRIVATE_AWS_SESSION_TOKEN=null
PRIVATE_AWS_DEFAULT_REGION=null
PRIVATE_AWS_BUCKET=null
PRIVATE_AWS_URL=null
PRIVATE_AWS_ENDPOINT=null
PRIVATE_AWS_PATH_STYLE=null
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
LOGIN_AUTOCOMPLETE=false

# --------------------------------------------
# OPTIONAL: FORGOTTEN PASSWORD SETTINGS
# --------------------------------------------
RESET_PASSWORD_LINK_EXPIRES=15
PASSWORD_CONFIRM_TIMEOUT=10800
PASSWORD_RESET_MAX_ATTEMPTS_PER_MIN=50
TWO_FACTOR_MAX_ATTEMPTS_PER_MIN=5
INVITE_PASSWORD_LINK_EXPIRES=1500

# --------------------------------------------
# OPTIONAL: MISC
# --------------------------------------------
LOG_CHANNEL=single
LOG_DEPRECATIONS=false
LOG_MAX_DAYS=10
APP_LOCKED=false
# Comma-separated usernames allowed to impersonate other users (e.g. admin,jsmith).
# Users in this list must ALSO be superusers. Wrap usernames that contain commas
# in double quotes, e.g. ALLOW_USER_IMPERSONATION=admin,"jane, doe". Leave blank
# to disable entirely.
ALLOW_USER_IMPERSONATION=
APP_CIPHER=AES-256-CBC
APP_FORCE_TLS=false
APP_ALLOW_INSECURE_HOSTS=false
GOOGLE_MAPS_API=
LDAP_MEM_LIM=500M
LDAP_TIME_LIM=600
BACKUP_TIME_LIMIT=600
IMPORT_TIME_LIMIT=600
IMPORT_MEMORY_LIMIT=500M
REPORT_TIME_LIMIT=12000
API_THROTTLE_PER_MINUTE=120
CSV_ESCAPE_FORMULAS=true
LIVEWIRE_URL_PREFIX=null
MAX_UNPAGINATED=5000

# ACCEPTANCE_SIGNATURE_MAX_DIMENSION bounds the signature PNG width AND height
# in pixels on the server-side guard. Default 6000. Raise if legitimate
# high-DPI browsers hit the "no signature detected" error. Higher ceilings
# use proportionally more memory per acceptance.
ACCEPTANCE_SIGNATURE_MAX_DIMENSION=6000

# --------------------------------------------
# OPTIONAL: SAML SETTINGS
# --------------------------------------------
REQUIRE_SAML=false
SAML_KEY_SIZE=2048

# --------------------------------------------
# OPTIONAL: HASHING
# --------------------------------------------
HASHING_DRIVER='bcrypt'
BCRYPT_ROUNDS=10
ARGON_MEMORY=1024
ARGON_THREADS=2
ARGON_TIME=2

# --------------------------------------------
# OPTIONAL: SCIM
# --------------------------------------------
SCIM_TRACE=false
SCIM_STANDARDS_COMPLIANCE=false

# --------------------------------------------
# OPTIONAL: WEBHOOK SETTINGS
# --------------------------------------------
WEBHOOK_ALLOW_INTERNAL_TARGETS=false

# --------------------------------------------
# OPTIONAL: SYNC ADAPTER SETTINGS
# --------------------------------------------
SYNC_ADAPTER_ALLOW_INTERNAL_TARGETS=false
```

We'll spend some time breaking down these options so you're clear on what should go where.

## REQUIRED: Basic App Settings

The first part of your `.env` file covers basic application settings.

```shell .env
# --------------------------------------------
# REQUIRED: BASIC APP SETTINGS
# --------------------------------------------
APP_ENV=production
APP_DEBUG=false
APP_KEY=ChangeMe
APP_URL=http://ChangeMe
APP_TIMEZONE='America/Los_Angeles'
APP_LOCALE=en-US
MAX_RESULTS=500
```

| Setting         | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| :-------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `APP_ENV`       | This should always be set to `production` unless you are a developer who is editing code within Snipe-IT.                                                                                                                                                                                                                                                                                                                                                                |
| `APP_DEBUG`     | Setting this to `true` will turn on debugging in your Snipe-IT installation. This can be very useful for debugging, but should **NEVER** be left to true in a production environment.                                                                                                                                                                                                                                                                                    |
| `APP_KEY`       | This is a randomly generated key that your system will use to store encrypted data. It's best not to change this manually, but to run `php artisan key:generate` to create a new key that is the right length. (You'll complete this step after you [Install Dependencies](doc:install-dependencies) - See [Step 5](doc:installation#generate-your-app-key) in the installation overview.)<br />**Make sure you keep a backup of this value somewhere safe (password manager, etc).** |
| `APP_URL`       | This is the url to your application, beginning with `http://` or `https://` (if you're running Snipe-IT over SSL/TLS). **This should not have a trailing slash, should not be left as null, and you should not have**`public`**&#x20;in the URL.**<br />Images and javascript will not load correctly if this is not set to **EXACTLY** the URL you access your Snipe-IT app from.                                                                                       |
| `APP_FORCE_TLS` | Set to `true` to force `https` protocol. Sometimes helpful if behind an F5 or other proxy server.                                                                                                                                                                                                                                                                                                                                                                        |
| `APP_TIMEZONE`  | Set this to be the timezone you wish your Snipe-IT installation to use. This should use a <Anchor target="_blank" href="http://php.net/manual/en/timezones.php">PHP-supported timezone</Anchor>, and should be enclosed in single quotes.                                                                                                                                                                                                                                |
| `APP_LOCALE`    | Set this to reflect the abbreviation for the language you'd like to use for Snipe-IT. The default language is US English (en-US), however we have additional language translations available, thanks to a great community of people [helping us translate Snipe-IT](doc:translations)!                                                                                                                                                                                   |
| `MAX_RESULTS`   | Maximum number of results returned in paginated results. Default is 500. You _can_ set this higher, however you'll generally start to see performance issues the higher you set this number.                                                                                                                                                                                                                                                                             |
| `MAX_UNPAGINATED` | Caps the number of records in exports and requests that run without pagination. The example sets it to `5000`. Snipe-IT 8.8.4 uses `10000` if the variable is omitted. |

<br />

<Callout icon="❗️" theme="error">
  ### IMPORTANT:

  Make sure you keep a backup of your `APP_KEY` somewhere safe.
</Callout>

### Setting a Language

Set `APP_LOCALE` in `.env` to one of the locale codes below. The default is `en-US`. A default language selected in Localization settings takes precedence over `.env`, and users can choose their own language in their profiles. See [Localization](doc:localization) for details.

These are the language options in the Snipe-IT 8.8.4 picker.

| Language              | Locale code |
| :-------------------- | :---------- |
| English (US)          | `en-US`     |
| English (UK)          | `en-GB`     |
| Amharic               | `am-ET`     |
| Afrikaans             | `af-ZA`     |
| Arabic                | `ar-SA`     |
| Armenian              | `hy-AM`     |
| Bulgarian             | `bg-BG`     |
| Chinese Simplified    | `zh-CN`     |
| Chinese Traditional   | `zh-TW`     |
| Catalan               | `ca-ES`     |
| Croatian              | `hr-HR`     |
| Czech                 | `cs-CZ`     |
| Danish                | `da-DK`     |
| Dutch                 | `nl-NL`     |
| English, Indonesia    | `en-ID`     |
| Estonian              | `et-EE`     |
| Filipino              | `fil-PH`    |
| Finnish               | `fi-FI`     |
| French                | `fr-FR`     |
| German                | `de-DE`     |
| German (Informal)     | `de-if`     |
| Greek                 | `el-GR`     |
| Hebrew                | `he-IL`     |
| Hungarian             | `hu-HU`     |
| Icelandic             | `is-IS`     |
| Indonesian            | `id-ID`     |
| Irish                 | `ga-IE`     |
| Italian               | `it-IT`     |
| Japanese              | `ja-JP`     |
| Khmer                 | `km-KH`     |
| Korean                | `ko-KR`     |
| Lithuanian            | `lt-LT`     |
| Latvian               | `lv-LV`     |
| Macedonian            | `mk-MK`     |
| Malay                 | `ms-MY`     |
| Maori                 | `mi-NZ`     |
| Mongolian             | `mn-MN`     |
| Norwegian Bokmål      | `nb-NO`     |
| Oromo (Ethiopian)     | `om-ET`     |
| Persian               | `fa-IR`     |
| Polish                | `pl-PL`     |
| Portuguese            | `pt-PT`     |
| Portuguese, Brazilian | `pt-BR`     |
| Romanian              | `ro-RO`     |
| Russian               | `ru-RU`     |
| Serbian (Latin)       | `sr-CS`     |
| Slovak                | `sk-SK`     |
| Slovenian             | `sl-SI`     |
| Somali                | `so-SO`     |
| Spanish               | `es-ES`     |
| Spanish, Colombia     | `es-CO`     |
| Spanish, Mexico       | `es-MX`     |
| Spanish, Venezuela    | `es-VE`     |
| Swedish               | `sv-SE`     |
| Tagalog               | `tl-PH`     |
| Tamil                 | `ta-IN`     |
| Thai                  | `th-TH`     |
| Turkish               | `tr-TR`     |
| Ukrainian             | `uk-UA`     |
| Vietnamese            | `vi-VN`     |
| Welsh                 | `cy-GB`     |
| Zulu                  | `zu-ZA`     |

For translation progress or to help add a language, see [Translations](doc:translations) and the [Snipe-IT Crowdin project](https://crowdin.com/project/snipe-it/).

## REQUIRED: Database Settings

The next section in the `.env` asks you about your database settings:

```shell .env
# --------------------------------------------
# REQUIRED: DATABASE SETTINGS
# --------------------------------------------
DB_CONNECTION=mysql
DB_HOST=localhost
DB_SOCKET=null
DB_PORT=3306
DB_DATABASE=null
DB_USERNAME=null
DB_PASSWORD=null
DB_PREFIX=null
DB_DUMP_PATH='/usr/local/bin'
DB_DUMP_SKIP_SSL=false
DB_DUMP_SINGLE_TRANSACTION=false
DB_CHARSET=utf8mb4
DB_COLLATION=utf8mb4_unicode_ci
```

<Callout icon="❗️" theme="error">
  ### IMPORTANT:

  You must create the database yourself if you did a manual installation (meaning you didn't use install.sh, or docker). Snipe-IT does not create the database or database users for you.  [Click here](doc:installation#create-the-database-and-user) to learn more about creating a database and database user.
</Callout>

<br />

| Setting                | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| :--------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DB_CONNECTION` | Use `mysql` for MySQL or `mariadb` for MariaDB. This also selects the matching database tools for backups and restores. |
| `DB_HOST`              | The host for your database. On most installations, you can leave this as `localhost`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `DB_SOCKET`            | Path to the unix socket if you are connecting via socket instead. This field is optional and should **only** be used if you are connecting via socket, otherwise leave it `null`.                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `DB_PORT`              | If you wish to use a non-standard database port, specify it here. If you're using a local socket, this must be an integer.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `DB_DATABASE`          | The name of your Snipe-IT database.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `DB_USERNAME`          | The MySQL/MariaDB username you set up to access your Snipe-IT database.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `DB_PASSWORD`          | The MySQL/MariaDB password for the user you specified above.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `DB_PREFIX`            | Only required if you wish to use a prefix for your database tables. (Most installations can leave this set to `null`.)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `DB_DUMP_PATH`         | Path to the directory that contains mysqldump on your machine. **This should point to the directory, not the binary itself**.<br />This is often something like `'/usr/bin'` on linux systems.<br />Windows users should use something like: `'C:\\PROGRA~1\\MARIAD~1.0\\bin'` or `'C:\\PROGRA~1\\MARIAD~1.1\\bin'`, depending your version (note the double-slashes).<br />If you're not sure what the path is to `mysqldump`, linux users can run `which mysqldump` and Windows users can use `cmd /c for %A in ("C:\Program Files\MariaDB 10.1\bin") do @echo %\~sA` via command line to reveal the path information. |
| `DB_CHARSET`           | This sets the charset of the tables to `utf8mb4` and should generally be left alone.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `DB_COLLATION`         | This sets to collation of the tables to `utf8mb4_unicode_ci` and should generally be left alone.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `DB_DUMP_SKIP_SSL`     | Some versions of mysql do not support the `--skip-ssl` option at all and backups will crash when this flag is used on versions that do not support it. This is set to `false` by default, but if you're having trouble with backups, try setting this to `true`.                                                                                                                                                                                                                                                                                                                                                         |
| `DB_DUMP_SINGLE_TRANSACTION` | Intended to request a single-transaction database dump, for example on a host that restricts table locking. In 8.8.4, the setting defaults to `false` and a plain `true` value does not activate it. |
| `DB_SSL`               | `true`/`false` to determine whether to use a SSL connection for your database.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `DB_SSL_CA_PATH`       | **IF &#x20;**`DB_SSL`**&#x20;is set to true:**  `/your/path/to/ca.pem` that corresponds to `PDO::MYSQL_ATTR_SSL_CA`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `DB_SSL_KEY_PATH` | Path to the client private key for database TLS with client certificate authentication. |
| `DB_SSL_CERT_PATH` | Path to the client certificate for database TLS with client certificate authentication. |
| `DB_SSL_CIPHER`        | **IF&#x20;**`DB_SSL`**&#x20;is set to true:**  The encryption cipher your database is using                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `DB_SSL_VERIFY_SERVER` | **IF &#x20;**`DB_SSL`**&#x20;is set to true:**  A `true`/`false` value that determines whether your database requires the SSL certificate to be verified.                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `DB_SSL_IS_PAAS`       | If you're using a PAAS database, set this to true.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

## REQUIRED: Outgoing Mail Settings

Outgoing mail settings are required in order for your Snipe-IT installation to send email. If you do not configure your mail settings, users will not be able to request a password reset if they get locked out, your email alerts for expiring licenses and assets (etc) will not work, and you cannot use asset acceptance/EULA requirements on your system.

```shell .env
# --------------------------------------------
# REQUIRED: OUTGOING MAIL SERVER SETTINGS
# --------------------------------------------
MAIL_MAILER=smtp
MAIL_HOST=email-smtp.us-west-2.amazonaws.com
MAIL_PORT=587
MAIL_USERNAME=YOURUSERNAME
MAIL_PASSWORD=YOURPASSWORD
MAIL_FROM_ADDR=you@example.com
MAIL_FROM_NAME=Snipe-IT
MAIL_REPLYTO_ADDR=you@example.com
MAIL_REPLYTO_NAME=Snipe-IT
MAIL_AUTO_EMBED=true
MAIL_AUTO_EMBED_METHOD=base64
MAIL_TLS_VERIFY_PEER=true
```

When you've completed the configuration setup and get to the [Pre-Flight & Setup](doc:pre-flight-setup) page, you will be able to test yout mail settings.

| Setting                  | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| :----------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MAIL_MAILER`            | Specify the driver you would like to use. On most installations, you can leave this as `smtp`. Other options include `mail` to use the system's PHP mail function, or `sendmail` if you wish to use your server's sendmail. If you do not wish to send any email from the system, you can set this to `log`.                                                                                                                                                                           |
| `MAIL_HOST`              | Specify the hostname for your outgoing mail server. Keep in mind that this server must be accessible from the server you're running Snipe-IT on.                                                                                                                                                                                                                                                                                                                                       |
| `MAIL_PORT`              | Set the port number that your mail server expects to send from. Some common port numbers are:<br />`25` for unencrypted connections<br />`587` for encrypted connections                                                                                                                                                                                                                                                                                                               |
| `MAIL_USERNAME`          | Set the username of the authenticated user you'll be sending email as.                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `MAIL_PASSWORD`          | Set the password for the authenticated user you'll be sending as.                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `MAIL_FROM_ADDR`         | Specify an email address that is used globally for all e-mails that are sent by your application. **This field is required and your system may throw 500 errors if it is null.**                                                                                                                                                                                                                                                                                                       |
| `MAIL_FROM_NAME`         | Specify the name that should show up in the recipient's inbox when they receive email from your Snipe-IT instance.                                                                                                                                                                                                                                                                                                                                                                     |
| `MAIL_REPLYTO_ADDR`      | Specify the address that should be the reply:to on emails from your Snipe-IT instance. This can be the same as your `MAIL_FROM_ADDR`, but it is required.                                                                                                                                                                                                                                                                                                                              |
| `MAIL_REPLYTO_NAME`      | Specify the name that should be the reply:to on emails from your Snipe-IT instance. This can be the same as your `MAIL_FROM_NAME` , but it is required.                                                                                                                                                                                                                                                                                                                                |
| `MAIL_AUTO_EMBED`        | Whether or not to embed images in emails (via CID or base64) versus linking to them. This can be helpful when your Snipe-IT installation is behind a private network, as employees not currently logged into that network would show broken images, however if your images are very large, this could cause the messages to be too large if you're embedding them.<br />If you set this value to `false`, it will link the images in emails from the server instead of embedding them. |
| `MAIL_AUTO_EMBED_METHOD` | Method that should be used for attaching inline images. Options are `attachment` (for CID) or `base64`.                                                                                                                                                                                                                                                                                                                                                                                |
| `MAIL_TLS_VERIFY_PEER`   | Snipe-IT mail will use TLS if the server offers it, so if you're using a self-signed certificate or want to refer to your mailserver by a name that isn't in the certificate (like the IP address, set this to `0` or `false`.)                                                                                                                                                                                                                                                        |

<br />

If you are having [issues sending mail](https://snipe-it.readme.io/docs/issues-sending-mail), you can try setting `MAIL_TLS_VERIFY_PEER=false` in your `.env` file.

### Microsoft Graph

Set `MAIL_MAILER=microsoft-graph` to send email through Microsoft 365. Grant the Microsoft Entra app registration the Microsoft Graph **Mail.Send** application permission and obtain admin consent. Set `MAIL_FROM_ADDR` to the primary SMTP address of the mailbox that sends the mail.

| Setting | Default | Notes |
| --- | --- | --- |
| `MICROSOFT_GRAPH_CLIENT_ID` | `null` | Application (client) ID from the Microsoft Entra app registration. |
| `MICROSOFT_GRAPH_CLIENT_SECRET` | `null` | Client secret value from the app registration. |
| `MICROSOFT_GRAPH_TENANT_ID` | `null` | Directory (tenant) ID of the Microsoft Entra tenant. |
| `MICROSOFT_GRAPH_SAVE_TO_SENT_ITEMS` | `false` | Set to `true` to keep a copy in the sender's Sent Items folder. |

### GoDaddy Email

If you're using GoDaddy for hosting, you will need to set your mail server to use `relay-hosting.secureserver.net` on port `25`, with `username` and `password` left as null values. See the [GoDaddy relay server documentation](https://www.godaddy.com/help/what-is-the-name-of-my-hosting-accounts-relay-server-953) for more specifics.

### Using Gmail

If you're using Gmail to send your emails, you'll want to use the settings below (in addition to filling out the from address and name in the config file):

|            |                       |
| :--------- | :-------------------- |
| `driver`   | `smtp`                |
| `host`     | `smtp.gmail.com`      |
| `port`     | `587`                 |
| `username` | `your_gmail_username` |
| `password` | `your_gmail_password` |

Additionally, you may need to tweak a few settings in your Gmail account to handle Google's security that can kick in if Google doesn't recognize the system you're trying to access it through.

- Sign into the Gmail account in a browser
- Check if you have enabled the two-factor authentication. If it is enabled, disable it or use a special [app password](https://support.google.com/accounts/answer/185833?hl=en).
- Go [here](https://www.google.com/settings/security/lesssecureapps) and enable access for "less secure" apps:
- Then go [here](https://accounts.google.com/b/0/DisplayUnlockCaptcha) and click Continue.
- If you're still getting errors, try [this solution on StackOverflow](http://stackoverflow.com/a/26041277/200021).

(More info on sending email through Laravel and Gmail is [available here](http://code.tutsplus.com/tutorials/sending-emails-with-laravel-4-gmail--net-36105), and more info on why Google makes you jump through these hoops is [available here](https://googleonlinesecurity.blogspot.co.uk/2014/04/new-security-measures-will-affect-older.html).)

#### If you're still having problems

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

| Setting                            | Default | Notes                                                                                                                                 |
| :--------------------------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------ |
| `MAIL_BACKUP_NOTIFICATION_DRIVER`  | `null`  | This should usually be set to `mail` or `null`                                                                                        |
| `MAIL_BACKUP_NOTIFICATION_ADDRESS` | `null`  | Optional email address to send backup notifications to.                                                                               |
| `BACKUP_ENV`                       | `true`  | Whether to backup your `.env` file. (Not available on the hosted platform.)                                                           |
| `BACKUP_FILESYSTEM_DRIVER` | `local` | Where to store backups. Use `s3` for Amazon S3 with the private S3 disk's bucket and credentials. |
| `BACKUP_FILESYSTEM_ROOT` | Unset | Local directory or S3 key prefix. Leave it unset to use `storage/app` locally or the bucket root on S3. For an S3 prefix, use a value like `snipe-it/` without a leading slash. |
| `BACKUP_TIME_LIMIT` | `600` | Maximum execution time in seconds for the system backup command. |
| `ALLOW_BACKUP_DELETE`              | `false` | Enables the option to delete backups in the UI. These backups will normally rotate out, so there isn't usually a need to enable this. |
| `ALLOW_DATA_PURGE`                 | `false` | Enable the option to purge deleted data in the UI.                                                                                    |
| `ALL_BACKUP_KEEP_DAYS`             | `7`     | The number of days for which backups must be kept.                                                                                    |
| `DAILY_BACKUP_KEEP_DAYS`           | `16`    | The number of days for which daily backups must be kept.                                                                              |
| `WEEKLY_BACKUP_KEEP_WEEKS`         | `8`     | The number of weeks for which one weekly backup must be kept.                                                                         |
| `MONTHLY_BACKUP_KEEP_MONTHS`       | `4`     | The number of months for which one monthly backup must be kept.                                                                       |
| `YEARLY_BACKUP_KEEP_YEARS`         | `2`     | The number of years for which one yearly backup must be kept.                                                                         |
| `BACKUP_PURGE_OLDEST_AT_MEGS`      | `5000`  | After cleaning up the backups, remove the oldest backup until  this amount of megabytes has been reached.                             |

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
BS_TABLE_STORAGE=cookieStorage
BS_TABLE_DEEPLINK=true
```

| Setting                      | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| :--------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SESSION_DRIVER`             | The driver you wish to use for session handling. Supported: `file`, `cookie`, `database`, `apc`, `memcached`, `redis`. Default is `file`.                                                                                                                                                                                                                                                                                                                                                                              |
| `SESSION_LIFETIME`           | Specify the time in **minutes** that the session should remain valid.                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `EXPIRE_ON_CLOSE`            | Specify whether or not the logged in session should be expired when the user closes their browser window.                                                                                                                                                                                                                                                                                                                                                                                                              |
| `ENCRYPT`                    | Specify whether you wish to use encrypted cookies for your Snipe-IT sessions.                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `COOKIE_NAME`                | Unless you're running multiple instances of Snipe-IT on the same domain, you should be able to leave this as the default. If you are running multiple Snipe-IT installs, you should probably set this to a unique name for each one so that your browser doesn't get sessions confused.                                                                                                                                                                                                                                |
| `COOKIE_DOMAIN`              | Specify what domain name Snipe-IT should honor cookies from. This provides enhanced security, and should be set to whatever the domain name is of your Snipe-IT installation if you choose to use it. If you are having problems logging into your Snipe-IT instance, check and make sure this setting is correct.                                                                                                                                                                                                     |
| `SECURE_COOKIES`             | By setting this option to `true`, session cookies will only be sent back to the server if the browser has a HTTPS connection. This will keep the cookie from being sent to you if it can not be done securely. If you are not running your Snipe-IT over TLS/SSL, you should leave this as `false`.                                                                                                                                                                                                                    |
| `API_TOKEN_EXPIRATION_YEARS` | This sets how long the API tokens should be valid for. The default is 40 years if no value is given, however if you're running 32-bit PHP, you should manually set this to something lower like 15 years, otherwise you may get a 401 Unauthorized error on API requests.                                                                                                                                                                                                                                              |
| `BS_TABLE_STORAGE`           | This allows you to configure whether you want to use local storage or cookies to remember which columns you have shown/hidden in the list views. Options are `cookieStorage` or `localStorage`, and the default setting is `localStorage`.<br />If you run into an issue where the browser returns a "cookie size too large" error, switching this to <br />`localStorage`<br /> if it was previously set to <br />`cookieStorage`<br /> can help. (Be sure to clear your cookies after updating this setting though.) |
| `BS_TABLE_DEEPLINK`          | This enables "deep linking" to search results on listings pages. Disable this by setting it to `false` in the event it is interfering with your workflow.                                                                                                                                                                                                                                                                                                                                                              |

<br />

<Callout icon="❗️" theme="error">
  ### IMPORTANT:

  If you are NOT running Snipe-IT over SSL and you enable `SECURE_COOKIES`, your users will not be able to login to the site. Only use this option if you are running Snipe-IT over SSL.
</Callout>

## Optional: Cache Settings

```text
# --------------------------------------------
# OPTIONAL: CACHE SETTINGS
# --------------------------------------------
CACHE_DRIVER=file
QUEUE_CONNECTION=sync
CACHE_PREFIX=snipeit
```

| Setting        | Default Value | Notes                                                                                                                                                                                                        |
| :------------- | :------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CACHE_DRIVER` | `file`        | The driver you wish to use for caching. This is usually `file`. Supported drivers: `apc`, `database`, `memcached`, `redis`, `dynamodb`, `null`.                                                              |
| `QUEUE_CONNECTION` | `sync` | Queue connection used by the application. With `sync`, queued jobs run immediately in the same process. |
| `CACHE_PREFIX` |               | When utilizing a RAM based store such as APC or Memcached, there might be other applications utilizing the same cache. So, we'll specify a value to get prefixed to all our keys so we can avoid collisions. |

## Optional: Login Throttling

Snipe-IT utilizes brute force prevention to prevent attackers from attempting to brute-force logins to your installation. There is no way to disable brute force prevention, but you can configure the maximum allowed attempts and the duration a user is locked out when they exceed that number.

| Setting                  | Default Value | Notes                                                                                            |
| :----------------------- | :------------ | :----------------------------------------------------------------------------------------------- |
| `LOGIN_MAX_ATTEMPTS`     | 5             | The maximum number of failed attempts allowed before the user is throttled.                      |
| `LOGIN_LOCKOUT_DURATION` | 60            | The duration (in seconds) that the user should be blocked from attempting to authenticate again. |
| `TWO_FACTOR_MAX_ATTEMPTS_PER_MIN` | `5` | Maximum number of two-factor authentication attempts per minute. |

## Optional: Amazon S3 Settings

Use these settings to store file uploads on Amazon S3 or a compatible service. The endpoint and path-style options are optional.

```text .env
# --------------------------------------------
# OPTIONAL: PUBLIC S3 Settings
# --------------------------------------------
PUBLIC_AWS_SECRET_ACCESS_KEY=null
PUBLIC_AWS_SESSION_TOKEN=null
PUBLIC_AWS_ACCESS_KEY_ID=null
PUBLIC_AWS_DEFAULT_REGION=null
PUBLIC_AWS_BUCKET=null
PUBLIC_AWS_URL=null
PUBLIC_AWS_ENDPOINT=null
PUBLIC_AWS_PATH_STYLE=null
PUBLIC_AWS_BUCKET_ROOT=null

# --------------------------------------------
# OPTIONAL: PRIVATE S3 Settings
# --------------------------------------------
PRIVATE_AWS_ACCESS_KEY_ID=null
PRIVATE_AWS_SECRET_ACCESS_KEY=null
PRIVATE_AWS_SESSION_TOKEN=null
PRIVATE_AWS_DEFAULT_REGION=null
PRIVATE_AWS_BUCKET=null
PRIVATE_AWS_URL=null
PRIVATE_AWS_ENDPOINT=null
PRIVATE_AWS_PATH_STYLE=null
PRIVATE_AWS_BUCKET_ROOT=null
PUBLIC_S3_PROXY=false
```

`PUBLIC_S3_PROXY` option: when enabled, public uploads (images, logos, avatars) are served through an application proxy controller instead of directly from S3, allowing a fully private bucket setup with no public ACLs.

| Setting | Default | Notes |
| --- | --- | --- |
| `PUBLIC_AWS_ENDPOINT` | `null` | Custom S3 endpoint for public uploads. |
| `PUBLIC_AWS_PATH_STYLE` | `null` | Set to `true` if the public S3 endpoint requires path-style bucket addressing. |
| `PUBLIC_AWS_SESSION_TOKEN` | `null` | Session token for temporary credentials used by the public uploads disk. |
| `PRIVATE_AWS_SESSION_TOKEN` | `null` | Session token for temporary credentials used by the private uploads disk and S3 backups. |
| `PRIVATE_AWS_ENDPOINT` | `null` | Custom S3 endpoint for private uploads. |
| `PRIVATE_AWS_PATH_STYLE` | `null` | Set to `true` if the private S3 endpoint requires path-style bucket addressing. |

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

<br />

| Setting                    | Default                | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| :------------------------- | :--------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `LOG`                      | `single`               | Whether to use a single log file, or multiple date-based log files for your app error logs. Set to `daily` for logs broken down into daily files.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `APP_LOG_MAX_FILES`        | `10`                   | Max number of daily app log files to retain.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `LOG_LEVEL`                | `warning`              | Level of logging that should be sent to the `storage/logs/laravel.log` file.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `PRIVATE_FILESYSTEM_DISK`  | `local`                | The disk that should be used to store private files (PDF uploads, signature files, EULAs, etc.)<br />Snipe-IT supports local file storage and some support for AWS S3. Options are `local` and `s3_private`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `PUBLIC_FILESYSTEM_DISK`   | `local_public`         | The disk that should be used to store private files (PDF uploads, signature files, EULAs, etc.)<br />Snipe-IT supports local file storage and some support for AWS S3. Options are `local_public` and `s3_public`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `APP_TRUSTED_PROXIES`      | `192.168.1.1,10.0.0.1` | Enter your host IP address if you use a reverse proxy.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `APP_TRUSTED_HEADERS` | Empty | Comma-separated list of forwarded header constants to trust from configured proxies. An empty value trusts no forwarded headers. See [`config/trustedproxy.php`](https://github.com/grokability/snipe-it/blob/v8.8.4/config/trustedproxy.php) for the available constants. |
| `ALLOW_IFRAMING`           | `false`                | Set this to `true` if you need to run Snipe-IT within an iframe. This is an uncommon scenario, so you can leave this out or set it to false in most cases.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `APP_ALLOW_INSECURE_HOSTS` | `false`                | Set this to this to `true` ONLY if you if you can’t make your `APP_URL` match the actual URL of your application, and your hosting environment is secure and not accessible to the outside world. (This can be useful in some situations where proxies are used.)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `APP_CIPHER`               | `AES-256-CBC`          | You should not change this unless you know what you're doing.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `GOOGLE_MAPS_API`          |                        | Include your Google Maps API key here if you'd like Snipe-IT to load maps from Google on your locations and suppliers pages. For more information on setting this up, see our [common issues](doc:common-issues#section-google-maps-not-loading).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `BACKUP_ENV`               | `true`                 | Set this to `true` if you wish to backup your `.env` file in your Admin > Backups process. Set it to `false` to disable backing up `.env` files.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `LDAP_MEM_LIM`             | `500M`                 | Memory limit for LDAP execution.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `LDAP_TIME_LIM`            | `600`                  | Time limit for LDAP execution.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `ENABLE_HSTS`              | `false`                | <Anchor target="_blank" href="https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security">HTTP Strict Transport Security (HSTS) is a web security policy mechanism</Anchor> that helps to protect websites against man-in-the-middle attacks such as protocol downgrade attacks and cookie hijacking. It allows web servers to declare that web browsers (or other complying user agents) should automatically interact with it using only HTTPS connections, which provide Transport Layer Security (TLS/SSL), unlike the insecure HTTP used alone.<br />The HSTS Policy is communicated by the server to the user agent via an HTTPS response header field named "Strict-Transport-Security". HSTS Policy specifies a period of time during which the user agent should only access the server in a secure fashion.<br />Websites using HSTS often do not accept clear text HTTP, either by rejecting connections over HTTP or systematically redirecting users to HTTPS (though this is not required by the specification). The consequence of this is that a user-agent not capable of doing TLS will not be able to connect to the site. |
| `REQUIRE_SAML`             | `false`                | Force SAML logins only and disable local login entirely.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `SAML_KEY_SIZE` | `2048` | RSA key size in bits when Snipe-IT generates a SAML signing key. |
| `ENABLE_CSP` | `true` | Controls whether Snipe-IT sends Content Security Policy headers. |
| `ADDITIONAL_CSP_URLS`      |                        | If you're using an outside server to host your images for the image or avatar fields, you'll need to add the URL where they are hosted to this config variable or else the Content Security Policy will prevent them from loading.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `LIVEWIRE_URL_PREFIX`      |                        | Make sure to set this value if you are running Snipe-IT in a subdirectory, to allow certain javascript files to load properly, example: `LIVEWIRE_URL_PREFIX=/snipeit`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `CSV_ESCAPE_FORMULAS` | `true` | Controls whether values that look like spreadsheet formulas are escaped in CSV exports. |
| `API_THROTTLE_PER_MINUTE`  | `120`                  | Number of API requests allowed per minute.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `ACCEPTANCE_SIGNATURE_MAX_DIMENSION` | `6000` | Maximum width and height in pixels for a PNG signature submitted during asset acceptance. |
| `ALLOW_USER_IMPERSONATION` | Empty | Comma-separated usernames of superusers allowed to impersonate users. An empty value disables impersonation. |
| `WEBHOOK_ALLOW_INTERNAL_TARGETS` | `false` | Controls whether webhook destination URLs may point to internal network addresses. The default blocks these destinations. |
| `SYNC_ADAPTER_ALLOW_INTERNAL_TARGETS` | `false` | Controls whether HTTP sync adapter base URLs may point to internal network addresses. The default blocks these targets. |

## Optional: OIDC for the API

To enable OpenID Connect (OIDC) authentication for the REST API, set `OIDC_API_ENABLED=true` and configure `OIDC_API_ISSUERS` and `OIDC_API_AUDIENCE` in your `.env` file. See [OIDC configuration options](doc:oidc#configuration-options) for all settings and defaults.

## REQUIRED: Set Directory Permissions

You’ll need to make sure that the `storage` directory and its subdirectories, as well as the `uploads` directory within `public` are writable by your web server, since caches, log files, and uploaded files get written there.

The easiest way to handle permissions is to have your non-privileged user that owns your snipe-it project root set as belonging to the same group that the web server runs as.

```
# Create a new webserver user and add it to the apache group
$ useradd -g apache snipeit
```

The above creates a new linux user `snipeit` and adds them to the `apache` group. This is just an example though, and if you have experience running web servers, you probably already know how to manage this.

For more info on linux users and groups, [click here](https://www.cyberciti.biz/faq/howto-linux-add-user-to-group/).

You should use the **minimum** permissions available for writing, based on how you’ve got your web server configured.

Next, you'll want to ensure that this user has write permissions to those directories.

```shell
# Grant recursive ownership of the storage, public/uploads, and bootstrap cache directories to the snipeit user
$ chown -R snipeit storage public/uploads bootstrap/cache
```

On Linux/OS X, you would do something like this:

```shell
# Make the directories writable
$ chmod -R 775 storage
$ chmod -R 775 public/uploads
$ chmod -R 775 bootstrap/cache
```

For help fixing permissions on IIS, see the [Windows/IIS Installation Guide](doc:windowsiis).

If you still run into a permissions error, you may need to increase the permissions to 775, or twiddle your user/group permissions on your server so that the web server (Apache, IIS, etc) can write to those directories.

<Callout icon="❗️" theme="error">
  ### IMPORTANT:

  Make sure the Snipe-IT project directory is not owned by root. Your webserver should be running as your webserver’s user (often apache, nobody, or www-data). But never, ever root. Ever.
</Callout>

## OPTIONAL: Set Your .htaccess to Redirect to SSL

If you are running Snipe-IT over HTTPS and wish to automatically redirect the user to the HTTPS version if they accidentally go to the HTTP version, uncomment the following lines from the `public/.htaccess` file:

```c public/.htaccess
RewriteCond %{HTTPS} off
RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
```

<Callout icon="❗️" theme="error">
  ### IMPORTANT:

  If you are NOT running Snipe-IT over SSL and you enable this feature, your users will not be able to access the site. Only use this option if you are running Snipe-IT over SSL.
</Callout>
