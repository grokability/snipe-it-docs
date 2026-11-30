---
title: Authentication & Sync Options
excerpt: >-
  Snipe-IT offers several different ways to sync users and assets into the
  system.
deprecated: false
hidden: false
metadata:
  robots: index
---
## The important distinction

These terms describe different operations, even when the same integration performs more than one:

- **Authentication:** proves who someone is when they sign in. It does not necessarily create or update an account.
- **Just-in-time (JIT) creation:** creates a local Snipe-IT user when they first authenticate successfully. It does not pre-populate users who never sign in.
- **Provisioning:** creates accounts before first login, or as a consequence of a lifecycle event in an identity provider (IdP).
- **Synchronization:** reconciles existing data with an external source, usually on demand or on a schedule. Depending on the connector and configuration, this may create or update records.
- **Deprovisioning:** disables, removes access to, or otherwise changes an account when its upstream identity is deactivated. The exact action is integration-specific; never assume that deleting an upstream identity deletes its Snipe-IT history.

## User identity options at a glance

| Method | Authenticates users? | Creates users? | Updates user attributes? | Runs without the user signing in? | Notes |
| --- | --- | --- | --- | --- | --- |
| Local Snipe-IT accounts | Yes, locally | Yes, via admin/API/import | Yes, via admin/API/import | Yes | Not an external directory sync. |
| LDAP / Active Directory authentication | Yes | First-login creation is supported in the LDAP flow | First-login mapping/update is supported | No, not from login alone | LDAP authentication and bulk LDAP synchronization are separate features. |
| LDAP / Active Directory user sync | No, not by itself | Yes | Yes | Yes | Manual or scheduled directory sync; can be used without LDAP login. |
| SAML SSO | Yes | Depends on configured SAML account-creation behavior | Depends on supported SAML attribute mapping and configuration | No | SAML login is not a background directory sync or SCIM replacement. |
| SCIM | No | Yes | Yes | Yes | IdP-driven lifecycle provisioning, including user and group operations; combine with SSO for login. |
| REST API / custom automation | No, unless separately implementing auth | Yes | Yes | Yes | Caller owns scheduling, mapping, reconciliation, error handling, and lifecycle policy. |
| CSV import | No | Yes | Yes, subject to importer matching and field support | Yes, as an administrative import | Batch import, not continuous identity lifecycle automation. |
| Remote-user / trusted-header login | Yes, via upstream auth system | Depends on the configured login flow | Depends on implementation/configuration | No | Requires a carefully secured trusted reverse proxy; not directory synchronization. |

**Important:** Do not use “JIT” as a synonym for SCIM. SCIM can provision users *before* they ever visit Snipe-IT; login-triggered creation happens only when someone authenticates. The Snipe-IT SCIM documentation describes its provisioning behavior as “almost JIT,” but it is a separate protocol and lifecycle model.

## LDAP: login versus sync

Snipe-IT supports LDAP/Active Directory authentication **and** LDAP user synchronization. These can be used together or independently.

**LDAP login:** Snipe-IT checks credentials against the configured directory. The current LDAP implementation also includes a first-login create/update path with mapped user fields; department and group synchronization on first login is mentioned in the project's release notes. Do not rely on first login to import everyone in a directory.

**LDAP user sync:** A directory sync can create and update local users without requiring those users to log in. Administrators can initiate a manual sync or configure a scheduled sync. Mapping, filters, directory scope, active-state handling, group membership, and account matching must be configured and tested for the target directory. The current LDAP setup wizard has Connection, Auth + Scope, Attribute Mapping, and Sync + Defaults stages.

**Common configuration:** Use LDAP sync to populate people who need to be assigned assets but never log in; use LDAP authentication or another SSO method for the subset who do log in.

## SAML SSO

SAML is an **authentication** protocol. It can support login-time account creation and attribute mapping where Snipe-IT's SAML settings permit it, but a SAML assertion is sent as part of login, not as a scheduled feed of every employee. Users who never sign in will not be populated merely because SAML SSO is enabled.

For organizations that need both federated login and an independently maintained user directory, **SAML + SCIM** is generally the clearest separation of responsibilities: SAML handles sign-in; SCIM handles user/group lifecycle changes.

## SCIM provisioning

SCIM (System for Cross-domain Identity Management) is an identity-management API used by an IdP to create, update, and manage Snipe-IT users and groups. It is not a sign-in mechanism. Depending on the IdP, changes can be sent when users are assigned to the application, updated, deactivated, or removed from the assignment scope.

SCIM is especially useful when users must exist in Snipe-IT **before first login** so that assets can be assigned to them. Configure an independent authentication method (commonly SAML SSO) for people who need to access the UI.

**Operational caution:** Confirm how your IdP represents disablement, unassignment, and deletion, and test the resulting Snipe-IT account state. Do not assume the same behavior across IdPs or that SCIM removes asset-assignment history. Also test group membership and large-group behavior on the version deployed.

## API and CSV provisioning

The **REST API** can create and update users through scripts, HRIS integrations, middleware, or other custom processes. This is a flexible integration route, not a built-in identity sync schedule: whoever builds the integration is responsible for matching users, retries, deduplication, conflict resolution, and account offboarding.

The **CSV importer** is appropriate for one-time migrations and periodic bulk updates. It is not equivalent to a live SCIM or LDAP feed. Confirm matching keys and supported columns before importing into an existing installation.

## Device and inventory synchronization is a separate category

Snipe-IT also has **native sync adapters** for MDM, RMM, and other device-management systems. These are about importing or reconciling **inventory**, not authenticating employees or automatically implementing the SCIM user lifecycle.

The repository currently advertises these 26 adapters:

- Action1
- Addigy
- Apple Business Manager
- Custom HTTP
- Fleet; Google Workspace (ChromeOS)
- Iru (Kandji)
- Jamf Platform
- Jamf Pro
- Jamf School
- JumpCloud
- Kaseya VSA 10
- Landscape
- Level.io
- ManageEngine Endpoint Central
- Meraki Systems Manager
- Microsoft Intune
- Mosyle Business
- Mosyle Manager
- NinjaOne
- Omnissa Workspace ONE
- osctrl
- Sophos Central
- UniFi
- UniFi Access
- Zentral.

Capabilities and supported fields differ by adapter. An adapter appearing in the list does **not** imply two-way sync, identity provisioning, every inventory field, or automatic asset assignment. Check the adapter-specific documentation and test matching rules before enabling it in production. Third-party scripts using the REST API remain an option.

## Which should I choose?

| Requirement | Start with |
| --- | --- |
| Employees sign in using the company IdP | SAML SSO (or supported LDAP authentication) |
| People must exist for asset assignment before their first login | SCIM or scheduled LDAP sync |
| Existing Active Directory/LDAP is the source of employee data | LDAP sync; add LDAP login if wanted |
| IdP pushes joiner/mover/leaver changes | SCIM, plus SSO for login |
| One-time employee migration | CSV import or REST API |
| Custom HRIS provisioning or bespoke business rules | REST API integration |
| Keep computers/devices aligned with an MDM/RMM | Native sync adapter or API-based integration |
| Only a few admins log in, but everyone can receive assets | SCIM/LDAP sync for all people; SSO/local login for admins |

## Common misconceptions

**“We enabled SAML, so everyone should appear in Snipe-IT.”** No. SAML authentication is not an all-users import. Use SCIM, LDAP sync, API, or CSV if accounts must exist before login.

**“LDAP sync means employees have to use LDAP passwords.”** No. Directory synchronization and LDAP authentication are independent capabilities.

**“SCIM replaces SSO.”** No. SCIM provisions identities; SSO authenticates them.

**“An MDM adapter provisions users.”** No. Inventory sync and identity provisioning are different workflows, even if a provider exposes both people and devices.

**“JIT means all IdP users are imported immediately.”** No. Login-time JIT depends on a successful login. IdP-driven SCIM provisioning can happen without one.

## Rollout checklist

1. Decide which system owns each record and field (IdP, LDAP, HRIS, MDM, or Snipe-IT).
2. Decide whether users must exist before their first login.
3. Choose authentication independently from provisioning/synchronization.
4. Establish stable user-matching identifiers and test renames/email changes.
5. Test creation, updates, deactivation, reactivation, and group membership.
6. Confirm the treatment of existing asset assignments and audit history when an identity is deactivated.
7. Test on a small pilot population; inspect logs and failures before scheduling wider syncs.
8. Document the sync cadence, credentials/scopes, and who resolves conflicting upstream data.
