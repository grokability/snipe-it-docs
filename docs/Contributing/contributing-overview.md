---
title: Overview
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
[block:callout]
{
  "type": "warning",
  "title": "The documentation in this section is for developers contributing to the core Snipe-IT package!",
  "body": "Consumers of the API should read the [reference section](/reference) for API documentation."
}
[/block]
Before opening an issue to report a bug or request help, make sure you've checked the [Common Issues](doc:common-issues) and [Getting Help](doc:getting-help) pages.
[block:api-header]
{
  "type": "basic",
  "title": "Developing on Snipe-IT"
}
[/block]

[block:callout]
{
  "type": "info",
  "title": "New to Contributing?",
  "body": "That's fine! Lots of the contributors to Snipe-IT are first-timers. If you're a little confused on how to get started, be sure to check out [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/) for an overview of good habits, and the [Github documentation on how to create a Pull Request](https://help.github.com/articles/creating-a-pull-request/) for the technical bits.\n\nIt can be scary at first, but don't worry - you'll do fine."
}
[/block]
Please submit all pull requests to the snipe/snipe-it repository in the `develop` branch!

As you're working on bug-fixes or features, please break them out into their own feature branches and open the pull request against your feature branch. It makes it much easier to decipher down the road, as you open multiple pull requests over time, and makes it much easier for us to approve pull requests quickly.

If you don't have a feature in mind, but would like to contribute back to the project, check out the open issues and see if there are any you can tackle.

If you have a feature in mind that hasn't been asked for in Github Issues, please open an issue so that we can discuss how it should work so that it will benefit the entire community.

[block:api-header]
{
  "type": "basic",
  "title": "Setting Up a Dev Installation"
}
[/block]
The only real difference in setting Snipe-IT up for local development versus setting it up for production usage is the .env configuration files.

You’ll want to make sure you have the configuration files updated for whichever environment you’re in, which will most likely be local.

If your development, staging and production sites all run on the same server (which is generally a terrible idea), see this example of how to configure the app using environmental variables.


[block:api-header]
{
  "type": "basic",
  "title": "Set up the debugbar"
}
[/block]
In dev mode, we use the fabulous Laravel Debugbar by barryvdh.

The profiler is enabled by default if you have debug set to true in your .env file. You certainly don’t have to use it, but it’s pretty handy for troubleshooting queries, seeing how much memory your pages are using, making sure your code isn't introducing n+1 queries, etc.
[block:api-header]
{
  "type": "basic",
  "title": "Database Considerations"
}
[/block]
Always make sure you're eager loading queries where possible, to avoid "N+1 query" issues with large data sets. The debugbar at the bottom of your development installation will show you the number of queries you're executing, which should alert you to any issues.
[block:api-header]
{
  "type": "basic",
  "title": "Purging the autoloader"
}
[/block]
If you’re doing any development on this, make sure you purge the auto-loader if you see any errors stating the new model you created can’t be found, etc, otherwise your new models won’t be grokked.

`php composer.phar dump`
[block:api-header]
{
  "type": "basic",
  "title": "Localization Support"
}
[/block]
When developing on Snipe-IT, please always use language strings (`trans('path/to/file.string')`) instead of regular text on any user-facing text, so that we can easily extend your changes out to the translation community.

You do not need to provide translated strings for all of the languages we support, only English (app/lang/en). We use CrowdIn for translation management by native speakers, so you only need to provide English strings. More info on translations  available on the [Translations](doc:translations) page.


[block:api-header]
{
  "type": "basic",
  "title": "Testing"
}
[/block]
We use Codeception and PHPUnit for acceptance and unit testing. To run Codeception tests, you'll need the PhantomJS node module installed. Start PhantomJS like this:

```
node_modules/.bin/phantomjs --webdriver=4444 --ignore-ssl-errors=true
```

Then you can run your Codeception tests in a separate SSH terminal, by running:

```
./vendor/bin/codecept run
```

in your project root.
[block:api-header]
{
  "type": "basic",
  "title": "Contributor Code of Conduct"
}
[/block]
Please note that this project is released with a Contributor Code of Conduct. By participating in this project you agree to abide by its terms. See the source on Github to read the current version of the Code of Conduct.