---
title: What's New in v3
author: snipe
hidden: true
published_at: '2016-04-13T20:53:53.878Z'
---
It's been a long time coming, but snipe-IT v3 is almost here. It's our biggest update yet (by far!), and we're excited to let you know what you can expect!

> ❗️ PHP 5.5.9 OR GREATER REQUIRED
>
> This upgrade requires PHP version 5.5.9 or higher. It will not work with older versions of PHP. PHP 5.5.9 was [released in February 2014](http://php.net/ChangeLog-5.php#5.5.9).

## User's Manual

Thanks to the awesome folks at Readme.io, we have a a new installation manual (this site) and a [new user's manual](https://snipe-it-manual.readme.io). These new manuals are versioned, so we should be able to better support older versions moving forward.

We're still working on building out the User's Manual, but we're glad to finally be able to separate the two, since non-tech end-users don't really need to be scared off by all the installation tech-speak.

## Demo!

The v3 branch has been added to the main repo, and I encourage those if you who are more adventurous to pull it down and start playing with it.

You can view the demo at [https://demo.snipeitapp.com.](https://demo.snipeitapp.com.)

Admin login is `admin`, password is `password`.

If you'd like to try upgrading your existing Snipe-IT installation to the upcoming v3, check out the [upgrade documentation](https://snipe-it.readme.io/docs/upgrading). Check the [releases page](https://github.com/snipe/snipe-it/releases) for the latest v3-alpha version.

## New Features

## New Look!

First of all, v3 features a brand new interface which is much more compact. Huge parts of Snipe-IT involve viewing very wide screens of data (asset listing, etc), so the we're hoping the compacted sidenav will help folks on smaller screens.

![2560](https://files.readme.io/TRcX6ZOTviNXDsZkCMTG_56a94712-dbca-11e5-8c4c-a3f4a0b1f429.png "56a94712-dbca-11e5-8c4c-a3f4a0b1f429.png")

The new look also comes with a snazzy color picker to let you customize your header color, and that color will also modify the color of your primary buttons and navigation "active" highlights.

## New Components Section

Now you can create components, like RAM, HDD, etc, and assign them to assets.

## Minimum Quantity for Accessories, Consumables, and Components

If you choose to use the new minimum restriction, you'll see a notification when you login when your stock is getting low.

![2544](https://files.readme.io/6TGq8PeET0e2dfiuqbsQ_d421ed86-e5b9-11e5-9a4b-39f91bd9f4f4.png "d421ed86-e5b9-11e5-9a4b-39f91bd9f4f4.png")

You'll also get an **email alert** when inventory drops below minimum thresholds, if you have alerts enabled. (You can now find the thresholds for inventory alerts and expiration alerts in your Settings panel.)

## Asset Tag Search

There is now a search bar in the top nav that lets you search for an asset by asset tag. This should integrate nicely with 2D barcode scanners. (We're still trying to work out how to handle focus intelligently without stealing cursor focus from other forms within the system.) Look for bulk barcode actions in the future (bulk scan checkin, etc).

## Better In-Context Help

We're working on ways to provide additional information to new users without cluttering up the UI. For example, clicking on the orange question mark in Accessories:

<img width="1031" alt="screen shot 2016-02-25 at 5 11 46 pm" src="https://cloud.githubusercontent.com/assets/197404/13340158/0682e0b8-dbe3-11e5-804d-5e6b0f7090c7.png" />

Would pop out contextual help:

<img width="1032" alt="screen shot 2016-02-25 at 5 11 55 pm" src="https://cloud.githubusercontent.com/assets/197404/13340160/0b19f580-dbe3-11e5-82ec-ba24e39e822e.png" />

## Language is now selectable in Settings, and on a User-level

You can now set a default language for the app, and users can override your selection with their own language selection.

<img width="1190" alt="screen shot 2016-03-10 at 2 28 02 pm" src="https://cloud.githubusercontent.com/assets/197404/13686857/c251a740-e6cc-11e5-8ce1-17156a396f4e.png" />

## Better Label Printing

Printing labels has always been a little rockier than it should be in Snipe-IT. We now allow you to adjust your own label sizes, and new labels can have both 2D and 3D barcodes on them:

![514](https://files.readme.io/MZQiNVvdROu3TgYlgIEQ_Screen%20Shot%202016-05-19%20at%207.52.51%20PM.png "Screen Shot 2016-05-19 at 7.52.51 PM.png")

## Preview of User Assets During Checkout

If a user you're trying to check an asset out to already has assets assigned, a new side-box will appear when you select their name from the dropdown list on checkout.

![2168](https://files.readme.io/E0GMK2hTJKTMFO5TWGDg_8c6614ba-eb25-11e5-8669-faf3e4a0bd5f.png "8c6614ba-eb25-11e5-8669-faf3e4a0bd5f.png")

## LDAP Improvements

LDAP import now updates existing users, versus the previous behavior of skipping existing users and only importing new users.

![2156](https://files.readme.io/7OGUNAQT4i88IOdfh8OW_8c03a94e-e0b0-11e5-8f01-cbdeac3952f7.png "8c03a94e-e0b0-11e5-8f01-cbdeac3952f7.png")

## Allow Multiple Email Addresses for Alerts

Previously, if you wanted your email alerts to go to more than one person, you'd need to set up a distribution list. In v3, you're able to enter multiple email addresses, separated by commas.

![1062](https://files.readme.io/4O9Dj0cBTeqJbBXGU3G1_multiple-emails.png "multiple-emails.png")

## Additional Validation Types in Custom Fields

We've given you a few more options to choose from for the type of validation you need to have done on your custom fields.

![1800](https://files.readme.io/Bs7Q9K6ySFK9c1m8oC7r_9f2cd602-f038-11e5-9676-67def7157811.png "9f2cd602-f038-11e5-9676-67def7157811.png")

## Re-Ordering Custom Fields

You can now drag and drop reorder your custom fields. Editing is coming soon!

## Importing Custom Fields

You can now import an asset's existing custom fields in your asset import. Check here for [updated documentation on importing assets](https://snipe-it-manual.readme.io/v3.0/docs/importing-assets), and be sure to check out the new section on [importing custom fields](https://snipe-it-manual.readme.io/v3.0/docs/importing-assets#importing-custom-fields).

## Bulk Checkin-and-Delete-Users

You can now bulk delete users and check in all of their assets, licenses, etc, and checkin-and-delete on individual user views.

![2154](https://files.readme.io/7G6ZJef6SS6KPIFCfFOU_Screen%20Shot%202016-05-20%20at%2012.41.31%20AM.png "Screen Shot 2016-05-20 at 12.41.31 AM.png")

![2378](https://files.readme.io/wuuIVEt7SimZIyoS7Yow_Screen%20Shot%202016-05-20%20at%2012.44.00%20AM.png "Screen Shot 2016-05-20 at 12.44.00 AM.png")

## Purge Deleted Data

You can now purge soft-deleted data either via the command line utility, or through the admin Settings panel.

![1624](https://files.readme.io/DQxUuNy0Q0iGIAHY0ihq_Screen%20Shot%202016-04-19%20at%204.42.07%20AM.png "Screen Shot 2016-04-19 at 4.42.07 AM.png")

You can read more about that in the [Purging Soft-Deletes documentation](doc:purging-soft-deletes).

## Technical Changes

> 📘 NERDS ONLY!
>
> The following changes are only important to developers and administrators in charge of managing the server set-up of their Snipe-IT instance,

## Laravel 5.2

We've upgraded to Laravel 5.2, which won't matter to those of you who aren't devs, but for those that are, you'll know that it opens a lot more doors for cleaner code and more straightforward things like authentication and authorization.

## Bye-bye Sentry

We're moving away from Catalyst's Sentry package, and switching to use Laravel 5's built-in goodies, now that they support the concept of authentication AND authorization. This is a massive rewrite, and I'll need all the help I can get from users who have a disposable test environment set up who can help me not only test installations, but upgrades.

## Better Migrations

I've gone back through and revamped some of the migrations and DB actions to hopefully allow Snipe-IT to once again run on PgSQL and other non-MySQL RDMS. That may not happen in v3, but we're working towards it for upcoming releases.

## New .env Configuration

This will come as a relief to those of you who upgrade often. Laravel 5 introduces the Rails-esque `.env` file to handle all configuration variables. This takes your configuration values out of the php files, which should make upgrading (and using the docker solution) much easier. Your initial upgrade to 3.* will be a little more hassle than usual as you have to copy over your config variables from a few different files into the .env file, but every upgrade that comes after should be much simpler.

## Setup Wizard (sort of)

You're still going to have to deal with composer, but I've added a pre-flight check and a web-based setup so that as long as composer is installed and you have valid database credentials (and a web server, of course), you should be able to fill in a few form details and get started. It's not flawless yet, and it's certainly not as easy to set up as, say, a wordpress site, but it's a start for more nooby folks that want to use Snipe-IT.

## Nicer Seeding

We've switched to using Model Factories for testing AND for seeding, so this should make seeding your database faster and more error-proof.

## Command Line Add-User

We've had a few circumstances where a user has managed to lock themselves out of the admin with no way to get their password back (no working email, etc). We've introduced a new command line tool that will allow you to create a new user that way, to handle those circumstances.

Check out the documentation on that [here](doc:adding-a-user).

#### BDD/Unit Tests

While I haven't finished ALL of the current tests, we're requiring new pull requests to include unit/BDD tests where applicable. I'll be expanding the contributor documentation to explain what testing framework we're using, and so on.

#### New Model Validation

We're using a new method to validate models which will hopefully prevent the pesky error that seems to always come back, where updating a thing throws an error that it already exists. We have model level validation done right this time, and are using Laravel 5's new FormRequest validation for form field validation.

#### Searchable Code-Level Documentation

While we still have a ways to go, we're working on better documenting the code and have made the [generated documentation available](http://snipe.github.io/snipe-it-devdocs). We've got most of the controllers documented at this point, but are still working on the models, service providers, helpers and middleware.

![screen shot 2016-04-07 at 1 55 27 pm](https://cloud.githubusercontent.com/assets/197404/14366618/86fc8888-fcc8-11e5-92d8-5b5a860d3a15.png)

**Changelog**

* added: 
* added: