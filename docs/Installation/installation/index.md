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
| Step 2 | [Creating a Database and User](doc:creating-a-database-and-user)      | < 1 minute  |
| Step 3 | [Configure Snipe-IT for your environment](doc:configuration)          | < 3 minutes |
| Step 4 | [Install package dependencies via composer](doc:install-dependencies) | < 3 minutes |
| Step 5 | [Generate Your App Key](doc:generate-your-app-key)                    | < 1 minute  |
| Step 6 | [Configure your webserver](doc:server-configuration)                  | ~10 minutes |
| Step 7 | [Pre-Flight & Setup](doc:pre-flight-setup)                            | < 3 minutes |

Installation should take around twenty minutes or less, if nothing goes wrong, and if you're pretty familiar with web server configuration.

If this all looks too overwhelming for you, we do offer [affordable hosted solutions](https://snipeitapp.com/hosting/) for folks who want to use Snipe-IT but don't know how to run a web server, or don't have time to keep up with updates. Hosted customers also get email support, and assistance with importing data.