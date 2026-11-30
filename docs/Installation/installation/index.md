---
title: Installation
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
      slug: requirements
      title: Requirements
    - type: basic
      slug: installation-issues
      title: Installation/Upgrading Issues
    - type: basic
      slug: getting-help
      title: Getting Help
---
The installation instructions provided here are for a production installation of Snipe-IT. If you are a developer looking to contribute to Snipe-IT, please see the [Contributing](doc:contributing) page.

## Installation Overview

Once you have [downloaded Snipe-IT](doc:downloading), you'll need to complete all of the steps in the installation section, in addition to configuring your server.

That means you will now create an empty MySQL/MariaDB database, customize your configuration file, [install the dependencies with composer](doc:install-dependencies), and then configure your web server.

Your steps should look something like this:

| Step   | Description                                                           | Est. Time    |
| :----- | :-------------------------------------------------------------------- | :----------- |
| Step 1 | [Download Snipe-IT](doc:downloading)                                  | < 1 minute  |
| Step 2 | [Creating a Database and User](#create-the-database-and-user)      | < 1 minute  |
| Step 3 | [Configure Snipe-IT for your environment](doc:configuration)          | < 3 minutes |
| Step 4 | [Install package dependencies via composer](doc:install-dependencies) | < 3 minutes |
| Step 5 | [Generate Your App Key](#generate-your-app-key)                    | < 1 minute  |
| Step 6 | [Configure your webserver](doc:server-configuration)                  | ~10 minutes |
| Step 7 | [Pre-Flight & Setup](doc:pre-flight-setup)                            | < 3 minutes |

Installation should take around twenty minutes or less, if nothing goes wrong, and if you're pretty familiar with web server configuration.

If this all looks too overwhelming for you, we do offer [affordable hosted solutions](https://snipeitapp.com/hosting/) for folks who want to use Snipe-IT but don't know how to run a web server, or don't have time to keep up with updates. Hosted customers also get email support, and assistance with importing data.

# Requirements

The requirements for Snipe-IT are fairly standard for a modern web server, and most servers will have most or all of these components already installed. If for some reason you don't have them installed, they are relatively easy to add.

<Callout icon="📘" theme="info">
  ### NOTE ON SHARED HOSTING:

  If you're installing Snipe-IT on shared hosting, you should have most of these installed already, with the exception of LDAP. LDAP integration may not be possible on shared hosting, depending on your web host. Email your hosting provider's support team to determine if your server meets the requirements to install Snipe-IT.
</Callout>

## General System Requirements

<br />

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
        PHP >=8.2.0 \<8.6
      </td>

      <td>
        - <Anchor target="_blank" href="http://php.net/manual/en/install.unix.debian.php">Install on Linux</Anchor>
        - <Anchor target="_blank" href="https://windows.php.net/download/">Install on Windows</Anchor>
      </td>
    </tr>

    <tr>
      <td>
        PHP Extensions:
      </td>

      <td>
        - <Anchor target="_blank" href="https://www.php.net/manual/en/json.installation.php">JSON</Anchor> PHP extension
        - <Anchor target="_blank" href="http://php.net/manual/en/openssl.installation.php">OpenSSL</Anchor> PHP extension
        - <Anchor target="_blank" href="http://php.net/manual/en/pdo.installation.php">PDO</Anchor> PHP extension
        - <Anchor target="_blank" href="http://php.net/manual/en/mbstring.installation.php">Mbstring</Anchor> PHP extension
        - <Anchor target="_blank" href="http://php.net/manual/en/tokenizer.installation.php">Tokenizer</Anchor> PHP extension
        - <Anchor target="_blank" href="http://php.net/manual/en/curl.installation.php">cURL</Anchor> PHP extension
        - <Anchor target="_blank" href="http://php.net/manual/en/mysqli.installation.php">MySQLi</Anchor> PHP extension
        - <Anchor target="_blank" href="http://php.net/manual/en/ldap.installation.php">LDAP</Anchor> PHP extension&#x20;
        - <Anchor target="_blank" href="http://php.net/manual/en/zip.installation.php">PHPZIP</Anchor> PHP extension
        - <Anchor target="_blank" href="http://php.net/manual/en/fileinfo.installation.php">Fileinfo</Anchor> PHP extension
        - <Anchor target="_blank" href="http://php.net/manual/en/book.bc.php">PHP BCMath</Anchor> PHP extension
        - <Anchor target="_blank" href="http://php.net/manual/en/xml.installation.php">PHP XML</Anchor> PHP extension
        - <Anchor target="_blank" href="https://www.php.net/manual/en/sodium.installation.php">PHP Sodium</Anchor> PHP extension
        - <Anchor target="_blank" href="https://www.php.net/manual/en/exif.setup.php">PHP Exif</Anchor> PHP extension
      </td>
    </tr>

    <tr>
      <td>
        MySQL 5.7+ or MariaDB
      </td>

      <td>
        - <Anchor target="_blank" href="https://downloads.mariadb.org/interstitial/mariadb-10.0.14/winx64-packages/mariadb-10.0.14-winx64.msi/from/http%3A//mirror.aarnet.edu.au/pub/MariaDB">Install for 64-bit</Anchor> - <Anchor target="_blank" href="https://downloads.mariadb.org/interstitial/mariadb-10.0.14/win32-packages/mariadb-10.0.14-win32.msi/from/http%3A//mirror.aarnet.edu.au/pub/MariaDB">Install for 32-bit</Anchor>
      </td>
    </tr>

    <tr>
      <td>
        GD Library (>=2.0) or Imagick PHP extension (>=6.3.8)
      </td>

      <td>
        For barcode generation and image resizing for image uploads.
      </td>
    </tr>

    <tr>
      <td>
        Notepad++ or another plain-text editor for the editing configuration file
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
| SSH access to the server with an SSH client (like Terminal for mac OS Desktops or [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for Windows Desktops) |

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
        MariaDB 10.11.11+ for Windows
      </td>

      <td>
        - [Install for 64-bit](https://downloads.mariadb.org/interstitial/mariadb-10.0.14/winx64-packages/mariadb-10.0.14-winx64.msi/from/http%3A//mirror.aarnet.edu.au/pub/MariaDB) - [Install for 32-bit](https://downloads.mariadb.org/interstitial/mariadb-10.0.14/win32-packages/mariadb-10.0.14-win32.msi/from/http%3A//mirror.aarnet.edu.au/pub/MariaDB)
      </td>
    </tr>

    <tr>
      <td>
        [PHP Manager for IIS](https://docs.microsoft.com/en-us/iis/application-frameworks/install-and-configure-php-on-iis/using-php-manager-for-iis-to-setup-and-configure-php) (makes managing PHP on IIS much easier)
      </td>

      <td>
        - first install [Web Platform Installer](https://www.microsoft.com/web/downloads/platform.aspx) - makes managing PHP on IIS much easier
      </td>
    </tr>

    <tr>
      <td>
        [Composer 2 install with the shell menus](https://getcomposer.org/Composer-Setup.exe)
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        [Notepad++](http://www.notepad-plus-plus.org/download/v6.6.6.html)
      </td>

      <td>
        or other plaintext editor for editing the config file
      </td>
    </tr>
  </tbody>
</Table>

# Downloading

Download Snipe-IT for a production installation using Git, a release archive, the Linux installer, or Docker.

If you plan to contribute to Snipe-IT, use the [Contributing](doc:contributing-overview) guide instead.

## 1. Clone with Git (Recommended)

Choose this option if Git is already installed on your server and you want the easiest upgrade path.

```
$ git clone https://github.com/grokability/snipe-it your-folder
```

To update later, run `git pull` in your Snipe-IT installation directory.

## 2. Download the Source Archive

Download the release archive if you prefer to install from a ZIP file instead of cloning the repository.

**Download the [latest release from GitHub](https://github.com/grokability/snipe-it/releases/latest)**.

Unzip the archive into your new Snipe-IT installation directory.

## 3. Download the Installer

Use the installer only on a fresh Linux **CentOS/Red Hat** or **Debian/Ubuntu** system that has no other sites running on it.

> circle-info This installer requires CentOS 6, Ubuntu 14, or later.
>
> If you are using RHEL 7, enable the Extra Packages for Enterprise Linux (EPEL) repository first. EPEL depends on the Red Hat `optional` (`rhel-7-server-optional-rpms`) and `extras` (`rhel-7-server-extras-rpms`) repositories.

```
$ wget https://raw.githubusercontent.com/grokability/snipe-it/master/install.sh
$ chmod 744 install.sh
$ ./install.sh
```

## 4. Use Docker

Use the [Docker guide](doc:docker) if you want to run Snipe-IT in containers.

## File Structure

After you unzip the archive or complete the Git clone, your Snipe-IT installation directory should look similar to this:

<Image src="https://files.readme.io/19274a3-_Users_agianotto_Sites_snipe-it-laravel_snipe-it_public.png" alt="Snipe-IT installation directory showing the public directory" align="center" caption="Use the public directory as your web root." border={true} />


> circle-info Use the highlighted `public` directory as your web root, not the top-level Snipe-IT installation directory.

# Create the database and user

Connect to MySQL or MariaDB as a database administrator:

```bash
mysql -u root -p
```

Create the database and an account for Snipe-IT. Replace the example password with your own.

```sql
CREATE DATABASE snipeit;
SHOW DATABASES;
CREATE USER 'snipe_user'@'localhost' IDENTIFIED BY 'YOUR_DB_PASSWORD_HERE';
GRANT ALL ON snipeit.* TO 'snipe_user'@'localhost';
```

If Snipe-IT connects from another host, replace `localhost` in the account name with that host. In this example, the database settings in your `.env` file are:

```text
DB_DATABASE=snipeit
DB_USERNAME=snipe_user
DB_PASSWORD=YOUR_DB_PASSWORD_HERE
```

Continue to [Env Configuration](doc:configuration) to finish setting up your `.env` file.

# Generate your app key

After you [configure your `.env` file](doc:configuration) and [install the dependencies](doc:install-dependencies), run this command from the Snipe-IT directory:

```bash
php artisan key:generate
```

This sets `APP_KEY` in your `.env` file. Keep a copy of the key somewhere safe, such as a password manager. Snipe-IT needs it to decrypt encrypted database fields.

If your web server is ready, open your Snipe-IT instance in a browser to continue to [Pre-Flight & Setup](doc:pre-flight-setup).
