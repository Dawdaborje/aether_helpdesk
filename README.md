<p align="center">
  <img src="./assets/helpdesk.svg" alt="Aether Helpdesk" width="96">
</p>

<h1 align="center">Aether Helpdesk</h1>

<p align="center">
  <strong>Tickets, SLA, canned replies, a knowledge base, a customer portal, email, satisfaction surveys and automation.</strong><br>
  9 plugins on the Aether platform. Only <code>helpdesk</code> and <code>helpdesk_ticket</code> are required.
</p>

---

## Why teams choose it

| | |
|---|---|
| **One thread per ticket** | Public replies and internal notes sit in one thread, so nothing is lost between agents. |
| **SLA that respects business hours** | Clocks run on business hours, pause while a ticket waits on the customer, warn before they run out and record misses. |
| **Works with or without an account** | The portal lets customers search, ask, follow, reply, rate and reopen a request without signing in. |
| **Tickets from anywhere** | The web, email, the portal or an agent. Mail is routed by mailbox, with a block list and quoted-reply trimming. |
| **Help that deflects tickets** | A knowledge base with revisions, audiences and ranked search that shows what people could not find. |
| **Modular** | Plugins talk through events, so every plugin beyond the first two is optional. |

## What it covers

**Handling tickets**
Round-robin or load-based assignment, merge and split, time tracking, ratings and a live board. Customers are party-owned.

**Response**
Business-hours SLA policies, canned replies with merge fields (personal, team or shared) and suggestions for the ticket at hand, and one-click macros.

**Self-service**
A help centre with a knowledge base and a customer portal. Mail into tickets through mailboxes that route by team, type and priority.

**Feedback and rules**
Satisfaction surveys sent when a ticket is solved, with reminders, expiry, low-rating alerts and reports. Rules that act on events or on the clock, with a dry run and a log of every run.

## The plugins (9)

| Plugin | What it does | Tests |
|---|---|---|
| [`helpdesk`](./helpdesk) | Teams, agents, priorities, ticket types, tags, settings, seed data | n/a |
| [`helpdesk_ticket`](./helpdesk_ticket) | Tickets, one thread of replies and notes, assignment, merge, split, time, ratings, board | e2e 82/82 |
| [`helpdesk_sla`](./helpdesk_sla) | Business-hours SLA policies and clocks that pause while waiting | e2e 35/35 |
| [`helpdesk_canned`](./helpdesk_canned) | Canned replies with merge fields, scopes, suggestions, signatures | e2e 27/27 |
| [`helpdesk_kb`](./helpdesk_kb) | Knowledge base: revisions, audiences, ranked search, gaps, deflection | e2e 43/43 |
| [`helpdesk_portal`](./helpdesk_portal) | Customer portal: help search, ask, follow, reply, rate, reopen | e2e 22/22 |
| [`helpdesk_email`](./helpdesk_email) | Mail in: secret webhook, routing mailboxes, block list, retrying inbox | e2e 29/29 |
| [`helpdesk_csat`](./helpdesk_csat) | Satisfaction surveys by link, reminders, expiry, alerts, reports | e2e 28/28 |
| [`helpdesk_automation`](./helpdesk_automation) | Event and clock rules, macros, dry run, run log | e2e 35/35 |

## Getting started

Build a plugin with `make -C <plugin>`. Load the workspace:

```sh
aether -c project/test/aether.toml --load-plugins ../../plugins/helpdesk
```

Roles live in `helpdesk`: `hd_agent`, `hd_manager` and `hd_admin`. Customers need no role. The members of the workspace are declared in [`workspace.toml`](./workspace.toml).

## Documentation

- **Design:** each plugin keeps its design next to its code, in `<plugin>/docs/design.md`.
- **Tests:** setting up and running the end-to-end scripts is described in [`tests/`](./tests).
- **Changes:** see [`CHANGELOG.md`](./CHANGELOG.md).

## Status

Version 0.1.0. All nine plugins are built, and the end-to-end results above are the last recorded counts.
