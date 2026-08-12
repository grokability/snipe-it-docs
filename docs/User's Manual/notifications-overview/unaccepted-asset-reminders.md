---
title: Unaccepted Asset Reminders
excerpt: Re-send notifications to users who have not yet accepted their items
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
To re-send emails to all users who have not yet [accepted their items](/docs/requiring-acceptance), run the following command from your Snipe-IT directory:

<br />

```
# Send unaccepted assets reminder
$ php artisan snipeit:acceptance-reminder
```

![](https://files.readme.io/9d712d91f7de222e7012428f801e61944297451e240f13daaca3e3b8cb304ccc-frame_generic_light-18.png)

You can also optionally manually send a reminder from the user detail page.

![](https://files.readme.io/6bdb0f6bbb658cf438831d86a83f7acbe95de85f7da045e334e521f924a769ee-frame_generic_light-21.png)
