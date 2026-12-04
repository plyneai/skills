# Result lifecycle and attribution

Use live described contracts. The same operations are available through MCP and
the supported authenticated API; this skill is not an API restriction. MCP's
human approval requirements remain binding and cannot be bypassed by switching
transport, operation name or result type.

## Read the question you are answering

| Question | Read surface | Meaning |
| --- | --- | --- |
| What events were recorded? | `plyne.signals.list` | Event feed, with several dated observations possible for one subject/definition. Apply the described date, status and subject filters; keep pagination. |
| Which Accounts or Leads currently fit? | Directory Account/Lead searches, then supported record/qualification detail reads for rationale | Current entity selection and eligibility. Search does not promise every UI Why now?/Why fits field. Use get_context/get_result for the relevant current decision context/rationale. A feed count or old qualified event is not current Directory fit. |
| Which signals belong or relate to this record? | Record signal/history APIs, such as `plyne.accounts.get_signals` | Record evidence and its ownership/relationship context; preserve returned subject attribution. |
| What decision/value is selected in this scope? | `plyne.qualification.get_result` or `plyne.enrichment.get_results` | Current scoped result, returned saved ID/version, and frozen evidence where applicable. |
| What evidence was used for this saved decision? | `plyne.qualification.get_result` or a saved qualification history read, such as `plyne.accounts.list_qualifications` or `plyne.leads.list_qualifications` | The selected decision's frozen evidence. `get_context` instead supplies current candidates for a prospective decision; it is not historical citation read-back. |

The event feed defaults to the newest first page (20 rows) with cursor pagination.
Continue the returned cursor to read more; a first page is not the complete record
history. Counts are omitted by default: `counts_included=false` means unavailable,
not zero. Request `include_summary=true` only when counts are needed and accept
that this additional aggregation can be slower. Summaries count individual signal
**definitions**, annotated with their categories; they are not already combined
category totals. Definition facets are calculated under the entity/search/date
scope before the selected definition, status and tag filters. Filtered result
totals can therefore differ from a facet count; do not sum these into a claimed
current-qualified count.

Directory's featured Why now? is a presentation choice, not an ownership change.
A signal shown under an Account as Contact activity still belongs to the named
contact. A Lead may use employer Account evidence through a validated relationship.
Never copy or reassign evidence, invent a relationship, or create a link merely
to manufacture visibility or make qualification evidence selectable. An intentional
user-requested `plyne.signals.link` remains supported under its described ownership
and relationship checks; linking does not transfer the signal's owned subject.
A research Source is its own URL-identified subject; citation URLs are evidence,
not an employer or Account identity.

## Ownership is server assigned

The server assigns `manual` or `managed` result origin and owning execution/context.
Do not send invented `result_origin`, execution ownership or organization fields.
Category, custom definition, display label and metadata do not establish permission
to edit/delete. Even an apparently manual-looking signal can be a protected
workflow/canonical output. Only same-organization manual/API results satisfying
live operation guards are editable. Foreign, managed and canonical outputs remain
protected; explain that boundary instead of weakening it.

## Update or delete deliberately

1. Read the actual saved result in its intended scope. Retain its result ID and
   exact timestamp/version. An occurrence/history-row ID is not a signal ID.
2. Describe/plan the matching operation. For signal edits, use
   `plyne.signals.update` with signal_id and expected_updated_at. For deletion use
   `plyne.signals.delete`, `plyne.enrichment.delete_result` or
   `plyne.qualification.delete_result` with its described ID/version fields.
3. Keep the idempotency key for that exact operation/input. If MCP returns an
   approval requirement, present the human approval form and wait. A general
   instruction to clean data does not authorize bypassing an approval challenge.
4. A stale version means re-read and reassess; do not blindly replace the version
   or retry a broader delete. Recover uncertain execution with the original
   request/idempotency key before issuing another mutation.
5. Deletion marks the saved result deleted and removes it from active/current
   reads and counts. It does not delete the entity or its Sheet membership,
   unfreeze prior decision evidence, or promote an older value/decision into a
   deleted current enrichment/qualification cell. Deleting one signal event does
   not hide a different surviving live event: other valid event evidence may still
   appear in the feed, record history or featured Why now?.
   No restore operation is exposed. Re-saving evidence is a new explicit action;
   it is not restoration and must not be used to evade protected-result rules.
6. Read back the relevant current scope. Directory projections may refresh
   asynchronously; use the mutation receipt and direct result reads to distinguish
   a pending projection from a failed deletion. Do not repeat ambiguous writes.

## Qualification history terminology

`accounts.list_qualifications` and `leads.list_qualifications` read saved ICP
decisions; they do not run an evaluation. Use the returned qualification result
ID for exact decision read-back and for `qualification_id` when narrowing a
record's signal history. `get_evaluations` operation names remain compatibility vocabulary; prefer the
qualification names on new calls. `evaluation_id` is not an accepted history
filter; supply only `qualification_id`. An execution/run ID and a paid evaluation's
request ID are separate identities and must not be substituted for the result ID.
The paid `qualification.evaluate` operation still means performing an evaluation;
its `evaluation_request_id` receipt is not a saved qualification result ID.
