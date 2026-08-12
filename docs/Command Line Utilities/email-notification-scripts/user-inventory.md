---
title: User Inventory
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
Snipe-IT offers an optional command line utility for sending out emails to your users that have items checked out to them, to remind them of what has been issued to them. This can be useful if your auditing process is a little more information, and you ask your users to self-report whether or not all of their items are still in their possession and in working order.

From the Snipe-IT project root directory, run:

```
# Send current checked-out inventory to all users with an email address 
$ php artisan snipeit:user-inventory
```

![](https://files.readme.io/026b8ba37e63fad86c7675c29f7381fb05283df1cdfa4baf1ba7277ed0eca208-frame_generic_light-19.png)

<br />

Starting in Snipe-IT v8 and higher, admins can send these reports selectively from the People section of the GUI by selecting the users they wish to remind and then selecting the Email List of All Assigned option.
