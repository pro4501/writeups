# HookLink — WebVerse Labs Pro (Web Range) Write-up

**Range:** [HookLink](https://dashboard.webverselabs-pro.com/ranges/hooklink) on [WebVerse Labs Pro](https://dashboard.webverselabs-pro.com) · **Difficulty:** Medium · **Flags:** 7
**Author:** Pratham Brahmbhatt

> This write-up covers *technique*, not answers — no flags are printed here, per the
> platform's writeup guidelines. All work was done inside the authorized lab range.

---

## What HookLink is

HookLink is a mock dating-app platform built as a small set of services behind a single
nginx reverse proxy that routes by hostname:

| Host | Service |
| --- | --- |
| `www` / `hooklink.local` | Marketing site |
| `app.hooklink.local` | Dating app + JSON API (cookie/JWT session) |
| `media.hooklink.local` | Photo / media service |
| `premium.hooklink.local` | Subscriptions service |
| `mod.hooklink.local` | Internal Trust & Safety console |

The whole range is one long lesson in **broken access control**. You start as an anonymous
visitor and, by chaining small authorization gaps, end with remote code execution on the
internal console host. None of the individual bugs are exotic — the point is how they
compound.

## Recon

A full TCP scan shows only `80/tcp` open; nginx out front, Express/Node behind it. The
interesting detail is the vhost routing: **undefined hosts 302-redirect to the marketing
site**, which masks the real services at first. Enumerate hostnames and watch for the ones
that *don't* follow that catch-all behaviour — those are the live services (`app`, `media`,
`premium`, `mod`). The app's own client JavaScript (`/js/app.js`, `/js/discover.js`) then
documents most of the vulnerable endpoints for you.

Register a throwaway account on the app to get an authenticated session, and start there.

---

## 1 — IDOR: member enumeration

**Class:** Insecure Direct Object Reference

The API exposes `GET /api/users/:id` and performs no ownership or relationship check. Any
authenticated user can read any other user's full record simply by changing the ID. Iterate
the ID range and you harvest the entire member directory — emails, roles, orientation,
lifestyle fields.

**Takeaway:** enforce per-object authorization on every record the API returns, expose only
fields the requester is entitled to, and prefer non-sequential identifiers.

## 2 — Broken access control + directory listing (media)

The media host serves any user's **private** album files to any authenticated user, and it
has **autoindex (directory listing) enabled**. Requesting a user's private directory returns
a browsable listing, which also reveals files that were never meant to be web-reachable.

**Takeaway:** authorize media access against ownership/match state, serve assets through
signed, scoped, expiring URLs, disable directory listing, and keep non-asset files out of
the web root.

## 3 — Password-reset token disclosure → account takeover

**Class:** Authentication / information disclosure

`POST /api/auth/forgot-password` returns the password-reset link — **including the valid
token** — inside the API response (in a debug `_meta` field), for any email address. There
is nothing to intercept: the endpoint simply returns the secret. Pass the token to
`POST /api/auth/reset-password` and you own the account.

**Takeaway:** never return reset tokens/links to the client; deliver them out-of-band only.
Strip debug metadata from production responses. Keep tokens short-lived, single-use and
rate-limited.

## 4 — Precise-geolocation oracle ("Crossed Paths")

`GET /api/nearby?lat=&lng=` returns **sub-metre-precise** distances to other users, even
though the UI only offers a coarse city picker. That precision is a trilateration oracle:
sample the distance to a target from a few known coordinates and you can resolve their exact
position. Query at a user's precise location and the feature confirms a "crossed paths"
event outright.

**Takeaway:** never expose raw distances or coordinates to clients. Snap to coarse buckets
server-side, add jitter, cap precision, and rate-limit location queries.

## 5 — Mass assignment → privilege escalation → staff console

**Class:** Mass assignment / over-posting

`PATCH /api/users/me` binds request fields straight onto the user record with no allow-list,
so a normal user can set their own `role` to `moderator`. The internal Trust & Safety console
(`mod.hooklink.local`) authorizes by the live DB role **and explicitly denylists the seeded
staff accounts** — which is the hint that taking over a real staff account (via #3) is *not*
the intended path. Growing your own moderator through mass assignment is. Once promoted, the
console opens, and its `/admin/system` page leaks the shared service signing secret.

**Takeaway:** whitelist exactly which fields a profile update may change; never accept
`role`, subscription tier or other privilege fields from client input. Put privileged
mutations behind dedicated, authorized endpoints.

## 6 — Broken access control inside the console

The console's user-detail pages expose internal admin notes, full billing details (card
type, last four, billing address), date of birth, and all of a member's intimate "Deep
Match" answers — to anyone who can reach the console, which (per #5) is any user.

**Takeaway:** gate the console behind authorization that cannot be reached through a
client-settable field, apply least-privilege field exposure, and log access.

## 7 — Command injection → RCE (root)

**Class:** OS command injection

The console's export feature signs a manifest over a user-supplied `label` by concatenating
it into a shell command, roughly:

```js
exec('echo ' + label + ' | sha256sum', ...)
```

Because the input lands inside a live shell command, a crafted `label` executes arbitrary
commands — and the service runs as **root**. From that shell you can read the environment
(shared JWT signing secret, database credentials, internal service map) and reach the full
data store.

**Takeaway:** never pass user input to a shell. Compute the signature in-process (e.g.
`crypto.createHmac`), or if a subprocess is unavoidable use `execFile`/`spawn` with an
argument array and strict validation. Run services as a non-root user.

---

## The chain

```
register → IDOR member dump → reset-token account takeover
        → mass-assign self to moderator → Trust & Safety console
        → broken access control (internal PII) → command injection → root RCE
```

The media (#2) and geolocation (#4) issues sit off to the side but independently expose
private photos and precise real-world locations of every member.

## Lessons

Almost every finding here is either a **missing authorization check** or **trusted-looking
input that wasn't validated**. Authorization is not a single front-door gate; it's a check on
*every object* and *every request*. A consistent "deny by default, then verify ownership"
posture, plus never handing user input to a shell, would have broken this chain at multiple
points.

---

*Write-up for the [HookLink range on WebVerse Labs Pro](https://dashboard.webverselabs-pro.com/ranges/hooklink). Authorized lab environment only.*
