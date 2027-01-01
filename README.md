VipeCloud API
=============

Overview
-------------
#### What can VipeCloud's API do for you?
   * Connect proprietary or other 3rd party systems to VipeCloud

#### Current Version
   * v3.1

#### General Information
   * Your account must gain authorization to use the VipeCloud API. Email support@vipecloud.com to request authorization
   * All requests must by made from HTTPS
   * All data sent should be JSON encoded (all data received will be JSON encoded)
   * Base URL for these functions: https://v.vipecloud.com/api/v3.1
   * API usage is currently throttled at 10 calls per 2 seconds per user
   * Community Only users can call the [contacts](contacts.md) and [contact_lists](contact_lists.md) endpoints only when their account administrator has assigned them the API Add-On. Without it, those endpoints return 422.
   
#### Interested in receiving webhooks?
   * Learn about our webhooks API: [Webhooks v1.0](webhooks_v1_0.md)

#### Responses
   * 200 for success
   * 403 when a limited API key is used outside its limits (see [Key limits](#key-limits))
   * 422 for incorrect post
   * 500 which is most likely a VipeCloud error


Authentication
-------------
Authorization is a Basic header of a base64 encoded concatenation of your VipeCloud user email and an active user API Key. API keys are managed in the Setup section of your VipeCloud account.

Sample PHP curl header to add to your POST
```php
<?php

$auth = base64_encode($user_email.":".$api_key);
curl_setopt($curl, CURLOPT_HTTPHEADER, array("Authorization: Basic $auth", "Accept: application/json"));

?>
```

Key limits
-------------
An API key can be limited to some of what its user can do: open **Limits** next to the key (Setup → Integrations → API keys), and tick the permissions the key needs. The key can use each ticked permission as its user can, and nothing else. A key with no limits keeps everything its user can do.

*View contacts* and *View CRM records* can also be limited to **Own records only** (the choice next to the permission). The key then reads only the records its user owns, and a request for other users' records returns the 403 below.

Such a key is also checked on the contact a request names: a contact id in the path (`/contacts/:id`) or in `contacts_master_id` or `contact_id` (one id, a comma-separated list, or an array, at the top level or inside each record of a batch request) that names a contact the key cannot see returns the same 403. So does an id that is not a plain positive integer but starts like a number (for example `0123` or `12abc`). It also gets the same 403 when a write would reach a contact it cannot see: adding or removing such a contact on a contact list, a task for it, or a contact create that matches it (or names another owner). The contact check applies on every endpoint, not only the contact ones: for example a text (`POST /texts`) or a social connect message (`POST /social_connect`) to a contact the key cannot see returns the same 403.

A limited key also needs *Edit contacts* wherever a request adds or updates a contact along the way: logging a task (`POST /tasks`, which adds or updates the contact named by `contact_email`) and a social connect message (`POST /social_connect`) whose `email` matches no contact yet. Without it, the request returns the same 403. A social connect message by `email` to a contact the key cannot see returns the same 403 too.

A key with *View contacts* limited to **Own records only** reads and changes only its user's own contact lists by id: `GET`, `PUT` or `DELETE /contact_lists/:id` on another user's list (or a list id that is not found) returns the same 403.

A contact named by email in a write (`contact_email` on `POST /tasks`, `email` on `POST /social_connect`) is checked the way the write itself finds the contact: an email written in angle brackets (`<name@example.com>`) or one that matches an archived contact, or a newer duplicate, the key cannot see returns the same 403.

A limited key used outside its limits returns **403**:

```json
{
   "status" : "error",
   "message" : "This API key is not allowed to do this. Ask the key's owner to widen its limits."
}
```

Reading an endpoint needs its view permission (for example *View contacts* for `GET /contacts`); creating, changing or deleting needs its change permission (*Edit contacts*), and sending needs the matching send permission (*Send email* for `POST /emails`). Sending to a whole contact list (a `contact_list_id`) also needs *Bulk send*. `GET /me` is always allowed.


Next Step: [Summary of Endpoints](SUMMARY.md)







