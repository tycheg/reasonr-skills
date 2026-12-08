---
name: reasonr-signin
description: Give a ReasonR project people's sign-in and accounts with the authentication module (reasonr-auth) and Keycloak — the module, the ACL lines, the engine's oidc authentication and session, the realm from the model, customers by phone on the app's screens, invitations and disabling, the sign-in portal for development and demos, Keycloak locally and in Kubernetes. Use when a project needs sign-in, registration, invitations, account deletion, or a way to sign in as someone to try an app.
---

# Sign-in with the authentication module

A project writes no sign-in code. Keycloak answers who a person is; the model answers what they may do (reasonr-access). The module `github.com/tycheg/reasonr-auth` ties them, and most of it is generated from the model.

## In the model

1. `reasonr.yaml`: `requires: { github.com/tycheg/reasonr-auth: vX.Y.Z }` (in development `replace` with a checkout).
2. In each bounded context whose actors are people, an ACL line: `acl Auth` / `actor Rider = Auth.User`. The person's id is the token's `sub` in every context.
3. Apps admit the identity actor and the domain actor: `app(Auth.User, Riders.Rider) Rider`. Static roles go in parentheses too: `app(Auth.User, Organization.Employee, admin) Office`.
4. `Auth.User` keeps the profile from the token. The engine calls `SignedIn(profile)` after each sign-in; react to `Auth.User.registered` in your context's ACL to make your own actor of a new person.
5. Your flows reach the account through an ACL file in the module's context, `src/contexts/Auth/<source>.acl.rr`:

```rr
acl Organization
  on Organization.Employee.dismissed
    [User.Id(id)].Disable()
```

Administrators (`authAdmin`, given in Keycloak) have the `Accounts` app: Invite by email, Disable/Enable, Sign out everywhere, Delete (forget). Its requests go to the external system `Auth.Identity`. Tests and demos have its fake; production runs the module's `identity` package or `reasonr-auth serve`.

## Tests

- Give `SignedIn` in `given`; it is the engine's call, not a person's action (the web driver has no place for it).
- An email someone has is refused by the fake after `Identity.Take(email: …)`.
- No tests of `forbidden` for access lists.

## The engine (`engine.yaml`)

```yaml
auth:
  - type: oidc
    issuer: https://sso.example.com/realms/{tenant}   # a realm per tenant: the issuer names the tenant
    actor: { type: Auth.User }
ingress:
  - type: http
    ui:
      auth:
        session:                                       # the engine keeps the tokens; the browser has a cookie
          public: https://app.example.com
          key_env: REASONR_SESSION_KEY
          phone: { verify: { type: twilio, account_env: TWILIO_ACCOUNT, token_env: TWILIO_TOKEN, service: VA… } }
integrations:
  auth: { key_env: REASONR_INTEGRATIONS_KEY }          # the engine's key: also its key to Keycloak
```

## The realm

`reasonr-auth realm|apply|seed|serve`:
- `apply --tenant acme --engine https://app.example.com --phone Rider,Driver --smtp host:25 src` makes or updates the realm: a client per app, static roles, the phone sign-in for the customer apps, mail.
- `realm --check realm.json` in CI fails when the model changed the realm.
- `seed` makes the demo people users with their ids and the password `demo`.
- A tenant's administrator gives static roles in their realm's console. The same phone in two tenants is two people.

## Customers by phone

The app's `SignIn` screen asks the number and calls `signIn(number)`. Keycloak brokers to the engine, which texts the code and brings the person back with `?_phone=1`. The screen gets `phone` (`PhoneStep`) and asks the code. Keycloak's pages never show; test mode's code is `000000`.

## Development and demos

- `reasonrd dev` with no Keycloak: the sign-in portal at `/ui/` (app → actor type → role → person) signs in with the test scheme, as a Keycloak token would. A person's label in the portal is the actor's first string field, the detail the second one: name the fields so.
- With Keycloak: `docker compose -f env/compose.yaml up -d` in the module (Keycloak at :8180, Mailpit at :8025), `reasonr-auth apply` with `--internal http://host.docker.internal:<port>`, `reasonrd dev --config <with oidc and session> --integrations Identity=http://localhost:8097`, `reasonr-auth serve --test-auth`. In test mode the portal also offers "Sign in with an account".
- After restarting `reasonrd dev` in memory, the demo's ids change: delete the realm and apply and seed again.
- Kubernetes: `kubectl apply -k env/k8s` gives Keycloak and Mailpit as plain non-root Deployments. Each test makes its tenant's realm through the Admin API, so one Keycloak serves every worker. Nothing starts containers by itself.
