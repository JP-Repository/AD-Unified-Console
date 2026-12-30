# Configure Microsoft Entra ID for AD Unified Console

This guide applies to the Windows desktop console (Microsoft public cloud). On-premises AD use does not require an Entra registration. The browser demo uses fictional data and never signs in to your tenant.

## Before you start

- An approved Microsoft Entra tenant and organizational work account.
- Permission to register an app, or assistance from your identity team.
- An authorized administrator to grant the delegated consent required by the tenant.
- Windows default browser in the same desktop or VDI session as the console, with approved HTTPS access to Microsoft sign-in and Graph.

The console is a public desktop client using MSAL, interactive authorization-code flow with PKCE, and Microsoft Graph v1.0. It does not use application permissions, client secrets, certificates or directory write scopes.

## 1. Register a dedicated application

Open [Microsoft Entra admin center](https://entra.microsoft.com/) → **Entra ID → App registrations → New registration**.

- Name: AD Unified Console (or your approved naming standard).
- Supported account types: Accounts in this organizational directory only (single tenant).
- Select Register. Copy the **Application (client) ID** and **Directory (tenant) ID** from Overview. Do not use the enterprise application's Object ID.

Illustration (fictional values; not a portal screenshot):

```mermaid
flowchart TD
  A["App registrations"] --> B["New registration"]
  B --> C["Name: AD Unified Console<br/>Single tenant"]
  C --> D["Overview: copy Application (client) ID<br/>and Directory (tenant) ID"]
```

## 2. Set desktop authentication

In your new registration select **Authentication → Add a platform → Mobile and desktop applications**.

- Add the redirect URI `http://localhost` and save.
- Use the system browser, not the web or SPA platform.
- No client secret or certificate is required. Do not enable implicit grants or password/device-code flows for this console. The configured desktop redirect identifies the required public client flow; follow organizational policy for any other public-client settings.
- The local callback is handled by MSAL on a loopback port; the browser and console must be in the same Windows session.

[Microsoft desktop app authentication documentation](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-desktop-app-configuration)

## 3. Configure Microsoft Graph delegated permissions

Select **API permissions → Add a permission → Microsoft Graph → Delegated permissions**. Add the scopes for the features your organization approves.

| Microsoft Graph scope | Used for | Mode | Admin consent required by scope |
| --- | --- | --- | --- |
| `User.ReadBasic.All` | Basic user identity and contact inventory | Basic | No |
| `User.Read.All` | Full user profiles, guest filtering and sync fields | Extended, replaces basic at sign-in | Yes |
| `GroupMember.Read.All` | Group inventory and membership relationships | Both | Yes |
| `Device.Read.All` | Device inventory | Both | Yes |
| `LicenseAssignment.Read.All` | Optional tenant subscription / SKU inventory | License option | No |

For a registration supporting both modes, all five may be configured. Start with basic user, group and device permissions if extended or license data is not needed. Tenant consent policies may require approval even for scopes marked No. The console requests the scopes dynamically, not all five at once. Standard OpenID Connect sign-in scopes are also used by MSAL. Do not add Graph application permissions or write permissions.

Illustration (example full-feature permission matrix, no tenant data):

```mermaid
flowchart LR
  A["Delegated Microsoft Graph"] --> B["Basic users OR Extended users"]
  A --> C["Groups + devices"]
  A --> D["Optional licenses"]
  B --> E["User.ReadBasic.All OR User.Read.All"]
  C --> F["GroupMember.Read.All + Device.Read.All"]
  D --> G["LicenseAssignment.Read.All"]
```

[Microsoft Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference)

## 4. Review and grant consent

An authorized administrator should review the requested read scopes and grant consent according to the organization's identity governance policies. In API permissions verify the approved scopes and consent status. The app itself never grants consent. The signed-in account must have access to the requested data; delegated access does not override RBAC or Conditional Access. Optional license inventory can require an appropriate Entra role, for example Directory Readers, where the endpoint requires one. See [subscribed SKUs](https://learn.microsoft.com/en-us/graph/api/subscribedsku-list?view=graph-rest-1.0).

## 5. Connect from the Windows console

Launch the approved application → Microsoft Entra ID → Connect. Enter the two GUIDs from Overview. Select **Extended user profiles and guest filter** only if needed and approved; select **Tenant licenses** only if required. Click **Sign in**, complete organizational authentication and MFA in your browser, then confirm the displayed tenant and identity before loading the directory.

```mermaid
flowchart TD
  A["Console: Microsoft Entra ID → Connect"] --> B["Application (client) ID + Directory (tenant) ID"]
  B --> C["Choose optional extended profiles / tenant licenses"]
  C --> D["Sign in through default browser"]
  D --> E["Confirm tenant and signed-in account"]
  E --> F["Load visible users, groups, devices and optional SKUs"]
```

Verify expected data appears for users, groups, devices and optional SKUs. Check group membership and extended attributes if enabled. Partial inventory is not a complete tenant count; investigate any failed collection. Sign out when finished.

## Troubleshooting

| Symptom / code | What to check |
| --- | --- |
| AADSTS50011 | Desktop platform and exact localhost redirect URI |
| AADSTS700016 | Correct application ID, tenant ID and registration availability |
| AADSTS65001 | Approved delegated permissions and consent |
| AADSTS53003 | Conditional Access; contact the identity team, do not bypass policy |
| Graph HTTP 403 | Correct scopes, consent, signed-in account permissions and any required Entra roles |
| Browser sign-in does not return | Same desktop session, loopback callback, proxy/browser redirection policy |
| License view unavailable | Select Tenant licenses, verify scope and supported reader role |
| Extended fields missing | Reconnect with Extended user profiles enabled; verify visibility and source attributes |

Only share redacted error codes, correlation IDs and synthetic screenshots through approved support channels. Never publish tokens, credentials, actual tenant IDs, client IDs, user/device inventory or organization-specific screenshots. The illustrations here are original schematic diagrams, not screenshots of a live tenant.
