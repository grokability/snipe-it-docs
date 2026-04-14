---
title: Installation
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
[block:api-header]
{
  "type": "basic",
  "title": "Installation Overview"
}
[/block]
Once you have [downloaded Snipe-IT](doc:downloading), you'll need to complete all of the steps in the installation section, in addition to configuring your server. 

That means you will now create an empty MySQL/MariaDB database, customize your configuration file, [install the dependencies with composer](doc:install-dependencies), and then configure your web server. 

Your steps should look something like this:
[block:parameters]
{
  "data": {
    "h-0": "Step",
    "h-1": "Description",
    "h-2": "Est. Time",
    "0-0": "Step 1",
    "0-1": "[Download Snipe-IT](doc:downloading)",
    "0-2": "< 1 minute",
    "1-1": "[Creating a Database and User](doc:creating-a-database-and-user)",
    "1-0": "Step 2",
    "1-2": "< 1 minute",
    "2-1": "[Configure Snipe-IT for your environment](doc:configuration)",
    "2-0": "Step 3",
    "2-2": "< 3 minutes",
    "3-0": "Step 4",
    "3-1": "[Install package dependencies via composer](doc:install-dependencies)",
    "3-2": "< 3 minutes",
    "5-0": "Step 6",
    "5-1": "[Configure your webserver](doc:server-configuration)",
    "5-2": "~10 minutes",
    "4-0": "Step 5",
    "4-1": "[Generate Your App Key](doc:generate-your-app-key)",
    "4-2": "< 1 minute",
    "6-0": "Step 7",
    "6-1": "[Pre-Flight & Setup](doc:pre-flight-setup)",
    "6-2": "< 3 minutes"
  },
  "cols": 3,
  "rows": 7
}
[/block]
Installation should take around twenty minutes or less, if nothing goes wrong, and if you're pretty familiar with web server configuration.

If this all looks too overwhelming for you, we do offer [affordable hosted solutions](https://snipeitapp.com/hosting/) for folks who want to use Snipe-IT but don't know how to run a web server, or don't have time to keep up with updates. Hosted customers also get email support, and assistance with importing data.