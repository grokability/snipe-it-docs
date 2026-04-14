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
      slug: ldap-sync
      title: LDAP Sync
    - type: basic
      slug: disabling-ldap
      title: Disabling LDAP
---
[block:callout]
{
  "type": "warning",
  "body": "You must have the `php-ldap` extension installed for LDAP integration to work",
  "title": "NOTE:"
}
[/block]
The LDAP functionality will import any users in your LDAP/Active Directory using the LDAP sync (in People > LDAP), and will update existing users. It will also allow users to use their LDAP credentials to login to Snipe-IT. 

To set up your Snipe-IT installation to be able to use LDAP for user login and import, go to `Admin > Settings` and scroll down to the LDAP settings sections.

**We never, ever write anything to your LDAP server**, and a read-only administrator account can be used for these settings. 
[block:api-header]
{
  "type": "basic",
  "title": "LDAP Login Overview"
}
[/block]
When you have LDAP enabled and a user tries to login, it will first query your LDAP server with their credentials. If they authenticate successfully with your LDAP server, their local user record will be updated and they will be logged in.

If the user does not authenticate successfully against your LDAP server, their local user is NOT updated, and the system falls back to trying to authenticate them as a local (non-LDAP) account. 
[block:api-header]
{
  "type": "basic",
  "title": "Configuration"
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "In most cases, all attribute values you enter should be all lowercase",
  "title": "TIP:"
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Option",
    "h-1": "Example",
    "h-2": "Notes",
    "h-3": "Required",
    "0-0": "LDAP Server",
    "0-1": "`ldap://ldap.example.com`",
    "0-2": "The URL of the LDAP server, beginning with `ldap://` or `ldaps://`",
    "0-3": "Yes",
    "3-0": "LDAP Bind Username",
    "3-1": "`cn=read-only-admin,dc=example,dc=com`",
    "3-2": "Admin username to use to connect to LDAP to search the OU for LDAP import.",
    "3-3": "Yes",
    "4-0": "LDAP Bind Password",
    "4-1": "`password`",
    "4-2": "Password to use when authenticating to LDAP",
    "4-3": "Yes",
    "5-0": "Base Bind DN",
    "6-0": "LDAP Filter",
    "7-0": "Username Field",
    "8-0": "Last Name",
    "9-0": "LDAP First Name",
    "10-0": "LDAP Authentication query",
    "11-0": "LDAP Version",
    "12-0": "LDAP Active Flag",
    "13-0": "LDAP Employee Number",
    "14-0": "LDAP Email",
    "5-1": "`dc=example,dc=com`",
    "5-2": "The base where the search for users will be executed.",
    "5-3": "Yes",
    "6-1": "`&(cn=*)`",
    "6-2": "The search filter for the LDAP query. \n\nFor AD filter enabled users using:\n&(sAMAccountType=805306368)(!(userAccountControl:1.2.840.113556.1.4.803:=2))\n\n**This should EXCLUDE the  final enclosing parentheses.** For example, `&(cn=*)`, NOT `(&(cn=*))`.",
    "6-3": "Yes",
    "7-2": "The name of the field in your LDAP that you want to use for Snipe-IT username.\n\nAD: usually `samaccountname`\nLDAP: usually `uid`",
    "7-1": "`uid`",
    "7-3": "Yes",
    "8-2": "The name of the field in your LDAP to use for last name. This is often `sn` (for surname).",
    "8-1": "`sn`",
    "8-3": "Yes",
    "9-2": "The name of the field in your LDAP to use for first name.\n\nAD: Usually `givenname`\nLDAP: Usually `cn`",
    "9-1": "`cn`",
    "9-3": "Yes",
    "10-1": "`uid=`",
    "10-2": "The LDAP query we should use to search your LDAP users.\n\nAD: Usually `sAMAccountName=`",
    "10-3": "Yes",
    "11-1": "`3`",
    "11-2": "Version of LDAP. This is usually going to be `3`",
    "11-3": "Yes",
    "12-1": "`active`",
    "12-2": "Optional flag for disabled user accounts.",
    "13-1": "`emp_no`",
    "13-2": "Only necessary if you use a field in LDAP to store an employee number. Can otherwise be left blank.",
    "12-3": "No",
    "13-3": "No",
    "14-2": "LDAP field that should map to an email address for the user.",
    "14-3": "No",
    "14-1": "`mail`",
    "2-0": "Active Directory Domain",
    "2-1": "`ad.yourdomain.com`",
    "2-2": "The domain to authenticate your AD against. This is often your company email domain, but not always. We concatenate this with your user's username to execute the authentication, so if your user was janedoe, and your AD domain was mysite.com, we create the User Principal Name by combining them.\n\nThis is only needed for AD (not LDAP) connections.",
    "2-3": "No",
    "1-0": "LDAP Port",
    "1-2": "Please note there is a difference between ldaps and start-TLS for ldap.  start-TLS uses port 389, while ldaps uses port 636.  ldaps has been deprecated in favour of start-TLS for ldap.  Both encrypted (start-TLS ldap)  and unencrypted ldap (ldap) run on port 389 concurrently.\n\nErrors encountered are generally due to misunderstanding how to implement TLS-encrypted ldap.",
    "1-1": "`389`"
  },
  "cols": 4,
  "rows": 15
}
[/block]
For an extensive list of Active Directory filters that can help you narrow down the users you sync, check out the [documentation on Microsoft's website](https://social.technet.microsoft.com/wiki/contents/articles/5392.active-directory-ldap-syntax-filters.aspx?Sort=MostRecent). 

Once your settings are entered, make sure you check the `LDAP Integration` checkbox to enable LDAP authentication.
[block:api-header]
{
  "title": "Testing LDAP Settings"
}
[/block]
In Snipe-IT `v4.0.10` and higher, there is an easier way to determine if your LDAP settings are correct.

Once you have entered your LDAP settings (in Admin > LDAP/AD), and you have checked the "Enable LDAP" checkbox and saved your settings, you will see two LDAP test buttons at the bottom of your LDAP Settings page.

(Click on the images below for a larger, animated demonstration if they do not play automatically.)

The first checks to make sure your LDAP binding and OU is correct, and we can search your directory. This is necessary for syncing your users via the LDAP Sync utility. 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/fefd001-test-ldap-bind.gif",
        "test-ldap-bind.gif",
        810,
        110,
        "#ebebeb"
      ]
    }
  ]
}
[/block]
The second LDAP test button attempts to actually authenticate with your LDAP server as if you were one of your users logging in, so you will need to provide a valid username and password for an LDAP user account that has permission to bind to your LDAP server. This user does not need to have searching/indexing capabilities. 

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/de6c1a4-test-ldap-login.gif",
        "test-ldap-login.gif",
        970,
        150,
        "#dddee0"
      ]
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Using Active Directory"
}
[/block]
If your LDAP server is an Active Directory server, make sure you check the AD checkbox on your LDAP Settings page (`Admin > LDAP/AD`), and add an Active Directory Domain to your settings. 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/e53cee0-Screen_Shot_2017-10-16_at_10.44.12_AM.png",
        "Screen Shot 2017-10-16 at 10.44.12 AM.png",
        1588,
        500,
        "#e7e7e8"
      ]
    }
  ]
}
[/block]
Snipe-IT will first check to see if you've set your LDAP server as an AD server, and will then try to use whatever AD Domain you've specified. If you don't add an AD Domain, it will try to guess the user's distinguished name using the email domain you set in your settings.

In the code, that looks like this:
[block:code]
{
  "codes": [
    {
      "code": "if ($settings->is_ad =='1') {\n\t\n    // Check if they are using the userprincipalname for the username field.\n    // If they are, we can skip building the UPN to authenticate against AD\n    if ($ldap_username_field=='userprincipalname') {\n        $userDn = $username;\n    } else {\n        // In case they haven't added an AD domain\n        if ($settings->ad_domain == '') {\n            $userDn      = $username.'@'.$settings->email_domain;\n        } else {\n            $userDn      = $username.'@'.$settings->ad_domain;\n        }\n    }\n\n} else {\n    $userDn      = $ldap_username_field.'='.$username.','.$settings->ldap_basedn;\n}",
      "language": "php"
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "LDAP Command Line Sync"
}
[/block]
LDAP syncing is also available via the [LDAP Sync](doc:ldap-sync) command line tool.
[block:api-header]
{
  "title": "Azure Active Directory"
}
[/block]
If you're using Azure for your AD service, the settings you need are slightly different:

- Enable LDAP: Check
- This is an Active Directory Server: Check
- LDAP Password Sync Yes: Check
- Active Directory Domain: Put Domain Here
- LDAP Server: Should exactly be like this: LDAP://PrivateIP:389 (Do not use LDAPS, Port 636, or Public IP)
- USE TLS: Do Not Check
- LDAP Bind Username: Just username such as "Admin" (NO CN, OU, DC needed)
- LDAP Bind Password: provide password here
- Base Bind DN: DC = Domain, DC = Com


Everything else can be left as the default.