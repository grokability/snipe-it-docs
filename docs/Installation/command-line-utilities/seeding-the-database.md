---
title: Seeding the Database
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
  "type": "danger",
  "title": "WARNING",
  "body": "Seeding your database will OVERWRITE ALL OF YOUR DATA. Do NOT run the seeder on a production database unless you want to kiss your data goodbye."
}
[/block]
Snipe-IT comes with a utility to seed the database with some realistic looking data. Common laptops, mobile phones, displays and so on will be loaded into your database.
 
To seed your database, simply run:
[block:code]
{
  "codes": [
    {
      "code": "php artisan db:seed",
      "language": "shell"
    }
  ]
}
[/block]
This can be handy when you first install Snipe-IT so you can get an idea of what a fully populated install would look like.
[block:callout]
{
  "type": "danger",
  "title": "WARNING",
  "body": "Seeding your database will OVERWRITE ALL OF YOUR DATA. Do NOT run the seeder on a production database unless you want to kiss your data goodbye."
}
[/block]