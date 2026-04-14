---
title: LDAP Sync & Login
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: 'Command line tools for LDAP in Snipe-IT:'
  pages:
    - type: basic
      slug: '-hosted-ldap-providers'
      title: '- Hosted LDAP Providers'
    - type: basic
      slug: ldap-sync
      title: LDAP Sync
    - type: basic
      slug: disabling-ldap
      title: Disabling LDAP
---
> 🚧 WARNING ABOUT USERNAMES & SYNCING
> 
> Snipe-IT considers the _username_ of a user to be the unique identifier when syncing with LDAP/AD. 
> 
> If you manually created some users, or imported them via CSV, using a non-email address style username, you are likely to create duplicate users when you subsequently sync with AD, Okta, Azure, etc. 
> 
> **Make sure you confirm what the username style is in the directory service you are syncing with BEFORE actually syncing for the first time. **

For example, if your manually created or CSV imported usernames look like `jane.smith` (with an `email` value of `jane.smith@yourdomain.com`), you should  confirm that the directory service you're syncing to uses `jane.smith` as a `username` value, OR update the usernames of your users to be consistent with what the directory service will use.

`jane.smith` is not the same as `jane.smith@yourdomain.com`, so you'll end up with duplicate users, one for `jane.smith` and one for `jane.smith@yourdomain.com`.

> ❗️ TAKE A BACKUP
> 
> Whenever you're touching data directly via MySQL, you should ALWAYS take a backup FIRST.

If you've already created your users manually or via CSV import, you can update a plain username to an email address using the following mysql command:

```sql
UPDATE users SET username = CONCAT(username,'@yourdomain.com') WHERE username NOT LIKE '%@%' AND deleted_at IS NULL;
```

This will look through the `users` table for any non-deleted records with  `username` fields with a value that is missing an `@` symbol, and then modify that record to be `username@yourdomain.com`.

If you just want to copy user email addresses into their username field, thus changing their login username to be their email address, you can run the following:

```text
UPDATE `users` SET `username` = `email` where email!='';
```

**You should make sure that all of your email addresses are unique before running this command. **

## Rebranding

If you need to change the email address domain for your usernames and email addresses, for example after a rebrand or if your company got acquired, you could run this:

```sql
UPDATE `users` SET `email` = REPLACE(email, '@old-domain.com', '@new-domain.com') WHERE `email` LIKE '%@old-domain.org';
UPDATE `users` SET `username` = `email` where email!='';
```

## Changing Email Format

If you need to convert your email addresses (and/or usernames) to a `firstname.lastname@domain.com` format, you can run:

```sql
UPDATE `users` SET `email` = lower(CONCAT(first_name, '.', last_name,'@yourdomain.com')) WHERE `last_name`!='';
UPDATE `users` SET `username` = `email` where email!='';
```

## Checking for Duplicates

To check for duplicate usernames for users that have not been soft-deleted:

```sql SQL
SELECT id, username, email, first_name, last_name, COUNT(*) FROM users WHERE deleted_at IS NULL GROUP BY email HAVING COUNT(*) > 1;
```

To return a count of duplicates for all rows for users that have not been soft-deleted:

```sql
SELECT id, username, email, first_name, last_name, COUNT(*) FROM users WHERE deleted_at IS NULL GROUP BY username;
```

This will return all usernames with the number of duplicates for each one.

> 🚧 You must have the `php-ldap` extension installed for LDAP integration to work

The LDAP functionality will import any users in your LDAP/Active Directory using the LDAP sync (in People > LDAP), and will update existing users. It will also allow users to use their LDAP credentials to login to Snipe-IT. 

To set up your Snipe-IT installation to be able to use LDAP for user login and import, go to `Admin > Settings` and scroll down to the LDAP settings sections.

**We never, ever write anything to your LDAP server**, and a read-only administrator account can be used for these settings. 

## LDAP Login Overview

When you have LDAP enabled and a user tries to login, it will first query your LDAP server with their credentials. If they authenticate successfully with your LDAP server, their local user record will be updated and they will be logged in.

If the user does not authenticate successfully against your LDAP server, their local user is NOT updated, and the system falls back to trying to authenticate them as a local (non-LDAP) account. 

## Configuration

Some settings are only used during LDAP Sync, some are only used during LDAP Login, and some settings are used for both. Check the "Used For" column to determine which settings are used for which.

> ❗️ Warning:
> 
> All LDAP attribute values **except "LDAP Authentication Query"** _MUST_ be entered in all lowercase.

[block:parameters]
{
  "data": {
    "h-0": "Option",
    "h-1": "Example",
    "h-2": "Notes",
    "h-3": "Required",
    "h-4": "Used For",
    "0-0": "LDAP Server",
    "0-1": "`ldap://ldap.example.com`",
    "0-2": "The URL of the LDAP server, beginning with `ldap://` or `ldaps://`",
    "0-3": "Yes",
    "0-4": "All",
    "1-0": "LDAP Password Sync",
    "1-1": "unchecked",
    "1-2": "If the user has succesfully authenticated before, and the LDAP server is down, this will enable the user to continue to log in.",
    "1-3": "No",
    "1-4": "Login",
    "2-0": "LDAP Permissions Group",
    "2-1": "No Default Group",
    "2-2": "The Permissions Group you want to assign to newly-created users",
    "2-3": "No",
    "2-4": "All",
    "3-0": "Active Directory Domain",
    "3-1": "`ad.yourdomain.com`",
    "3-2": "The domain to authenticate your AD against. This is often your company email domain, but not always. We concatenate this with your user's username to execute the authentication, so if your user was janedoe, and your AD domain was mysite.com, we create the User Principal Name by combining them.  \n  \nThis is only needed for AD (not LDAP) connections.",
    "3-3": "No",
    "3-4": "Login",
    "4-0": "Client-Side TLS key",
    "4-1": "",
    "4-2": "Almost always only used for Google Secure LDAP (GSuite)",
    "4-3": "No",
    "4-4": "Sync",
    "5-0": "Client-Side TLS Certificate",
    "5-1": "",
    "5-2": "Almost always only used for Google Secure LDAP (GSuite)",
    "5-3": "No",
    "5-4": "Sync",
    "6-0": "Use TLS",
    "6-1": "unchecked",
    "6-2": "If your LDAP server supports the STARTTLS extension to encrypt a normally-unencrypted connection, check this. Usually it's just better to use ldaps:// but if you can't do that for some reason, this is a reasonable fallback",
    "6-3": "No",
    "6-4": "All",
    "7-0": "Use SSL certificate validation",
    "7-1": "Checked - \"Allow invalid SSL certificate\"",
    "7-2": "If you use a directory server that does not have a _public_ verifiable TLS certificate, then you should check this box. This is true for _most_ Active Directory servers.",
    "7-3": "No",
    "7-4": "All",
    "8-0": "LDAP Bind Username",
    "8-1": "`cn=read-only-admin,dc=example,dc=com`",
    "8-2": "Admin username to use to connect to LDAP to search the OU for LDAP import.",
    "8-3": "Yes",
    "8-4": "Sync",
    "9-0": "LDAP Bind Password",
    "9-1": "`password`",
    "9-2": "Password to use when authenticating to LDAP",
    "9-3": "Yes",
    "9-4": "Sync",
    "10-0": "Base Bind DN",
    "10-1": "`dc=example,dc=com`",
    "10-2": "The base where the search for users will be executed.",
    "10-3": "Yes",
    "10-4": "All",
    "11-0": "LDAP Filter",
    "11-1": "`&(cn=*)`",
    "11-2": "The search filter for the LDAP query.  \n  \nFor AD filter enabled users using:  \n&(sAMAccountType=805306368)(!(userAccountControl:1.2.840.113556.1.4.803:=2))  \n  \n**This should EXCLUDE the  final enclosing parentheses.** For example, `&(cn=*)`, NOT `(&(cn=*))`.",
    "11-3": "Yes",
    "11-4": "Sync",
    "12-0": "Username Field",
    "12-1": "`uid`",
    "12-2": "The name of the field in your LDAP that you want to use for Snipe-IT username.  \n  \nAD: usually `samaccountname`  \nLDAP: usually `uid`",
    "12-3": "Yes",
    "12-4": "All",
    "13-0": "Last Name",
    "13-1": "`sn`",
    "13-2": "The name of the field in your LDAP to use for last name. This is often `sn` (for surname).",
    "13-3": "Yes",
    "13-4": "All",
    "14-0": "LDAP First Name",
    "14-1": "`cn`",
    "14-2": "The name of the field in your LDAP to use for first name.  \n  \nAD: Usually `givenname`  \nLDAP: Usually `cn`",
    "14-3": "Yes",
    "14-4": "All",
    "15-0": "LDAP Authentication query",
    "15-1": "`uid=`",
    "15-2": "The LDAP query we should use to search your LDAP users. **THIS IS THE ONLY FIELD THAT SHOULD BE MIXED CASE!**  \n  \nAD: Usually `sAMAccountName=`",
    "15-3": "Yes",
    "15-4": "Login",
    "16-0": "LDAP Version",
    "16-1": "`3`",
    "16-2": "Version of LDAP. This is usually going to be `3`",
    "16-3": "Yes",
    "16-4": "All",
    "17-0": "LDAP Active Flag",
    "17-1": "`active`",
    "17-2": "Optional flag for disabled user accounts. _WARNING_: if this flag is set, and doesn't exist in your directory, users will not be able to log in!",
    "17-3": "No",
    "17-4": "Sync",
    "18-0": "LDAP Employee Number",
    "18-1": "`emp_no`",
    "18-2": "Only necessary if you use a field in LDAP to store an employee number. Can otherwise be left blank.",
    "18-3": "No",
    "18-4": "All",
    "19-0": "LDAP Department",
    "19-1": "`department`",
    "19-2": "LDAP field that should map to Departments in Snipe-IT. If the Department in Snipe-IT doesn't exist, it will be created",
    "19-3": "No",
    "19-4": "All",
    "20-0": "LDAP Email",
    "20-1": "`mail`",
    "20-2": "LDAP field that should map to an email address for the user.",
    "20-3": "No",
    "20-4": "All"
  },
  "cols": 5,
  "rows": 21,
  "align": [
    "left",
    "left",
    "left",
    "left",
    "left"
  ]
}
[/block]

For an extensive list of Active Directory filters that can help you narrow down the users you sync, check out the [documentation on Microsoft's website](https://social.technet.microsoft.com/wiki/contents/articles/5392.active-directory-ldap-syntax-filters.aspx?Sort=MostRecent). 

Once your settings are entered, make sure you check the `LDAP Integration` checkbox to enable LDAP authentication.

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

In the code, that looks like this:

```php
if ($settings->is_ad =='1') {
	
    // Check if they are using the userprincipalname for the username field.
    // If they are, we can skip building the UPN to authenticate against AD
    if ($ldap_username_field=='userprincipalname') {
        $userDn = $username;
    } else {
        // In case they haven't added an AD domain
        if ($settings->ad_domain == '') {
            $userDn      = $username.'@'.$settings->email_domain;
        } else {
            $userDn      = $username.'@'.$settings->ad_domain;
        }
    }

} else {
    $userDn      = $ldap_username_field.'='.$username.','.$settings->ldap_basedn;
}
```

## LDAP Command Line Sync

LDAP syncing is available via the GUI and also available via the [LDAP Sync](doc:ldap-sync) command line tool.

> 📘 For Hosted Snipe-IT  Customers
> 
> If you need to set up an LDAP sync cron job on the hosted platform, just shoot us an email at [support@snipeitapp.com](mailto:support@snipeitapp.com) and we'll get you sorted. :)