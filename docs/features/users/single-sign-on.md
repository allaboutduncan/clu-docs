---
description: Sign users in to CLU from the identity headers of an auth proxy such as Authentik, Authelia, oauth2-proxy or Tailscale
---

# Single Sign-On

!!! info "New in v7.6"
    Single sign-on from a reverse proxy is new in **v7.6**. It is off until you turn it on.

If an auth proxy already signs your users in (**Authentik**, **Authelia**, **oauth2-proxy**, **Tailscale serve**), CLU can take the user from the proxy's headers. Nobody has to log in twice, and an install where nobody has a CLU password is no longer open to anything that reaches the port directly.

Set it up under **Settings → System → Single Sign-On**. Like the rest of Settings, it's [Store Owner](roles.md) only.

<!-- TODO: screenshot — Settings → System → Single Sign-On (assets/users/sso-settings.png) -->

## Settings

| Setting | What it does |
| --- | --- |
| **Sign users in from the proxy's headers** | Turns single sign-on on. |
| **Trusted proxy addresses** | The IP addresses or CIDR ranges your proxy connects from, comma-separated (for example `172.18.0.5`). The headers are honoured only on requests from these addresses. **List the proxy itself, not a whole Docker network**: every address listed can sign in as anyone. |
| **Sign-out URL** *(optional)* | Where **Logout** sends a user the proxy signed in, usually your proxy's own sign-out page. |
| **Username header** | The header that names the user. |
| **Groups header** *(optional)* | The header that lists the user's groups. |
| **Group to role map** | One `group=role` per line, where the role is `owner`, `clerk` or `reader`. When a user is in several groups, the highest role wins. |
| **Role when no group matches** | Reader, Clerk, or **No access**. |
| **Create an account at a user's first visit** | When on, a user the proxy names gets a CLU account the first time they visit. When off, only users who already have an account get in. |

Below the fields, a readout shows what CLU sees for the request you're making right now: whether it came from a trusted address, and which user and groups the headers name.

### Header names for common proxies

| Proxy | Username header | Groups header |
| --- | --- | --- |
| Authentik (the default) | `X-authentik-username` | `X-authentik-groups` |
| Authelia | `Remote-User` | `Remote-Groups` |
| oauth2-proxy | `X-Forwarded-User` | `X-Forwarded-Groups` |

Your proxy must set these headers itself and drop any copy a client sent. Forward-auth setups do this.

## Turning it on

Open CLU **through the proxy**, fill in the settings, and save. CLU refuses the save, and tells you why, unless the new settings recognise your own request: it has to come from a trusted address and carry a username. That way you can't lock yourself out by saving a typo.

The user the proxy names for you becomes a **Store Owner**. On a fresh install, the placeholder owner account is renamed to you, so any reading history you already have stays on your account.

## How it behaves

- **Trust is judged by the connection, not by `X-Forwarded-For`.** A client can write any `X-Forwarded-For` it likes, so CLU checks the address that actually connected.
- **Requests from anywhere else get the normal login.** Headers from an untrusted address are ignored. Accounts with a CLU password can still log in directly, and a direct request is never treated as the Store Owner, even when no account has a password.
- **No session cookie.** CLU reads the headers on every request, so going around the proxy never inherits a proxy sign-in.
- **Roles follow groups for proxy-created accounts.** An account the proxy created gets its role from the group map at every visit. Accounts you made on the [Users page](managing-users.md) keep the role you gave them. The last Store Owner is never demoted.
- **New accounts see nothing at first.** A new Reader or Clerk needs [folder grants](library-and-folder-access.md) before they see any comics.
- **Refused users get a 403.** A user the proxy names but CLU won't admit (disabled, no group with access, or auto-create off) gets an error page, not a login form.

## What it doesn't change

- **OPDS reader apps and API clients** don't go through the proxy's login. Give them an [API token](my-account.md#api-tokens), or a CLU password for [OPDS](../collection/opds.md) Basic auth.
- **Custom Headers** under **Settings → Downloads → Direct Downloads** are headers CLU *sends* on download requests (for example Cloudflare Access service tokens). They aren't used to identify anyone and work the same with single sign-on on or off. The browser extension's downloads need no sign-in either way.

## Locked out?

Set `CLU_SSO_DISABLED=1` on the container and restart. Single sign-on is then off, whatever is saved, and you can log in with a CLU password.

If you switch single sign-on off while no owner has a password, your browser stays signed in and CLU warns you to set one.

## Related

- [Roles & Permissions](roles.md)
- [Managing Users](managing-users.md)
- [First Run & Logging In](first-run.md)
