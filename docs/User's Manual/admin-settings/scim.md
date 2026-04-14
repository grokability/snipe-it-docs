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

The Snipe-IT SCIM URL’s will start with `https://your_servername/scim/v2/<something>` - in most SCIM providers, you need to just place that prefix of `https://your_servername/scim/v2` and the SCIM protocol will handle the rest for you.

> ❗️ Snipe-IT can only sync Users, not Groups
>
> Snipe-IT only has built-in mappings for Users, but not yet for the Groups section. Snipe-IT cannot sync Groups via SCIM at this time.

## Fields that Snipe-IT Cannot Handle (yet)

* displayName
* Mobile Phone Number
* Manager

## Unsupported HTTP Verbs

`DELETE` is not supported by the underlying library yet

## All supported mappings into Snipe-IT

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        SCIM Name
      </th>
      <th>
        Snipe-IT Users field
      </th>
      <th>
        Data Type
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
        string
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
        string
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
        string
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
        string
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
        boolean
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
        string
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
        string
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
        string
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
        string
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
        string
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
        string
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
        string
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
        string
      </td>
      <td>
      </td>
    </tr>
    <tr>
      <td>
        (Enterprise Namespace):employeeNumber
      </td>
      <td>
        employee_num
      </td>
      <td>
        string
      </td>
      <td>
      </td>
    </tr>
    <tr>
      <td>
        department
      </td>
      <td>
        (Lookup by name to set department_id)
      </td>
      <td>
        string
      </td>
      <td>
      </td>
    </tr>
  </tbody>
</Table>

## Environment Variables

In your `.env` file, you can specify two new environment values that modify how Snipe-IT's SCIM server works.

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Name
      </th>
      <th>
        Description
      </th>
      <th>
        Default value
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        `SCIM_TRACE`
      </td>
      <td>
        When set to `true`, all SCIM requests and responses will be logged to a `scim.log` file in the storage/logs directory
      </td>
      <td>
        `false`
      </td>
    </tr>
    <tr>
      <td>
        `SCIM_STANDARDS_COMPLIANCE`
      </td>
      <td>
        When set to `true`, Snipe-IT tries to more closely follow the SCIM specifications. Definitely needed for OneLogin.
      </td>
      <td>
        `false`
      </td>
    </tr>
  </tbody>
</Table>