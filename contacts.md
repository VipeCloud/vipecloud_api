Contacts (POST / GET / DELETE)
-------------------------------------

> **Role restrictions:** users whose role does not include contacts (for example a Lead Capture Manager) get `403` with the message "Your role does not include this area." on this endpoint, whatever the method.

#### Create new / update existing Contacts in VipeCloud
```
POST /contacts(/:id)
```
When POSTing to /contacts, the body can either be an individual contact record or an array of contact records. If you are updating existing contacts, it is recommended that you include a contacts_master_id parameter for the contact. If not, the system will search for existing contacts based on the unique setting for your contact email address (account-wide, per user, or none). If submitting an array of contact records to create, first_name and either email or mobile_phone are always required. If a contacts_master_id is given for a contact to update, the requirement of first_name and either email or mobile_phone is not required. 

You can, optionally, include a "contact_lists" parameter to your contact POST body. If you do, we will assume the contact_list_ids you submit represent the ENTIRETY of the contact lists the contact should be a part of. We will compare your POSTed contact_list_ids to any existing contact_lists for the contact. If the contact is part of contact lists not in your POST they will be removed from the list. And if contacts in your POST are not on the list they will be added. To remove a contact from ALL contact lists they are on, submit "0" as the contact_list_id (e.g. contact_lists : ["0"]).

Unique custom fields participate in matching: when no `contacts_master_id` is supplied, VipeCloud matches on every attribute your account has marked unique — not only the standard fields, but any **custom field** configured as unique (account-wide or per user). If a submitted `custom_fields` value matches the value held by an existing contact on a unique custom field, that contact is **updated** rather than a second contact being created. This applies whether the `custom_fields` key is the custom field's ID or its name. Custom fields that are not marked unique never affect matching.

Unique rules also participate in matching. A unique rule is a combination of two or three fields that must be unique together, set up by an account admin under Setup → Customizations → Unique Rules — for example **Email + Brand**, which allows one contact per email address for each brand. When no `contacts_master_id` is supplied and the submitted values match an existing contact on every field in a rule, that contact is **updated** rather than a second contact being created. On a create, a field in the rule that is left out of the request or sent blank counts as blank, and matches a contact that has no value in that field. Custom fields in a rule are read from `custom_fields` under their ID or name, as above. When updating a contact by `contacts_master_id`, fields you don't send keep their stored values, and a change that would give the contact the same values as another contact under a rule is refused with an `exists_for_user` or `exists_in_account` status, the same as a duplicate unique field.

Suppression enforcement: when a contact is created or added to a contact list through the API, VipeCloud re-checks the account's standing suppression records (email unsubscribes, bounced addresses, and text opt-outs). If the submitted email address or mobile phone is suppressed, the contact and its new list memberships are created with the matching flags (`unsubscribe`, `bounced`, `text_opt_out`) set. A suppressed address cannot be returned to a mailable or textable state by omitting these flags — or setting them to 0 — in the request body.

Sample post body below.
```   
{ 
   "first_name" : "Road", //required
   "last_name" : "Runner", 
   "email" : "email", //email or mobile_phone required
   "title" : "Evader",
   "website" : "www.acme.com", 
   "work_phone" : "1234567890", 
   "mobile_phone" : "1234567891", //email or mobile_phone required
   "direct_phone" : "1234567892", 
   "phone" : "1234567893", 
   "company_name" : "Acme", 
   "address1" : "123 Acme Street", 
   "address2" : "", 
   "city" : "Disneyland", 
   "state" : "CA", 
   "zip" : "12345", 
   "country" : "USA", 
   "unsubscribe" : 0,
   "personal_linkedin_url" : "https://www.linkedin.com/...",
   "personal_twitter_url" : "https://www.twitter.com/...",
   "personal_facebook_url" : "https://www.facebook.com/...",
   "tags" : ["Speedy"], 
   "verify" : 0, //if this is 1 AND you are an enterprise user AND this user has less than 10K verifications this month, we will verify the contact's email address on import
   "custom_fields" : { //an object of custom field values, keyed by custom field id OR field name (names are matched case-insensitively against your account's contact custom fields — use GET /custom_fields to list them). Keys that don't match a custom field on your account are skipped.
      "528" : "value",
      "Liquid Assets" : "value"
   },
   "contact_lists" : [ //an array of contact_list_ids.
      "0" => 123,
      "1" => 1234
   ],
   "add_to_contact_lists" : [ 123, 1234 ], //optional parameter that accepts an array of contact_list_ids to add the contact directly to a set of lists (the user must own the contact list)
   "remove_from_contact_lists" : [ 12345, 12346 ] //optional parameter that accepts an array of contact_list_ids to remove the contact directly from a set of lists (the user must own the contact list)
}
```

#### GET Contacts
```
GET /contacts(/:id)
```
If no id, returns an array of the contacts for the authenticated user. If id, returns the details for a contact. If you only require certain contact parameters, append them (comma-separated) as a "to_get" parameter: 

```
E.g. GET /contacts/123?to_get=contacts_master_id,first_name 
```

NEW: Contact records returned through this endpoint will always return "contacts_master_id" and "id" parameters. The new "id" parameter is part of a movement towards id parameter consistency across item types.

```
E.g. GET /contacts?to_get=first_name

[
   {
      'contacts_master_id': 123,
      'id': 123,
      'first_name': "Road"
   },
   {
      'contacts_master_id': 124,
      'id': 124,
      'first_name': "Runner"
   }
]
```


Custom Fields: If a "to_get" parameter is not used, custom fields will be included in the contact record(s) returned. If you want to include custom fields while using the "to_get" query parameter, please include "custom_fields" within the param value

```
E.g. GET /contacts?to_get=first_name,custom_fields

[
   {
      'contacts_master_id': 123,
      'id': 123,
      'first_name': "Road",
      'custom_field_1': "value 1"
      'custom_field_2': "value 2" 
   },
   {
      'contacts_master_id': 124,
      'id': 124,
      'first_name': "Runner",
      'custom_field_1': "value 3"
      'custom_field_2': "value 4" 
   }
]
```

Full contact record:
```   
{ 
  [
    { 
     "contacts_master_id" : 123,
     "first_name" : "Road", 
     "last_name" : "Runner", 
     "email" : "email", 
     "title" : "Evader",
     "website" : "www.acme.com", 
     "work_phone" : "1234567890", 
     "mobile_phone" : "1234567891", 
     "direct_phone" : "1234567892", 
     "phone" : "1234567893", 
     "company_name" : "Acme", 
     "address1" : "123 Acme Street", 
     "address2" : "", 
     "city" : "Disneyland", 
     "state" : "CA", 
     "zip" : "12345", 
     "country" : "USA", 
     "personal_linkedin_url" : "https://www.linkedin.com/...",
     "personal_twitter_url" : "https://www.twitter.com/...",
     "personal_facebook_url" : "https://www.facebook.com/...",
     "tags" : ["Speedy"],
     "bounced" : 0,
     "soft_bounced" : 0,
     "human_score" : 8,
     "contact_lists" : [
        "0" => [
            "contact_list_id" : 123,
            "contact_list_name" : "First list"
        ]
     ]
    },
    {
    ...
    }
  ]
}
```

Bounce and lead-quality fields (read-only — these cannot be set through the API, and any values sent in a create or update request are ignored):

- `bounced` — `1` when email to this address bounced and the contact is not emailed.
- `soft_bounced` — `1` when that bounce was a soft (temporary) bounce, such as a full mailbox: email to the contact is paused in your account only, and the flag clears after the next successful delivery. Three soft bounces for the same address within 30 days turn it into a hard bounce. `0` with `bounced` set to `1` means a hard bounce, which stops email to the address everywhere.
- `human_score` — an estimate from Contact Research, from `1` to `10`, of how likely the contact is a real, findable person. `null` until the contact has been researched.

All three can be requested with `to_get`, e.g. `GET /contacts/123?to_get=first_name,soft_bounced,human_score`.

Contact owner: a contact returned by `GET /contacts/:id` always includes `user_id`, the id of the user who owns the contact, also when `to_get` limits the other fields.

```
E.g. GET /contacts/123?to_get=first_name

{
   'first_name': "Road",
   'contacts_master_id': 123,
   'id': 123,
   'user_id': 456
}
```

#### GET Contacts by email
```
GET /contacts?email=:email
```
Returns an array of the contacts with this email address that the authenticated user is allowed to see. Each contact includes `user_id`, the id of the user who owns it. `to_get` works as on `GET /contacts`. Without `archived`, only active contacts are returned; with `archived=1`, only archived contacts are returned.

- **Which contacts are searched:** this follows the unique setting for your contact email address. When email is unique across your account, the whole account is searched. Otherwise (unique per user, or not unique), only the authenticated user's own contacts are searched.
- **Visibility:** only contacts the authenticated user can see in VipeCloud are returned. An Admin can see every contact in the account. Other users can see their own contacts and the contacts their teams share with them. A contact the user cannot see is never returned.
- **No match:** when no contact in the searched scope (above) that the user can see has this email, the response is `422` with the message "No contacts were found."

```
E.g. GET /contacts?email=road.runner@acme.com&to_get=first_name,email

[
   {
      'first_name': "Road",
      'email': "road.runner@acme.com",
      'contacts_master_id': 123,
      'id': 123,
      'user_id': 456
   }
]
```

#### DELETE Contacts
```
DELETE /contacts/:id
```
If the contact cannot be found, or has already been deleted, a 422 will be returned with the message 'No contact was found'. Upon successful deletion of a contact, a status of success will be returned.

Account admins can delete any contact in the account. Every other user can delete only the contacts they own. A request to delete any other contact gets the same 422 response as a contact that cannot be found.

Example error response
```
{
  "status" : "error",
  "message" : "No contact was found."
}
```

Example Success Response
```
{ "status" : "success" }
```
