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

## Overall design

```mermaid
flowchart LR
    u([User]) --> ua["User app"]
    a([Admin]) --> aa["Admin app"]
    subgraph frontend["frontend"]
        ua
        aa
    end
    ua -->|REST, JWT| be["backend<br/>Go, Gin"]
    aa -->|REST, JWT| be
    cli["cli-tool"] -->|REST| be
    be --> pg[("PostgreSQL<br/>users, wallets, history,<br/>requests, audit log")]
    be --> rd[("Redis<br/>sessions, rate limits,<br/>RBAC sync, node ids")]
    be -.->|logs| fb["Fluent Bit"]
    fb -.-> lk["Loki"]
    lk -.-> gf["Grafana"]
```

Everything runs on Kubernetes from the [deployment](https://github.com/Template7/deployment)
Helm chart; locally, the chart also runs PostgreSQL and Redis in the cluster.

| Repo | What |
|:-----|:-----|
| [backend](https://github.com/Template7/backend) | The REST API: auth (JWT access tokens, rotating refresh tokens, sessions), users and the single admin, wallets, transfers, deposit and withdraw requests, audit log, admin dashboard. Go, Gin, PostgreSQL, Redis, Casbin; Swagger docs. |
| [frontend](https://github.com/Template7/frontend) (private) | Two web apps on the backend's API: the user app and the admin app, kept apart so the admin one can be locked down. React, TypeScript, Vite. |
| [deployment](https://github.com/Template7/deployment) | Helm chart for the backend (production defaults, a local values file), plus the Fluent Bit → Loki → Grafana log stack. |
| [cli-tool](https://github.com/Template7/cli-tool) | `template7-cli`: creates, funds and deletes test users, runs a demo and a random-traffic simulation through the API. |
| [common](https://github.com/Template7/common) | Go packages shared by the services: the structured logger (with trace ids) and the Redis client. |
| [protobuf](https://github.com/Template7/protobuf) | Protocol buffer definitions shared by the services (roles, account status, currencies) and the Go code generated from them. |

## Try it locally

Needs a local Kubernetes (OrbStack, Docker Desktop or kind) and Helm.

```sh
# the backend, with PostgreSQL and Redis, on http://localhost:31080
git clone https://github.com/Template7/deployment && cd deployment
helm upgrade --install backend ./backend -f ./backend/values/local.yaml -n template7 --create-namespace

# the admin account (once; asks for the password)
kubectl -n template7 exec -it deploy/backend -- ./backend create-admin --username admin

# some users and traffic
go install github.com/Template7/cli-tool/cmd/template7-cli@latest
template7-cli users create -n 5 && template7-cli demo
```

Each repo's README has the details: configuration, API notes, development and CI.
