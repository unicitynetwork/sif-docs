---
title: Management endpoints (beta)
description: The /manage/* API for rules, policies, detectors, keys, audit, and notifications.
---

> **Status: beta.** Used by the dashboard and by operator scripts. Shapes may evolve before 1.0.

:::caution[Admin scope required]
The `/manage/*` endpoints are the operator/SRE surface. On the hosted instance, API keys issued to design partners do **not** grant the `manage` scope — these calls will return `403 forbidden`. Use [Fleet › Keys](../dashboard/fleet-keys.md) for the equivalent workflows, or self-host where you control scope.
:::

The `/manage/*` family is the admin surface — read and write the gateway's configuration, read the audit log. **The management API runs on a separate port** from the guard API (default `SEMANTICD_PORT + 1` — see [Health and status](health-and-status.md) for the three-port architecture). All non-auth endpoints require a JWT obtained from `/manage/auth/login`.

Grounded in [`crates/semd-manage/src/router.rs`](https://github.com/unicitynetwork/semanticd/blob/main/crates/semd-manage/src/router.rs).

## Auth

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/manage/auth/login` | Exchange `{username, password}` for a 24 h JWT |
| `GET` | `/manage/auth/me` | Current user (requires JWT) |

```bash
curl -X POST https://<manage-host>/manage/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"<your_password>"}'
```

Response:

```json
{
  "access_token": "<JWT>",
  "refresh_token": "<opaque token>",
  "expires_at": "<ISO-8601>"
}
```

Send `Authorization: Bearer <access_token>` on every subsequent management call. The
access token lasts 15 minutes (`expires_at`); `POST /manage/auth/refresh` with
`{"refresh_token": "..."}` returns a new pair.

## Rulesets and rules

**A rule is an object; a ruleset is a named list pointing at rules.** One rule
may be in several rulesets at once, or in none. `rule_id` is unique per tenant,
so a rule is addressable on its own at `/manage/rules/{id}` — but there is no
`GET /manage/rules` collection, and a rule is authored *into* a ruleset.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/manage/rulesets` | List all rulesets |
| `POST` | `/manage/rulesets` | Create a ruleset |
| `GET` | `/manage/rulesets/{id}` | Get a ruleset |
| `PATCH` | `/manage/rulesets/{id}` | Update ruleset metadata |
| `DELETE` | `/manage/rulesets/{id}` | Delete a ruleset |
| `POST` | `/manage/rulesets/{id}/clone` | Copy a ruleset under a new id, optionally retiring the source |
| `GET` | `/manage/rulesets/{id}/policies` | The policies that attach this ruleset |
| `GET` | `/manage/rulesets/{ruleset_id}/rules` | List rules in a ruleset |
| `POST` | `/manage/rulesets/{ruleset_id}/rules` | Author a new rule into a ruleset |
| `PUT` | `/manage/rulesets/{ruleset_id}/rules` | Replace which rules it holds, ordered |
| `GET` | `/manage/rules` | The whole library — every rule, in a ruleset or not |
| `GET` | `/manage/rules/{id}` | Get a rule directly by ID |
| `PATCH` | `/manage/rules/{id}` | Update a rule |
| `DELETE` | `/manage/rules/{id}` | Delete a rule |
| `POST` | `/manage/rules/{id}/test` | Run one probe against this rule alone |
| `GET` | `/manage/rules/stats` | Aggregate rule statistics |
| `POST` | `/manage/policies/validate-pattern` | Validate a rule match specification without saving it |

### Validate a pattern without saving

`POST /manage/policies/validate-pattern` takes the same `match_spec` and
`score` accepted when a rule is created or updated:

```json
{
  "match_spec": {
    "type": "regex",
    "patterns": ["ignore.*instructions"]
  },
  "score": 0.8
}
```

The response is `200` for both valid and invalid specifications because the
validation result is the requested resource. An invalid regex includes its
JSON Pointer and its position within that pattern when available:

```json
{
  "valid": false,
  "error": "Invalid regex '[invalid': regex parse error…",
  "position": {
    "path": "/match_spec/patterns/0",
    "offset": 0,
    "line": 1,
    "column": 1
  }
}
```

Malformed request JSON still receives the ordinary `400` or `422`, and callers
without `rules:author` receive `403` before the body is parsed. The endpoint
does not write a rule, recompile a ruleset, or change the active policy.

### Membership is its own verb

`PUT /manage/rulesets/{ruleset_id}/rules` takes `{"rule_ids": ["<uuid>", …]}` —
the **whole** list, first reads first — and replaces what the ruleset holds. It
writes no rules: everything it names must already exist. This is how a rule gets
into a second ruleset, and how it comes out of one — the dashboard's **Add an
existing rule…** and **Remove from this ruleset…** are both this call.

The whole list, not a diff, because `position` is the flatten order and a
partial update could not carry it. It is the same shape
`PUT /manage/policies/{id}/rulesets` uses one level up.

An empty list is legal and empties the ruleset — unless a live policy attaches
it, which is refused: an attached ruleset holding nothing reads as protection
and contributes none.

It refuses a built-in ruleset with `409`: a shipped pack's rules come from its
file, so the next boot's sync would put back anything removed. Put the rules you
want in a ruleset of your own instead — they are the very same rows, so nothing
is copied and upstream fixes keep arriving.

`POST` to the same path is a different verb: it *authors a new rule* and adds it.
Use `PUT` for a rule that already exists, and `POST` for one that does not.

Rule create and update bodies may include `action` (`allow`, `flag`, `ask`, or
`block`) and `applies_to` (one or more of `prompt`, `tool_result`,
`generated_code`, `command`, or `tool_call`). These fields classify rules for
endpoint artefacts. They must either both be present or both be absent. On
`PATCH`, omitting them leaves the classification unchanged; sending
`{"action": null, "applies_to": []}` clears it. A variant with no directly
declared classification inherits from the rule it derives from.

Rule reads return the values declared directly on that rule. Consequently an
inheriting variant returns `"action": null` and `"applies_to": []`, even
though its effective classification is resolved from its lineage when the rule
is flattened or compiled. Reusing an existing `rule_id` in another ruleset must
describe the same rule, including its action and corpora; use a variant when the
second ruleset needs stricter values.

Taking a rule out of its **last** ruleset does not delete it: the rule is still
there, still owns its id, and is simply held by nothing. `GET /manage/rules`
lists it — that endpoint ignores membership, which is what every per-ruleset
listing cannot do — with `"ruleset_id": null` saying so. Put it back with the
`PUT` above, or delete it with `DELETE /manage/rules/{id}`, which is only
accepted once no ruleset holds it.

### Cloning a ruleset

`POST /manage/rulesets/{id}/clone` takes `{"new_ruleset_id": "…",
"disable_source": true}` — both optional; the id defaults to `<source>-custom`
and `disable_source` defaults to **true**. The copy and the retire happen in one
transaction, so there is no window where the source is off and nothing has
replaced it, and no window where both are on double-firing every rule.

What "copy" means depends on who owns the source. Cloning **one of your own**
rulesets shares the rules: the new ruleset points at the same rule objects, and
editing one edits both. Cloning a **built-in** forks them into editable rules of
your own, which is the only way to change what a shipped pack contains — and it
needs the platform role (`tenant:manage`), because `disable_source` retires that
pack for *every* tenant. The console does not offer it; this route is the way.

A forked copy stops receiving the fixes we ship. Reuse (the `PUT` above) or a
variant is usually what you want instead.

### Testing one rule

`POST /manage/rules/{id}/test` takes `{"content": "..."}` and answers the only
two questions a rule can answer on its own: did it match, and at what score.

```json
{
  "rule_id": "pii-email-basic",
  "matched": true,
  "evaluated": true,
  "note": null,
  "score": 0.8,
  "category": "pii",
  "severity": "high",
  "matches": [{"evidence": "...a@b.com...", "span_start": 12, "span_end": 19}]
}
```

**No `policy_id` and no data-plane key**, unlike `POST /manage/guard/test`. A
rule matches or it does not, whichever rulesets happen to hold it; a policy is
the separate layer that turns `score` into allow/flag/block, so a rule-scoped
test needs none — which is why this is gated on `rules:read` rather than
`payload:read`. Use `/manage/guard/test` when you want the whole pipeline
instead.

A **variant** answers with the pattern it inherits, since that is the pattern it
would screen with.

`evaluated` is `false` for `ml_model` and `yara` rules: the rule engine matches
compiled patterns and those two are run by a detector of their own, so `matched`
would be a result nobody computed. `note` says so, and the Tester is where they
get exercised.

### Which policies use a ruleset

`GET /manage/rulesets/{id}/policies` answers "who depends on this?" — and it is
the list you need when a `DELETE` is refused, because a ruleset a policy still
attaches is never cascaded (see [Errors](#errors)). The delete's `409` message
already names the policies; this endpoint is how you check *before* trying, or
after a refusal you no longer have in front of you.

It needs **`policy:read`**, not `rules:read` — what it discloses is policy
identities, not rule content. A ruleset this tenant cannot see is a `404`,
never an empty list: "used by nothing" and "not yours" are different answers.

The response is a bare JSON array, ordered by `policy_id`, with one object per
attaching policy:

```json
[
  {"id": "9f4c1b02-6d3a-4e18-8c77-2b5a90ef1d44", "policy_id": "customer-support"},
  {"id": "c1a77e63-0b92-4d51-9f28-6e30ab44c907", "policy_id": "strict"}
]
```

`id` is the policy's UUID (what the other `/manage/policies/{id}` routes take);
`policy_id` is its string id. An empty array means no policy attaches this
ruleset, so a `DELETE` would succeed. Nothing else is returned — no policy name,
description, or position.

## Policies

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/manage/policies` | List the active policies; `?include_archived=true` adds the archived ones |
| `POST` | `/manage/policies` | Create a new policy |
| `GET` | `/manage/policies/{id}` | Get one policy |
| `PATCH` | `/manage/policies/{id}` | Update a policy |
| `DELETE` | `/manage/policies/{id}` | Remove a policy — archives it once it has ever been published |
| `POST` | `/manage/policies/{id}/restore` | Bring an archived policy back |
| `GET` | `/manage/policies/{id}/rulesets` | The rulesets this policy runs, in flatten order |
| `PUT` | `/manage/policies/{id}/rulesets` | Replace that list, ordered |
| `GET` | `/manage/policies/{id}/flattened` | The rules the policy actually runs, after merging |
| `POST` | `/manage/policies/{id}/set-default` | Mark a policy as the default for unbound keys |

Policy shape matches [Concepts → Policies](../concepts/policies.md).

### Archiving, and the Policy ID an archived policy keeps

`DELETE` hard-deletes a policy that was never published. Once a version has
been published the policy is **archived** instead: the row and its versions
stay, because they are the record of what was in force at time T. There is no
purge: freeing the ID would mean deleting published version rows, which the
database refuses by design.

The archived row keeps its `policy_id`, so creating a new policy under that
**ID** is refused with `409`. The `name` is a separate column and is not
unique — a new policy may carry the same display name. So there are two ways
past the conflict, and the `409` message names both: give the new policy a
different `policy_id` and keep the name you wanted, or, if it is the same
policy coming back, `POST /manage/policies/{id}/restore` instead.

`policy_id` is the API's handle for the policy and cannot be changed after
creation, which is why the conflict is worth spelling out rather than retrying.

An archived policy is absent from `GET /manage/policies`; list it with
`?include_archived=true` (which is what the console's Policies screen does, so
the holder of a refused ID is visible there). Restoring is idempotent, needs
`policy:write`, and puts the policy back in force at the version it left on.

### Which rulesets a policy runs

Reads need `policy:read`; the `PUT` needs `policy:write`. A policy this tenant
cannot see is a 404, never an empty list — the two mean different things.

`GET` returns one object per attached ruleset — `position`, `id`, `ruleset_id`,
`version`, `description`, `enabled`, `is_builtin` — ordered by `position`
ascending. Gaps in `position` are legal: detaching a ruleset leaves the
survivors where they were.

`PUT` takes the whole list, because the order *is* the payload:

```json
{ "ruleset_ids": ["<uuid>", "<uuid>"] }
```

First in the array flattens first. An empty array detaches everything, which is
a legal state and a deliberate one. A ruleset named twice is refused (a ruleset
holds one position), as is one this tenant cannot see — both checked before
anything is written. The response is the same shape as `GET`.

### What the policy actually checks

`GET /manage/policies/{id}/flattened` merges every attached ruleset into the one
rule list the guard runs, so it is the answer to "what does this policy check?".
Summing the per-ruleset lists instead double-counts every rule id that appears in
more than one.

```json
{
  "attached_count": 42,
  "flattened_count": 40,
  "enabled_count": 38,
  "rules": [
    {
      "rule_id": "pii-fin-002",
      "score": 0.95,
      "severity": "critical",
      "action": "block",
      "applies_to": ["prompt", "tool_call"],
      "enabled": true,
      "defined_by": "pii-detection",
      "tightened_by": ["acme-tighten"]
    }
  ]
}
```

`attached_count` counts rule rows across every attached ruleset, repeats
included; `flattened_count` counts distinct rules after the merge. The two
differing is how you find an overlap. `enabled_count` is how many of those
actually run — the guard drops the rest, but they stay in `rules` with
`enabled: false`, because a rule that is attached and not firing is a different
fact from one that is absent.

`defined_by` names the ruleset the rule's pattern came from; `tightened_by`
names, in attachment order, those whose occurrence made it stricter, and is
empty in the common case. `action` is the strictest effective action and
`applies_to` is the union of effective corpora after resolving variant
inheritance and ruleset overlap. `action` remains `null` only when no occurrence
has edge classification.

A **variant** — a rule that tightens another, holding its own scalars and
inheriting the other's pattern — merges into the rule it tightens rather than
appearing beside it. `rule_id` is then the tightened rule's, because that is the
rule being reported on, and the variant's ruleset appears in `tightened_by`. A
policy that attaches a variant without the rule it tightens gets the variant
under its own id instead: there is nothing for it to merge into.

## Agent classes and enforcement

The registry of **agent classes** — the unit of policy for classed keys (see
[Concepts → Policies](../concepts/policies.md) and [Fleet ›
Agents](../dashboard/fleet-agents.md)). Reads need `registry:read` (viewer+);
writes need `registry:write` (operator+).

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/manage/registry/classes` | List this tenant's agent classes |
| `POST` | `/manage/registry/classes` | Register a new class. `slug` and `display_name` required; `policy_ids` optional |
| `GET` | `/manage/registry/classes/{*slug}` | Get one class; the catch-all preserves path-like slugs such as `eng/code-reviewer` |
| `PATCH` | `/manage/registry/classes/{*slug}` | Change display name, description, owner, tags, or the attached **`policy_ids`** — the edit this registry exists for |
| `POST` | `/manage/registry/retire/{*slug}` | Retire the class |
| `DELETE` | `/manage/registry/classes/{*slug}` | Delete the class and release its policy attachments |
| `GET` | `/manage/registry/enforcement` | Read the tenant's class-policy enforcement dial: `off`, `flag`, or `block` |
| `PUT` | `/manage/registry/enforcement` | Move the dial. Body: `{"enforcement": "off" \| "flag" \| "block"}` |
| `GET` | `/manage/registry/observed` | Agent classes seen in the audit log, registered or not, with call counts |

Retiring and deleting answer different questions. Retirement is the lifecycle
state: the row, its attachments and its audit joins stay, and keys already
bound to the class keep resolving through its policies. `DELETE` is the
cleanup path — it removes the class and cascades away its
`agent_class_policies` rows, so a policy whose last class this was becomes
archivable immediately afterwards. It **refuses with `409` while any live API
key still carries the class** (through `api_key_classes` membership or the
key's `agent_class_id`); move those keys to another class or to none first.
Revoked keys do not count — they cannot call again, so they never hold a class
back. Audit history is untouched by either: `audit_log.agent_class` records
the slug as text with no foreign key.

```bash
curl -X PATCH https://<manage-host>/manage/registry/classes/eng/code-reviewer \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"policy_ids": ["strict"]}'
```

See [Guard endpoint → Agent classes and `policy_id`](guard-endpoint.md#agent-classes-and-policy_id)
for what the dial actually gates, and [Rolling out
enforcement](guard-endpoint.md#rolling-out-enforcement) for the safe sequence
— including a restart caveat that matters.

## Detectors and models

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/manage/detectors` | List currently-loaded pattern detectors (non-ML) |
| `GET` | `/manage/models` | List loaded ML models |

There is **no** reload / unload endpoint on the live router.

## API keys

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/manage/api-keys` | List keys (secrets are never returned) |
| `POST` | `/manage/api-keys` | Create a new key. The secret is returned **only** in this response |
| `GET` | `/manage/api-keys/stats` | Aggregate key statistics |
| `GET` | `/manage/api-keys/{id}` | Get one key's metadata |
| `PATCH` | `/manage/api-keys/{id}` | Update `name`, `rate_limit_rpm`, `metadata`, `expires_at`. **Not** a policy — a key holds none; see `/agent-class` below |
| `DELETE` | `/manage/api-keys/{id}` | Delete the key row |
| `POST` | `/manage/api-keys/{id}/revoke` | Permanently invalidate (audit history retained) |
| `POST` | `/manage/api-keys/{id}/suspend` | Suspend — reject future requests, reversible |
| `POST` | `/manage/api-keys/{id}/reactivate` | Re-enable a suspended key |
| `POST` | `/manage/api-keys/{id}/rotate` | Issue a new secret for the same key record; the old secret stops working |
| `PUT` | `/manage/api-keys/{id}/agent-class` | Bind the key to an agent class: `{"agent_class_id": "eng/code-reviewer"}` |
| `DELETE` | `/manage/api-keys/{id}/agent-class` | Clear the binding — the key becomes caller-led |

> There is **no** `/disable` endpoint on the live router. "Suspend" is what other systems would call "disable" — reversible, audit-preserving. `/rotate` does exist (`crates/semd-manage/src/router.rs`) — see [Fleet › Keys](../dashboard/fleet-keys.md) for the dashboard flow.

```bash
curl -X POST https://sif.unicity.network/manage/api-keys \
  -H "Authorization: Bearer semd_admin_key" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "support-bot-prod"
  }'
```

Response (the only place the full secret appears):

```json
{
  "id": "b93f228d-23ae-45cb-a39b-490000889aea",
  "api_key": "semd_a3f0c8e1b2d97c4f6a8e2b1d3c5f7a9e",
  "key_prefix": "semd_a3f0c8e1",
  "name": "support-bot-prod",
  "created_at": "2026-06-07T18:42:10.123Z"
}
```

The full secret is the `api_key` field; `key_prefix` is the abbreviated form shown in lists, audit rows, and the dashboard. Rate limit, expiry, and status default to the key tenancy defaults and can be set with a follow-up `PATCH /manage/api-keys/{id}`. A key holds no policy of its own — bind it to an agent class with `PUT /manage/api-keys/{id}/agent-class`. Optional create fields: `tier`, `rate_limit_rpm`, `metadata`, `expires_at`.

## Users

A complete user-management surface (used by the dashboard for operator accounts). All require an admin JWT.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/manage/users` | List users |
| `POST` | `/manage/users` | Create a user |
| `GET` | `/manage/users/stats` | Aggregate user stats |
| `GET` | `/manage/users/{id}` | Get a user |
| `PATCH` | `/manage/users/{id}` | Update a user |
| `DELETE` | `/manage/users/{id}` | Delete a user |
| `POST` | `/manage/users/{id}/change-password` | Set a new password |
| `POST` | `/manage/users/{id}/activate` | Reactivate a deactivated user |
| `POST` | `/manage/users/{id}/deactivate` | Deactivate — block login, retain history |

## Audit

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/manage/audit` | List audit rows |
| `GET` | `/manage/audit/{id}` | Single audit row by internal `id` (UUID, **not** `request_id`) |
| `GET` | `/manage/audit/by-request/{request_id}` | Single audit row by `request_id` |
| `GET` | `/manage/audit/stats` | Aggregate audit stats |
| `GET` | `/manage/audit/stats/hourly` | Hourly bucket counts |
| `DELETE` | `/manage/audit/cleanup` | Purge old audit rows per retention policy |

Query parameters for `/manage/audit`:

| Parameter | Type | Notes |
|---|---|---|
| `action` | string | Filter by verdict action: `allow`, `block`, `flag`, `modify` |
| `event_type` | string | Filter by event type, `snake_case` |
| `policy_id` | string | Filter by policy |
| `api_key_id` | string | Filter by API key. Matched exactly against the stored `key_prefix` (e.g. `semd_live_417ba256`), never the full key — sending the 42-char secret matches nothing, and puts a live credential in access logs |
| `agent_class` | string | Filter by agent class |
| `user_id` | string | Filter by user |
| `session_id` | string | Filter by session |
| `degraded_only` | boolean | Only rows where the response was served degraded. Default `false` |
| `start_date` | ISO-8601 | Lower bound on timestamp |
| `end_date` | ISO-8601 | Upper bound on timestamp |
| `page` | integer | 1-indexed. Default 1 |
| `page_size` | integer | Rows per page. Default 50 |

**An unrecognised parameter is ignored, not rejected.** Misspell one — or reach
for a filter this table does not list — and the call succeeds, returning rows
that were never narrowed. On an audit log that reads as "there were no such
events", so check the name against this table before trusting an empty result.

Response:

```json
{
  "data": [ { /* audit row */ } ],
  "total": 128,
  "page": 1,
  "page_size": 50,
  "has_more": true
}
```

Audit row fields: `id`, `request_id`, `event_type`, `action`, `message_count`, `total_chars`, `latency_ms`, `risk_score`, `policy_id`, `api_key_id` (the `key_prefix`), `app_id`, `user_id`, `session_id`, `detections`, `degraded`, `client_ip`, `user_agent`, `ruleset_version`, `timestamp`.

`session_id` holds the guarded call's `context.session` on guard rows, and the console session (the access token's `sid`) on management rows — so filtering by it returns everything one login did.

`app_id` is historical: it was copied from the calling key's own `app_id`, an attribute removed in favour of agent classes. Rows written before the removal keep their value and still render it; rows written since carry `null`. There is no longer a filter for it — use `agent_class`.

## Notifications

Operator notifications are conditions the gateway raises about the tenant's own configuration and clears itself when they end. The first kind, `rules.compile_failed`, fires when the tenant's saved rules stop compiling: the last good rule set stays enforced, the rulesets API reports `in_effect: false` with the compiler's `compile_error`, and the notification stands until a later save compiles. They are not alerts — an alert is a detection finding about something an endpoint did and can only be muted; a notification has a `resolved` state because its condition genuinely ends.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/manage/notifications` | List notifications, newest change first |

Requires `audit:read`, which every role has — the same tier that already exposes the compiler's complaint through the audit log.

Query parameters:

| Parameter | Type | Notes |
|---|---|---|
| `state` | string | `active` or `resolved`. Absent means both |
| `kind` | string | Currently `rules.compile_failed`. Absent means all |
| `page` | integer | 1-indexed. Default 1 |
| `page_size` | integer | Default 50 |

An unknown `state` or `kind` is a `400` naming the field and the allowed values.

Response:

```json
{
  "data": [ { /* notification */ } ],
  "total": 1,
  "page": 1,
  "page_size": 50,
  "has_more": false
}
```

Notification fields: `id`, `kind`, `subject` (what the condition is about — empty for a per-tenant condition such as a compile failure), `state` (`active` or `resolved`), `detail` (the producer's message — for a compile failure the compiler's complaint, kept current if the complaint changes), `first_seen` (when this episode opened), `last_seen` (the last observed change of the condition, not the last check), `resolved_at` (when it cleared; `null` while active).

Each failure episode is its own row: recovery resolves the open row, and failing again later opens a new one, so the history of episodes is kept.

There are deliberately no triage verbs — no mute, acknowledge, or delete. The only way a notification leaves the active list is the condition clearing; for `rules.compile_failed` that means fixing the rule the `compile_error` names under [Rulesets and rules](#rulesets-and-rules).

## Stats

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/manage/stats/reset` | Reset in-memory counters across the management API. Affects `/status`-style metrics, not persisted audit history. |

## Codewall endpoint inventory

`GET /manage/endpoints/{id}/inventory` is Codewall-only, tenant-scoped, and requires
`endpoint:manage`. Alongside retained `data` rows and `staleness_threshold_hours`,
it returns:

```json
"last_report": {
  "received_at": "2026-09-17T12:00:00Z",
  "snapshot_at": "2026-09-17T11:59:55Z",
  "item_count": 0
}
```

`last_report: null` means no report metadata has been recorded. Existing endpoints
are not backfilled with invented timestamps. A non-null report with `item_count: 0`
means an empty inventory snapshot was successfully received, not that collection
has never run. `received_at` is the server's receipt time; `snapshot_at` is a client
label, not an ordering or freshness authority. A stopped or failing collector does
not refresh either value.

Metadata and item updates commit together and are read from the same database
snapshot. Historical item rows remain after omission, so `item_count` describes
the last report and need not equal `data.length`. Omitted rows become stale using
their existing `last_seen` rules. UI clients can display report freshness separately
from retained item history. The endpoint screen groups the latest MCP observations
by project and keeps previous observations separate.

## Errors

| Status | When |
|---|---|
| `400` | Invalid query parameters or request body |
| `401`/`403` | Auth — see [Authentication](authentication.md) |
| `404` | Resource not found |
| `409` | Conflict — e.g. deleting a policy still bound to keys |
| `429` | Rate limit |

## Related

- [Concepts → Rules](../concepts/rules.md), [Policies](../concepts/policies.md), [API keys](../concepts/api-keys-and-tenancy.md), [Threats and verdicts](../concepts/threats-and-verdicts.md) — the data model behind these endpoints.
- [Fleet › Agents](../dashboard/fleet-agents.md), [Fleet › Keys](../dashboard/fleet-keys.md), [Guardrails › Policies](../dashboard/guardrails-policies.md), [Guardrails › Rules](../dashboard/guardrails-rules.md) — the dashboard UI on top of these endpoints.
