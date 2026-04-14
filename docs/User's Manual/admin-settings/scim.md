---
title: SCIM
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
To enable SCIM support, you first need to generate an API key for a Superuser. As a superuser, go to the user menu near the upper-right, and choose "Manage API keys." Click "Create New Token." Copy the token and paste that in as a "Bearer Token" on your SCIM client's configuration pages.

The SCIM client will be able to create users from your directory, and Snipe-IT will try to map every field it can to the appropriate field within Snipe-IT.

The Snipe-IT SCIM URL’s will start with https\://your\_servername/scim/v2/&lt;something&gt; - in most SCIM providers, you need to just place that prefix of https\://your\_servername/scim/v2 and the SCIM protocol will handle the rest for you.

> ❗️ Snipe-IT can only sync Users, not Groups
>
> Snipe-IT only has built-in mappings for Users, but not yet for the Groups section. Snipe-IT cannot sync Groups via SCIM at this time.

## Fields that Snipe-IT Cannot Handle (yet)

* displayName
* externalId
* Mobile Phone Number
* Manager

## Unsupported HTTP Verbs

`DELETE` is not supported by the underlying library yet

## All supported mappings into Snipe-IT

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        SCIM Name
      </th>

      <th>
        Snipe-IT Users field
      </th>

      <th>
        Required?
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        userName
      </td>

      <td>
        username
      </td>

      <td>
        **YES**
      </td>
    </tr>

    <tr>
      <td>
        givenName
      </td>

      <td>
        First Name
      </td>

      <td>
        **YES**
      </td>
    </tr>

    <tr>
      <td>
        familyName
      </td>

      <td>
        Last Name
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        emails.work.value
      </td>

      <td>
        Email
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        active
      </td>

      <td>
        Activated
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        phoneNumbers.work.value
      </td>

      <td>
        Phone
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        addresses.work.streetAddress
      </td>

      <td>
        Address
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        addresses.work.locality
      </td>

      <td>
        City
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        addresses.work.region
      </td>

      <td>
        State
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        addresses.work.postalCode
      </td>

      <td>
        ZIP
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        addresses.work.country
      </td>

      <td>
        Country
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        title
      </td>

      <td>
        jobtitle
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        preferredLanguage
      </td>

      <td>
        locale
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        (Enterprise Namespace):employeeNumber
      </td>

      <td>
        employee\_num
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        department
      </td>

      <td>
        (Lookup by name to set department\_id)
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>