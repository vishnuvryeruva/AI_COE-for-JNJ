# DEV shared mailbox — run checklist

IAM granted **Application** `Mail.Read` + `Mail.Send` on:

- App: `SAP BTP PLATFORM SUBACCOUNT - JNJ-MT-PRD`
- Client ID: `e861aec8-56ac-417c-aefe-847af8a93100`
- Tenant ID: `3ac94b33-9135-4821-9502-eafda6592a35`
- Shared mailbox primary SMTP: `RA-BAIP-JNJ-CX-MT-DEv@its.jnj.com` (alias `RA-BAIP-JNJ-CX-MT-DEv`; display name may show as `BAIP-JNJ-CX-MT-DEV`)

## 1. Client secret

1. Entra → App registrations → that app → **Certificates & secrets** → New client secret  
   (or ask IAM if they already issued one)
2. Put it in both:
   - `cs-agent/.env`
   - `cs-agent/backend/.env`  
   Replace `REPLACE_WITH_CLIENT_SECRET_FROM_ENTRA`

## 2. Redirect URI

Register this **Web** redirect URI on the same Entra app (Authentication):

- Vite local: `http://localhost:5173/api/v1/auth/callback`  
- Docker local: `http://localhost:8080/api/v1/auth/callback`

Match `AZURE_REDIRECT_URI` in `.env` to the one you registered.

## 3. Run (hot reload)

```bash
cd cs-agent
npm install
npm install --prefix backend

# Terminal 1 — needs Postgres matching .env (or use Docker for DB only)
npm run backend

# Terminal 2
npm run dev
```

Open http://localhost:5173 → Sign in with J&J → Find emails (searches the shared mailbox).

## 4. What the code does now

- Sign-in: Entra OIDC (`User.Read` + openid/profile/offline_access only when shared mailbox is set)
- Mail: app-only token → Graph `/users/RA-BAIP-JNJ-CX-MT-DEv@its.jnj.com/...`
- Approve & send: sends **from the shared mailbox**

## 5. Still confirm with Messaging

Ask that Exchange application access is limited to `RA-BAIP-JNJ-CX-MT-DEv@its.jnj.com` only.

**Do not mail `BAIP-JNJ-CX-MT-DEV@its.jnj.com`** — that address does not exist (NDR: unknown To). Use the `RA-` primary SMTP.
