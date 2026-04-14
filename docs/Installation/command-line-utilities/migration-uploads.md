---
title: Moving Uploads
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
If you decide to use a non-local filesystem to store your uploads in (for example, Amazon's S3 or Rackspace), doing so is pretty straightforward if you're just getting start with Snipe-IT. However if you've been with us a while and were previously using the local filesystem, but you'd like to switch to using a cloud storage provider, we have provided you with a command-line utility that makes that easy.


[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:move-uploads",
      "language": "shell"
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/3362ea9-Screen_Shot_2018-09-29_at_4.48.56_AM.png",
        "Screen Shot 2018-09-29 at 4.48.56 AM.png",
        2120,
        1366,
        "#0a1207"
      ],
      "sizing": "full"
    }
  ]
}
[/block]
This will launch a utility that searches through all of your uploaded files, and will attempt to upload to them to the cloud provider you specified in your `.env` file.

There is an optional `true` flag you can pass to this command that will also remove the local copies of the files that were uploaded.
[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:move-uploads true",
      "language": "php"
    }
  ]
}
[/block]
Proceed with caution! There is no way to undo this command, and you should probably make a backup first. It will ask you to confirm your decision, however there's no backing out if you type `yes`.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/8f361cc-Screen_Shot_2018-09-29_at_4.49.46_AM.png",
        "Screen Shot 2018-09-29 at 4.49.46 AM.png",
        1728,
        686,
        "#1e130f"
      ]
    }
  ]
}
[/block]
The script will check to make sure your current `FILESYSTEM_DISK` is not set to `local` before proceeding. 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5f9d352-Screen_Shot_2018-09-29_at_4.58.10_AM.png",
        "Screen Shot 2018-09-29 at 4.58.10 AM.png",
        1462,
        720,
        "#15110f"
      ]
    }
  ]
}
[/block]