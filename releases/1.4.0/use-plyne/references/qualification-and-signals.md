# Select signals and save qualification

## Select the right signal

1. Read `plyne.signals.list_definitions` for the subject's entity type, then
   `plyne.signals.get_definition` for a candidate. Compare the research question,
   lookback, source scope and entity compatibility, not just its label. Disabled
   definitions can be reused without activating them.
2. Reuse the matching definition. If no compatible custom signal exists, tell
   the user and propose a label, question, entity type, time window and source
   scope. Ask whether to create that definition and wait for approval; a request
   to save findings alone is not approval to create configuration. If several
   candidates fit differently, ask which question they intend. Never silently
   substitute an unrelated definition or a generic category.
   After approval, inspect `plyne.signals.create_definition`; choose a valid icon
   from the `signal.icons` catalog through `plyne.catalogs.search_catalog` when required and save the approved configuration.
   Use its returned ID when saving evidence. Creating the definition configures
   a disabled question; it does not run research or add targets.
3. Acquire or assess evidence for the subject and requested time window. A
   definition's source URLs are starting points, not proof that an event happened.
4. Save with `plyne.signals.save`, the returned entity ID and selected
   `signal_definition_id`. Include observed fact, source URL, supporting excerpt,
   references, event date when known, and structured facts. Use `needs_review`
   for unreviewed evidence; `detected` only when reviewed evidence establishes
   the finding. `not_detected` requires an adequate search scope, not a failed
   request. Preserve uncertainty and synthetic labels.
5. Read `plyne.signals.list` using the returned subject and selected definition
   filters, or the actual record signal/history API. The event feed has no
   `sheet_id` filter; use described record history `sheet_ids` filters when Sheet
   attribution matters. Check the saved definition and evidence. Save/update
   findings, not merely a list of URLs.

## Qualify against the intended ICP

Start with `plyne.qualification.get_context` for the existing entity. For a
Sheet cell pass both `sheet_id` and `qualification_definition_id`; otherwise
omit both. Supply the intended `icp_id` and revision when known. This reads
saved data without research, evaluation or credit usage. It returns the current
target decision, reusable definitions and bounded evidence candidates with
citations and original subjects. An empty list is valid. A truncated list is not
proof of missing evidence; narrow by definition or use `signals.list`.

Existing managed workflow findings can be selected as evidence; their definitions
are not offered as editable destinations for new findings.

The returned ICP is the requested profile; `current_result` is the selected
current decision, not a guarantee that it used that profile. Compare its recorded
ICP/revision before reusing it.

A qualified personal assessment alone does not make a Directory-ready Lead.
Verify the current, organization-attributed employer and its qualified Account
decision under the same ICP revision or proven matching native workflow context.
Missing/ambiguous employment or missing/mismatched Account assessment means
Needs review; an applicable unqualified Account means Not qualified. Preserve
the personal assessment and report the combined readiness separately. Use saved
context first; do not invent a relationship or start unapproved paid work.

Both native Lead Signals and saved manual ICP decisions remain eligible for
Directory when produced through a Sheet. A Sheet records the cell/run result;
Directory selects the current entity decision using the shared authority rules.
A later decision can therefore differ from an older Sheet cell without changing
that cell or its history. Read back each view's actual decision, score, reasoning
and evidence together. Never treat a qualification as a signal. Do not supply
resultScope; Sheet provenance is not a decision eligibility rule.

A saved qualification is identified by its qualification ID and owning execution,
not by a source occurrence. A successful standalone save may have no occurrence
ID; do not create a signal or source just to fill one. API evaluation IDs identify
qualification results; finding IDs continue to identify source occurrences.
Keep returned IDs in their described fields and restart evaluation pagination if
the service rejects an older cursor.

Company-only criterion outcomes may be recorded as a separate Account assessment.
Use the Lead decision's exact recorded Account assessment reference when explaining
that decision. Do not substitute the Account's latest assessment or copy the
person's verdict/score onto the company. Reassessment and source retirement do
not rewrite the older decision's frozen evidence.

Select evidence for the actual criteria. A company's signal stays on that
company. To use current employer evidence in a Lead decision, pass the selected
company `signal_ids` directly to `qualification.save_result`; the backend checks
the organization-attributed relationship and freezes the selected evidence.
Do not call `signals.link` just to make qualification succeed. That operation is
for an intentional durable association. If the employer relationship is missing
or ambiguous, resolve it rather than guessing or copying the company finding
onto the person. A decision's evidence is not a new personal signal.


1. Read `plyne.icps.list` and `plyne.icps.get`; resolve the intended saved ICP,
   exact revision and criteria. Do not pick the first profile or invent criteria.
   If no suitable ICP exists, propose its name, target entity and concrete fit
   criteria; ask whether to create it and wait. For ambiguous candidates, show
   their meaningful differences and ask which to use. Do not invent a profile,
   silently skip qualification or change criteria to fit available findings.
   After approval, inspect preparation and creation contracts, prepare criteria
   when required, and save the agreed profile. If preparation changes their
   meaning, get that interpretation resolved before saving. Read back its exact
   returned ICP/revision IDs before qualification. Configuration approval does
   not authorize a paid evaluation; separately agree on its planned credit cost.
2. Evaluate each required criterion against evidence. Distinguish absent data
   from an established negative. A hiring/expansion signal is only one input,
   not a universal qualification rule. Preserve criterion-level uncertainty.
3. Choose the assessment path:
   - An external assistant assessment can use saved `signal_ids`,
     `enrichment_ids` and/or criterion matches with public references. Persist
     status and reasoning with `plyne.qualification.save_result`.
   - `plyne.qualification.evaluate` is a paid research/evaluation operation.
     Use only within the requested budget; preserve its completed request ID.
     Save the unchanged result using `evaluation_request_id` and the same exact
     ICP revision. Do not override its decision, evidence or score.
4. Choose the destination explicitly:
   - **Directory:** omit both `sheet_id` and `qualification_definition_id`.
   - **Sheet:** supply both, use existing membership and a compatible manual
     qualification column. If the requested Sheet lacks one, inspect
     `plyne.sheets.create_qualification_column`. Creating the column alone does
     not evaluate or save a decision. Protected workflow outputs are not editable.
5. Save `icp_id` and `icp_revision_id` with `qualified`, `unqualified` or `unclear`,
   reasoning and attributable evidence. Use actual saved signal/enrichment IDs;
   arbitrary IDs or unrelated entity evidence are not valid. Related Account
   evidence can support a Lead only through a validated relationship; selection
   does not create a permanent signal link. Saving a manual Sheet qualification
   updates that cell and is also eligible for Directory. It preserves Source,
   workflow context and other cells. Do not
   invent a score when no defensible scoring rule exists.
6. Read `plyne.qualification.get_result` in the same scope and verify the
   decision/evidence. Replacement requires `replace_existing=true` and the exact
   `expected_qualification_id` read from that scope. Preserve historical decisions
   and frozen citations; do not edit old source material to rewrite history.

## Completion example

“Find these Accounts, select expansion evidence and qualify them against ICP X”
is complete only when the identities are resolved, relevant findings are saved
under compatible signal definitions, and each requested Account has an
attributable decision for ICP X's revision (including `unclear` where necessary).
A Sheet is optional organization of those records, not a substitute for these
results. Sending results to Plyne means saving them; sending outreach is a
separate action and is not implied.

## Current decisions and historical events

An event feed row proves a recorded event, not current fit. Directory searches
select current qualification and featured evidence; record signal/history APIs
show event evidence. Previous frozen decisions keep their saved evidence even
when live manual evidence is later edited or soft-deleted. Deleting a current
decision does not promote an older decision; deleting one event leaves other
distinct live events intact. See [Result lifecycle](result-lifecycle.md).
