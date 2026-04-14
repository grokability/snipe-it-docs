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

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Requirement
      </th>

      <th>
        Notes/Installing
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        PHP >= 7.4  \< v8.1.2
      </td>

      <td>
        * [Install on Linux](http://php.net/manual/en/install.unix.debian.php)  
        * [Install on Windows](https://windows.php.net/download/)
      </td>
    </tr>

    <tr>
      <td>
        PHP Extensions:
      </td>

      <td>
        * [JSON](https://www.php.net/manual/pt_BR/json.installation.php)  PHP Extension  
        * [OpenSSL](http://php.net/manual/en/openssl.installation.php)  PHP Extension  
        * [PDO](http://php.net/manual/en/pdo.installation.php)  PHP Extension  
        * [Mbstring](http://php.net/manual/en/mbstring.installation.php)  PHP Extension  
        * [Tokenizer](http://php.net/manual/en/tokenizer.installation.php)  PHP Extension  
        * [cURL](http://php.net/manual/en/curl.installation.php)  PHP Extension  
        * [MySQLi](http://php.net/manual/en/mysqli.installation.php)  PHP Extension  
        * [LDAP](http://php.net/manual/en/ldap.installation.php)  PHP extension (only if using LDAP)  
        * [PHPZIP](http://php.net/manual/en/zip.installation.php)  PHP extension  
        * [Fileinfo](http://php.net/manual/en/fileinfo.installation.php)  PHP extension  
        * [PHP BCMath](http://php.net/manual/en/book.bc.php)  PHP extension  
        * [PHP XML](http://php.net/manual/en/xml.installation.php)   PHP extension  
        * [PHP Sodium](https://www.php.net/manual/en/sodium.installation.php)  PHP Extension  
        * [PHP Exif](https://www.php.net/manual/en/exif.setup.php)   PHP Extension
      </td>
    </tr>

    <tr>
      <td>
        MySQL or MariaDB
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        GD Library (>=2.0) or Imagick PHP extension (>=6.3.8)
      </td>

      <td>
        For barcode generation and image resting for image uploads.
      </td>
    </tr>

    <tr>
      <td>
        [Atom.io](http://atom.io), Notepad++ or another plain-text editor for the editing configuration file
      </td>

      <td>
        The specific text editor doesn't matter, just as long as it doesn't save as rich text or try to convert apostrophes and quotes into curly quotes.
      </td>
    </tr>

    <tr>
      <td>
        Git
      </td>

      <td>
        Highly recommended for easier install/upgrade, but not required.
      </td>
    </tr>
  </tbody>
</Table>

## Requirements Specific to Linux/OSX

| Requirement                                                                                                                                                                     |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Mod Rewrite                                                                                                                                                                     |
| SSH access to the server with an SSH client (like Terminal for mac OS Desktops or [Putty ](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)for Windows Desktops) |

## Requirements Specific to Windows Server

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Requirement
      </th>

      <th>
        Notes/Installing
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        IIS
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        IIS URL Rewrite
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        MariaDB 10.0.14 for Windows
      </td>

      <td>
        * [Install for 64-bit](https://downloads.mariadb.org/interstitial/mariadb-10.0.14/winx64-packages/mariadb-10.0.14-winx64.msi/from/http%3A//mirror.aarnet.edu.au/pub/MariaDB)  
        * [Install for 32-bit](https://downloads.mariadb.org/interstitial/mariadb-10.0.14/win32-packages/mariadb-10.0.14-win32.msi/from/http%3A//mirror.aarnet.edu.au/pub/MariaDB)
      </td>
    </tr>

    <tr>
      <td>
        [PHP Manager for IIS](https://docs.microsoft.com/en-us/iis/application-frameworks/install-and-configure-php-on-iis/using-php-manager-for-iis-to-setup-and-configure-php) (makes managing PHP on IIS much easier)
      </td>

      <td>
        * first install [Web Platform Installer](https://www.microsoft.com/web/downloads/platform.aspx)  
        * makes managing PHP on IIS much easier
      </td>
    </tr>

    <tr>
      <td>
        [Composer 2 install with the shell menus](https://getcomposer.org/Composer-Setup.exe)
      </td>

      <td>
        For v6.x of Snipe-IT, Composer 2 is required.
      </td>
    </tr>

    <tr>
      <td>
        [Notepad++](http://www.notepad-plus-plus.org/download/v6.6.6.html) for editing files
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>
