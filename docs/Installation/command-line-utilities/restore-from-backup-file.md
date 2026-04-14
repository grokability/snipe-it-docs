---
title: Restore from Backup File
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
  "title": "NOTE:",
  "body": "This command is intended for **official Snipe-IT generated backups ONLY**. If you are trying to restore from a manually generated database and filesystem backups (using PHPMyAdmin, `mysqldump`, etc), this command will not work unless you recreate the structure of the zip file that Snipe-IT generates."
}
[/block]
If you have a previously generated Snipe-IT backup file that you'd like to restore back to (for example, if you did a backup right before a big LDAP sync, and you realized the sync wasn't configured correctly and you need to roll that back), you can use the command-line utility to restore it to a known good state:
[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:restore /full/path/to/your/backup.zip",
      "language": "shell"
    }
  ]
}
[/block]
There are a few additional optional parameters you can also use:
[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:restore /full/path/to/your/backup.zip --force",
      "language": "shell"
    }
  ]
}
[/block]
This will force the restore without asking you to confirm by typing `Yes` after the prompt. 

[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:restore /full/path/to/your/backup.zip --no-progress",
      "language": "shell"
    }
  ]
}
[/block]
This will hide the progress bar in the terminal.

Afterwards, run:
[block:code]
{
  "codes": [
    {
      "code": "php artisan migrate",
      "language": "text"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Assembling a Snipe-IT Compatible Backup File"
}
[/block]
If for some reason you can't get the Snipe-IT-generated backup to work (and for example have to do a manual database dump, etc), the file structure Snipe-IT is expecting in the .zip file you can assemble it yourself:

- SQL file should be at the top level. It can be named anything, but must end in `.sql` and there must only be done.
- You should have a `public/uploads` directory (with subdirectories) and a `storage/private_uploads` directory (with subdirectories).
- Anything else in the zip file will be skipped.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/c08da2e-Screen_Shot_2022-09-27_at_3.34.43_PM.png",
        "Screen Shot 2022-09-27 at 3.34.43 PM.png",
        1220,
        1370,
        "#000000"
      ],
      "sizing": "full"
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/c9fcf73-Screen_Shot_2022-09-27_at_3.34.27_PM.png",
        "Screen Shot 2022-09-27 at 3.34.27 PM.png",
        1212,
        412,
        "#000000"
      ]
    }
  ]
}
[/block]