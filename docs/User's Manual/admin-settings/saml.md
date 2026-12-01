---
title: SAML
excerpt: Configuration guidelines for SAML Single-Sign On (SSO) support
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
> ❗️ TLS Security Warning
>
> If your Snipe-IT instance is not secured by TLS (formerly SSL) and you are using these settings to secure your installation, we HIGHLY recommend you stop here and instead first setup TLS for your instance. Almost always, unless you know what you are doing, an administrator's time would be better spent securing their Snipe-IT installation with TLS before using SAML.

> 📘 Just-in-Time (JIT) Provisioning
>
> By default, SAML sign-in requires an existing active Snipe-IT account. To create accounts on sign-in, enable **Create users on first SAML login** in the SAML settings. Enable this only if your identity provider restricts who can sign in to Snipe-IT.
>
> Snipe-IT matches the username from the SAML response using `NameID` or your configured username attribute. If the username is new, Snipe-IT creates an active account without granting any permissions. It copies the name and email from the SAML claims when provided. An existing deactivated or deleted account still blocks sign-in with that username.
>
> Use [SCIM](/docs/scim) or [LDAP sync](/docs/ldap-sync-login) when people need to exist in Snipe-IT before their first sign-in, including people who only need to receive checked-out items.

Snipe-IT includes the ability to integrate SAML (Security Assertion Markup Language) for login, which will allow you to login using third-party services such as Azure AD, Google Workspace, Okta, OneLogin, [Jumpcloud](https://jumpcloud.com/support/integrate-with-snipe-it) , and many other standards based SAML Identity Providers (IdP).

<Image align="center" border={false} width="100%" src="https://files.readme.io/243b57a-Screen_Shot_2020-10-22_at_7.05.01_PM.png" />

<Image border={false} src="https://files.readme.io/1d8217d-Screen_Shot_2020-10-22_at_7.05.10_PM.png" title="Screen Shot 2020-10-22 at 7.05.10 PM.png" />

## General Steps

* Configure SAML values at IdP (Entity-ID, Assertion Consumer Service (ACS) URL, Single Logout Service (SLS) URL)
* Download IdP Metadata or Get IdP Metadata URL
* Upload IdP Metadatafile or Paste IdP Metadata URL to Snipe-IT SAML settings
* _(Optional)_ Add additional custom config to Snipe-IT SAML settings. If you're having trouble getting SAML to work, try adding `baseurl=https://assets.example.com/saml/` (with your SAML url) here.

## Snipe-IT SAML settings

**Attribute Mapping - Username**

It is possible to override the default setting which is to use the value from the `NameID` response element to match against the username of existing users. If your IdP uses another element in the SAML response, set that value here.

Relevant example from SAML response:

```xml
<Subject>
    <NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">email.address@example.com</NameID>
    <SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
        <SubjectConfirmationData InResponseTo="ONELOGIN_..." NotOnOrAfter="2020-10-01T00:00:00.000Z" Recipient="https://assets.example.com/saml/acs"/>
    </SubjectConfirmation>
</Subject>
```

If you have existing users configured in Snipe-IT, make sure that their usernames match the value of the `NameID` element!

**SAML Force Login**

When this checkbox is enabled, you will not see a login form of Snipe-IT anymore when you go to the Snipe-IT website. Instead it will redirect you directly to the IdP SAML Login.

When you need to see the login form of Snipe-IT to login with an existing user without SAML login, you could add the following query parameter to your Snipe-IT URL: `/login?nosaml`:

`https://assets.example.com/login?nosaml`

This might be useful when there are some technical problems with your IdP to be able to sill login to Snipe-IT. For this scenario, make sure that there is an "admin" user in the Snipe-IT user database, who does not login via SAML.

If you need to disable SAML to recover access, see [Locked out by SAML](doc:emergency-mode#locked-out-by-saml).

**SAML Single Log Out**

When this checkbox is enabled, then Snipe-IT will send a logout request to your IdP when you click on the `Logout` button in Snipe-IT.

This will cause the user to be first redirected to the IdP on logout. Leave unchecked if the IdP doesn't correctly support SP-initiated SAML SLO.

**SAML Custom Settings**

Here you can add custom settings to adjust the configuration of the underlaying library which provides the SAML functionality.

Values are defined as _**key-value pairs**_ like the following: `key=value`

Config values are (some may be missing) ([Source](https://github.com/onelogin/php-saml/blob/master/lib/Saml2/Settings.php))

| Config Values                    |        |
| :------------------------------- | :----- |
| `strict=true\                    | false` |
| `baseurl=...`                    |        |
| `debug=true\                     | false` |
| `sp.anySpConfig=...`             |        |
| `idp.anyIdpConfig=...`           |        |
| `security.anySecurityConfig=...` |        |

When you run Snipe-IT behind a reverse proxy the following property might be necessary: `baseurl=https://assets.example.com/saml`

## Advanced SAML Settings (Security and Encryption)

A few options in the "SAML Custom Settings" can be useful if you're implementing a high-security setup. When implemented, Snipe-IT will use the _same_ certificates for all signing and encryption. Changing any of these settings will change the contents of the Snipe-IT Metadata XML, so if your IdP is not directly referencing the Metadata URL, you will need to re-download the Metadata and re-present it to your IdP after changing these settings.

`security.authnRequestsSigned=true` - This will activate signed authorization requests.

`security.wantAssertionsEncrypted=true` - This means that Snipe-IT will require that any assertions coming from your Identity Provider (IdP) **must** be encrypted.

`security.wantAssertionsSigned=true` - This will make Snipe-IT require that any assertions sent by your Identity Provider **must** be digitally signed.

`security.wantNameIdEncrypted=true` - This will make Snipe-IT require that the `NameId` that is sent from the IdP **must** be encrypted.

`security.logoutResponseSigned=false` - This will remove the requirement that Single Logout Service (SLO/SLS) requests be signed. Try setting this if a logout from your Snipe-IT instance results in an error in your `laravel.log` file like:

```
There was an error with SAML SLS: invalid_logout_response  
Reason: Signature validation failed. Logout Response rejected  
```

`security.wantNameId=false` - if you're using some other attribute _other_ than NameID to transfer usernames, _and_ your identity provider isn't even sending NameID's at all, this setting may help.

## Debug SAML Settings

When you need to check the SAML response which is received by Snipe-IT, a simple workaround might be to use the developer tools of your browser.

After configuring your SAML config in Snipe-IT, just go to an incognito tab, open the devloper tools (mostly with F12) and go to the "network" tab.

Now open your Snipe-IT website and wait that the login of your IdP is shown. Login in with your IdP credentials and wait until you are redirected back to your Snipe-IT instance.

Now check the entries of your developer tools "network" tab. There should be an entry for "acs" or "saml/acs", which represents the redirect from your IdP to your callback URL which includes the SAML Response as body parameter. Click on the entry and scroll down in the entry's details to the request body and copy the value of the parameter `SAMLResponse`.

The value is base64 encoded, so find a tool which could decode it (I would not suggest to do this online, because the value contains a valid access token for your user at your IdP!). When you have decoded it you have the SAML response in XML format :)

Hint: Works in Google Chrome, and other browsers may work the same way.

### SAML-tracer Chrome Plug-In

You may also want to try this Chrome plug-in, which can help you debug SAML's various assertions and responses - [https://chromewebstore.google.com/detail/saml-tracer/mpdajninpobndbfcldcmbpnnbhibjmch?hl=en](https://chromewebstore.google.com/detail/saml-tracer/mpdajninpobndbfcldcmbpnnbhibjmch?hl=en)

## Entra ID (Formerly Azure AD) as SAML Identity Provider

Go to Entra ID, and click "Enterprise Applications":

<Image align="center" border={false} src="https://files.readme.io/fc969fe7e6425f377688003a29296b92b8f2358a1bd523a01ee00c3fcc849e89-Screenshot_2025-06-02_at_2.19.49_PM.png" />

Pick **New application**:

<Image align="center" border={false} src="https://files.readme.io/2b71019e4b84bc9732e106d795923e3a5fd75a61482807092294d836cfb942cd-Screenshot_2025-06-02_at_2.22.11_PM.png" />

Then pick, **Create your own application**:

<Image align="center" border={false} src="https://files.readme.io/5de922178f28df41513e01d770b2cc2570b6a665c44f4b0ea9f0542a3e7ce9bc-Screenshot_2025-06-02_at_2.14.02_PM.png" />

Pick an application name ("Snipe-IT" is usually a good choice), leaving the "Integrate any other application you don't find in the gallery (Non-gallery)" selected, and click "Create":

<Image align="center" border={false} src="https://files.readme.io/70e1b622655b7aa1f5269a17108454287e53a58b83f6e0a17db06159b32c641e-Screenshot_2025-06-02_at_2.23.59_PM.png" />

Then pick "Set up single sign on":

<Image align="center" border={false} src="https://files.readme.io/17c96eb0d3c92afa008ddaa6d7840e7c8eab5588ed61f35adc052864454eae44-Screenshot_2025-06-02_at_2.26.03_PM.png" />

Then pick SAML:

<Image align="center" border={false} src="https://files.readme.io/a764c3a94e6c9cde29cf12752e977921cfad1d45f3574cde6b1b320bb30d17ac-Screenshot_2025-06-02_at_2.27.06_PM.png" />

Then click "edit" in  the "Basic SAML Configuration" section:

<Image align="center" border={false} src="https://files.readme.io/a8bb3a1752f08914cec9b1942b6159c601fc7399162c3781857786b1cb8fb849-Screenshot_2025-06-02_at_2.28.10_PM_copy.png" />

Using the following settings from your Snipe-IT instance:

<Image align="center" border={false} src="https://files.readme.io/a70dc3d5053f6e205237bde9babb26fad55ff75f5c0295bc9bddc55144ddead8-Screenshot_2025-06-02_at_2.45.48_PM.png" />

Put those values in for the "Identifier (Identity ID)," "Reply URL (Assertion Consumer Service URL)," and "Logout Url (Optional)" fields, into their respective fields in Entra ID.

Download this metadata once you have filled in all of the above information, by clicking the "Federation Metadata XML" download link:

<Image align="center" border={false} src="https://files.readme.io/c89324a0b6021ca271ba219dcbbdf5a9fa242133aa8a62dede402554671a6b0a-Screenshot_2025-06-02_at_2.33.23_PM.png" />

**Now, a_very_ important step - upload that file into Snipe-IT's SAML settings here**:

<Image align="center" border={false} src="https://files.readme.io/d0cc1bbae549da428883dc61d4b03ff6d85ea821f5e4f9f76147bb78e6650983-Screenshot_2025-06-02_at_2.52.25_PM.png" />

**Finally, add the users that are allowed to sign in via SAML to the Azure AD app under Users and Groups. If you miss this step, users will receive an error if they try and sign in via SAML.**

Alternatively, if you would like to manage user assignment in Azure AD in a different way, refer to this documentation from Microsoft.
[https://docs.microsoft.com/en-us/azure/active-directory/manage-apps/ways-users-get-assigned-to-applications](https://docs.microsoft.com/en-us/azure/active-directory/manage-apps/ways-users-get-assigned-to-applications)

### Azure SAML Single Logout Service (SLO / SLS)

To enable SAML SLO Service on Azure in versions of Snipe-IT at version 5.1.2-pre or later, make sure to add:

`retrieveParametersFromServer=true`

to the _SAML Custom Settings_ text box near the bottom of the SAML Settings page.

### Using `username` as NameId in Azure (as opposed to email-addresses like `userprincipalname`)

> ❗️ Important Security Note
>
> If your Azure AD tenant allows external or guest users, and you allow _all_ authenticated users to sign-in via SAML in Azure AD, it is recommended for security reasons that you do NOT implement this truncated username functionality. This is because any guest with a duplicate non-guest username that exists in your directory will be accepted by the application, and logged in. For example, this could allow `jsmith@anydomain.com` to login as `jsmith@yourorganization.com` as they share the same `jsmith` username.
>
> Instead, you should configure Snipe IT usernames as full email addresses.

In "Attributes & Claims":

<Image align="center" border={false} src="https://files.readme.io/23285ada291ed8056d9f1608efcf1ab8a6e7fd70d5663dc914558d0eab3bda9e-Screenshot_2025-06-02_at_2.28.10_PM_copy_2.png" />

for Unique User Identifier (Name ID), you need to add a "Transformation." Pick Trim(), then pick 'Trailing'. For 'Value', type '@yourdomain.com' (for whatever domain you need to 'trim' off of the userprincipalname). If your Azure AD uses multiple domains, you can add multiple transformations to remove each of the domains.

This will ensure that Azure sends just the username-portion of the email address over to Snipe-IT, rather than the full address. If that username-portion matches the username field of a Snipe-IT user, the user will be logged in to Snipe-IT.

### Additional Azure AD Troubleshooting

#### Azure AD x509 Error

If you see an error like:

> Sorry, but we're having trouble signing you in.
>
> AADSTS75011: Authentication method 'X509, MultiFactor' by which the user authenticated with the service doesn't match requested authentication method 'Password, ProtectedTransport'. Contact the Snipe-IT application owner.

or

> Sorry, but we're having trouble signing you in.
>
> AADSTS75011: Authentication method 'Multifactor, Fido' by which the user authenticated with the service doesn't match requested authentication method 'Password, ProtectedTransport'. Contact the Snipe-IT application owner.

**For passwordless authentication, add`security.requestedAuthnContext=false` to the "SAML Custom Settings" text box near the bottom of the SAML settings page. This should resolve the error.**

## Okta as SAML Identity Provider:

* In Snipe-IT, check the SAML Enabled checkbox and save.
* Create a new Application in Okta (select web and SAML 2.0).

<Image border={false} src="https://files.readme.io/68c5072-Screen_Shot_2022-06-13_at_2_17_52_PM.png" title="Screen_Shot_2022-06-13_at_2_17_52_PM.png" />

<Image border={false} src="https://files.readme.io/c25ef55-Screen_Shot_2022-06-13_at_2_18_47_PM.png" title="Screen_Shot_2022-06-13_at_2_18_47_PM.png" />

* Add the **Assertion Consumer Service (ACS) URL** from snipe settings to the **Single sign on URL** field in Okta.
* Add the **Entity ID** from snipe to the **Audience URI (SP Entity ID)** field in Okta.
* Please be sure to select an appropriate Application username! It should match the usernames you use in Snipe-IT

<Image border={false} src="https://files.readme.io/10aecdf-3afa17e-Screen_Shot_2022-06-13_at_2_19_53_PM.png" title="3afa17e-Screen_Shot_2022-06-13_at_2_19_53_PM.png" />

* Click next.
* Select the Sign On tab and click on "View Setup Instructions"

<Image border={false} src="https://files.readme.io/4f4f797-Screen_Shot_2022-06-13_at_2_22_07_PM.png" title="Screen_Shot_2022-06-13_at_2_22_07_PM.png" />

* Copy the IDP Metada from the setup instructions and paste it to **SAML IdP Metadata** in Snipe-IT.

<Image border={false} src="https://files.readme.io/53e769a-Screen_Shot_2022-06-13_at_2_22_43_PM.png" title="Screen_Shot_2022-06-13_at_2_22_43_PM.png" />

After testing the SAML login (do not forget to assign your application in Okta to accounts that should be able to login to Snipe) you can select the **Make SAML the primary login** to bypass classic login.

## Google as SAML Identity Provider

Google _only_ will allow you to authenticate via full email address, _not_ "short usernames".

TLS on your Snipe-IT server is required - the SSO federation will fail otherwise. This is a Google requirement.

Follow Google's directions here: [https://support.google.com/a/answer/6087519?hl=en&ref_topic=7559288](https://support.google.com/a/answer/6087519?hl=en\&ref_topic=7559288)

First, go to [https://admin.google.com](https://admin.google.com), and navigate to "Web and Mobile Apps"

<Image border={false} src="https://files.readme.io/57423cc-Screen_Shot_2022-02-11_at_3.54.19_PM.png" title="Screen Shot 2022-02-11 at 3.54.19 PM.png" />

Click Add App > Add custom SAML App

<Image border={false} src="https://files.readme.io/511f26d-Screen_Shot_2022-02-11_at_3.55.41_PM.png" title="Screen Shot 2022-02-11 at 3.55.41 PM.png" />

<Image border={false} src="https://files.readme.io/93ab6e9-Screen_Shot_2022-02-11_at_3.55.53_PM.png" title="Screen Shot 2022-02-11 at 3.55.53 PM.png" />

Give the app a useful name ("Snipe-IT" is probably a good choice), and an optional description and icon if you like.

When you get to the Google Identity Provider details, choose to 'download the IdP Metadata'.

<Image border={false} src="https://files.readme.io/1f16825-Screen_Shot_2022-02-11_at_3.59.23_PM.png" title="Screen Shot 2022-02-11 at 3.59.23 PM.png" />

Open that file in a text editor, and paste its contents into the Snipe-IT textarea that says "SAMl IdP Metadata". Turn on Make sure to check "SAML enabled" and click save - then you'll see values for the Entity-ID, ACS URL and the SLS URL.

<Image border={false} src="https://files.readme.io/634f4cd-Screen_Shot_2022-02-11_at_4.00.40_PM.png" title="Screen Shot 2022-02-11 at 4.00.40 PM.png" />

Paste those values into the appropriate fields in the Google setup. When prompted for "Additional attributes" you don't need any.

Click Finish. **Then, make sure to enable your Google SAML App for all users in your organization** (or whichever subset you choose).

<Image border={false} src="https://files.readme.io/b89c6a6-Screen_Shot_2022-02-11_at_4.15.29_PM.png" title="Screen Shot 2022-02-11 at 4.15.29 PM.png" />

<Image border={false} src="https://files.readme.io/f8c9a2b-Screen_Shot_2022-02-11_at_4.17.43_PM.png" title="Screen Shot 2022-02-11 at 4.17.43 PM.png" />

Click 'ON for everyone' and click 'SAVE'

Please note that it can take up to 24 hours for Google's setup process to complete!

### Additional Google Troubleshooting

#### "Not a SAML app" error message

This usually means you have to wait for Google to finish setting up your App. Please be patient, as this can take up to 24 hours!

## Shibboleth as SAML Identity Provider:

You may wish to use: `urn:oid:1.3.6.1.4.1.5923.1.1.1.6` as your "Attribute Mapping - Username" if you are not identifying users by NameId.

You may also need to set `security.requestedAuthnContext=false` in the "SAML Custom Settings" field.

## JumpCloud as a SAML Identity Provider:

Please see the official Jumpcloud + Snipe-IT [integration guide on JumpCloud's website](https://jumpcloud.com/support/integrate-with-snipe-it) .

## Authentik as a SAML Identity Provider

Please see the official Authentik + Snipe-IT [integration guide on Authentik's website](https://docs.goauthentik.io/integrations/services/snipe-it/).

## Iru as a SAML Identity Provider

There is an optional setting on the Iru side you need to enable for the SAML Assertions to be considered 'valid' by Snipe-IT. The setting "Session Management" needs to be **Session Length Supported**.
