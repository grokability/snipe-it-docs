---
title: Location Scoping Check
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
If you wish to enable location scoping with Full Multiple Company Support, you can generate a report of any conflicting users, items, etc where the company+location are mismatched so you can manually fix them.

To generate this report, run:

<Terminal>
  {`
                # Check for conflicting items+users+locations for location-scoped company support
            	$ php artisan snipeit:test-locations-fmcs
            `}
</Terminal>

For longer-lived installations with a lot of assets, accessories, locations, users, etc, this can take several minutes.

<Image align="center" className="border" border={true} src="https://files.readme.io/3cba0f7caaf1e70aa4ecdb990102bb33661ba942aa28afa681570bbb0b818c4c-431421988-8f4bd505-30cc-40a8-8447-f42b52acbde6.png" />