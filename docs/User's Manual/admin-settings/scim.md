---
title: SCIM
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
To enable SCIM support, you first need to generate an API key for a Superuser. As a superuser, go to the user menu near the upper-right, and choose "Manage API keys." Click "Create New Token." Copy the token and paste that in as a "Bearer Token" on your SCIM client's configuration pages.

The SCIM client will be able to create users from your directory, and Snipe-IT will try to map every field it can to the appropriate field within Snipe-IT.

The Snipe-IT SCIM URL’s will start with https://your_servername/scim/v2/<something> - in most SCIM providers, you need to just place that prefix of https://your_servername/scim/v2 and the SCIM protocol will handle the rest for you.
[block:callout]
{
  "type": "danger",
  "title": "Snipe-IT can only sync Users, not Groups",
  "body": "Snipe-IT only has built-in mappings for Users, but not yet for the Groups section. Snipe-IT cannot sync Groups via SCIM at this time."
}
[/block]

[block:api-header]
{
  "title": "Fields that Snipe-IT Cannot Handle (yet)"
}
[/block]
 - displayName
 - externalId
 - Mobile Phone Number
 - Manager

[block:api-header]
{
  "title": "Unsupported HTTP Verbs"
}
[/block]
`DELETE` is not supported by the underlying library yet
[block:api-header]
{
  "title": "All supported mappings into Snipe-IT"
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "SCIM Name",
    "h-1": "Snipe-IT Users field",
    "0-0": "userName",
    "0-1": "username",
    "1-0": "givenName",
    "1-1": "First Name",
    "2-0": "familyName",
    "2-1": "Last Name",
    "3-0": "emails.work.value",
    "3-1": "Email",
    "4-0": "active",
    "4-1": "Activated",
    "5-0": "phoneNumbers.work.value",
    "5-1": "Phone",
    "6-0": "addresses.work.streetAddress",
    "6-1": "Address",
    "7-0": "addresses.work.locality",
    "7-1": "City",
    "8-0": "addresses.work.region",
    "8-1": "State",
    "9-0": "addresses.work.postalCode",
    "9-1": "ZIP",
    "10-0": "addresses.work.country",
    "10-1": "Country",
    "11-0": "title",
    "11-1": "jobtitle",
    "12-0": "preferredLanguage",
    "12-1": "locale",
    "13-0": "(Enterprise Namespace):employeeNumber",
    "13-1": "employee_num",
    "14-0": "department",
    "14-1": "(Lookup by name to set department_id)",
    "h-2": "Required?",
    "0-2": "**YES**",
    "1-2": "**YES**",
    "2-2": "",
    "3-2": "",
    "4-2": ""
  },
  "cols": 3,
  "rows": 15
}
[/block]