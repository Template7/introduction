<p>
  <img align="left" src="resource/readme/logo.png">
</p>

# Template7

A template for a small, production-shaped service: a multi-currency wallet with users, an
admin, and a web front end, built, tested and deployed the way a real product would be.

<br/>

Users hold wallets in four currencies (ntd, usd, jpy, cny), transfer money to each other, and
ask to deposit or withdraw; the one admin approves or rejects those requests, manages users and
reads the audit log. The point is less the wallet than what surrounds it: authentication and
sessions, RBAC, rate limits, idempotent money calls, migrations, tests against real databases,
CI, container images and a Helm chart.

[See it](#see-it) · [Overall design](#overall-design) · [Repos](#repos) · [Try it locally](#try-it-locally)

## See it

### User app

Check balances and history, send money to another wallet, and ask for a deposit.

![User app: wallet history, a transfer, then a deposit request that waits for review](resource/readme/user-app.gif)

### Admin app

Watch the dashboard, approve or reject requests, look into a user's wallet, and read the audit
log of every admin action.

![Admin app: dashboard, approving and rejecting deposit requests, a user's wallet, the audit log](resource/readme/admin-app.gif)

### Assistant

Both apps have an optional chat assistant. It looks things up and prepares actions, but never
carries them out: each one appears as a card, and nothing is sent until you confirm it.

**For users:** ask about balances, history and requests, or have it prepare a transfer, a deposit
request or a withdraw request.

![User app assistant: checking a balance, then confirming a transfer and a deposit request it prepared](resource/readme/user-assistant.gif)

**For the admin:** ask about the dashboard, users, wallets, requests and the audit log, or have it
prepare an approval, a rejection (with the reason the user will see) or an account status change.

![Admin app assistant: listing pending deposits, then confirming an approval and a rejection it prepared](resource/readme/admin-assistant.gif)

Some things to ask:

| As a user | As the admin |
|:----------|:-------------|
| "Show my last 5 transactions" | "Which deposit requests are pending?" |
| "Send 85 usd to `<wallet id>` for concert tickets" | "Approve alice's 500 usd deposit" |
| "Request a 500 usd deposit, note: bank ref 77142" | "Reject bob's: no matching bank transfer" |

(The waits for the model's replies are shortened in the recordings.)

### Logs

The backend writes JSON logs, which Fluent Bit ships to Loki. In Grafana: start from everything,
narrow to the rejected requests, then follow one request by its trace id.

![Grafana Explore: all backend logs, only rejected requests, then one request by trace id](resource/readme/logs.gif)

## Overall design

```mermaid
flowchart LR
    u([User]) --> ua["User app"]
    a([Admin]) --> aa["Admin app"]
    subgraph frontend["frontend"]
        ua
        aa
    end
    ua --> be["backend<br/>Go, Gin"]
    aa --> be
    ua -.-> cb["chatbot<br/>(optional)"]
    aa -.-> cb
    cb -.-> be
    cli["cli-tool"] --> be
    be --> pg[(PostgreSQL)]
    be --> rd[(Redis)]
    be -.->|logs| fb["Fluent Bit"]
    fb -.-> lk["Loki"]
    lk -.-> gf["Grafana"]
```

Everything runs on Kubernetes from the [deployment](https://github.com/Template7/deployment)
Helm charts; locally, the backend chart also runs PostgreSQL and Redis in the cluster. Dotted
lines are optional parts: the log stack and the assistant.

## Repos

| Repo | What |
|:-----|:-----|
| [backend](https://github.com/Template7/backend) | The REST API: auth (JWT access tokens, rotating refresh tokens, sessions; Google sign-in for the admin), users and the single admin, wallets, transfers, deposit and withdraw requests, audit log, admin dashboard. Go, Gin, PostgreSQL, Redis, Casbin; Swagger docs. |
| [frontend](https://github.com/Template7/frontend) | Two web apps on the backend's API: the user app and the admin app, kept apart so the admin one can be locked down. React, TypeScript, Vite. |
| [chatbot](https://github.com/Template7/chatbot) | Optional AI assistant in both apps, running on Claude or Gemini. It reads with the signed-in user's or admin's own token and only drafts actions (transfers and requests; approvals, rejections and account status changes); nothing is sent until they confirm. Go. |
| [deployment](https://github.com/Template7/deployment) | Helm charts for the backend (production defaults, a local values file) and the chatbot, plus the Fluent Bit → Loki → Grafana log stack. |
| [cli-tool](https://github.com/Template7/cli-tool) | `template7-cli`: creates, funds and deletes test users, runs a demo and a random-traffic simulation through the API. |
| [common](https://github.com/Template7/common) | Go packages shared by the services: the structured logger (with trace ids) and the Redis client. |
| [protobuf](https://github.com/Template7/protobuf) | Protocol buffer definitions shared by the services (roles, account status, currencies) and the Go code generated from them. |

## Try it locally

Needs a local Kubernetes (OrbStack, Docker Desktop or kind) and Helm; Go for the test data, and
Node 24 for the web apps. The admin signs in with Google only, so you also need an OAuth client:
in the [Google Cloud console](https://console.cloud.google.com/auth/clients), create one of type
**Web application** with these authorized redirect URIs (the trailing slashes matter), and copy
its client ID. The client secret isn't used.

- `http://localhost:5181/` for the admin app
- `http://localhost:8765/` for `template7-cli`

While the consent screen is in testing, add your Google account there as a test user.

**1. Backend**, with PostgreSQL and Redis, on http://localhost:31080 (Swagger at
[`/swagger/index.html`](http://localhost:31080/swagger/index.html)):

```sh
git clone https://github.com/Template7/deployment && cd deployment
helm upgrade --install backend ./backend -f ./backend/values/local.yaml -n template7 --create-namespace \
  --set config.auth.google.clientId=<client id> \
  --set 'config.auth.google.adminEmails={you@gmail.com}'
kubectl -n template7 rollout status deploy/backend

# the admin account (once)
kubectl -n template7 exec deploy/backend -- ./backend create-admin --username admin
```

**2. Some users and traffic** (`login` opens the browser to sign in as the admin):

```sh
go install github.com/Template7/cli-tool/cmd/template7-cli@latest
template7-cli login
template7-cli users create -n 5 && template7-cli demo
```

**3. Web apps**, from the directory you keep your checkouts in:

```sh
git clone https://github.com/Template7/frontend && cd frontend
corepack enable && pnpm install
export BACKEND_URL=http://localhost:31080
pnpm dev:user     # http://localhost:5180, sign in as fakeuser001 / fake-password
pnpm dev:admin    # http://localhost:5181, sign in with Google; in a second terminal (export BACKEND_URL there too)
```

**4. Logs** (optional): install Loki, Grafana and Fluent Bit as described in
[deployment → Logging](https://github.com/Template7/deployment#logging-optional), then open
Grafana's Explore and try:

```logql
{job="backend"} |= "request rejected" | json | line_format "{{.status}} {{.method}} {{.path}} {{.error}}"
{job="backend"} | json | traceId="..."
```

**5. Assistant** (optional): needs a Claude or Gemini API key. Install it as described in
[deployment → Chatbot](https://github.com/Template7/deployment#chatbot-optional); it listens on
http://localhost:8090, where both dev servers look for it. Then open **✦ Assistant** in either app.

Each repo's README has the details: configuration, API notes, development and CI.
