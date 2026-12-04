# J&J Entra ID registration: submission preparation

**Prepared:** November 16, 2026  
**Confirmed scope:** Current POC: users sign in and access their own Outlook mailbox, confirmed by Vishnu on November 16, 2026.  
**Status:** Draft for completing the J&J intake. CMDB ID, formal owners, final display name, pilot assignment and approved deployment URL still need confirmation. No registration or consent request has been submitted by this preparation work.

## What the supplied messages establish

Arif explicitly confirms that the **Entra Services request must be submitted twice**:

1. **App creation:** create the application in J&J Entra ID.
2. **API permissions/admin consent:** submit after app creation, identifying the shared mailbox or mail-enabled security group for the requested mail access.

Praveen supplies the **M365 Application Integration** Power App as an integration-intake entry point after app creation. Arif says that app leads to the same Entra request. The messages do not establish a separate third Entra request.

Use the original IRIS catalog link from Arif's Teams message and the full Power App link from Praveen's message. The Power App URL in the supplied screenshot is truncated.

The original registration article is **KB000010190282**, visible in Praveen's message. The AI summary also references **KB000010248216** for Exchange permissions and **KB000010246065** for CMDB application creation. Those article bodies and the live request form were not supplied or independently inspected here; their detailed requirements remain to be checked.

## Confirmed registration scope

Register the current signed-in user's own-mailbox workflow, as selected by Vishnu and implemented in the repository. The browser signs the employee in through Entra; the backend obtains delegated Microsoft Graph tokens and accesses that employee's mailbox.

| Setting | Selected value, verified in code |
|---|---|
| Mailbox | Signed-in employee's own Outlook mailbox |
| OAuth flow for Graph | Authorization code with PKCE; confidential Web backend |
| Mailbox endpoints | `/me/mailFolders/inbox/messages`, `/me/messages/{id}`, `/me/sendMail` |
| Graph permissions | **Delegated** `User.Read`, `Mail.Read`, `Mail.Send` |
| Sign-in/refresh scopes | `openid`, `profile`, `offline_access` |
| Draft storage | Application PostgreSQL database |
| Sending | Signed-in user explicitly selects the approve-and-send action |
| Remaining integration work | Registration, configuration and live J&J tenant validation |

Use the existing detailed [IT registration request](JNJ-IT-App-Registration-Request.md) as the technical attachment. The AI summary's app-only/shared-mailbox proposal is outside this selected registration scope.

Evidence: [requested scopes and MSAL flow](cs-agent/backend/msgraph/auth.js), [Graph endpoints](cs-agent/backend/msgraph/graph.js), and [approval/send handler](cs-agent/backend/server.js).

## Prepare these inputs

| Input | Available information / next action |
|---|---|
| Registered application name | Existing technical request uses **AI4U CS Agent**; screenshots use **BAIP Customer Service Email Assistant**. Confirm the display name and that both describe this application. |
| Environment | Existing request identifies a BTP sandbox/POC. Confirm the requested environment and any separate registrations required by J&J. |
| CMDB application ID | Not established by the supplied evidence. Check the registration KB and confirm the correct record with the application owner; the AI summary suggests Ganesan/Ram as contacts. This is separate from the Entra client ID issued after registration. |
| Requestor, business owner, technical owner | Existing request names Vishnu Yeruva as requestor and Pramod Naik as sponsor. Confirm formal application owners and credential-rotation ownership. |
| Mailbox model and access scope | **Confirmed: delegated access to each signed-in user's own mailbox.** Record approved pilot accounts. Confirm which mailbox address or IDMS/mail-enabled group and owner approval J&J requires for this scenario. |
| Pilot application assignment | Identify approved users or an assignment group. An application-assignment group is distinct from a group used to scope Exchange mailbox access. |
| Approved app route and callback | Existing request proposes `https://cs-agent.cfapps.us10.hana.ondemand.com/api/v1/auth/callback`. Confirm the actual approved route before registering it. |
| Architecture attachment | Show browser sign-in through Entra, the BTP backend's delegated `/me` Graph calls, PostgreSQL draft storage, and SAP AI Core classification/drafting. The existing `.drawio` describes a generic container-platform option and needs alignment before use as this request's architecture attachment. |
| App description and business justification | Use the confirmed current-POC wording below. |

## First request: app creation for the current POC

Use the app-creation option in the IRIS Entra Services catalog. Exact field names and mandatory attachments must be checked in the live form.

| Setting | Draft value |
|---|---|
| Application name | AI4U CS Agent — BAIP Customer Service Email Assistant; confirm final display name |
| Tenant audience | J&J single tenant: accounts in this organizational directory only |
| Platform | **Web**, confidential backend client; browser UI with Node.js backend on SAP BTP Cloud Foundry |
| Authentication | Authorization code with PKCE, state and nonce validation |
| Redirect URI | Confirmed deployment origin + `/api/v1/auth/callback` |
| Local redirect, only if approved | Docker: `http://localhost:8080/api/v1/auth/callback`; Vite: `http://localhost:5173/api/v1/auth/callback`. Register only the approved development route(s). |
| Graph permissions to configure ahead of consent | **Delegated** `User.Read`, `Mail.Read`, `Mail.Send` |
| Additional sign-in scopes requested by code | `openid`, `profile`, `offline_access` |
| User access | Require assignment to approved pilot users/group; apply J&J tenant access policies |
| Credential support | Current code supports a backend client secret. Certificate or workload-identity support requires implementation changes if mandated by J&J. |

**Copy-ready business justification and functionality:**

> SAP BAIP Engineering is developing AI4U CS Agent, a customer-service email assistant hosted on SAP BTP. In the current POC, an approved J&J user signs in through Microsoft Entra ID, searches and imports selected emails from their own Outlook Inbox, and prepares AI-assisted reply drafts using SAP AI Core. Drafts are stored in the application for review. An email is sent through Microsoft Graph only when the signed-in user explicitly selects the review screen's approve-and-send action. The current integration requests delegated User.Read, Mail.Read and Mail.Send. Shared-mailbox access, unattended ingestion and live SAP data/document retrieval are outside the implemented integration and require separate agreed design work.

Add the confirmed CMDB ID, formal owners, pilot scope, architecture attachment and approved route to this text/form. Ask who will add the API permissions in Entra ahead of the second request if the requestor cannot edit the registration.

**Information to obtain:** application/client ID, directory/tenant GUID, registered callback, app owners, credential provisioning method and expiry/rotation owner. Consent is a separate request; receiving a client ID does not establish mail access.

## Second request: API permissions and admin consent

After app creation and permission configuration:

1. Open the M365 Application Integration entry point supplied by Praveen, or the IRIS Entra Services route supplied by Arif, and select the API-permissions/admin-consent request as directed by the actual form.
2. Reference the first request number, application/client ID, tenant ID, environment and confirmed application name.
3. For the current POC, request consent for **delegated `User.Read`, `Mail.Read`, `Mail.Send`**, with the sign-in/refresh scopes documented above. J&J policy may require administrator approval even where Microsoft permits user consent.
4. Supply the mailbox or IDMS/mail-enabled security group and owner approval required by the J&J process. For the own-mailbox pilot, ask which group/mailbox identification the team requires rather than inventing a shared mailbox requirement.
5. Include business justification, the matching architecture, app functionality and approved pilot users/group. These supporting items are listed in the supplied AI summary; verify the live KB/form requirements.

**Copy-ready consent description for the current POC:**

> Please review and approve delegated Microsoft Graph access for [confirmed application name], client ID [CLIENT_ID], tenant [TENANT_ID], created under [FIRST_REQUEST_NUMBER]. Requested Graph permissions are User.Read for the signed-in user's profile, Mail.Read for searching/importing their Outlook Inbox, and Mail.Send for replies sent only after their explicit review-screen approval. The app also requests openid, profile and offline_access for sign-in and token refresh. Approved pilot users/group: [PILOT_ASSIGNMENT]. Required mailbox/IDMS access scope and owner approval: [CONFIRMED_SCOPE_AND_APPROVAL]. Business justification and the current architecture are attached. Please confirm consent, assignment and any Exchange access restrictions applied under J&J policy.

**Scope clarification to include if the intake asks for a shared mailbox:**

> This POC uses delegated Microsoft Graph access to each signed-in employee's own Outlook mailbox. Please confirm which mailbox or IDMS/mail-enabled group information is required for this scenario in the admin-consent request. Approved pilot accounts and application-assignment group: [PILOT_ASSIGNMENT].

## Corrections to the AI-generated summary

- **The permission type is confirmed: Delegated.** The selected POC and current implementation use the signed-in employee's identity. Client credentials cannot use delegated permissions; see [Microsoft's client-credentials documentation](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow).
- **`Mail.ReadWrite` is not necessary merely to generate reply text.** The current app stores drafts in its own database and sends through `Mail.Send`. Exchange draft creation or other mailbox writes change the permission requirement. See the [Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference#mailreadwrite).
- **SAP BTP Destination Service with client credentials is a proposed design.** Current code uses MSAL in the backend and calls Graph directly through delegated user tokens; see [Microsoft's delegated access flow](https://learn.microsoft.com/en-us/graph/auth-v2-user).
- **Consent does not automatically create credentials or configure the application.** Credential setup, secret delivery, deployment configuration and live validation are separate steps.
- **Do not claim attachment-content processing is implemented.** The current Graph adapter fetches message bodies and does not fetch attachment contents.

Once J&J completes registration and consent, configure the backend using the settings in the existing [IT request](JNJ-IT-App-Registration-Request.md), disable guest access for the company rollout, and validate sign-in, mailbox access and an explicitly approved test send. This guide does not establish that the current code is deployed or that J&J tenant access is working.
