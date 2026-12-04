# Saving results to Plyne

Describe each selected operation immediately before preparing its input. These
operation keys are navigation anchors; do not treat this document as a schema.

| Result | Where to save it | Important distinction |
| --- | --- | --- |
| Lead or Account identity | `plyne.directory.save_entities` with compatible Lead/Account rows | Search existing Leads or Accounts first; use returned entity IDs and inspect per-row failures. A provider-specific company ID is not a Plyne Account ID. |
| Dated occurrence or research finding | `plyne.signals.save` | Link the owned Account ID, source URL, summary and observed evidence text. Preserve citations and dates. Use `structured_data` for observed scope and extra facts. |
| Typed entity attribute | `plyne.enrichment.save_results` | Reuse an owned, compatible enrichment definition from `list_definitions`/`get_definition`; create one with `create_definition` only when needed. Store value, reasoning and references. |
| ICP decision | `plyne.qualification.save_result` | Read the exact ICP revision; link saved evidence and preserve uncertainty. See [Signals and qualification](qualification-and-signals.md). |
| User-requested working table | `plyne.sheets.create` or `plyne.sheets.add_entities` | Reuse the intended Sheet. Data-only creation omits workflow activation inputs. Input being tabular does not itself justify a Sheet. |

Account evidence uses `entity_type=account` and a returned `entity_id`.
Source findings have different identity rules; use a source-type definition and
the described Source contract instead of inventing an Account association.

## Scope and attribution

Directory summarizes the entity. A Sheet organizes membership and independently
scoped cells. Qualification detail records the evidence used for that decision.
A Sheet-linked ICP decision is eligible for Directory under the same authority
rules as a standalone save. Sheet cells retain their own run result and history;
a newer Directory decision does not silently rewrite older cells. Saving a
manual qualification preserves the Sheet row's source and workflow outputs.

The backend assigns execution ownership for saved decisions and computed values;
do not invent an execution ID or a result-to-Sheet field. Verify completion with
the save receipt and result read-back in the requested scope. Directory list rows
refresh asynchronously, so temporary list absence alone is not a failed save or
permission to repeat the write. Use the original request key to resolve ambiguity.

A research **Source** is a URL-identified subject; a citation/reference URL is
proof for a finding; row provenance describes where a record or result came
from. Qualification is an assessment, not a signal or acquisition source.
Never copy employer signals onto a person to make them available as evidence.

## Findings

Choose an existing compatible Custom Signal definition when one matches the
research question; inspect `plyne.signals.list_definitions` and `get_definition`.
An empty list does not block independent research, but ask the user before
creating a missing custom definition. Do not silently replace the intended
question with a generic category. Category-only storage is available only when
that is the user's chosen destination. See the approval flow in
[Signals and qualification](qualification-and-signals.md). Definitions configure
meaning; saving a finding does not schedule monitoring.

An evidence status is separate from an ICP qualification. Preserve uncertainty;
`needs_review` is appropriate for unreviewed supplied evidence. `detected` means
reviewed evidence establishes the finding, not that the Account is ICP qualified.
Never fabricate event dates, citations, quotations, scores or qualifications.

Read back with the matching record signal/history API, such as
`plyne.accounts.get_signals`, using the returned Account ID. `plyne.signals.list`
is an event feed and can contain multiple events per definition; its totals
do not establish current Directory qualification. Repeating an identical evidence save can return an
existing record unchanged; use `plyne.signals.update` for an intended edit.

## Enrichment

For independent Account facts, omit `sheet_id` from save and read-back calls.
For Sheet-specific values, use the intended Sheet and its compatible column;
read `plyne.sheets.get` rather than assuming a standalone definition is a column.
Do not replace canonical fields or workflow-produced assessments through a
custom enrichment result.

Read `plyne.enrichment.get_results` before replacing a current value. Replacement
requires `replace_existing=true` and the exact `expected_enrichment_id` returned
by that read. A concurrency conflict means re-read and reassess; never blindly
retry an overwrite. Preserve existing history and provenance.

## Completion and recovery

1. Plan each operation and inspect fees plus any workflow pricing/effects.
2. Execute with a stable, operation-specific idempotency key.
3. Inspect receipt status and per-item results. Carry returned IDs forward.
4. Recover ambiguous writes with `get_request` and the original key.
5. Read back the Account's evidence and typed values in the intended scope.
6. Report what was persisted, what remains unresolved and actual credit usage.

Store skill ID/version in the research audit context. The local scenario adds
these to signal `structured_data`; they are not invented top-level API fields.

## Changes and deletion

Read [Result lifecycle and attribution](result-lifecycle.md) before editing or
deleting. Use exact saved IDs and returned versions. Missing ownership or a
managed result is a protected boundary, not a reason to invent provenance or
choose another transport. MCP and supported API paths share domain protections.
