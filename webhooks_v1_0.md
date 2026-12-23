
VipeCloud Webhooks v1.0
=============

1. [Overview](#overview)
2. [Webhook Events](#webhook-events)
3. [Configuring Your Settings](#configure-your-settings)
4. [Receiving Webhooks](#receiving-webhooks)
5. [Responding To Webhooks](#responding-to-webhooks)
6. [Verifying Webhooks](#verifying-webhooks)
7. [Territory Check Answers](#territory-check-answers)


<a name="#overview"></a>Overview
-------------
Use webhooks to be notified about events that happen in your VipeCloud account. 
Our v1.0 webhook api currently supports all email events in your account.


<a name="#events"></a>Webhook Events
-------------
Below is a list of the webhook events we current support.
  * email_delivered
  * email_open
  * email_click
  * email_bounce
  * email_unsubscribe

There is also one event for [territory checks](territory_checks.md), `territory_check.answered`. It has its own URL,
signature and retries: see [Territory Check Answers](#territory-check-answers).

> **Note:** `email_unsubscribe` above is a webhook **event** — it notifies your configured endpoint when a contact unsubscribes from email. A separate `email_unsubscribe` automation **trigger** also exists (see [Automations](automations.md#triggers-trigger_type)) and lets you fire an automation action (add to a list, cancel a series, etc.) when the same thing happens. These are two separate features that share a name.

Sample webhook event payload
```   
{
  "vc_user" : "road.runner@acme.com",
  "vc_share" : "1234567890",
  "vc_event" : "evt_abcdefghijklmkop",
  "event_type" : "email_open",
  "email_to" : "wile.e.coyote@acme.com",
  "email_from" : "road.runner@acme.com",
  "email_subject" : "Beep Beep",
  "timestamp" : "123456789", //NOTE - this parameter is appended to your webhook URL and not in the POST body itself
  "first_open" => 1,  //NOTE - this parameter is only included for email_open events
  "url" : "www.acme.com", //NOTE - this parameter is only included for email_click events
  "content_title" : "Acme Website" //NOTE - this parameter is only included in a click on an email attachment
}
```

<a name="#configure"></a>Configure Your Settings
-------------
Webhooks are setup in the <a href="https://v.vipecloud.com/account_settings/webhooks">Webhooks</a> 
sub-section of your Account Settings. Add your endpoint and test with our sample payload send.

<a name="#receiving"></a>Receiving Webhooks
-------------
Webhook data is sent as JSON in the POST request body. 
The full event details are included and can be used directly, after parsing the JSON.

<a name="#responding"></a>Responding to Webhooks
-------------
To acknowledge receipt of a webhook, your endpoint should return a 200 HTTP status code. 
Any other information you return in the request headers or request body will be ignored. 
Any response code other than 200 will indicate to VipeCloud that you did not receive the webhook. 
This does mean that a URL redirection or a "Not Modified" response will be treated as a failure.

When a webhook is not successfully received for any reason, VipeCloud will notify you via email. Upon
sending a new successful test webhook, we'll re-send any webhooks which did not receive the 200 response.

<a name="#verify"></a>Verifying Webhooks
-------------
As an extra security measure, we include a signature parameter in the URL we send to your webhook.
The signature is a base64 encoded concatenation of the request path, including the timestamp parameter,
based on the shared secret. (i.e. https://www.acme.com/webhook?timestamp=TIMESTAMP).

Your shared secret can be found here: https://v.vipecloud.com/account_settings/webhook after you setup your webhook url.

Below is sample PHP code to generate the signature. Compare the signature we send with the one you generate
to verify the event.
```php
<?php

function authenticateSignature($app){
  $path = "https://$_SERVER[HTTP_HOST]$_SERVER[REQUEST_URI]"; //sample might be https://www.acme.com?timestamp=123456789&signature=ASDFGHJKL
  $clean_path = explode("&", $path); //keep the timestamp and remove the signature from the URL
  $encoded_sig = $app->request()->params('signature');
  $expected_sig = hash_hmac('sha256', $clean_path[0], $secret,$raw=true); //use the shared secret we provide in your Webhook settings
  $decoded_enc_sig = base64_decode(strtr($encoded_sig, '-_','+/')); 
  if($expected_sig === $decoded_enc_sig){
    return true;
  }
  else{
    return false;
  }
}

?>
```

<a name="territory-check-answers"></a>Territory Check Answers
-------------
The `territory_check.answered` event has its own URL, signature and retry rules. The sections above are about email events only.

It is sent when a brand answers a [territory check](territory_checks.md) or changes its answer. A written reply that [waits for the user](territory_checks.md#how-replies-are-read) sends nothing until the user confirms it in VipeCloud. Set the **Territory check answers URL** in Account Settings > Webhooks. It is separate from the email events URL, must be a public `https` address without a port number, user name or password, and may be up to 500 characters. One URL per account. Only an Admin can set it.

The setting is there when territory checks through the API are switched on for the account.

```
POST /your/endpoint
Content-Type: application/json
X-VipeCloud-Event: territory_check.answered
X-VipeCloud-Event-Id: tca_3021
X-VipeCloud-Signature: t=1799767323,v1=2c0f6a...
```

```json
{
  "event_id": "tca_3021",
  "event": "territory_check.answered",
  "created_at": "2027-01-12T15:22:03Z",
  "data": {
    "check_id": 66120,
    "send_id": 7310,
    "contact_id": 48210,
    "reference": "brand-17",
    "brand": { "name": "Roadside Grill", "account_id": 9001, "contact_id": 5120 },
    "answer": {
      "answer_id": 3021,
      "outcome": "available",
      "note": "Open, see the attached map.",
      "answered_by": { "name": "Wile Coyote", "email": "wile@roadsidegrill.example" },
      "answered_via": "page",
      "answered_at": "2027-01-12T15:22:03Z",
      "files": [ { "file_id": 811, "name": "aspen-map.png", "mime_type": "image/png", "size": 482113 } ]
    }
  }
}
```

`send_id` and `reference` are `null` for checks the user sent by hand. The candidate's details and file links are not included; read them through the API, with [`GET /territory_checks/{check_id}`](territory_checks.md#read-checks-and-answers).

**Test events.** "Send test" in the settings sends a made-up answer with `"test": true`, an `event_id` that starts with `tca_test_`, and `check_id` 0. Verify it as any other event, answer `2xx`, and do not store it.

**Verify the signature.** `X-VipeCloud-Signature` is not the `signature` parameter of email events.

1. Take `t` and `v1` from the header.
2. Compute the HMAC-SHA256, in lowercase hex, of `t`, a `.` and the request body exactly as received, with the shared secret from your Webhooks settings.
3. Compare it with `v1` in constant time, and refuse a `t` more than 5 minutes from now.

Complete endpoint in PHP:

```php
<?php
$shared_secret = getenv('VIPECLOUD_WEBHOOK_SECRET');
$body = file_get_contents('php://input'); // the raw body, before any parsing
parse_str(str_replace(',', '&', $_SERVER['HTTP_X_VIPECLOUD_SIGNATURE'] ?? ''), $signature);
$time = (string) ($signature['t'] ?? '');
$expected = hash_hmac('sha256', $time . '.' . $body, $shared_secret);
if (!hash_equals($expected, (string) ($signature['v1'] ?? '')) || abs(time() - (int) $time) > 300) {
    http_response_code(400);
    exit;
}

$event = json_decode($body, true);
if (empty($event['test'])) {
    // Save $event under its event_id here, and do slow work later.
}
http_response_code(200);
```

The same in Node.js, with no packages:

```js
const crypto = require("node:crypto");
const http = require("node:http");
const secret = process.env.VIPECLOUD_WEBHOOK_SECRET;

function verified(header, body) {
  const parts = Object.fromEntries(String(header || "").split(",").map((part) => part.split("=")));
  const expected = crypto.createHmac("sha256", secret).update(`${parts.t}.`).update(body).digest();
  const given = Buffer.from(parts.v1 || "", "hex");
  return given.length === expected.length && crypto.timingSafeEqual(given, expected)
    && Math.abs(Date.now() / 1000 - Number(parts.t)) <= 300;
}

http.createServer((request, response) => {
  const chunks = [];
  request.on("data", (chunk) => chunks.push(chunk));
  request.on("end", () => {
    const body = Buffer.concat(chunks); // the raw body, before any parsing
    if (!verified(request.headers["x-vipecloud-signature"], body)) {
      response.writeHead(400).end();
      return;
    }
    const event = JSON.parse(body);
    if (!event.test) {
      // Save event under its event_id here, and do slow work later.
    }
    response.writeHead(200).end();
  });
}).listen(process.env.PORT || 3000);
```

**Respond** with any `2xx` within 10 seconds and do slow work afterwards. Redirects count as failures.

**Retries.** After a failure we try again after 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours and 24 hours, then stop and email the account administrator, at most once a day. Each attempt has a fresh timestamp and signature with the same `event_id`.

**Duplicates and order.** An event can arrive more than once or out of order. Ignore an `event_id` you have handled, and keep the answer with the latest `answered_at`. To catch up after an outage, call `GET /territory_checks?updated_since=...`.
