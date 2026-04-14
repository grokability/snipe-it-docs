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

<HTMLBlock>{`
<table style="width: 100%; border-collapse: collapse;">
<thead>
<tr>
  <th style="border: 1px solid #ddd; padding: 8px;">Requirement</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Notes/Installing</th>
</tr>
</thead>
<tbody>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>PHP &gt;= 8.1.0</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><ul>
<li><a href="http://php.net/manual/en/install.unix.debian.php">Install on Linux</a>  <br /> - <a href="https://windows.php.net/download/">Install on Windows</a></li>
</ul>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>PHP Extensions:</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><ul>
<li><a href="https://www.php.net/manual/pt_BR/json.installation.php">JSON</a> PHP Extension  <br /> - <a href="http://php.net/manual/en/openssl.installation.php">OpenSSL</a> PHP Extension  <br /> - <a href="http://php.net/manual/en/pdo.installation.php">PDO</a> PHP Extension  <br /> - <a href="http://php.net/manual/en/mbstring.installation.php">Mbstring</a> PHP Extension  <br /> - <a href="http://php.net/manual/en/tokenizer.installation.php">Tokenizer</a> PHP Extension  <br /> - <a href="http://php.net/manual/en/curl.installation.php">cURL</a> PHP Extension  <br /> - <a href="http://php.net/manual/en/mysqli.installation.php">MySQLi</a> PHP Extension  <br /> - <a href="http://php.net/manual/en/ldap.installation.php">LDAP</a> PHP extension (only if using LDAP)  <br /> - <a href="http://php.net/manual/en/zip.installation.php">PHPZIP</a> PHP extension  <br /> - <a href="http://php.net/manual/en/fileinfo.installation.php">Fileinfo</a> PHP extension  <br /> - <a href="http://php.net/manual/en/book.bc.php">PHP BCMath</a> PHP extension  <br /> - <a href="http://php.net/manual/en/xml.installation.php">PHP XML</a>  PHP extension  <br /> - <a href="https://www.php.net/manual/en/sodium.installation.php">PHP Sodium</a> PHP Extension  <br /> - <a href="https://www.php.net/manual/en/exif.setup.php">PHP Exif</a>  PHP Extension</li>
</ul>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>MySQL or MariaDB</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"></td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>GD Library (&gt;=2.0) or Imagick PHP extension (&gt;=6.3.8)</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>For barcode generation and image resting for image uploads.</p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><a href="http://atom.io">Atom.io</a>, Notepad++ or another plain-text editor for the editing configuration file</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>The specific text editor doesn&#39;t matter, just as long as it doesn&#39;t save as rich text or try to convert apostrophes and quotes into curly quotes.</p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Git</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Highly recommended for easier install/upgrade, but not required.</p>
</td>
</tr>
</tbody>
</table>
`}</HTMLBlock>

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