---
title: Fix Missing Assigned Type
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
In previous versions of Snipe-IT, it was possible to log an asset checkout without including an `assigned_type` value, which could cause a 500 error when trying to view that asset. We have a console command that will allow you to fix that.

<Terminal>
  {` 
          # Fix assigned_to that doesn't include an assigned_type
        	$ php artisan snipeit:assigned-to-fixup
        `}
</Terminal>

with an optional `--debug : Display debugging output` flag for more debugging information.

<Terminal>
  {`
          # Fix assigned_to that doesn't include an assigned_type with additional debugging info
        	$ php artisan snipeit:assigned-to-fixup --debug
        `}
</Terminal>