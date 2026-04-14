---
title: Configuration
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
[block:api-header]
{
  "type": "basic",
  "title": "Your Environmental Config File"
}
[/block]

[block:callout]
{
  "type": "warning",
  "title": "IMPORTANT!",
  "body": "Snipe-IT caches these variables for you to speed things up. If you make subsequent changes to this file, make sure you run `php artisan config:clear` to clear the compiled version to see your changes."
}
[/block]
All system configuration variables are stored in a single `.env` file in your project's root. To get started, copy over the `.env.example` file to a new `.env` file:
[block:code]
{
  "codes": [
    {
      "code": "cp .env.example .env",
      "language": "shell",
      "name": "Shell (Linux)"
    }
  ]
}
[/block]
([Click here](http://stackoverflow.com/questions/5004633/how-to-manually-create-a-file-with-a-dot-prefix-in-windows-for-example-htacce) for information on renaming files that begin with a dot in Windows.)

When you first get started, your `.env` file looks like this:
[block:code]
{
  "codes": [
    {
      "code": "# --------------------------------------------\n# REQUIRED: BASIC APP SETTINGS\n# --------------------------------------------\nAPP_ENV=production\nAPP_DEBUG=false\nAPP_KEY=ChangeMe\nAPP_URL=null\nAPP_TIMEZONE='UTC'\nAPP_LOCALE=en\nMAX_RESULTS=500\n\n# --------------------------------------------\n# REQUIRED: UPLOADED FILE STORAGE SETTINGS\n# --------------------------------------------\nPRIVATE_FILESYSTEM_DISK=local\nPUBLIC_FILESYSTEM_DISK=local_public\n\n#PRIVATE_FILESYSTEM_DISK=s3_private\n#PUBLIC_FILESYSTEM_DISK=s3_public\n\n\n# --------------------------------------------\n# REQUIRED: DATABASE SETTINGS\n# --------------------------------------------\nDB_CONNECTION=mysql\nDB_HOST=127.0.0.1\nDB_DATABASE=null\nDB_USERNAME=null\nDB_PASSWORD=null\nDB_PREFIX=null\nDB_DUMP_PATH='/usr/bin'\nDB_CHARSET=utf8mb4\nDB_COLLATION=utf8mb4_unicode_ci\n\n# --------------------------------------------\n# OPTIONAL: SSL DATABASE SETTINGS\n# --------------------------------------------\nDB_SSL=false\nDB_SSL_IS_PAAS=false\nDB_SSL_KEY_PATH=null\nDB_SSL_CERT_PATH=null\nDB_SSL_CA_PATH=null\nDB_SSL_CIPHER=null\n\n# --------------------------------------------\n# REQUIRED: OUTGOING MAIL SERVER SETTINGS\n# --------------------------------------------\nMAIL_DRIVER=smtp\nMAIL_HOST=email-smtp.us-west-2.amazonaws.com\nMAIL_PORT=587\nMAIL_USERNAME=YOURUSERNAME\nMAIL_PASSWORD=YOURPASSWORD\nMAIL_ENCRYPTION=null\nMAIL_FROM_ADDR=you@example.com\nMAIL_FROM_NAME='Snipe-IT'\nMAIL_REPLYTO_ADDR=you@example.com\nMAIL_REPLYTO_NAME='Snipe-IT'\nMAIL_AUTO_EMBED_METHOD='attachment'\n\n# --------------------------------------------\n# REQUIRED: IMAGE LIBRARY\n# This should be gd or imagick\n# --------------------------------------------\nIMAGE_LIB=gd\n\n\n# --------------------------------------------\n# OPTIONAL: BACKUP SETTINGS\n# --------------------------------------------\nMAIL_BACKUP_NOTIFICATION_DRIVER=null\nMAIL_BACKUP_NOTIFICATION_ADDRESS=null\nBACKUP_ENV=true\nALLOW_BACKUP_DELETE=false\nALLOW_DATA_PURGE=false\n\n# --------------------------------------------\n# OPTIONAL: SESSION SETTINGS\n# --------------------------------------------\nSESSION_DRIVER=file\nSESSION_LIFETIME=12000\nEXPIRE_ON_CLOSE=false\nENCRYPT=false\nCOOKIE_NAME=snipeit_session\nCOOKIE_DOMAIN=null\nSECURE_COOKIES=false\nAPI_TOKEN_EXPIRATION_YEARS=15\n\n# --------------------------------------------\n# OPTIONAL: SECURITY HEADER SETTINGS\n# --------------------------------------------\nAPP_TRUSTED_PROXIES=192.168.1.1,10.0.0.1\nALLOW_IFRAMING=false\nREFERRER_POLICY=same-origin\nENABLE_CSP=false\nCORS_ALLOWED_ORIGINS=null\nENABLE_HSTS=false\n\n# --------------------------------------------\n# OPTIONAL: CACHE SETTINGS\n# --------------------------------------------\nCACHE_DRIVER=file\nQUEUE_DRIVER=sync\nCACHE_PREFIX=snipeit\n\n# --------------------------------------------\n# OPTIONAL: REDIS SETTINGS\n# --------------------------------------------\nREDIS_HOST=null\nREDIS_PASSWORD=null\nREDIS_PORT=null\n\n# --------------------------------------------\n# OPTIONAL: MEMCACHED SETTINGS\n# --------------------------------------------\nMEMCACHED_HOST=null\nMEMCACHED_PORT=null\n\n# --------------------------------------------\n# OPTIONAL: PUBLIC S3 Settings\n# --------------------------------------------\nPUBLIC_AWS_SECRET_ACCESS_KEY=null\nPUBLIC_AWS_ACCESS_KEY_ID=null\nPUBLIC_AWS_DEFAULT_REGION=null\nPUBLIC_AWS_BUCKET=null\nPUBLIC_AWS_URL=null\nPUBLIC_AWS_BUCKET_ROOT=null\n\n# --------------------------------------------\n# OPTIONAL: PRIVATE S3 Settings\n# --------------------------------------------\nPRIVATE_AWS_ACCESS_KEY_ID=null\nPRIVATE_AWS_SECRET_ACCESS_KEY=null\nPRIVATE_AWS_DEFAULT_REGION=null\nPRIVATE_AWS_BUCKET=null\nPRIVATE_AWS_URL=null\nPRIVATE_AWS_BUCKET_ROOT=null\n\n# --------------------------------------------\n# OPTIONAL: AWS Settings\n# --------------------------------------------\nAWS_ACCESS_KEY_ID=null\nAWS_SECRET_ACCESS_KEY=null\nAWS_DEFAULT_REGION=null\n\n# --------------------------------------------\n# OPTIONAL: LOGIN THROTTLING\n# --------------------------------------------\nLOGIN_MAX_ATTEMPTS=5\nLOGIN_LOCKOUT_DURATION=60\n\n# --------------------------------------------\n# OPTIONAL: FORGOTTEN PASSWORD SETTINGS\n# --------------------------------------------\nRESET_PASSWORD_LINK_EXPIRES=15\nPASSWORD_CONFIRM_TIMEOUT=10800\nPASSWORD_RESET_MAX_ATTEMPTS_PER_MIN=50\n\n# --------------------------------------------\n# OPTIONAL: MISC\n# --------------------------------------------\nAPP_LOG=single\nAPP_LOG_MAX_FILES=10\nAPP_LOG_LEVEL=warning\nAPP_LOCKED=false\nAPP_CIPHER=AES-256-CBC\nAPP_FORCE_TLS=false\nAPP_ALLOW_INSECURE_HOSTS=false\nGOOGLE_MAPS_API=\nLDAP_MEM_LIM=500M\nLDAP_TIME_LIM=600\nIMPORT_TIME_LIMIT=600\nIMPORT_MEMORY_LIMIT=500M\nREPORT_TIME_LIMIT=12000\nREQUIRE_SAML=false\nAPI_THROTTLE_PER_MINUTE=120\n",
      "language": "shell",
      "name": ".env"
    }
  ]
}
[/block]
We'll spend some time breaking down these options so you're clear on what should go where.
[block:callout]
{
  "type": "warning",
  "title": "NOTE:",
  "body": "Make sure there are no trailing spaces after the values you add in your `.env` file, as that can sometimes cause unexpected results."
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "REQUIRED: Basic App Settings"
}
[/block]
The first part of your `.env` file covers basic application settings. 
[block:code]
{
  "codes": [
    {
      "code": "# --------------------------------------------\n# REQUIRED: BASIC APP SETTINGS\n# --------------------------------------------\nAPP_ENV=production\nAPP_DEBUG=false\nAPP_KEY=ChangeMe\nAPP_URL=null\nAPP_TIMEZONE='America/Los_Angeles'\nAPP_LOCALE=en\nMAX_RESULTS=500",
      "language": "shell",
      "name": ".env"
    }
  ]
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Setting",
    "h-1": "Notes",
    "0-0": "`APP_ENV`",
    "0-1": "This should always be set to `production` unless you are a developer who is editing code within snipe-IT.",
    "1-0": "`APP_DEBUG`",
    "1-1": "Setting this to `true` will turn on debugging in your Snipe-IT installation. This can be very useful for debugging, but should NEVER be left to `true` in a production environment.",
    "2-0": "`APP_KEY`",
    "2-1": "This is a randomly generated key that your system will use to store encrypted data. It's best not to change this manually, but to run `php artisan key:generate` to create a new key that is the right length. (You'll complete this step after you [Install Dependencies](doc:install-dependencies) - See [Step 5](doc:generate-your-app-key) in the installation overview.)\n\n**Make sure you keep a backup of this value somewhere safe (password manager, etc).** ",
    "3-0": "`APP_URL`",
    "3-1": "This is the url to your application, beginning with `http://` or `https://` (if you're running Snipe-IT over SSL). **This should not have a trailing slash, should not be left as `null`, and you should not have `public` in the URL.**\n\nImages and javascript will not load correctly if this is not set to EXACTLY the URL you access your Snipe-IT app from.",
    "4-0": "`APP_TIMEZONE`",
    "4-1": "Set this to be the timezone you wish your Snipe-IT installation to use. This should use a [PHP-supported timezone](http://php.net/manual/en/timezones.php), and should be enclosed in single quotes.",
    "5-0": "`APP_LOCALE`",
    "5-1": "Set this to reflect the two-letter or 5-letter abbreviation for the language you'd like to use for Snipe-IT. The default language is US English (`en`), however we have additional language translations available, thanks to a great community of people [helping us translate Snipe-IT](doc:translations)",
    "6-0": "`MAX_RESULTS`",
    "6-1": "Maximum number of results returned in paginated results. Default is 500."
  },
  "cols": 2,
  "rows": 7
}
[/block]

[block:callout]
{
  "type": "danger",
  "title": "IMPORTANT:",
  "body": "Make sure you keep a backup of your `APP_KEY` somewhere safe."
}
[/block]
### Setting a Language 

If you wish to use one of the other available languages, simply replace the default value of `locale` from `en` to one of the values listed below.


[block:parameters]
{
  "data": {
    "h-0": "Language",
    "h-1": "Value",
    "0-0": "English (US)",
    "0-1": "`en`",
    "1-0": "English (UK)",
    "1-1": "`en-GB`",
    "2-0": "Afrikaans",
    "2-1": "`af`",
    "3-0": "Arabic",
    "3-1": "`ar`",
    "4-0": "Bulgarian",
    "4-1": "`bg`",
    "5-0": "Chinese Simplified",
    "6-0": "Chinese Traditional",
    "5-1": "`zh-CN`",
    "6-1": "`zh-TW`",
    "7-0": "Croatian",
    "7-1": "`hr`",
    "8-0": "Czech",
    "8-1": "`cs`",
    "9-0": "Danish",
    "9-1": "`da`",
    "10-0": "Dutch",
    "10-1": "`nl`",
    "11-0": "Estonian",
    "11-1": "`et`",
    "12-0": "Finnish",
    "12-1": "`fi`",
    "13-0": "French",
    "13-1": "`fr`",
    "14-0": "German",
    "14-1": "`de`",
    "15-0": "Greek",
    "15-1": "`el`",
    "16-0": "Hebrew",
    "16-1": "`he`",
    "17-0": "Hungarian",
    "17-1": "`hu`",
    "18-0": "Indonesian",
    "18-1": "`id`",
    "19-0": "English, Indonesia",
    "19-1": "`en-ID`",
    "20-0": "Irish",
    "20-1": "`ga-IE`",
    "21-0": "Italian",
    "21-1": "`it`",
    "22-0": "Japanese",
    "23-0": "Korean",
    "22-1": "`ja`",
    "23-1": "`ko`",
    "24-0": "Latvian",
    "24-1": "`lv`",
    "25-0": "Lithuanian",
    "25-1": "`lt`",
    "26-0": "Malay",
    "26-1": "`ms`",
    "27-0": "Maori",
    "27-1": "`mi`",
    "28-0": "Mongolian",
    "28-1": "`mn`",
    "29-0": "Norwegian",
    "30-0": "Persian",
    "29-1": "`no`",
    "30-1": "`fa`",
    "31-0": "Polish",
    "31-1": "`pl`",
    "32-0": "Portuguese",
    "32-1": "`pt-PT`",
    "33-0": "Portuguese, Brazilian",
    "33-1": "`pt-BR`",
    "34-0": "Romanian",
    "34-1": "`ro`",
    "35-0": "Russian",
    "35-1": "`ru`",
    "36-0": "Spanish",
    "36-1": "`es-ES`",
    "37-0": "Spanish, Colombia",
    "37-1": "`es-CO`",
    "38-0": "Swedish",
    "39-0": "Tamil",
    "40-0": "Turkish",
    "41-0": "Vietnamese",
    "42-0": "Zulu",
    "38-1": "`sv-SE`",
    "39-1": "`ta`",
    "40-1": "`tr`",
    "41-1": "`vi`",
    "42-1": "`zu`"
  },
  "cols": 2,
  "rows": 43
}
[/block]
If you're interested in additional languages, or would like to help us translate some of the incomplete existing languages, please see the [Translations](doc:translations) page. Check out [the Snipe-IT CrowdIn translation project here](https://crowdin.com/project/snipe-it/) to see current translation progress and all available languages.
[block:api-header]
{
  "type": "basic",
  "title": "REQUIRED: Database Settings"
}
[/block]
The next section in the `.env` asks you about your database settings:
[block:code]
{
  "codes": [
    {
      "code": "# --------------------------------------------\n# REQUIRED: DATABASE SETTINGS\n# --------------------------------------------\nDB_CONNECTION=mysql\nDB_HOST=localhost\nDB_DATABASE=null\nDB_USERNAME=null\nDB_PASSWORD=null\nDB_PREFIX=null\nDB_DUMP_PATH='/usr/local/bin'",
      "language": "shell",
      "name": ".env"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "danger",
  "body": "You must create the database yourself if you did a manual installation (meaning you didn't use install.sh, or docker). Snipe-IT does not create the database or database users for you.  [Click here](doc:creating-a-database-and-user) to learn more about creating a database and database user.",
  "title": "IMPORTANT:"
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Setting",
    "h-1": "Notes",
    "0-0": "`DB_CONNECTION`",
    "0-1": "Leave this as `mysql`. Snipe-IT currently only supports MySQL/MariaDB.",
    "1-0": "`DB_HOST`",
    "1-1": "The host for your database. On most installations, you can leave this as `localhost`.",
    "2-0": "`DB_DATABASE`",
    "2-1": "The name of your Snipe-IT database.",
    "3-0": "`DB_USERNAME`",
    "3-1": "The MySQL username you set up to access the database.",
    "4-0": "`DB_PASSWORD`",
    "4-1": "Your database password for the user you specified above.",
    "5-0": "`DB_PREFIX`",
    "5-1": "Only required if you wish to use a prefix for your database tables. (Most installations can leave this set to `null`.)",
    "6-0": "`DB_DUMP_PATH`",
    "6-1": "Path to the directory that contains mysqldump on your machine. **This should point to the directory, not the binary itself.**\n\nThis is often something like `'/usr/bin'` on linux systems. \n\nWindows users should use something like: `'C:\\\\PROGRA~1\\\\MARIAD~1.0\\\\bin'` or `'C:\\\\PROGRA~1\\\\MARIAD~1.1\\\\bin'`, depending your version (note the double-slashes).\n\nIf you're not sure what the path is to mysqldump, linux users can run `which mysqldump` and Windows users can use `cmd /c for %A in (\"C:\\Program Files\\MariaDB 10.1\\bin\") do @echo %~sA` via command line to reveal the path information.",
    "7-0": "`DB_SOCKET`",
    "7-1": "Path to the unix socket if you are connecting via socket instead. This field is optional and should only be used if you are connecting via socket.",
    "8-0": "`DB_PORT`",
    "8-1": "(Optional) If you wish to use a non-standard database port, specify it here."
  },
  "cols": 2,
  "rows": 9
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "REQUIRED: Outgoing Mail Settings"
}
[/block]
Outgoing mail settings are required in order for your Snipe-IT installation to send email. If you do not configure your mail settings, users will not be able to request a password reset if they get locked out, your email alerts for expiring licenses and assets (etc) will not work, and you cannot use asset acceptance/EULA requirements on your system.
[block:code]
{
  "codes": [
    {
      "code": "# --------------------------------------------\n# REQUIRED: OUTGOING MAIL SERVER SETTINGS\n# --------------------------------------------\nMAIL_DRIVER=smtp\nMAIL_HOST=email-smtp.us-west-2.amazonaws.com\nMAIL_PORT=587\nMAIL_USERNAME=YOURUSERNAME\nMAIL_PASSWORD=YOURPASSWORD\nMAIL_ENCRYPTION=null\nMAIL_FROM_ADDR=you@example.com\nMAIL_FROM_NAME=Snipe-IT\nMAIL_REPLYTO_ADDR=you@example.com\nMAIL_REPLYTO_NAME=Snipe-IT\nMAIL_AUTO_EMBED=true\nMAIL_AUTO_EMBED_METHOD=base64",
      "language": "shell",
      "name": ".env"
    }
  ]
}
[/block]
When you've completed the configuration setup and get to the [Pre-Flight & Setup](doc:pre-flight-setup) page, you will be able to test yout mail settings. 
[block:parameters]
{
  "data": {
    "0-0": "`MAIL_DRIVER`",
    "h-0": "Setting",
    "h-1": "Notes",
    "0-1": "Specify the driver you would like to use. On most installations, you can leave this as `smtp`. Other options include `mail` to use the system's PHP mail function, or `sendmail` if you wish to use your server's sendmail. If you do not wish to send any email from the system, you can set this to `log`.",
    "1-0": "`MAIL_HOST`",
    "1-1": "Specify the hostname for your outgoing mail server. Keep in mind that this server must be accessible from the server you're running Snipe-IT on.",
    "2-0": "`MAIL_PORT`",
    "2-1": "Set the port number that your mail server expects to send from. Some common port numbers are:\n\n- `25` for unencrypted connections\n- `587` for encrypted connections",
    "3-0": "`MAIL_USERNAME`",
    "3-1": "Set the username of the authenticated user you'll be sending email as.",
    "4-0": "`MAIL_PASSWORD`",
    "4-1": "Set the password for the authenticated user you'll be sending as.",
    "5-0": "`MAIL_ENCRYPTION`",
    "5-1": "Here you may specify the encryption protocol that should be used when the application sends e-mail messages. A sensible default using the transport layer security protocol should provide great security, however if your server doesn't support TLS or any other encryption (shame!), you can use `null`.",
    "6-0": "`MAIL_FROM_ADDR`",
    "6-1": "Specify an email address that is used globally for all e-mails that are sent by your application.",
    "7-0": "`MAIL_FROM_NAME`",
    "7-1": "Specify the name that should show up in the recipient's inbox when they receive email from your Snipe-IT instance.",
    "8-0": "`MAIL_REPLYTO_ADDR`",
    "9-0": "`MAIL_REPLYTO_NAME`",
    "8-1": "Specify the address that should be the reply:to on emails from your Snipe-IT instance. This can be the same as your `MAIL_FROM_ADDR`, but it is required.",
    "9-1": "Specify the name that should be the reply:to on emails from your Snipe-IT instance. This can be the same as your `MAIL_FROM_NAME `, but it is required.",
    "10-0": "`MAIL_AUTO_EMBED`",
    "11-0": "`MAIL_AUTO_EMBED_METHOD`",
    "10-1": "Whether or not to embed images in emails (via CID or base64) versus linking to them. This can be helpful when your Snipe-IT installation is behind a private network, as employees not currently logged into that network would show broken images.",
    "11-1": "Method that should be used for attaching inline images. Options are `attachment` (for CID) or `base64`."
  },
  "cols": 2,
  "rows": 12
}
[/block]
### GoDaddy Email

If you're using GoDaddy for hosting, you will need to set your mail server to use `relay-hosting.secureserver.net` on port `25`, with `username` and `password` left as null values. See the [GoDaddy relay server documentation](https://www.godaddy.com/help/what-is-the-name-of-my-hosting-accounts-relay-server-953) for more specifics.

### Using Gmail

If you're using Gmail to send your emails, you'll want to use the settings below (in addition to filling out the from address and name in the config file):

[block:parameters]
{
  "data": {
    "0-0": "`driver`",
    "0-1": "`smtp`",
    "1-0": "`host`",
    "1-1": "`smtp.gmail.com`",
    "2-0": "`port`",
    "2-1": "`587`",
    "3-0": "`encryption`",
    "3-1": "`tls`",
    "4-0": "`username`",
    "4-1": "`your_gmail_username`",
    "5-0": "`password`",
    "5-1": "`your_gmail_password`"
  },
  "cols": 2,
  "rows": 6
}
[/block]
Additionally, you may need to tweak a few settings in your Gmail account to handle Google's security that can kick in if Google doesn't recognize the system you're trying to access it through.

- Sign into the Gmail account in a browser
- Go [here](https://www.google.com/settings/security/lesssecureapps) and enable access for "less secure" apps:
- Then go [here](https://accounts.google.com/b/0/DisplayUnlockCaptcha) and click Continue.
- If you're still getting errors, try [this solution on StackOverflow](http://stackoverflow.com/a/26041277/200021).

(More info on sending email through Laravel and Gmail is [available here](http://code.tutsplus.com/tutorials/sending-emails-with-laravel-4-gmail--net-36105), and more info on why Google makes you jump through these hoops is [available here](https://googleonlinesecurity.blogspot.co.uk/2014/04/new-security-measures-will-affect-older.html).)

### If you're still having problems

If you don’t have easy access to a mail server (or you can't get your settings to work for some reason), we suggest signing up for [Mandrill](http://mandrillapp.com).
[block:api-header]
{
  "type": "basic",
  "title": "REQUIRED: Image Library Settings"
}
[/block]

GD Library or Imagemagick are required to generate barcodes for Snipe-IT, and to resize uploaded images associated with assets, asset models, etc. Specify which one you have available on your server.
[block:code]
{
  "codes": [
    {
      "code": "# --------------------------------------------\n# REQUIRED: IMAGE LIBRARY\n# This should be gd or imagick\n# --------------------------------------------\nIMAGE_LIB=gd\n",
      "language": "shell",
      "name": ".env"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "OPTIONAL: Backup Settings"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "# --------------------------------------------\n# OPTIONAL: BACKUP SETTINGS\n# --------------------------------------------\nMAIL_BACKUP_NOTIFICATION_DRIVER=null\nMAIL_BACKUP_NOTIFICATION_ADDRESS=null\nBACKUP_ENV=true\nALLOW_BACKUP_DELETE=false\nALLOW_DATA_PURGE=false",
      "language": "text"
    }
  ]
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Setting",
    "h-1": "Notes",
    "0-0": "`MAIL_BACKUP_NOTIFICATION_DRIVER`",
    "0-1": "This should be the same as your `MAIL_DRIVER` above.",
    "1-0": "`MAIL_BACKUP_NOTIFICATION_ADDRESS`",
    "1-1": "Optional email address to send backup notifications to.",
    "2-0": "`BACKUP_ENV`",
    "2-1": "Whether to backup your `.env` file",
    "3-0": "`ALLOW_BACKUP_DELETE`",
    "3-1": "Enables the option to delete backups in the UI. These backups will normally rotate out, so there isn't usually a need to enable this. Defaults to `false`.",
    "4-0": "`ALLOW_DATA_PURGE`",
    "4-1": "Enabled the option to purge deleted data in the UI. Defaults to `false`."
  },
  "cols": 2,
  "rows": 5
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "OPTIONAL: Session Settings"
}
[/block]
These settings can usually be left as their defaults, however we'll walk through what each of the options do.
[block:code]
{
  "codes": [
    {
      "code": "# --------------------------------------------\n# OPTIONAL: SESSION SETTINGS\n# --------------------------------------------\nSESSION_DRIVER=file\nSESSION_LIFETIME=12000\nEXPIRE_ON_CLOSE=false\nENCRYPT=false\nCOOKIE_NAME=snipeit_session\nCOOKIE_DOMAIN=null\nSECURE_COOKIES=false\nAPI_TOKEN_EXPIRATION_YEARS=15\n",
      "language": "shell",
      "name": ".env"
    }
  ]
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Setting",
    "h-1": "Notes",
    "0-0": "`SESSION_DRIVER`",
    "0-1": "The driver you wish to use for session handling. Supported: `cookie`, `database`, `apc`,\n`memcached`, `redis`. Default is `file`.",
    "2-0": "`EXPIRE_ON_CLOSE`",
    "2-1": "Specify whether or not the logged in session should be expired when the user closes their browser window.",
    "3-0": "`ENCRYPT`",
    "3-1": "Specify whether you wish to use encrypted cookies for your Snipe-IT sessions.",
    "4-0": "`COOKIE_NAME`",
    "4-1": "Unless you're running multiple instances of Snipe-IT, you should be able to leave this as the default. If you are running multiple Snipe-IT installs, you should probably set this to a unique name for each one so that your browser doesn't get sessions confused.",
    "5-0": "`COOKIE_DOMAIN`",
    "5-1": "Specify what domain name Snipe-IT should honor cookies from. This provides enhanced security, and should be set to whatever the domain name is of your Snipe-IT installation if you choose to use it. If you are having problems logging into your Snipe-IT instance, check and make sure this setting is correct.",
    "6-0": "`SECURE_COOKIES`",
    "6-1": "By setting this option to `true`, session cookies will only be sent back to the server if the browser has a HTTPS connection. This will keep the cookie from being sent to you if it can not be done securely. If you are not running your Snipe-IT over SSL, you should leave this as `false`.",
    "7-1": "This sets how long the API tokens should be valid for. The default is 40 years if no value is given, however if you're running 32-bit PHP, you should manually set this to something lower like 15 years, otherwise you may get a 401 Unauthorized error on API requests.",
    "7-0": "`API_TOKEN_EXPIRATION_YEARS`",
    "1-0": "`SESSION_LIFETIME`",
    "1-1": "Specify the time in **minutes** that the session should remain valid."
  },
  "cols": 2,
  "rows": 8
}
[/block]

[block:callout]
{
  "type": "danger",
  "body": "If you are NOT running Snipe-IT over SSL and you enable `SECURE_COOKIES`, your users will not be able to login to the site. Only use this option if you are running Snipe-IT over SSL.",
  "title": "IMPORTANT:"
}
[/block]

[block:api-header]
{
  "title": "Optional: Cache Settings"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "# --------------------------------------------\n# OPTIONAL: CACHE SETTINGS\n# --------------------------------------------\nCACHE_DRIVER=file\nQUEUE_DRIVER=sync\nCACHE_PREFIX=snipeit",
      "language": "text"
    }
  ]
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Setting",
    "h-1": "Default Value",
    "h-2": "Notes",
    "2-2": "When utilizing a RAM based store such as APC or Memcached, there might be other applications utilizing the same cache. So, we'll specify a value to get prefixed to all our keys so we can avoid collisions.",
    "2-0": "`CACHE_PREFIX`",
    "1-0": "`QUEUE_DRIVER`",
    "1-1": "`sync`",
    "0-0": "`CACHE_DRIVER`",
    "0-1": "`file`",
    "0-2": "The driver you wish to use for caching. This is usually `file`. Supported drivers: `apc`, `database`, `memcached`, `redis`, `dynamodb`, `null`."
  },
  "cols": 3,
  "rows": 3
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Optional: Login Throttling"
}
[/block]
Snipe-IT utilizes brute force prevention to prevent attackers from attempting to brute-force logins to your installation. There is no way to disable brute force detection, but you can configure the maximum allowed attempts and the duration a user is locked out when they exceed that number.
[block:parameters]
{
  "data": {
    "0-0": "`LOGIN_MAX_ATTEMPTS`",
    "1-0": "`LOGIN_LOCKOUT_DURATION`",
    "h-0": "Setting",
    "h-1": "Default Value",
    "h-2": "Notes",
    "0-1": "5",
    "1-1": "60",
    "0-2": "The maximum number of failed attempts allowed before the user is throttled.",
    "1-2": "The duration (in seconds) that the user should be blocked from attempting to authenticate again."
  },
  "cols": 3,
  "rows": 2
}
[/block]

[block:api-header]
{
  "title": "Optional: Amazon S3 Settings"
}
[/block]
These should be used if you wish to store your file uploads on Amazon S3. **All of the fields below are required if you want to use this option.** 
[block:code]
{
  "codes": [
    {
      "code": "# --------------------------------------------\n# OPTIONAL: PUBLIC S3 Settings\n# --------------------------------------------\nPUBLIC_AWS_SECRET_ACCESS_KEY=null\nPUBLIC_AWS_ACCESS_KEY_ID=null\nPUBLIC_AWS_DEFAULT_REGION=null\nPUBLIC_AWS_BUCKET=null\nPUBLIC_AWS_URL=null\nPUBLIC_AWS_BUCKET_ROOT=null\n\n# --------------------------------------------\n# OPTIONAL: PRIVATE S3 Settings\n# --------------------------------------------\nPRIVATE_AWS_ACCESS_KEY_ID=null\nPRIVATE_AWS_SECRET_ACCESS_KEY=null\nPRIVATE_AWS_DEFAULT_REGION=null\nPRIVATE_AWS_BUCKET=null\nPRIVATE_AWS_URL=null\nPRIVATE_AWS_BUCKET_ROOT=null",
      "language": "text",
      "name": ".env"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Optional: AWS SES Settings"
}
[/block]
If you want to use Amazon's Simple Email Service instead of regular SMTP, you can fill out the settings below in your `.env` instead of the settings in the mail section.
[block:code]
{
  "codes": [
    {
      "code": "# --------------------------------------------\n# OPTIONAL: AWS SES Settings\n# --------------------------------------------\nAWS_ACCESS_KEY_ID=null\nAWS_SECRET_ACCESS_KEY=null\nAWS_DEFAULT_REGION=null",
      "language": "text",
      "name": ".env"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Optional: Misc"
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Setting",
    "h-1": "Default Value",
    "h-2": "Notes",
    "0-0": "`LOG`",
    "0-1": "`single`",
    "1-1": "`10`",
    "1-0": "`APP_LOG_MAX_FILES`",
    "3-0": "`FILESYSTEM_DISK`",
    "3-1": "`local`",
    "4-0": "`APP_TRUSTED_PROXIES`",
    "4-1": "`192.168.1.1,10.0.0.1`",
    "5-0": "`ALLOW_IFRAMING`",
    "5-1": "`false`",
    "7-0": "`APP_CIPHER`",
    "7-1": "`AES-256-CBC`",
    "8-2": "Include your Google Maps API key here if you'd like Snipe-IT to load maps from Google on your locations and suppliers pages. For more information on setting this up, see our [common issues](doc:common-issues#section-google-maps-not-loading).",
    "8-0": "`GOOGLE_MAPS_API`",
    "5-2": "Set this to true if you need to run Snipe-IT within an iframe. This is an uncommon scenario, so you can leave this out or set it to false in most cases.",
    "7-2": "You should not change this unless you know what you're doing.",
    "3-2": "Snipe-IT only supports local disks at this time, so this setting should be left isn is.",
    "0-2": "Whether to use a single log file, or multiple date-based log files for your app error logs. Set to `daily` for logs broken down into daily files.",
    "1-2": "Max number of daily app log files to retain.",
    "4-2": "Enter your host IP address if you use a reverse proxy.",
    "9-0": "`BACKUP_ENV`",
    "9-1": "`true`",
    "9-2": "Set this to true if you wish to backup your .env file in your Admin > Backups process. Set it to false to disable backing up `.env` files.",
    "10-0": "`LDAP_MEM_LIM`",
    "11-0": "`LDAP_TIME_LIM`",
    "10-1": "`500M`",
    "11-1": "`600`",
    "12-0": "`ENABLE_HSTS`",
    "12-1": "`false`",
    "12-2": "[HTTP Strict Transport Security (HSTS) is a web security policy mechanism](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) that helps to protect websites against man-in-the-middle attacks such as protocol downgrade attacks and cookie hijacking. It allows web servers to declare that web browsers (or other complying user agents) should automatically interact with it using only HTTPS connections, which provide Transport Layer Security (TLS/SSL), unlike the insecure HTTP used alone. \n\nThe HSTS Policy is communicated by the server to the user agent via an HTTPS response header field named \"Strict-Transport-Security\". HSTS Policy specifies a period of time during which the user agent should only access the server in a secure fashion. \n\nWebsites using HSTS often do not accept clear text HTTP, either by rejecting connections over HTTP or systematically redirecting users to HTTPS (though this is not required by the specification). The consequence of this is that a user-agent not capable of doing TLS will not be able to connect to the site.",
    "10-2": "Memory limit for LDAP execution",
    "11-2": "Time limit for LDAP execution",
    "6-2": "Set this to this to true ONLY if you if you can’t make your `APP_URL` match the actual URL of your application, and your hosting environment is secure and not accessible to the outside world. (This can be useful in some situations where proxies are used.)",
    "6-1": "`false`",
    "6-0": "`APP_ALLOW_INSECURE_HOSTS`",
    "2-0": "`LOG_LEVEL`",
    "2-1": "`warning`",
    "2-2": "Level of logging that should be sent to the `storage/logs/laravel.log` file."
  },
  "cols": 3,
  "rows": 13
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "REQUIRED: Set Directory Permissions"
}
[/block]
You’ll need to make sure that the `storage` directory and its subdirectories, as well as the `uploads` directory within `public` are writable by your web server, since caches, log files, and uploaded files get written there. 

The easiest way to handle permissions is to have your non-privileged user that owns your snipe-it project root set as belonging to the same group that the web server runs as.  
[block:code]
{
  "codes": [
    {
      "code": "useradd -g apache snipeit",
      "language": "shell"
    }
  ]
}
[/block]
The above creates a new linux user `snipeit` and adds them to the `apache` group. This is just an example though, and if you have experience running web servers, you probably already know how to manage this.  

For more info on linux users and groups, [click here](https://www.cyberciti.biz/faq/howto-linux-add-user-to-group/).

You should use the minimum permissions available for writing, based on how you’ve got your web server configured. 
[block:code]
{
  "codes": [
    {
      "code": "chown -R snipeit storage public/uploads bootstrap/cache",
      "language": "shell"
    }
  ]
}
[/block]
Next, you'll want to ensure that this user has write permissions to those directories.

On Linux/OS X, you would do something like this:
[block:code]
{
  "codes": [
    {
      "code": "chmod -R 775 storage\nchmod -R 775 public/uploads\nchmod -R 775 bootstrap/cache",
      "language": "shell"
    }
  ]
}
[/block]

For help fixing permissions on IIS, see the [Windows/IIS Installation Guide](doc:windowsiis).

If you still run into a permissions error, you may need to increase the permissions to 775, or twiddle your user/group permissions on your server so that the web server (Apache, IIS, etc) can write to those directories.
[block:callout]
{
  "type": "danger",
  "title": "IMPORTANT:",
  "body": "Make sure the Snipe-IT project directory is not owned by root. Your webserver should be running as your webserver’s user (often apache, nobody, or www-data). But never, ever root. Ever."
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "OPTIONAL: Set Your .htaccess to Redirect to SSL"
}
[/block]
If you are running Snipe-IT over HTTPS and wish to automatically redirect the user to the HTTPS version if they accidentally go to the HTTP version, uncomment the following lines from the `public/.htaccess` file:
[block:code]
{
  "codes": [
    {
      "code": "RewriteCond %{HTTPS} off\nRewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]",
      "language": "c",
      "name": "public/.htaccess"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "danger",
  "body": "If you are NOT running Snipe-IT over SSL and you enable this feature, your users will not be able to access the site. Only use this option if you are running Snipe-IT over SSL.",
  "title": "IMPORTANT:"
}
[/block]