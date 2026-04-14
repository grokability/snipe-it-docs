---
title: LDAP Sync & Login
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: 'Command line tools for LDAP in Snipe-IT:'
  pages:
    - slug: ldap-sync
      title: LDAP Sync
      type: basic
    - slug: disabling-ldap
      title: Disabling LDAP
      type: basic
    - slug: ldap-troubleshooter
      title: LDAP Troubleshooter
      type: basic
    - slug: hosted-ldap-providers
      title: Hosted LDAP Providers
      type: basic
---
<Image align="center" src="https://files.readme.io/0c005ee6efa8dfcb87eca8010998d2ea8d3b91ee181d3c29b49919026479e1a6-frame_generic_light-14.png" />

# Before You Get Started

> 🚧 WARNING ABOUT USERNAMES & SYNCING
>
> Snipe-IT considers the _username_ of a user to be the unique identifier when syncing with LDAP/AD.
>
> If you manually created some users, or imported them via CSV, using a non-email address style username, you are likely to create duplicate users when you subsequently sync with AD, Okta, Azure, etc.
>
> **Make sure you confirm what the username style is in the directory service you are syncing with BEFORE actually syncing for the first time.**

For example, if your manually created or CSV imported usernames look like `jane.smith` (with an `email` value of `jane.smith@yourdomain.com`), you should  confirm that the directory service you're syncing to uses `jane.smith` as a `username` value, OR update the usernames of your users to be consistent with what the directory service will use.

`jane.smith` is not the same as `jane.smith@yourdomain.com`, so you'll end up with duplicate users, one for `jane.smith` and one for `jane.smith@yourdomain.com`.

> ❗️ TAKE A BACKUP
>
> Whenever you're touching data directly via MySQL, you should ALWAYS take a backup FIRST.

# Helpful MySQL Commands

If you've already created your users manually or via CSV import and are either switching to an AD/LDAP system that requires a different username format, we provide some helpful MySQL commands that can hopefully get you sorted. These commands would be run against the Snipe-IT database, either via MySQL command line or using a MySQL GUI tool such as phpMyAdmin, Sequel Ace, or others.

## Update Plain Username to Email Address

You can update a plain username to an email address using the following mysql command:

<Terminal>
  {`
                                          # Update a regular username to append the domain name
                                          $ UPDATE users SET username = CONCAT(username,'@yourdomain.com') WHERE username NOT LIKE '%@%' AND deleted_at IS NULL;
                                          `}
</Terminal>

This will look through the `users` table for any non-deleted records with  `username` fields with a value that is missing an `@` symbol, and then modify that record to be `username@yourdomain.com`.

If you just want to copy user email addresses into their username field, thus changing their login username to be their email address, you can run the following:

<Terminal>
  {`
                                      # Update a regular username to be the same as the user's email address
                                      $ UPDATE users SET username = email where email!='';
                                      `}
</Terminal>

**You should make sure that all of your email addresses are unique before running this command.**

## Rebranding

If you need to change the email address domain for your usernames and email addresses, for example after a rebrand or if your company got acquired, you could run this:

<Terminal>
  {`
                                                    # Update the domain names of email addresses from the old domain to the new one
                                                    $ UPDATE users SET email = REPLACE(email, '@old-domain.com', '@new-domain.com') WHERE email LIKE '%@old-domain.org';

                                                    # Update the username to the updated email address
                                                    $ UPDATE users SET username = email where email!='';
                                                    `}
</Terminal>

<br />

## Changing Email Format

If you need to convert your email addresses (and/or usernames) to a `firstname.lastname@domain.com` format, you can run:

<Terminal>
  {`
                                    # Convert email addresses to be lastname.firstname@yourdomain.com
                                    $ UPDATE users SET email = lower(CONCAT(first_name, '.', last_name,'@yourdomain.com')) WHERE last_name!='';

                                    # Update the username to be the email address
                                    $ UPDATE users SET username = email where email!='';
                                    `}
</Terminal>

## Checking for Duplicates

To check for duplicate usernames for users that have not been soft-deleted:

<Terminal>
  {`
                                # Check for duplicate usernames 
                                $ SELECT id, username, email, first_name, last_name, COUNT(*) FROM users WHERE deleted_at IS NULL GROUP BY email HAVING COUNT(*) > 1;
                                `}
</Terminal>

To return a count of duplicates for all rows for users that have not been soft-deleted:

<Terminal>
  {`
                                # Return a count of duplicates 
                                $ SELECT id, username, email, first_name, last_name, COUNT(*) FROM users WHERE deleted_at IS NULL GROUP BY username;
                                `}
</Terminal>

This will return all usernames with the number of duplicates for each one.

## Hosted LDAP Providers

If you're using a common AD/LDAP hosted directory service such as Google Workspace, Azure/Entra, etc, you'll want to check out **[the documentation on Hosted LDAP Providers](https://snipe-it.readme.io/docs/hosted-ldap-providers)**, as many of them require a few additional steps to integrate with Snipe-IT. 

> 🚧 You must have the `php-ldap` extension installed for LDAP integration to work

The LDAP Sync  functionality will import any users in your LDAP/Active Directory using the LDAP sync (in `People > LDAP`), and will update existing users. It will also allow users to use their LDAP credentials to login to Snipe-IT.

To set up your Snipe-IT installation to be able to use LDAP for user login and import, go to `Admin > Settings` and scroll down to the LDAP settings sections.

**We never, ever write anything to your LDAP server**, and a read-only administrator account can be used for these settings.

# LDAP Login Overview

When you have LDAP enabled and a user tries to login, it will first query your LDAP server with their credentials. If they authenticate successfully with your LDAP server, their local user record will be updated and they will be logged in.

If the user does not authenticate successfully against your LDAP server, their local user is NOT updated, and the system falls back to trying to authenticate them as a local (non-LDAP) account.

# Configuration

Some settings are only used during LDAP Sync, some are only used during LDAP Login, and some settings are used for both. Check the "Used For" column to determine which settings are used for which.

> ❗️ Warning:
>
> All LDAP attribute values **except "LDAP Authentication Query"** _MUST_ be entered in all lowercase.

<Table align={["left","left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Option
      </th>

      <th>
        Example
      </th>

      <th>
        Notes
      </th>

      <th>
        Required
      </th>

      <th>
        Used For
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        LDAP Server
      </td>

      <td>
        `ldap://ldap.example.com`
      </td>

      <td>
        The URL of the LDAP server, beginning with `ldap://` or `ldaps://`
      </td>

      <td>
        Yes
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP Password Sync
      </td>

      <td>
        unchecked
      </td>

      <td>
        If the user has succesfully authenticated before, and the LDAP server is down, this will enable the user to continue to log in.
      </td>

      <td>
        No
      </td>

      <td>
        Login
      </td>
    </tr>

    <tr>
      <td>
        LDAP Permissions Group
      </td>

      <td>
        No Default Group
      </td>

      <td>
        The Permissions Group you want to assign to newly-created users
      </td>

      <td>
        No
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        Active Directory Domain
      </td>

      <td>
        `ad.yourdomain.com`
      </td>

      <td>
        The domain to authenticate your AD against. This is often your company email domain, but not always. We concatenate this with your user's username to execute the authentication, so if your user was janedoe, and your AD domain was mysite.com, we create the User Principal Name by combining them.

        This is only needed for AD (not LDAP) connections.
      </td>

      <td>
        No
      </td>

      <td>
        Login
      </td>
    </tr>

    <tr>
      <td>
        Client-Side TLS key
      </td>

      <td>

      </td>

      <td>
        Almost always only used for Google Secure LDAP (GSuite)
      </td>

      <td>
        No
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        Client-Side TLS Certificate
      </td>

      <td>

      </td>

      <td>
        Almost always only used for Google Secure LDAP (GSuite)
      </td>

      <td>
        No
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        Use TLS
      </td>

      <td>
        unchecked
      </td>

      <td>
        If your LDAP server supports the STARTTLS extension to encrypt a normally-unencrypted connection, check this. Usually it's just better to use `ldaps://` but if you can't do that for some reason, this is a reasonable fallback
      </td>

      <td>
        No
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        Use SSL certificate validation
      </td>

      <td>
        Checked - "Allow invalid SSL certificate"
      </td>

      <td>
        If you use a directory server that does not have a _public_ verifiable TLS certificate, then you should check this box. This is true for _most_ Active Directory servers.
      </td>

      <td>
        No
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP Bind Username
      </td>

      <td>
        `cn=read-only-admin,dc=example,dc=com`
      </td>

      <td>
        Admin username to use to connect to LDAP to search the OU for LDAP import.
      </td>

      <td>
        Yes
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        LDAP Bind Password
      </td>

      <td>
        `password`
      </td>

      <td>
        Password to use when authenticating to LDAP
      </td>

      <td>
        Yes
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        Base Bind DN
      </td>

      <td>
        `dc=example,dc=com`
      </td>

      <td>
        The base where the search for users will be executed.
      </td>

      <td>
        Yes
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP Filter
      </td>

      <td>
        `&(cn=*)`
      </td>

      <td>
        The search filter for the LDAP query.

        For AD filter enabled users using:
        `&(sAMAccountType=805306368)(!(userAccountControl:1.2.840.113556.1.4.803:=2))`
      </td>

      <td>
        Yes
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        LDAP Authentication query
      </td>

      <td>
        `uid=`
      </td>

      <td>
        The LDAP query we should use to search your LDAP users. **THIS IS THE ONLY FIELD THAT SHOULD BE MIXED CASE!**

        AD: Usually `sAMAccountName=`
      </td>

      <td>
        Yes
      </td>

      <td>
        Login
      </td>
    </tr>

    <tr>
      <td>
        LDAP Active Flag
      </td>

      <td>
        `active`
      </td>

      <td>
        Optional flag for disabled user accounts. _WARNING_: if this flag is set, and doesn't exist in your directory, users will not be able to log in!
      </td>

      <td>
        No
      </td>

      <td>
        Sync
      </td>
    </tr>
  </tbody>
</Table>

For an extensive list of Active Directory filters that can help you narrow down the users you sync, check out the [documentation on Microsoft's website](https://social.technet.microsoft.com/wiki/contents/articles/5392.active-directory-ldap-syntax-filters.aspx?Sort=MostRecent).

# Troubleshooting

If you're having trouble, we provide an[ LDAP Troubleshooter](/docs/command-line-utilities) command line tool that should help you figure out where the issues might be.

# Field Mapping for Syncing

<Callout icon="📘" theme="info">
  **Note that in most cases, the value for mapped fields in your LDAP Field Mapping Settings should be lowercase, even if they are actually mixed case in your AD/LDAP**. For example, if your AD/LDAP uses `displayName`, you still want to use `displayname` (lowercased) in your LDAP Field Mapping settings in Snipe-IT.
</Callout>

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Option
      </th>

      <th>
        Common Value
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        LDAP Username Field
      </td>

      <td>
        `uid` or `samaccountname`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Email Field
      </td>

      <td>
        `mail`
      </td>
    </tr>

    <tr>
      <td>
        LDAP First Name Field
      </td>

      <td>
        AD: `givenname`
        LDAP: `cn`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Last Name Field
      </td>

      <td>
        `sn`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Employee Number Field
      </td>

      <td>
        `emp_no`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Department Field
      </td>

      <td>
        `department`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Manager Field
      </td>

      <td>
        `manager`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Phone Field
      </td>

      <td>
        `telephonenumber`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Mobile Number Field (v8.2.2+)
      </td>

      <td>
        `mobile`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Display Name (v8.2.2+)
      </td>

      <td>
        `displayname`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Address Field
      </td>

      <td>
        `streetaddress`
      </td>
    </tr>

    <tr>
      <td>
        LDAP City Field
      </td>

      <td>
        `l`
      </td>
    </tr>

    <tr>
      <td>
        LDAP State/Province Field
      </td>

      <td>
        `st`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Postal Code Field
      </td>

      <td>
        `postalcode`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Country Field
      </td>

      <td>
        `co`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Job Title Field
      </td>

      <td>
        `title`
      </td>
    </tr>

    <tr>
      <td>
        LDAP Location Name
      </td>

      <td>
        `physicaldeliveryofficename`
      </td>
    </tr>
  </tbody>
</Table>

## Testing LDAP Settings

In Snipe-IT `v4.0.10` and higher, there is an easier way to determine if your LDAP settings are correct.

Once you have entered your LDAP settings (in Admin > LDAP/AD), and you have checked the "Enable LDAP" checkbox and saved your settings, you will see two LDAP test buttons at the bottom of your LDAP Settings page.

(Click on the images below for a larger, animated demonstration if they do not play automatically.)

The first checks to make sure your LDAP binding and OU is correct, and we can search your directory. This is necessary for syncing your users via the LDAP Sync utility.

![](https://files.readme.io/fefd001-test-ldap-bind.gif "test-ldap-bind.gif")

The second LDAP test button attempts to actually authenticate with your LDAP server as if you were one of your users logging in, so you will need to provide a valid username and password for an LDAP user account that has permission to bind to your LDAP server. This user does not need to have searching/indexing capabilities.

![](https://files.readme.io/de6c1a4-test-ldap-login.gif "test-ldap-login.gif")

## Using Active Directory

If your LDAP server is an Active Directory server, make sure you check the AD checkbox on your LDAP Settings page (`Admin > LDAP/AD`), and add an Active Directory Domain to your settings.

![](https://files.readme.io/e53cee0-Screen_Shot_2017-10-16_at_10.44.12_AM.png "Screen Shot 2017-10-16 at 10.44.12 AM.png")

Snipe-IT will first check to see if you've set your LDAP server as an AD server, and will then try to use whatever AD Domain you've specified. If you don't add an AD Domain, it will try to guess the user's distinguished name using the email domain you set in your settings.

<br />

## LDAP Command Line Sync

LDAP syncing is available via the GUI and also available via the [LDAP Sync](doc:ldap-sync) command line tool.

> 📘 For Hosted Snipe-IT  Customers
>
> If you need to set up an LDAP sync cron job on the hosted platform, just shoot us an email at [support@snipeitapp.com](mailto:support@snipeitapp.com) and we'll get you sorted. :)

<br />