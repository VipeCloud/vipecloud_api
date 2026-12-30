# Territory Checks

Ask many franchise brands whether a territory is open for one candidate, then read their answers. Each brand gets its own email from the VipeCloud user, with a link to answer. Brands do not need a VipeCloud login.

- [Basics](#basics)
- [Send checks](#send-checks)
- [Read checks and answers](#read-checks-and-answers)
- [Map files](#map-files)
- [Remind](#remind)
- [Resend one check](#resend-one-check)
- [Cancel](#cancel)
- [Errors](#errors)
- [Webhook](#webhook)

## Basics

Base URL: `https://v.vipecloud.com/api/v3.1`

**Authentication.** HTTP Basic with your VipeCloud email and API key. Emails go out as this user, from their connected mailbox. Without one they go through VipeCloud's server; if the account does not allow that, a send or preview returns `409 invalid_state`. The examples below use these two variables:

```bash
export VC_USER="road.runner@acme.example"
export VC_KEY="YOUR_API_KEY"
```

**Permissions**
- The account must be authorized for the API, and territory checks through the API must be switched on for it (support@vipecloud.com).
- The user must have an FSE plan themselves; an FSE teammate on the account is not enough. The user's plan must include territory checks. A read-only user can read checks, but not send, remind, resend or cancel.
- The user sees the checks of the contacts they can view, whoever sent them. When they cannot view a check's brand, its `reference`, `brand` fields, `email`, `note` and `answered_by` fields are `null` and its files are left out.
- Remind, resend and cancel work only on what this user sent.
- The candidate must be a contact the user can view, with a city, state or ZIP. To add one first, use [`POST /contacts`](contacts.md).

**Limits**

| Limit | Value |
|---|---|
| Brands per request | 100 |
| API calls | 10 per 2 seconds per user |
| Emails | 300 per user per 24 hours, shared with the user's other individual emails. Checks over the limit wait and go out when it allows. |
| Reminders | 2 per check, at least 3 days apart |

Times are UTC, ISO 8601. Ignore fields you do not recognize; new ones may be added.

## Send checks

`POST /territory_checks`

| Field | Type | Required | Description |
|---|---|---|---|
| `contact_id` | integer | yes | The candidate |
| `brands` | array | yes | 1 to 100 brands, see below |
| `preview` | boolean | no | `true` checks everything and sends nothing. Default `false` |
| `idempotency_key` | string | to send | Your unique id for this send, up to 100 characters. Not needed with `preview` |
| `expected_preview_hash` | string | no | The `preview_hash` from a preview. The send is refused if the result would now differ |
| `note` | string | no | Plain text added to every email, up to 1,000 characters |
| `create_missing_brands` | boolean | no | Save brands VipeCloud does not know, and send to them. Needs both `brand_name` and `email`. Default `false` |

**Each brand** is an object with exactly one of these:

| Field | Description |
|---|---|
| `account_id` | The brand's VipeCloud account |
| `contact_id` | A contact at the brand |
| `brand_name` | The brand's name. Add `email` to say which address to use, or to add a brand VipeCloud does not know |

and optionally:

| Field | Description |
|---|---|
| `email` | The address to use for this send |
| `reference` | Your own id for this brand, up to 100 characters. Returned in every response and webhook |
| `allow_repeat` | `true` sends to this brand even if it already has an open check for this candidate. Default `false` |

`allow_repeat` is set on each brand. On the request itself it is refused with `invalid_request`.

The email and answer page share the fields the account has chosen, by default the candidate's first name, last name, city, state and ZIP.

### How brands are matched

Names must match exactly, ignoring case, accents, punctuation, extra spaces and the endings Inc, LLC, Corp, Ltd and Franchising. Emails must match exactly. **VipeCloud never guesses.** A brand that matches nothing is returned as `unmatched`; one that could be several is returned as `ambiguous` with the choices.

If you give no `email`, VipeCloud uses the first of these it has: the address of the contact you named, the address of the last check to this brand, the brand's development contact, its primary contact. A new brand's name can have up to 100 characters, and the user's role must allow adding records.

### Preview

```bash
curl -X POST "https://v.vipecloud.com/api/v3.1/territory_checks" \
  -u "$VC_USER:$VC_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "contact_id": 48210,
  "preview": true,
  "brands": [
    { "account_id": 9001, "reference": "brand-17" },
    { "brand_name": "Acme Fitness", "email": "dev@acmefitness.example", "reference": "brand-22" },
    { "brand_name": "Sunny Cafe", "reference": "brand-31" },
    { "brand_name": "Northwind Cleaning", "email": "growth@northwind.example", "reference": "brand-40" }
  ]
}'
```

`200 OK`

```json
{
  "status": "success",
  "preview": true,
  "preview_hash": "5f1c0b7e9a",
  "contact_id": 48210,
  "from_email": "road.runner@acme.example",
  "summary": { "total": 4, "sendable": 2, "not_sendable": 2 },
  "sample_email": {
    "to": "development@roadsidegrill.example",
    "subject": "Territory Check Request: Sally Duck",
    "text": "Is Aspen, CO 81611 available for Sally Duck? Reply AVAILABLE or NOT AVAILABLE, or use a link below. ..."
  },
  "results": [
    { "index": 0, "reference": "brand-17", "result": "ready", "brand": { "name": "Roadside Grill", "account_id": 9001, "contact_id": 5120 }, "email": "development@roadsidegrill.example", "will_create": false },
    { "index": 1, "reference": "brand-22", "result": "ready", "brand": { "name": "Acme Fitness", "account_id": 9044, "contact_id": 5133 }, "email": "dev@acmefitness.example", "will_create": false },
    { "index": 2, "reference": "brand-31", "result": "ambiguous", "requested": { "brand_name": "Sunny Cafe" },
      "message": "More than one brand has this name. Pick one.",
      "choices": [
        { "name": "Sunny Cafe", "account_id": 9102, "contact_id": null, "contact_name": null, "email": null, "location": "Aspen, CO" },
        { "name": "Sunny Cafe", "account_id": 9377, "contact_id": null, "contact_name": null, "email": null, "location": "Austin, TX" }
      ], "will_create": false },
    { "index": 3, "reference": "brand-40", "result": "unmatched", "requested": { "brand_name": "Northwind Cleaning", "email": "growth@northwind.example" },
      "message": "No brand matches. Set create_missing_brands to true to add it.", "will_create": false }
  ]
}
```

- `index` is the brand's position in your request.
- `message` explains a result in words. A `ready` brand can have one too, for example when another brand uses the same address.
- `requested` repeats what you gave for a brand that was not found. It takes the place of `brand` and `email`.
- `will_create` is `true` for a brand that the send would add, because you set `create_missing_brands`.
- `sample_email` is one of the emails, or `null` when nobody can be sent to. A preview in which nobody can be sent to is still `200`.

### Send

The same request with `"preview": false` and an `idempotency_key`:

```bash
curl -X POST "https://v.vipecloud.com/api/v3.1/territory_checks" \
  -u "$VC_USER:$VC_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "contact_id": 48210,
  "idempotency_key": "candidate-881-round-1",
  "expected_preview_hash": "5f1c0b7e9a",
  "brands": [
    { "account_id": 9001, "reference": "brand-17" },
    { "brand_name": "Acme Fitness", "email": "dev@acmefitness.example", "reference": "brand-22" },
    { "brand_name": "Sunny Cafe", "reference": "brand-31" },
    { "brand_name": "Northwind Cleaning", "email": "growth@northwind.example", "reference": "brand-40" }
  ]
}'
```

`202 Accepted`

```json
{
  "status": "success",
  "preview": false,
  "replayed": false,
  "send_id": 7310,
  "send_status": "running",
  "contact_id": 48210,
  "summary": { "total": 4, "queued": 2, "not_sent": 2 },
  "results": [
    { "index": 0, "reference": "brand-17", "result": "queued", "check_id": 66120, "brand": { "name": "Roadside Grill", "account_id": 9001, "contact_id": 5120 }, "email": "development@roadsidegrill.example" },
    { "index": 1, "reference": "brand-22", "result": "queued", "check_id": 66121, "brand": { "name": "Acme Fitness", "account_id": 9044, "contact_id": 5133 }, "email": "dev@acmefitness.example" },
    { "index": 2, "reference": "brand-31", "result": "ambiguous", "requested": { "brand_name": "Sunny Cafe" },
      "message": "More than one brand has this name. Pick one.",
      "choices": [
        { "name": "Sunny Cafe", "account_id": 9102, "contact_id": null, "contact_name": null, "email": null, "location": "Aspen, CO" },
        { "name": "Sunny Cafe", "account_id": 9377, "contact_id": null, "contact_name": null, "email": null, "location": "Austin, TX" }
      ] },
    { "index": 3, "reference": "brand-40", "result": "unmatched", "requested": { "brand_name": "Northwind Cleaning", "email": "growth@northwind.example" },
      "message": "No brand matches. Set create_missing_brands to true to add it." }
  ]
}
```

Brands with a problem do not stop the others. If no brand can be sent to, nothing is created and you get a `422` with the same `results`.

Emails go out in the background, a few seconds apart: allow about 5 minutes for 100. Read the checks to follow delivery.

**Results**

| `result` | Meaning |
|---|---|
| `ready` | Preview only: would be sent |
| `queued` | Accepted |
| `unmatched` | No such brand |
| `ambiguous` | Several brands match; see `choices`, and send again with the `account_id` or `contact_id` of the right one |
| `missing_email` | The brand has no email address, or no main one; `choices` lists its contacts with an address |
| `invalid_email` | The address is not valid, is the candidate's own, or has a character VipeCloud cannot send to: an accent, an emoji, `'`, `?` or a backtick |
| `unsubscribed` | The address has opted out. This cannot be overridden |
| `bounced` | Email to this address has failed before |
| `already_sent` | An open check exists; `check_id` is that check |
| `duplicate` | The same brand appears earlier in your list. Brands that share an address are not duplicates: each gets its own email |

### Sending safely more than once

Create one `idempotency_key` for each send you intend, and reuse it when you retry after a timeout.

- Same key, same body: nothing is sent again. You get the original results with `"replayed": true` and the `send_status` of now.
- Same key, different body: `409 idempotency_conflict`.
- The first request was refused, or had nobody to email: nothing was kept, and the key can be used again.
- Same key, but the first send stopped before it was complete: `409 send_abandoned`. Its message says whether anything was sent. Start again with a new key.

Keys are kept for at least 30 days. To send to brands you corrected afterwards, use a new key with only those brands.

## Read checks and answers

`GET /territory_checks/{check_id}` returns one check. `GET /territory_checks` returns a list, most recently updated first.

| Parameter | Description |
|---|---|
| `contact_id` | One candidate |
| `send_id` | One send |
| `answer` | `available`, `unavailable`, `not_registered`, `needs_review`, or `none` for no answer yet |
| `updated_since` | Only checks changed at or after this time, such as `2027-01-12T15:00:00Z` |
| `limit` | 1 to 100, default 50 |
| `cursor` | `next_cursor` from the previous page |

Give at least one of `contact_id`, `send_id` or `updated_since`.

```bash
curl "https://v.vipecloud.com/api/v3.1/territory_checks?send_id=7310&limit=50" \
  -u "$VC_USER:$VC_KEY"
```

`200 OK`

```json
{
  "status": "success",
  "send": { "send_id": 7310, "kind": "check", "send_status": "done", "pause_reason": null, "resume_at": null },
  "summary": { "total": 2, "available": 1, "unavailable": 0, "not_registered": 0, "needs_review": 0, "none": 1 },
  "checks": [
    {
      "check_id": 66120,
      "send_id": 7310,
      "contact_id": 48210,
      "reference": "brand-17",
      "brand": { "name": "Roadside Grill", "account_id": 9001, "contact_id": 5120 },
      "email": "development@roadsidegrill.example",
      "delivery": { "status": "sent", "error": null, "sent_at": "2027-01-12T15:04:11Z" },
      "opened_at": "2027-01-12T15:20:40Z",
      "reminders_sent": 0,
      "last_sent_at": "2027-01-12T15:04:11Z",
      "reply_to_review": false,
      "answer": {
        "answer_id": 3021,
        "outcome": "available",
        "note": "Open, see the attached map.",
        "answered_by": { "name": "Wile Coyote", "email": "wile@roadsidegrill.example" },
        "answered_via": "page",
        "answered_at": "2027-01-12T15:22:03Z",
        "files": [ { "file_id": 811, "name": "aspen-map.png", "mime_type": "image/png", "size": 482113 } ]
      },
      "updated_at": "2027-01-12T15:22:03Z"
    },
    {
      "check_id": 66121,
      "send_id": 7310,
      "contact_id": 48210,
      "reference": "brand-22",
      "brand": { "name": "Acme Fitness", "account_id": 9044, "contact_id": 5133 },
      "email": "dev@acmefitness.example",
      "delivery": { "status": "sent", "error": null, "sent_at": "2027-01-12T15:04:14Z" },
      "opened_at": null,
      "reminders_sent": 0,
      "last_sent_at": "2027-01-12T15:04:14Z",
      "reply_to_review": false,
      "answer": null,
      "updated_at": "2027-01-12T15:04:14Z"
    }
  ],
  "next_cursor": null
}
```

`summary` counts every check that matches your filters, not only this page. A single check is returned as `{"status":"success","check":{...}}`.

`send` is returned only when you filter by `send_id`. For a reminder's `send_id` you get the checks it reminds; their `delivery` is still that of the check itself, and `reminders_sent` and `last_sent_at` show the reminders. `kind` is `check` or `reminder`. `send_status` is `building`, `running`, `paused`, `done`, `canceled` or `abandoned`. While a send is `paused`, `pause_reason` says why:

| `pause_reason` | What to do |
|---|---|
| `daily_limit`, `provider_limit` | Nothing. A sending limit was reached; it goes on by itself, at about `resume_at` |
| `mailbox_disconnected` | The user reconnects their mailbox in VipeCloud |
| `email_not_allowed` | The user cannot send email or use territory checks at the moment. Check the user's plan and email settings |
| `provider_error` | The email provider refused the connection, or did not answer twice in a row. The user checks their Sent folder and email settings, then continues the send in VipeCloud |
| `needs_mailbox` | The send went through VipeCloud's server, which the account no longer uses. It cannot be continued: [cancel](#cancel) it, have the user connect a mailbox, then send to the remaining brands again with a new `idempotency_key` |

With a `resume_at`, VipeCloud tries again by itself at about that time. When `resume_at` is `null`, the send waits for the user: except after `needs_mailbox`, they continue it in VipeCloud. The API cannot continue a paused send.

**Paging.** Repeat the request with the same filters and `cursor` set to `next_cursor`, until `next_cursor` is `null`.

**Following changes.** Keep the largest `updated_at` you have seen, and ask for `updated_since` that time. You get the checks that changed at that moment again, so compare `answer_id` with what you have.

**`delivery.status`**

| Value | Meaning |
|---|---|
| `queued` | Waiting, including while the daily limit is reached |
| `sending` | In progress |
| `sent` | Accepted for delivery. Only this and `bounced` have a `sent_at` |
| `bounced` | Sent, but the address refused it. A check can change from `sent` to `bounced` later; `updated_since` then returns it |
| `failed` | Not sent; `error` is `mailbox_refused`, `provider_refused` or `not_sent` |
| `unconfirmed` | It may have been sent, but VipeCloud could not confirm. It is not retried automatically |
| `skipped` | Not sent, because something changed after you queued it, such as the address opting out; `error` says what, such as `unsubscribed`, `bounced`, `invalid_email`, `answered`, `reply_to_review`, `closed` or `candidate_not_visible` |
| `canceled` | Canceled before sending |
| `not_tracked` | The user sent this check by hand |

**`answer.outcome`**

| Value | Meaning |
|---|---|
| `available` | The territory is open |
| `unavailable` | It is not open |
| `not_registered` | The brand is not registered to sell there |
| `needs_review` | The brand needs to look into it |

`answered_via` is `page`, `email_reply` or `text_reply`. A brand can change its answer; you always get the newest, with a new `answer_id`.

### How replies are read

An answer given on the answer page counts at once, whoever opened the link. VipeCloud also reads written replies. An email reply is read only when it reaches a mailbox the user has connected to VipeCloud.

A reply is recorded by itself only when it comes from the person the check was sent to and clearly answers this check. Any other reply that may be an answer waits for the user, for example:

- a colleague of that person replied
- the reply is unclear, or has only files
- the check was sent again with [resend](#resend-one-check), even if the reply is clear. Reminders do not have this effect
- someone on your account wrote to the brand about something else after the check

While a reply waits, `reply_to_review` is `true`, `answer` does not change and no webhook is sent. When the user confirms it in VipeCloud, it becomes the answer. If they dismiss it, there is no new answer.

## Map files

`GET /territory_checks/{check_id}/files`

Returns the files sent with the newest answer, with download links that work for 10 minutes without authentication. Anyone with a link can open that file until then. Download and store the file; do not store the link.

```bash
curl "https://v.vipecloud.com/api/v3.1/territory_checks/66120/files" \
  -u "$VC_USER:$VC_KEY"
```

```json
{
  "status": "success",
  "files": [
    { "file_id": 811, "name": "aspen-map.png", "mime_type": "image/png", "size": 482113, "url": "https://...", "expires_at": "2027-01-12T15:40:00Z" }
  ]
}
```

`url` and `expires_at` are `null` for a file that cannot be downloaded at the moment.

## Remind

`POST /territory_checks/remind`

Emails the brands that have not answered. Give exactly one of `contact_id` (this user's checks for that candidate), `send_id` or `check_ids` (up to 100). `preview`, `idempotency_key`, `expected_preview_hash` and `note` work as they do when sending.

```bash
curl -X POST "https://v.vipecloud.com/api/v3.1/territory_checks/remind" \
  -u "$VC_USER:$VC_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "send_id": 7310, "idempotency_key": "candidate-881-reminder-1" }'
```

`202 Accepted`

```json
{
  "status": "success",
  "preview": false,
  "replayed": false,
  "send_id": 7355,
  "send_status": "running",
  "summary": { "total": 2, "queued": 1, "not_sent": 1 },
  "results": [
    { "check_id": 66120, "reference": "brand-17", "result": "answered", "brand": { "name": "Roadside Grill" }, "email": "development@roadsidegrill.example" },
    { "check_id": 66121, "reference": "brand-22", "result": "queued", "brand": { "name": "Acme Fitness" }, "email": "dev@acmefitness.example" }
  ],
  "more": false
}
```

A preview has the same rows, with `ready` in place of `queued`, and the `preview_hash`, `from_email` and `sample_email` of a send preview.

| `result` | Meaning |
|---|---|
| `answered` | The brand has answered this check, or a newer one for the same candidate |
| `too_soon` | Less than 3 days since the last email, or a reminder is already waiting to go out; possible from `available_at` |
| `reminder_limit` | It has had 2 reminders |
| `reply_to_review` | A reply that may be the answer waits for the user to confirm in VipeCloud. A waiting reply that does not look like an answer does not stop a reminder |
| `not_delivered` | The check itself did not go out; use [resend](#resend-one-check) |
| `closed` | The check was closed or has expired, or the brand has a newer check for the same candidate |
| `unsubscribed`, `bounced` | The address cannot be emailed |

If more than 100 checks qualify, the 100 oldest are reminded and `more` is `true`. A replayed request has no `more`.

If nothing qualifies you get `200` with `queued: 0` and no `send_id` or `send_status`.

A reminder that did not go out does not count toward the 2. Send it again with this endpoint and a new key, not with resend.

## Resend one check

`POST /territory_checks/{check_id}/resend`

For a check whose delivery is `failed`, `bounced`, `skipped`, `canceled` or `unconfirmed`. To nudge a delivered check, use remind.

| Field | Required | Description |
|---|---|---|
| `email` | sometimes | A different address. Required after `bounced`, after `skipped` (unless `error` is `candidate_not_visible`), and when the old address has opted out or failed. Optional otherwise |
| `confirm_possible_duplicate` | for `unconfirmed` | `true` accepts that the brand may get the email twice |

```bash
curl -X POST "https://v.vipecloud.com/api/v3.1/territory_checks/66121/resend" \
  -u "$VC_USER:$VC_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "email": "franchising@acmefitness.example" }'
```

`202 Accepted`

```json
{ "status": "success", "check_id": 66121, "delivery": { "status": "queued", "error": null, "sent_at": null } }
```

You get `409 invalid_state` when the check:

- is already queued, sending, sent or answered, so repeating the call does not send twice
- is `unconfirmed` and you did not set `confirm_possible_duplicate`
- was sent by hand by the user
- is closed or has expired, or the brand has a newer check for the same candidate

A missing address, or one that cannot be emailed, returns `422 invalid_request`. If the new try does not go out, a `bounced` or `unconfirmed` check keeps that status.

After a resend, a written reply waits for the user to confirm it: see [How replies are read](#how-replies-are-read). Answers on the answer page still count at once.

## Cancel

`POST /territory_checks/cancel`

```bash
curl -X POST "https://v.vipecloud.com/api/v3.1/territory_checks/cancel" \
  -u "$VC_USER:$VC_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "send_id": 7310 }'
```

`200 OK`

```json
{ "status": "success", "send_id": 7310, "send_status": "canceled", "canceled": 12, "already_sent": 38 }
```

Stops emails that have not gone out, also of a `paused` send or of reminders. Emails already sent cannot be recalled and their links keep working. `already_sent` includes emails that are going out now or could not be confirmed.

Canceling a canceled send again returns the same result. A send that has finished returns `409 invalid_state`.

## Errors

```json
{
  "status": "error",
  "error_code": "idempotency_conflict",
  "message": "This idempotency_key was already used with a different request."
}
```

Most validation errors also name the field, for example `"field": "brands[3].email"`.

| HTTP | `error_code` | When |
|---|---|---|
| 422 | `invalid_request` | A field is missing or not valid |
| 422 | `too_many_brands` | Over 100 brands or `check_ids` |
| 422 | `nothing_to_send` | No brand could be sent to; includes `results` |
| 422 | none | Authentication failed, or the account is not authorized for the API |
| 403 | `not_allowed` | Not switched on for the account, not an FSE user, not in the user's plan, a read-only user, or the user cannot send email at the moment |
| 404 | `not_found` | No such candidate, check or send, or the user cannot view it; for remind, resend and cancel, also when another user sent it |
| 405 | `method_not_allowed` | This address does not take that HTTP method |
| 409 | `idempotency_conflict` | Key reused with a different request |
| 409 | `send_abandoned` | The first send with this key stopped before it was complete; use a new key |
| 409 | `preview_changed` | The result would differ from your preview; preview again |
| 409 | `invalid_state` | Not possible in the present state of the check, the send or the user's mailbox; `message` says why |
| 500 | `server_error` | Try again with the same `idempotency_key` |

Calls over the rate limit are slowed down rather than refused.

## Webhook

VipeCloud can call your endpoint as soon as a brand answers, so you do not have to poll. See the [`territory_check.answered` webhook](webhooks_v1_0.md#territory-check-answers).
