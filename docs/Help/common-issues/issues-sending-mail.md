---
title: Issues Sending Mail
excerpt: >-
  It can be pretty tricky to debug someone else's mail server issues, but here
  are the solutions to a few common issues we've seen users experience. 
deprecated: false
hidden: false
metadata:
  robots: index
next:
  pages:
    - slug: configuration
      title: Configuration
      type: basic
---
## Unable to connect with STARTTLS: stream\_socket\_enable\_crypto(): SSL operation failed with code 1

This usually means the TLS certificate of your mail server is invalid, misconfigured or self-signed. You can try adding this line to your .env:

```
MAIL_TLS_VERIFY_PEER=false
```

Then clear your config cache and try again. If that doesn't work, see <Anchor label="other suggestions posted here" target="_blank" href="https://medium.com/@erlandmuchasaj/starttls-stream-socket-enable-crypto-error-de7dea4e1a">other suggestions posted here</Anchor>.

## Issues with Gmail

Please see the [email configuration documentation](/docs/configuration#using-gmail) for the extra steps needed for configuring email to send through Gmail.