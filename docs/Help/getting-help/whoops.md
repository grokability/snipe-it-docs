---
title: '"Whoops!"'
excerpt: 500 error
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
If you're seeing the error "Whoops. Something went wrong" with no other output on the screen and a status code of 500, you'll need to [turn on debug mode](doc:getting-help#section-step-1-enable-debug-mode) or look at the log file in `storage/logs/laravel.log`.



[block:callout]
{
  "type": "danger",
  "title": "In Production?",
  "body": "It's generally not a good idea to enable debugging in a production app. Instead look at the error logs in `storage/logs/laravel.log`."
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/612265d-Screen_Shot_2018-05-16_at_4.14.10_PM.png",
        "Screen Shot 2018-05-16 at 4.14.10 PM.png",
        1808,
        1148,
        "#decdcc"
      ],
      "sizing": "full"
    }
  ]
}
[/block]
There are many reasons why you might trigger a 500 error (misconfigured `.env` file, etc), but we won't be able to help you unless you can provide us with a stacktrace, either by [enabling debug mode](doc:getting-help#section-step-1-enable-debug-mode), or by [looking in your app logs](doc:getting-help#section-step-3-check-your-app-and-server-logs), located at `storage/logs/laravel.log`.

### To enable debug mode:

- Open your `.env` file and change `APP_DEBUG=false` to `APP_DEBUG=true`
- From the command line at your Snipe-IT project root, run `php artisan config:clear`

[block:callout]
{
  "type": "danger",
  "title": "Unpossible!",
  "body": "It is quite literally impossible for us to be able to assist you with a 500 \"Whoops\" error without additional information. The stack trace tells us where the error is occurring, and what might have triggered it."
}
[/block]
When debug is enabled, you'll see a long stack trace on your screen:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5edc6a1-Screen_Shot_2018-05-16_at_4.20.25_PM.png",
        "Screen Shot 2018-05-16 at 4.20.25 PM.png",
        2112,
        1560,
        "#e0d4d3"
      ],
      "sizing": "full"
    }
  ]
}
[/block]
In order to be able to see what's happening on your install (what specific errors you're triggering), we need the entire stack trace from that page, or as much of the app error log as is possible.
[block:callout]
{
  "type": "danger",
  "title": "PASTE ONLY",
  "body": "When opening a Github issue and providing the stack trace, please copy+paste the errors into the Github issue. Do not attach them as files. If you're not familiar with GH Markdown, we'll reformat it for you to make it more readable."
}
[/block]
If for some reason you cannot enable debug but you have access to the app logs, the easiest way to provide us with ONLY the relevant information (which will make it easier for us to troubleshoot your issue), is to **tail the log file and then trigger the error**.
[block:api-header]
{
  "title": "Tailing a Log File on Linux/OSX"
}
[/block]
Type the following into a Linux command line prompt at your Snipe-IT project root:
[block:code]
{
  "codes": [
    {
      "code": "tail -f storage/logs/laravel.log",
      "language": "shell"
    }
  ]
}
[/block]
Then trigger the error again, which would give you output like this:


[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/acc3961-Screen_Shot_2018-05-16_at_4.35.28_PM.png",
        "Screen Shot 2018-05-16 at 4.35.28 PM.png",
        2778,
        1822,
        "#1d1d1d"
      ],
      "sizing": "full"
    }
  ]
}
[/block]
You can then copy and paste that, or you can tail the error log and output the relevant information into a file:
[block:code]
{
  "codes": [
    {
      "code": "tail -f storage/logs/laravel.log > snipe-logfile.txt",
      "language": "text"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Tailing the Log File on IIS:"
}
[/block]
To tail a log file on IIS, you can use Powershell:
[block:code]
{
  "codes": [
    {
      "code": "Get-Content C:\\inetpub\\wwwroot\\snipe-it\\storage\\logs\\laravel.log -Wait",
      "language": "shell"
    }
  ]
}
[/block]
If you're not comfortable with Powershell, see the other options available to Windows users at [this StackOverflow article](https://serverfault.com/questions/7263/convenient-windows-equivalent-to-tail-f-logfile).

Then copy and paste the contents of that file into the Github issue. (Remember, don't attach it, paste it in.) **Be sure to redact any personal or sensitive data before including it in Github.** Information such as database passwords, email passwords, app keys, etc should NEVER be exposed on Github.
[block:callout]
{
  "type": "danger",
  "title": "REMEMBER TO TURN DEBUGGING BACK OFF",
  "body": "**Once your issue is resolved, ALWAYS turn APP_DEBUG back to false, and clear your config cache again**. Leaving debug mode on in a production environment can expose sensitive information about your filesystem and database. Debug should NEVER be left enabled on systems exposed to the outside world."
}
[/block]