# WebVerse Labs Pro — HookLink Write-up

A technique-focused write-up for the **[HookLink](https://dashboard.webverselabs-pro.com/ranges/hooklink)** web range on [WebVerse Labs Pro](https://dashboard.webverselabs-pro.com).

- **Difficulty:** Medium
- **Flags:** 7
- **Theme:** broken access control, end to end
- **Outcome:** anonymous visitor → root RCE on the internal console host

> No flags are printed — the write-up covers the *technique*, not the answers, per the
> platform's submission guidelines. All work was done in an authorized lab environment.

## Read it

**→ [hooklink-writeup.md](hooklink-writeup.md)**

## What's inside

HookLink is a mock dating-app platform (app + API, media, subscriptions, and an internal
Trust & Safety console behind an nginx reverse proxy). The write-up walks the full chain and
the lesson behind each step:

| # | Finding | Class |
| --- | --- | --- |
| 1 | Member enumeration via `GET /api/users/:id` | IDOR |
| 2 | Private photos + directory listing | Broken access control |
| 3 | Password-reset token returned in the API response | Account takeover |
| 4 | Precise-distance "nearby" oracle | Geolocation disclosure |
| 5 | `PATCH /api/users/me` mass assignment of `role` | Privilege escalation |
| 6 | Console exposes moderation notes, billing, PII | Broken access control |
| 7 | `exec()` on user input in the export tool | Command injection → root RCE |

**The chain:** register → IDOR member dump → reset-token account takeover → mass-assign self
to moderator → Trust & Safety console → internal PII → command injection → root RCE.

## Takeaway

Almost every finding is a missing authorization check or unvalidated input. Authorization
isn't a single front-door gate — it's a check on *every object* and *every request*.

---

*Author: Pratham Brahmbhatt · Write-up for the HookLink range on WebVerse Labs Pro. Authorized lab environment only.*
