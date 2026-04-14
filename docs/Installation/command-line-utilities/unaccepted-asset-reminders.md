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

<Terminal>
  {`
      # Send unaccepted assets reminder
    	$ php artisan snipeit:acceptance-reminder
    `}
</Terminal>