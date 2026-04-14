---
title: Requirements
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
      slug: downloading
      title: Downloading
    - type: basic
      slug: installation-issues
      title: Installation/Upgrading Issues
    - type: basic
      slug: getting-help
      title: Getting Help
---
The requirements for Snipe-IT are fairly standard for a modern web server, and most servers will have most or all of these components already installed. If for some reason you don't have them installed, they are relatively easy to add.

> 📘 NOTE ON SHARED HOSTING:
> 
> If you're installing Snipe-IT on shared hosting, you should have most of these installed already, with the exception of LDAP. LDAP integration may not be possible on shared hosting, depending on your web host. Email your hosting provider's support team to determine if your server meets the requirements to install Snipe-IT.

## General System Requirements

<block>
  <parameters>
    ```json
    {
      "data": {
        "h-0": "Requirement",
        "h-1": "Notes/Installing",
        "0-0": "PHP >= 8.1.0",
        "0-1": "- [Install on Linux](http://php.net/manual/en/install.unix.debian.php)  <br /> - [Install on Windows](https://windows.php.net/download/)",
        "1-0": "PHP Extensions:",
        "1-1": "- [JSON](https://www.php.net/manual/en/json.installation.php) PHP Extension  <br /> - [OpenSSL](http://php.net/manual/en/openssl.installation.php) PHP Extension  <br /> - [PDO](http://php.net/manual/en/pdo.installation.php) PHP Extension  <br /> - [Mbstring](http://php.net/manual/en/mbstring.installation.php) PHP Extension  <br /> - [Tokenizer](http://php.net/manual/en/tokenizer.installation.php) PHP Extension  <br /> - [cURL](http://php.net/manual/en/curl.installation.php) PHP Extension  <br /> - [MySQLi](http://php.net/manual/en/mysqli.installation.php) PHP Extension  <br /> - [LDAP](http://php.net/manual/en/ldap.installation.php) PHP extension (only if using LDAP)  <br /> - [PHPZIP](http://php.net/manual/en/zip.installation.php) PHP extension  <br /> - [Fileinfo](http://php.net/manual/en/fileinfo.installation.php) PHP extension  <br /> - [PHP BCMath](http://php.net/manual/en/book.bc.php) PHP extension  <br /> - [PHP XML](http://php.net/manual/en/xml.installation.php)  PHP extension  <br /> - [PHP Sodium](https://www.php.net/manual/en/sodium.installation.php) PHP Extension  <br /> - [PHP Exif](https://www.php.net/manual/en/exif.setup.php)  PHP Extension",
        "2-0": "MySQL or MariaDB",
        "2-1": "",
        "3-0": "GD Library (>=2.0) or Imagick PHP extension (>=6.3.8)",
        "3-1": "For barcode generation and image resting for image uploads.",
        "4-0": "Notepad++ or another plain-text editor for the editing configuration file",
        "4-1": "The specific text editor doesn't matter, just as long as it doesn't save as rich text or try to convert apostrophes and quotes into curly quotes.",
        "5-0": "Git",
        "5-1": "Highly recommended for easier install/upgrade, but not required."
      },
      "cols": 2,
      "rows": 6,
      "align": [
        "left",
        "left"
      ]
    }
    ```
  </parameters>
</block>

## Requirements Specific to Linux/OSX

| Requirement                                                                                                                                                                     |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Mod Rewrite                                                                                                                                                                     |
| SSH access to the server with an SSH client (like Terminal for mac OS Desktops or [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for Windows Desktops) |

## Requirements Specific to Windows Server

| Requirement                                                                                                                                                                                                      | Notes/Installing                                                                                                                                                                                                                                                                                                                                        |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| IIS                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                                                         |
| IIS URL Rewrite                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                                                         |
| MariaDB 10.0.14 for Windows                                                                                                                                                                                      | - [Install for 64-bit](https://downloads.mariadb.org/interstitial/mariadb-10.0.14/winx64-packages/mariadb-10.0.14-winx64.msi/from/http%3A//mirror.aarnet.edu.au/pub/MariaDB) - [Install for 32-bit](https://downloads.mariadb.org/interstitial/mariadb-10.0.14/win32-packages/mariadb-10.0.14-win32.msi/from/http%3A//mirror.aarnet.edu.au/pub/MariaDB) |
| [PHP Manager for IIS](https://docs.microsoft.com/en-us/iis/application-frameworks/install-and-configure-php-on-iis/using-php-manager-for-iis-to-setup-and-configure-php) (makes managing PHP on IIS much easier) | - first install [Web Platform Installer](https://www.microsoft.com/web/downloads/platform.aspx) - makes managing PHP on IIS much easier                                                                                                                                                                                                                 |
| [Composer 2 install with the shell menus](https://getcomposer.org/Composer-Setup.exe)                                                                                                                            | For v6.x of Snipe-IT, Composer 2 is required.                                                                                                                                                                                                                                                                                                           |
| [Notepad++](http://www.notepad-plus-plus.org/download/v6.6.6.html) for editing files                                                                                                                             |                                                                                                                                                                                                                                                                                                                                                         |