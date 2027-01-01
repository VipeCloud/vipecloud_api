Automations (POST / GET)
-------------
Create, update, and retrieve Automations (formerly AutoResponders) from your user accounts. NOTE - /autoresponders will continue to work for the time being.

#### POST Automations

```http
POST /automations(/:id)
```

Attribute | type | required | description
--- | --- | --- | ---
item_type | enum | no | "contact_list" (default), "contact", "opportunity", or "suite_party". Selects the trigger container — see [item_type reference](#item_type-reference) below.
contact_list_id | integer | cond. | Required when item_type is "contact_list" (or not specified).
suite_party_id | integer | cond. | Required when item_type is "suite_party".
stage_id | integer | cond. | Required when item_type is "opportunity". Creating or editing an opportunity automation requires account permission above the Standard role.
template_type | enum | yes | The action to perform. See [Actions](#actions-template_type) below for the full list and per-item_type availability.
template_id | integer | cond. | Required (and used) for template-backed actions ("email", "series", "text", "social", "task", "opportunity") on every item_type. **On item_type "contact_list" only**, the `template_id` key must additionally be present in the body — any value, `0` is conventional — for every action except "cancel_*", "custom_field" and "stop_ai_booking_agent", even actions that don't use the value at all ("ai_scheduling", "ai_brand_matching", "ai_contact_research", "add_to_list", "remove_from_list", "add_to_watchlist", "remove_from_watchlist"). See the footnote under [Actions](#actions-template_type) below. This presence-only requirement does NOT apply to item_type "contact", "opportunity", or "suite_party" — there, a missing template_id on a non-template-backed action is simply ignored.
template_ids | integer[] | cond. | Required on EVERY item_type when template_type is "cancel_email", "cancel_text", or "cancel_series" (or send `cancel_template_ids` instead — see below); a missing/absent key 422s (see [Errors](#errors)) regardless of item_type. Contains the template ids (of the matching type) whose scheduled sends/steps should be canceled when the automation fires.
cancel_template_ids | integer[] | no | Accepted as an alias for `template_ids`, on any item_type, when `template_ids` is not present in the same request AND `cancel_template_ids` is itself truthy (a present-but-empty array does not alias, and does not satisfy the `template_ids`-required check on any item_type — that combination still 422s). If both are present, `template_ids` wins.
action_custom_field_id | integer | cond. | Required when template_type is "custom_field". Must be a "contact"-type custom field — an "opportunity"-type custom field is rejected even on an opportunity automation.
action_custom_field_value | string/array | cond. | Required when template_type is "custom_field". For Checkbox fields, must be the string "true"/"false" **or** a JSON boolean (`true`/`false`) — both are accepted and normalized to the string form before storage. For Dropdown/Picklist fields, must be a valid option value (or an array of valid values). For Lookup fields, must be the id of a record of the field's target type that you can access (for a Lookup field that points at users, the id of an active user of your account that you can see; on an update, the user the automation already stores is accepted while still active, even if you cannot see that user). When the automation runs, the value is set only if the user it runs as can also access that record (for a user target, the value only has to be an active user of the account, because the author was checked when the automation was saved); otherwise the field is left unchanged and the run is logged as "Custom Field Not Updated".
action_contact_list_id | integer | cond. | Required when template_type is "add_to_list" or "remove_from_list". The destination list.
stage_moves | array | cond. | Required when template_type is "move_opp_stage". A JSON array (or JSON-encoded string) of `{pipeline_id, stage_id, loss_reason_id}` objects — `loss_reason_id` is optional and only meaningful when the target stage is a lost-type stage. Duplicate `pipeline_id`s keep the first valid pair; unmatched pairs are dropped silently.
target_stage_id | integer | cond. | Required when template_type is "move_opp_stage_delayed". Only valid when trigger_type is "opp_stage_change".
target_loss_reason_id | integer | no | Optional with "move_opp_stage_delayed". Only applied when the target stage is a lost-type stage; stored in the response's `automation_data.loss_reason_id`.
watch_target_user_id | integer | no | Optional with "add_to_watchlist". Must be a user visible to the caller (their own id is always allowed); when omitted, the action defaults to the run-context user at execution time.
ai_scheduler_contact_list_id | integer | cond. | Required when template_type is "ai_scheduling". The contact list backing the scheduler to book.
ai_text_template_id | integer | cond. | Required when template_type is "ai_scheduling". Must contain the AI Booking Agent merge tag.

`ai_scheduling` is additionally restricted by `trigger_type` — see the footnote on the [Actions](#actions-template_type) table below. This is a real, enforced restriction, unlike the general `item_type`/`trigger_type` note further down.
ab_num_brands | integer | no | Optional with "ai_brand_matching". Clamped to 1-10; defaults to 3.
ab_notify_inapp | boolean | no | Optional with "ai_brand_matching".
ab_send_email | boolean | no | Optional with "ai_brand_matching".
acr_auto_update_fields | boolean | no | Optional with "ai_contact_research".
acr_log_task | boolean | no | Optional with "ai_contact_research".
acr_task_type_id | integer | no | Optional with "ai_contact_research". Ignored (silently) if it doesn't resolve to a task type owned by this account.
acr_bookmark_task | boolean | no | Optional with "ai_contact_research".
acr_notify_inapp | boolean | no | Optional with "ai_contact_research".
trigger_type | enum | cond. | The firing condition. See [Triggers](#triggers-trigger_type) below — required for every item_type except "suite_party", where it is set automatically.

#### item_type reference

`item_type` selects the trigger container. It defaults to `"contact_list"` when omitted or not a string — this is unchanged, backwards-compatible behavior.

item_type | Required field | Notes
--- | --- | ---
contact_list (default) | contact_list_id | Today's default. The add-to-list loop guard (see Errors) only runs on this item_type.
contact | none — contact_list_id is stored as 0 | Account-wide; not scoped to a list. Intended for "custom_field", "text_opt_out", and "email_unsubscribe" triggers.
opportunity | stage_id | Requires account permission above the Standard role (perm > 250), otherwise 403.
suite_party | suite_party_id | trigger_type is forced to "suite_party_joined" — do not send trigger_type for this item_type.

Two item_types visible in the VipeCloud web app are **not yet available** through this endpoint and return `501`: `email_parsed` (automations attached to an inbox-sync rule) and `fb_lead_ad` (automations attached to a Facebook Lead Ad form). Support is planned for a future API release.

`item_type` is not cross-validated against `trigger_type` — the pairings in the Triggers table below reflect the supported/intended combinations (what the web app builds), not an enforced allowlist. Sending an unsupported pairing is not guaranteed to be rejected. **This general statement does not apply to `template_type` "ai_scheduling"**, which has its own real, enforced `trigger_type` restriction — see the footnote on the [Actions](#actions-template_type) table below.

#### Actions (template_type)

Every item_type additionally accepts every template-backed action (`email`, `series`, `text`, `social`, `task`, `opportunity`) through its default case — those aren't repeated as a fourth "allowed on" column value below.

template_type | Required fields | contact | contact_list | opportunity | suite_party
--- | --- | --- | --- | --- | ---
email, series, text, social, task, opportunity | template_id | Yes | Yes | Yes | Yes
no_template | none | No | No | Yes | No
cancel_email, cancel_text, cancel_series | template_ids (see above) — requires account permission above the Standard role (perm > 250) | Yes | Yes | Yes | Yes
custom_field | action_custom_field_id, action_custom_field_value | Yes | Yes | Yes | Yes
ai_scheduling² | ai_scheduler_contact_list_id, ai_text_template_id | Yes | Yes¹ | Yes | Yes
ai_brand_matching | none required (optional ab_num_brands/ab_notify_inapp/ab_send_email) | Yes | Yes¹ | No | No
ai_contact_research | none required (optional acr_* fields) | Yes | Yes¹ | No | No
add_to_list, remove_from_list | action_contact_list_id | Yes | Yes¹ | Yes | Yes
move_opp_stage | stage_moves | Yes | No | Yes | No
move_opp_stage_delayed | target_stage_id | No | No | Yes | No
add_to_watchlist | none required (optional watch_target_user_id) | Yes | Yes¹ | Yes | Yes
remove_from_watchlist | none | Yes | Yes¹ | Yes | Yes
stop_ai_booking_agent³ | none — requires AI Booking Agent enabled | Yes | Yes | Yes | Yes

`custom_field` note: the field referenced by `action_custom_field_id` must have `item_type = "contact"` regardless of which automation item_type you're building — an opportunity-type custom field is always rejected, even inside an item_type "opportunity" automation.

¹ **`template_id` presence quirk, item_type "contact_list" only:** the required-field check for this item_type does not inspect which action was requested — it requires `contact_list_id`, `template_type`, and `template_id` to all be present, with `template_id` exempted only for "cancel_*", "custom_field" and "stop_ai_booking_agent". So on "contact_list" (and only on "contact_list"), every action marked Yes¹ above requires a `template_id` key in the body even though the action doesn't use its value — send `"template_id": 0`. Omitting it returns the same 422 as omitting `contact_list_id`: `"Creating or updating an Automation requires a contact_list_id, template_type, and (template_id if not a cancel template_type or template_ids array if a cancel type)."` This does not apply on item_type "contact", "opportunity", or "suite_party".

² **`ai_scheduling` trigger restriction (independent of `item_type`):** this action is only allowed when `trigger_type` is `"sign_up_form"` or `"scheduler_completion"` — the two AI-Scheduling-allowed trigger values reachable through this endpoint. (The underlying allowlist also includes `"email_parsed"` and `"fb_lead_ad"`, but the item_types those triggers belong to are not yet available through this endpoint — see the note under [item_type reference](#item_type-reference) above — so they aren't reachable here.) Any other `trigger_type` returns 422 with `"AI Scheduling is only allowed for the following trigger types: email_parsed, fb_lead_ad, sign_up_form, scheduler_completion"` — see [Errors](#errors). In practice this means item_type "suite_party" (`trigger_type` is always forced to `"suite_party_joined"`) and item_type "opportunity" using its typical `"opp_stage_change"` trigger cannot successfully create an `ai_scheduling` automation through this endpoint, even though both are marked "Yes" above (the action is offered; the trigger requirement is what rejects them) — only item_type "contact"/"contact_list" with `trigger_type` explicitly set to `"sign_up_form"` or `"scheduler_completion"` can.

³ **`stop_ai_booking_agent` (Cancel AI Booking Agent):** takes no fields and needs no `template_id` on any item_type, and works with any `trigger_type`. When the automation fires, it stops every active AI Booking Agent conversation with the contact (whichever user on the account started it) and cancels any Booking Agent runs still queued for that contact. Conversations that follow up on an already-booked meeting keep running. Returns 403 `"AI Booking Agent is not enabled"` if AI Booking Agent isn't enabled for the account.

#### Triggers (trigger_type)

trigger_type | Required companion fields | Typical item_type | Notes
--- | --- | --- | ---
contact | delay_days, delay_hours, delay_min | contact_list | Fires when a contact is added to the list. Optionally accepts contact_trigger_hours (1/0) plus the contact_trigger_from_/contact_trigger_to_ hour/min/ampm window fields.
recurring | recurring_day, recurring_hour, recurring_min, recurring_ampm | contact_list | No leading zeros. Optionally weekday_only can be set to "on".
custom_field | custom_field_id, hour, min, ampm | contact_list, contact | This is the trigger-side field — a different parameter from the action's action_custom_field_id.
sign_up_form | delay_days, delay_hours, delay_min | contact_list | Fires on sign-up form completion. Reachable today; previously undocumented.
scheduler_completion | delay_days, delay_hours, delay_min | contact_list | Fires when a scheduler meeting is booked. Reachable today; previously undocumented.
meeting_reminder_follow_up | delay_days, delay_hours, delay_min, send_before_or_after ("before" or "after") | contact_list | contact_trigger_hours is ignored for this trigger (no time-of-day window). Reachable today; previously undocumented.
opp_stage_change | delay_days, delay_hours, delay_min; optional opp_stage_change_add_list and cancel_primary_contact_series ("on") | opportunity | Used together with item_type "opportunity"'s required stage_id. opp_stage_change_add_list must be a contact_list_id owned by this account to take effect — a missing or unowned id is not rejected; it is silently dropped and the save succeeds without the add-to-list behavior.
suite_party_joined | delay_days, delay_hours, delay_min | suite_party | Set automatically when item_type is "suite_party" — do not send trigger_type yourself.
text_opt_out | scope ("user"/"account"/"contact_list"), plus scope_user_id (scope="user") or scope_contact_list_id (scope="contact_list") | contact | Non-admins are always forced to scope="user" targeting themselves, regardless of what is submitted. An admin's scope_user_id must belong to their own account or it is silently ignored and scope falls back to the caller. **scope="contact_list" with a missing or unowned scope_contact_list_id fails the save** — see the note on the generic 422 fallback in [Errors](#errors).
email_unsubscribe | scope ("user"/"account"/"contact_list"), plus scope_user_id (scope="user") or scope_contact_list_id (scope="contact_list") | contact | Same scoping rules as text_opt_out, including the scope="contact_list" failure mode above. **Not the same as the `email_unsubscribe` webhook event** documented in [Webhooks v1.0](webhooks_v1_0.md#webhook-events) — the webhook notifies your endpoint when a contact unsubscribes from email; this automation trigger fires an automation action (e.g. add to list, cancel a series) when that happens. They are two separate features that share a name.

A missing or unrecognized `trigger_type` is rejected — see the Errors table.

```http
POST /automations(/:id)
```
Sample body when creating a standard Contact List Automation.

```json
{
    "contact_list_id" : 123,
    "template_type" : "email",
    "template_id" : 456,
    "trigger_type" : "contact",
    "delay_days" : 0,
    "delay_hours" : 0,
    "delay_min" : 0
}
```

```http
POST /automations(/:id)
```
Sample body when creating a Suite Party Joined Automation. This automation fires when a contact joins the specified suite/community.

```json
{
    "item_type" : "suite_party",
    "suite_party_id" : 789,
    "template_type" : "email",
    "template_id" : 456,
    "delay_days" : 0,
    "delay_hours" : 1,
    "delay_min" : 0
}
```

```http
POST /automations(/:id)
```
Sample body when creating a Custom Field Action Automation. This automation sets a custom field value on the contact when triggered.

```json
{
    "contact_list_id" : 123,
    "template_type" : "custom_field",
    "action_custom_field_id" : 456,
    "action_custom_field_value" : "Active Customer",
    "trigger_type" : "contact",
    "delay_days" : 0,
    "delay_hours" : 0,
    "delay_min" : 0
}
```

```http
POST /automations(/:id)
```
Sample body when creating a Checkbox Custom Field Action Automation. A JSON boolean (`true`) is also accepted for `action_custom_field_value` on a Checkbox field.

```json
{
    "contact_list_id" : 123,
    "template_type" : "custom_field",
    "action_custom_field_id" : 789,
    "action_custom_field_value" : "true",
    "trigger_type" : "contact",
    "delay_days" : 0,
    "delay_hours" : 0,
    "delay_min" : 0
}
```

```http
POST /automations(/:id)
```
Sample body when creating an Automation for canceling templates. Upon being added to the list, if the added contact has a scheduled email set to go out based on the templates 1234, 5678, or 9012, those scheduled sends will be canceled. Requires account permission above the Standard role.

```json
{
    "contact_list_id" : 123,
    "template_type" : "cancel_email",
    "trigger_type" : "contact",
    "delay_days" : 0,
    "delay_hours" : 0,
    "delay_min" : 0,
    "template_ids" : [
        1234, 5678, 9012
    ]
}
```

```http
POST /automations(/:id)
```
Sample body when creating an Add-to-List Automation on item_type "contact_list". Note `template_id: 0` — see the `template_id` presence quirk documented above and footnoted in the [Actions](#actions-template_type) table: it is required here even though "add_to_list" never uses its value.

```json
{
    "contact_list_id" : 123,
    "template_type" : "add_to_list",
    "template_id" : 0,
    "action_contact_list_id" : 321,
    "trigger_type" : "contact",
    "delay_days" : 0,
    "delay_hours" : 0,
    "delay_min" : 0
}
```

```http
POST /automations
```
Sample body for an Opportunity Stage Change automation that moves a contact's opportunities to a new stage a fixed number of days later. `item_type` "opportunity" requires account permission above the Standard role.

```json
{
    "item_type" : "opportunity",
    "stage_id" : 55,
    "template_type" : "move_opp_stage_delayed",
    "target_stage_id" : 60,
    "trigger_type" : "opp_stage_change",
    "delay_days" : 3,
    "delay_hours" : 0,
    "delay_min" : 0
}
```

```http
POST /automations
```
Sample body for an account-wide Text Opt Out automation, scoped to a single contact list. Adds the contact to a suppression list when they text-opt-out.

```json
{
    "item_type" : "contact",
    "template_type" : "add_to_list",
    "action_contact_list_id" : 321,
    "trigger_type" : "text_opt_out",
    "scope" : "contact_list",
    "scope_contact_list_id" : 123
}
```

#### GET Automations
```http
GET /automations(/:id)
```
Retrieve automations by id or retrieve a list of all automations in the user's account.

Sample response to get a contact list automation by id. GET /automations/123
```json
{
    "id" : 123,
    "contact_list_id" : 123,
    "contact_list_name" : "My contact list",
    "template_type" : "email",
    "template_id" : 456,
    "template_title" : "My email template",
    "trigger" : "contact",
    "delay_days" : 0,
    "delay_hours" : 0,
    "delay_min" : 0,
    "schedule_data" : null,
    "weekday_only" : null,
    "item_type" : "contact_list"
}
```

Sample response for a suite_party_joined automation. GET /automations/456
```json
{
    "id" : 456,
    "contact_list_id" : 0,
    "template_type" : "email",
    "template_id" : 789,
    "template_title" : "Welcome to our community",
    "trigger" : "suite_party_joined",
    "delay_days" : 0,
    "delay_hours" : 1,
    "delay_min" : 0,
    "schedule_data" : "{\"suite_party_id\":\"123\",\"contact_trigger_hours\":0}",
    "weekday_only" : null,
    "item_type" : "suite_party",
    "suite_name" : "My Community",
    "suite_type" : "community"
}
```

Sample response for a custom_field action automation. GET /automations/789
```json
{
    "id" : 789,
    "contact_list_id" : 123,
    "contact_list_name" : "My contact list",
    "template_type" : "custom_field",
    "template_id" : 456,
    "trigger" : "contact",
    "delay_days" : 0,
    "delay_hours" : 0,
    "delay_min" : 0,
    "schedule_data" : null,
    "weekday_only" : null,
    "item_type" : "contact_list",
    "automation_data" : {
        "custom_field_value" : "Active Customer",
        "field_type" : "Dropdown"
    }
}
```

Sample response for an opportunity item_type automation. GET /automations/901. Unlike other item_types, `schedule_data` is returned as a decoded object (not a JSON-encoded string) here, and the response additionally includes `stage_info` and `pipeline_info` (the full target stage/pipeline database rows — abbreviated below to their id fields only; the real response includes every column) plus `contact_list_name` (populated only when `schedule_data.opp_stage_change_add_list` is set).

```json
{
    "id" : 901,
    "contact_list_id" : 0,
    "template_type" : "move_opp_stage_delayed",
    "template_id" : 0,
    "trigger" : "opp_stage_change",
    "delay_days" : 3,
    "delay_hours" : 0,
    "delay_min" : 0,
    "schedule_data" : {
        "stage_id" : "55",
        "opp_stage_change_add_list" : 0,
        "cancel_primary_contact_series" : 0,
        "contact_trigger_hours" : 0
    },
    "weekday_only" : null,
    "item_type" : "opportunity",
    "contact_list_name" : "",
    "stage_info" : { "opportunity_stage_id" : 55, "pipeline_id" : 12 },
    "pipeline_info" : { "pipeline_id" : 12 },
    "automation_data" : {
        "target_stage_id" : 60
    }
}
```

Sample response to get all automations. GET /automations
```json
[
    {
        "id" : 123,
        "contact_list_id" : 123,
        "contact_list_name" : "My contact list",
        "template_type" : "email",
        "template_id" : 456,
        "template_title" : "My email template",
        "trigger" : "contact",
        "delay_days" : 0,
        "delay_hours" : 0,
        "delay_min" : 0,
        "schedule_data" : null,
        "weekday_only" : null,
        "item_type" : "contact_list"
    },
    {
        "id" : 456,
        "contact_list_id" : 0,
        "template_type" : "series",
        "template_id" : 789,
        "template_title" : "Onboarding Series",
        "trigger" : "suite_party_joined",
        "delay_days" : 0,
        "delay_hours" : 0,
        "delay_min" : 30,
        "schedule_data" : "{\"suite_party_id\":\"123\"}",
        "weekday_only" : null,
        "item_type" : "suite_party"
    }
]
```

#### Errors

HTTP | `message` | When
--- | --- | ---
403 | "Your role can only manage automations for sign-up forms, schedulers, email parsing and Facebook Lead Ads." | POST (create or update): the key's role is limited to lead-source automations (for example a Lead Capture Manager) and the trigger is not a sign-up form, scheduler, email parsing rule or Facebook Lead Ad
403 | "Your role cannot add or change steps that email, text or otherwise contact a contact." | POST (create or update): the key's role is limited to lead-source automations and the step sends email or texts, launches a series, starts an AI Booking Agent conversation, triggers a Zap, or is any other step that can contact a contact
403 | "Your role can only add leads to or remove them from sign-up form or scheduler lists." | POST (create or update): the key's role is limited to lead-source automations and an "Add to list" or "Remove from list" step targets a list that is not a sign-up form or scheduler list of the account
501 | "The '{item_type}' item_type is supported in the web app but is not yet available via the API. It is planned for a future API release." | item_type is "email_parsed" or "fb_lead_ad"
422 | "Unsupported item_type '{item_type}'." | item_type is any other unrecognized value
422 | "Creating or updating an Automation requires a contact_list_id, template_type, and (template_id if not a cancel template_type or template_ids array if a cancel type)." | item_type "contact_list" is missing a required field
503 | "Could not verify contact list. Please try again." | item_type "contact_list": the ownership lookup itself failed — retry, your input may be valid. Also returned by template_type "add_to_list"/"remove_from_list" when the action_contact_list_id lookup itself fails.
422 | "Contact list not found." | item_type "contact_list": contact_list_id doesn't belong to your account — also returned by add_to_list/remove_from_list when action_contact_list_id doesn't belong to your account
422 | "That action is not available for this automation type." | template_type is not in the item_type's action allowlist (see [Actions](#actions-template_type))
422 | "Creating or updating a cancel_email/cancel_text/cancel_series automation requires a template_ids array (or cancel_template_ids)." | template_type is cancel_email/cancel_text/cancel_series and neither `template_ids` nor `cancel_template_ids` is present — checked on every item_type, before the permission check below, so this 422 wins even for a caller who also lacks permission
403 | "You do not have permission to create cancel automations." | template_type is cancel_email/cancel_text/cancel_series and your account permission is at or below the Standard role
422 | "This add-to-list action would create a loop with another automation. Adjust the trigger or destination so no chain of add-to-list automations can return to its starting list." | template_type "add_to_list" on item_type "contact_list" would close a cycle in your account's add-to-list automation graph
403 | "You do not have permission to create or edit opportunity automations." | item_type "opportunity" and your account permission is at or below the Standard role
422 | "Creating or updating an Automation requires a stage_id and template_type." | item_type "opportunity" is missing a required field
503 | "Could not verify opportunity stage. Please try again." | item_type "opportunity": the top-level stage_id lookup itself failed — retry. Also returned by template_type "move_opp_stage" when a per-pair stage lookup fails, and by "move_opp_stage_delayed" when the target_stage_id lookup fails.
422 | "Opportunity stage not found." | item_type "opportunity": stage_id doesn't belong to your account
422 | "Creating a suite_party automation requires suite_party_id and template_type." | item_type "suite_party" is missing a required field
503 | "Could not verify suite/community. Please try again." | item_type "suite_party": the community lookup itself failed — retry
422 | "Suite/Community not found." | item_type "suite_party": suite_party_id doesn't belong to your account
422 | "custom_field template_type requires action_custom_field_id and action_custom_field_value." | template_type "custom_field" is missing a required field
503 | "Could not verify custom field. Please try again." | template_type "custom_field": the field lookup itself failed — retry
422 | "Custom field not found." | template_type "custom_field": action_custom_field_id doesn't belong to your account
422 | "Custom field must be a contact field type." | template_type "custom_field": the referenced field's item_type isn't "contact"
422 | "Checkbox custom field value must be 'true' or 'false'." | template_type "custom_field" on a Checkbox field with any other action_custom_field_value
503 | "Could not validate custom field options. Please try again." | template_type "custom_field" on a Dropdown/Picklist field: the option-list read itself failed — retry
422 | "Invalid value for dropdown/picklist custom field." | template_type "custom_field" on a Dropdown/Picklist field with a value not in the field's option list
422 | "Lookup custom field value must be the id of a record you can access." | template_type "custom_field" on a Lookup field with a value that is not a record id, or a record you can't access (a user Lookup: not an active user of your account that you can see; on an update, the active user the automation already stores is accepted even if you cannot see that user)
503 | "Could not verify that record. Please try again." | template_type "custom_field" on a Lookup field: the record check itself failed — retry
422 | "AI Scheduling is only allowed for the following trigger types: email_parsed, fb_lead_ad, sign_up_form, scheduler_completion" | template_type "ai_scheduling" with a trigger_type outside the allowed set — see the footnote on the [Actions](#actions-template_type) table above. Checked before AI Booking Agent enablement or any other ai_scheduling field.
403 | "AI Booking Agent is not enabled" | template_type "ai_scheduling" and AI Booking Agent isn't enabled for this account
403 | "AI Booking Agent is not enabled" | template_type "stop_ai_booking_agent" and AI Booking Agent isn't enabled for this account
422 | "Scheduler is required" | template_type "ai_scheduling" is missing ai_scheduler_contact_list_id
422 | "Text template is required" | template_type "ai_scheduling" is missing ai_text_template_id
503 | "Could not verify scheduler. Please try again." | template_type "ai_scheduling": the scheduler lookup itself failed — retry
422 | "Invalid scheduler" | template_type "ai_scheduling": ai_scheduler_contact_list_id doesn't resolve to a scheduler on your account
422 | "Text template must contain %VC_BOOKING_AGENT% merge tag" | template_type "ai_scheduling": ai_text_template_id doesn't reference a template containing the required merge tag
403 | "Vipe AI is not enabled for this account." | template_type "ai_brand_matching" and AI Brand Matching isn't enabled
503 | "Could not verify brand documents. Please try again." | template_type "ai_brand_matching": the brand-document lookup itself failed — retry
422 | "No brand documents found. Upload at least one brand document at Vipe AI > Matching before using AI Brand Matching in automations." | template_type "ai_brand_matching" and no brand documents exist for this account
403 | "Vipe AI is not enabled for this account." | template_type "ai_contact_research" and AI Contact Research isn't enabled — matches the "ai_brand_matching" row above; both are entitlement failures, not bad requests
422 | "Please choose a contact list." | template_type "add_to_list"/"remove_from_list" is missing action_contact_list_id
422 | "You cannot assign this action to that user." | template_type "add_to_watchlist": watch_target_user_id isn't visible to the calling user
422 | "Please add at least one pipeline and stage." | template_type "move_opp_stage": stage_moves is missing, not an array, or empty
422 | "No valid pipeline/stage pairs were provided." | template_type "move_opp_stage": every supplied pair failed validation (unowned stage, wrong pipeline, duplicate pipeline)
422 | "The stage \"X\" requires a loss reason. Choose one for this action." | template_type "move_opp_stage" or "move_opp_stage_delayed" targets a lost-type stage configured to require a loss reason, and none of the supplied loss_reason_id values belong to that stage
422 | "Please choose a target stage." | template_type "move_opp_stage_delayed" is missing target_stage_id
422 | "Target stage not found." | template_type "move_opp_stage_delayed": target_stage_id doesn't belong to your account
422 | "This action is only available for the Opportunity Stage Change trigger." | template_type "move_opp_stage_delayed" used with any trigger_type other than "opp_stage_change"
422 | "Template not found." | template_type is one of the template-backed actions ("email", "series", "text", "social", "task", "opportunity" — it already passed the action allowlist above) but template_id doesn't resolve to a template of that type you can use (doesn't exist, wrong type, or not owned by your account)
422 | "Failed to create automation." | POST with no id: trigger_type is missing or not one of the recognized values in the Triggers table. Also returned, with the same generic message, when trigger_type is "text_opt_out" or "email_unsubscribe" with scope="contact_list" and scope_contact_list_id is missing or doesn't belong to your account — that specific condition's message is not surfaced to the caller.
422 | "Automation not found or update failed." | POST with an id (update): the automation doesn't exist/isn't yours, trigger_type is missing or not recognized, or (same as the create row above) a text_opt_out/email_unsubscribe scope="contact_list" save with a missing or unowned scope_contact_list_id

