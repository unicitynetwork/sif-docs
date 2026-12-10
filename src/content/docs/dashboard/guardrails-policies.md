---
title: Guardrails › Policies
description: Edit how detector outputs become verdicts, and control which version is running.
sidebar:
  order: 6
---

Guardrails › Policies (`/guardrails/policies`) is where detector outputs become
verdicts. Every call resolves its policies from the caller's agent class, or from
the `policy_id` it names, so a policy is the answer to
"what happens when this caller trips a detector?"

The screen is a list on the left and an editor panel on the right. The panel always
shows the policy the list has selected, read fresh — so after a save or a mode
change it shows what the server now holds, not what you opened it with.

## Rollout mode

Three settings, and they are the first thing to get right:

| Mode | What the guard does |
|---|---|
| `off` | The policy does not run |
| `monitor` | Detections are recorded; nothing is blocked |
| `enforce` | Detections act — blocked, flagged or modified per the thresholds |

Mode is part of a policy's versioned content: changing it mints a new draft
version and takes effect only when you publish that version. The policy page
shows both — the mode in force, and the one staged in a draft beside it.

In Codewall, newly compiled Off policy versions disable central content uploads.
For an existing Off policy, make an edit that creates a new version, publish it,
and wait for endpoints to adopt it. Republishing or rolling back to a version
compiled before Off upload suppression was introduced can retain its original
upload behavior.

Move a policy to `monitor` first when you are tuning it, publish that, watch
[Activity › Threats](activity-threats.md) for what it *would* have done, then
promote it. Rolling back is a publish of an earlier version, and it restores
that version's mode along with its content.

## Thresholds

A detector returns a score. The thresholds decide what that score means:

- **Block threshold** — a rule scoring this or higher is blocked
- **Flag threshold** — recorded, but allowed through

Both live in the `0`–`1` range. The fields accept a decimal point as you type it,
so `0.85` is reachable a keystroke at a time.

**Fail mode** decides what happens when the engine cannot reach a verdict — a
timeout, a crash, a model that will not load:

- `closed` — refuse the request. Safe, and it means an outage stops traffic.
- `open` — allow it through. Traffic survives an outage; nothing is checked while
  it lasts.

## Versions

A policy has a version history. The panel's `⋯` menu opens **Version history…**,
which separates three things:

- **Drafts** — saved, not published. The engine is not running these.
- **The current version** — what is actually in force.
- **Superseded** — published once, since replaced.

**In force** means the engine is running it. A draft ahead of the published version
is shown as such: you have edited the policy, and the change is not live until you
publish.

| Verb | Effect |
|---|---|
| View | Read a version without switching to it |
| Publish | Make a version the one in force |
| Discard | Delete a draft |

Publishing an earlier version is how you roll back. It does not delete anything —
the version you were on becomes superseded.

In Codewall, publishing also makes that version available to endpoints. It does
not change which machines target the policy: choose an endpoint's policy from
its **Fleet › Endpoints** detail screen. Endpoints with no explicit assignment
follow the tenant default.

## Built-in checks

In both SIF and Codewall, **Built-in checks** allow automatic YARA signatures, DLP scanning,
prompt-injection ML, jailbreak ML and harmful-content ML to be disabled per policy.
**Disable all built-ins** clears all five; **Restore built-in defaults** restores
the previous automatic behavior. Saving a reduction requires confirmation.
In Codewall, save a draft and publish it to apply. SIF follows the server's
`policies.auto_publish` setting (enabled by default), so saving can apply changes
immediately. Unpublished drafts still require **Publish**.

Configured YARA rules and configured injection/jailbreak model rules still run
at their existing thresholds. Disabling DLP or harmful-content built-ins disables
those detectors' entire check; neither supports configured model rules. Separate
pattern/entity rules remain unchanged. In Codewall, DLP or harmful-content cannot be selected
for central blocking while their built-in checks are disabled. YARA or classifier
checks with no applicable configured rules are reported as not applicable.

These controls do not override the detector master switches, opt-in settings,
model availability. In Codewall, collection permissions also apply. In particular,
restoring defaults does not enable harmful-content ML. Existing policies keep their behavior.

The API/YAML field is `disabled_builtin_detectors`, a list containing any of
`yara`, `dlp_scanner`, `prompt_injection_ml`, `jailbreak_ml`, and
`harmful_content_ml`. An omitted or empty list keeps built-ins available.
Omitting the field from a PATCH preserves it; sending `[]` restores defaults.

## Central analysis setup

In Codewall, **Central analysis** controls whether selected endpoint content is
uploaded for asynchronous detection. Select **Original input** or **Fully
redacted**, choose the corpora, then save and publish. **Keep evidence** controls
retention separately. Fully redacted upload erases the input before analysis;
central detectors cannot find secrets or signatures in the erased text.

Publishing requires a content encryption keyring and a valid analysis runtime
on the deployment. The server supplies the public key; policy authors do not
enter keys. If the publish dialog reports a setup prerequisite, ask the
deployment administrator to configure it, then reopen the dialog to retry.
The published policy remains in force while publication is refused.

Deployment administrators provision the persistent keyring with
`scripts/provision-content-keyring.py`, mount it read-only, and configure
`codewall.analysis.content_keys_file` (environment override:
`SEMANTICD__CODEWALL__ANALYSIS__CONTENT_KEYS_FILE`). The Codewall staging workflow
performs this provisioning. Preserve its private keys across deployments:
published policies and queued content depend on them. The keyring belongs to
the server deployment; it is separate from tenant receipt-signing keys.

Runtime errors require checking the server's loaded detector configuration and
model assets. See the repository's
[central analysis deployment guide](https://github.com/unicitynetwork/semanticd/blob/main/docs/codewall-central-analysis-validation.md#staging-activation)
for setup and endpoint validation. Successful publication alone does not prove
that an endpoint is uploading or that analysis completes.

### Blocking user prompts

**Block prompts with central analysis** makes supported endpoints wait for a
central verdict after local checks, in **Enforce** mode. It requires **Original
input** permission for **User prompts**. YARA rules and validated credit-card
detection are selected by default. Prompt-injection, jailbreak and harmful-content
ML blocking is opt-in per policy, using the existing thresholds. Selected detectors
must also be enabled in the policy and available on the server. Tool calls continue
through the existing asynchronous analysis path.

Failed central checks **deny** by default. Timeouts, unavailable detectors,
credential refresh and inputs over 100,000 bytes can therefore refuse even a
harmless prompt. **Allow** explicitly accepts proceeding without a central
verdict on these failures. The central timeout must leave at least 1,250 ms
within the endpoint evaluation timeout for finalization, recording the decision
and returning the reply. The central timeout is a maximum: request setup and local
checks can reduce the time available. Deny also requires denying when the endpoint
cannot evaluate policy.

Check the timeout against the selected models, expected prompt lengths and
background analysis load before enabling ML blocking. Longer inputs require
multiple model windows. Selected ML models run concurrently after cheap checks,
but still compete for the available CPU capacity. Newly enabled central blocking
starts with a 5,000 ms timeout; existing policies keep their saved value. This is
a maximum wait, so completed checks return immediately. It does not guarantee
completion under every workload. The maximum
is the endpoint evaluation timeout minus 1,250 ms: for example, a 15,000 ms
endpoint budget permits up to 13,750 ms for central checks. The supported
20,000 ms endpoint maximum therefore permits at most 18,750 ms. The server engine
and selected classifier timeouts must also accommodate the policy budget; the
Codewall staging profile uses 18,750 ms for these ceilings, including deferred analysis. A timeout denial is a failed check, not an attack finding.

Before enabling the server's `codewall.central_enforcement_enabled`, the deployment
administrator must set `codewall.central_max_in_flight` to a positive maximum of
simultaneous verdict requests per backend instance. The application has no
implicit limit; the example configuration and staging deployment explicitly
start with **16 per instance and no per-tenant limit**. Sixteen is an adjustable
starting value, not a measured capacity guarantee. Staging operators can override
it with `CODEWALL_CENTRAL_MAX_IN_FLIGHT` in the deployment environment.
Optional `codewall.central_max_in_flight_per_tenant` applies the same additional
ceiling independently to each tenant; omitting it leaves only the global limit.
Leave it unset to let active tenants use spare capacity. Configure it only when
tenant isolation is worth potentially leaving global slots unused.
These are server configuration settings, not policy controls or per-tenant
overrides. Size them against the deployed resources and workload. Excess requests
receive an immediate overload failure and follow the policy's failure action
(deny by default); they do not wait in another queue. Content uploads retain
their separate limits.

Save a draft, upgrade the endpoints, then publish. Older endpoints show
**Needs upgrade** and cannot receive the enforcing version; they may still be
running their previous policy. Unsupported prompt adapters refuse requests.
Successful publication does not establish that all endpoints enforce it:
check their applied version and status in Fleet.

A signed final central block creates a **Blocked centrally** alert even if the
optional content upload never arrives. Retries do not count the same invocation
twice. Evidence is shown only when its endpoint, invocation, policy and content
hash match the final record. Decisions identify confirmed central placement;
unmatched records stay unconfirmed. These records report the endpoint's final
decision, not independent proof that a host prevented execution. Failed checks
appear under Failures rather than as detected attacks. Existing advisory alerts
and their mute state remain separate.

## The dirty bar

While the editor differs from the saved policy, a bar names which fields have
changed and states that nothing runs until you save. It clears when the save lands
and the panel re-reads the server's copy — so an empty bar after a save means the
save worked, not that it was lost.

## The rest of the fields

**Every field…** opens the full editor, including the execution plan and per-detector
configuration as JSON. The panel shows the decisions worth making; nothing became
unreachable when the table went.

**Download YAML** exports the policy. Import is not available from the console —
file-backed policies are loaded from disk by the gateway.

## Drift

A file-backed policy can drift from the YAML it came from — someone edited it
through the API, or the file changed underneath. Drifted policies are surfaced on
[Home](home.md) with a Review verb.

## Narrowing the list

Above the list are three filters — **Active**, **Archived** and **All** — each
carrying its own count, plus a search box that matches on name and Policy ID.
**Active** is the default.

Archived policies are fetched even when they are not shown, because each one
still holds its Policy ID and a refused ID whose holder is invisible was the
whole of the problem. So when the Active filter is hiding archived rows, the
empty state says how many, and points at **Archived**. An archived row that is
on screen is marked `· archived`.

Opening a link to an archived policy widens the filter for you, rather than
selecting a row the filter then hides.

## Archiving and deleting

Which of the two you get depends on whether the policy has ever been published,
and the menu says which before you commit to it:

| The policy | Menu item | What happens |
|---|---|---|
| Has a published version | **Archive policy…** | It stops running and is kept for the audit trail. Its Policy ID stays taken; a new policy may reuse the *name*. You can restore it later |
| Was never published | **Delete policy…** | It is removed outright and its Policy ID is freed. This cannot be undone |

Both ask you to type the **Policy ID** — not the name — to arm the button. A
published version records what was in force at the time, and the database
refuses to delete one, which is why archiving exists at all: there is no purge.

A policy bound to keys cannot simply vanish; move those keys to another policy
first. The default policy cannot be archived or deleted — make another the
default first.

## Restoring

An archived policy's `⋯` menu offers **Restore policy**, and the editor panel
shows an **Archived** banner with the same verb. Restoring puts it back in force
at the version it left on.

Until then the server refuses every change to an archived policy, so its editor
fields are disabled rather than accepting edits that would fail on save. An
archived policy also cannot be made the default; restore it first.

## Capabilities

Reading needs `policy:read`; editing, publishing, archiving, deleting and
restoring need `policy:write`.

See also: [Policies](../concepts/policies.md),
[Tune a policy threshold](../guides/tune-a-policy-threshold.md).
