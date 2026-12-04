# Draft email to Nitin (copy into Outlook)

**To:** Verma, Nitin  
**Cc:** Ganesan, Ramachandran; DL-ITSDSIML1  
**Subject:** RE: API Permissions — shared mailbox details for AI4U CS Agent / TASK000028694976

**Attach:** `AI4U-CS-Agent-Architecture-Shared-Mailbox.jpg`  
(also available as `AI4U-CS-Agent-Architecture.drawio`)

---

Hi Nitin,

Thank you for the guidance. Please find the details required for the Application / Delegated access review.

### Clarification on the Entra app currently on the ticket

The ticket currently lists:

- **App Name:** SAP BTP PLATFORM SUBACCOUNT - JNJ-MT-PRD  
- **App Id:** `e861aec8-56ac-417c-aefe-847af8a93100`

That registration is the **BTP platform / subaccount** Entra app (it already has directory application permissions such as Group.Read.All / User.Read.All). It was linked because CMDB CI `jnj-mt-prd-na` was used when the POC did not yet have its own CMDB application record.

The product that needs Outlook/Graph mail access is **AI4U CS Agent** (BAIP Customer Service Email Assistant). Please advise if we should continue on this task with mail permissions on the listed app, or create/associate a dedicated Entra app for AI4U CS Agent. We will follow IAM’s preferred path.

Configured Graph mail permissions on the app (pending admin consent):

- Microsoft Graph **Application** `Mail.Read` — Read mail in all mailboxes *(Messaging: please scope Exchange application access to the shared mailbox below)*  
- Microsoft Graph **Application** `Mail.ReadBasic` — Read basic mail in all mailboxes  

We also need **Application `Mail.Send`** if Messaging approves send-from-shared-mailbox after human approval in the app. Please confirm whether to add that now.

### Information requested

**1. Application name and Client id**  
- Application name (product): **AI4U CS Agent** / BAIP Customer Service Email Assistant  
- Client id currently on ticket: `e861aec8-56ac-417c-aefe-847af8a93100` (BTP platform app — confirm if this is the correct target for mail consent)  
- Directory (tenant) ID: `3ac94b33-9135-4821-9502-eafda6592a35`

**2. Shared Mailbox email address associated with the application**  
`BAIP-JNJ-CX-MT-DEV@its.jnj.com`

**3. Owner approval for the Shared Mailbox**  
Owner: **Ramachandran Ganesan** — `RGanesa6@its.jnj.com`  
Ram is copied on this email for owner confirmation / approval as required by Messaging.

**4. Mail-enabled security group (IDMS)**  
Please confirm if an additional IDMS / mail-enabled security group is required when access is already bound to the shared mailbox above.  
If yes, our intent is an **approved pilot assignment group** for who may sign into the application.  
Pilot / assignment group: *[insert IDMS group if available — otherwise ask Messaging what to create]*

**5. Business justification for the requested access**  
SAP BAIP Engineering is developing AI4U CS Agent, a customer-service email assistant hosted on SAP BTP. Approved pilot users sign in through Microsoft Entra ID, search/import selected emails from the **shared DEV mailbox** `BAIP-JNJ-CX-MT-DEV@its.jnj.com`, and prepare AI-assisted reply drafts (SAP AI Core). Drafts are stored in the application for human review. Mail is sent through Microsoft Graph **only** when a signed-in user explicitly chooses approve-and-send. The application never collects J&J passwords.

**6. Application architecture diagram**  
Attached: **AI4U-CS-Agent-Architecture-Shared-Mailbox.jpg**  
Diagram shows: Browser → BTP (React + Node) → Entra sign-in → Graph access to shared mailbox `BAIP-JNJ-CX-MT-DEV@its.jnj.com` (owner `RGanesa6@its.jnj.com`) → PostgreSQL drafts/audit → SAP AI Core for classify/draft.

**7. Description of the application or connector functionality**  
- Entra sign-in for approved pilot users  
- On-demand search/read of the shared mailbox Inbox via Microsoft Graph (`/users/{shared-mailbox}/...`)  
- Prepare AI-assisted reply drafts; human review required before send  
- Optional send via Graph from the shared mailbox after explicit approval  
- Optional manual `.msg` / `.eml` upload as a secondary path  
- Per-user work queues and audit trail inside the application  
- No unattended mailbox polling / webhook in this POC phase  

**Redirect URI** (to confirm on the approved Entra app):  
`https://cs-agent.cfapps.us10.hana.ondemand.com/api/v1/auth/callback`  
(Local testing only if approved: `http://localhost:8080/api/v1/auth/callback`)

Please route to @DL-HCL Global Messaging Operations T2 as needed for Exchange API permission / shared-mailbox scoping. Once you confirm the correct Entra app target and any IDMS group requirement, we will complete any remaining permission configuration and wait for your consent/approval.

Thanks,  
Vishnu Yeruva  
AI COE / SAP BAIP Engineering
