Me (GET)
-------------
### GET the currently authenticated user

```http
GET /me
```

Returns the currently authenticated user, in the same format as `GET /users/:id`. Append the `digital_business_card_link` query parameter with a value of `1` to also return the user's `digital_business_card_link`, if their card is configured and active.

```json
{
  "user_id" : 12345,
  "account_master_id" : 100,
  "first_name" : "Wiley",
  "last_name" : "Coyote",
  "name" : "Wiley Coyote",
  "email" : "wiley.coyote@acme.com",
  "phone" : "123-456-7890",
  "company" : "Acme",
  "photo_url" : "",
  "perm" : 350,
  "product" : "vipecloud",
  "timezone" : "America/New_York",
  "api_keys" : ["123456XYZ"],
  "user_role" : "Admin",
  "role" : "admin",
  "team_memberships" : [
    { "team_id": 100, "team_name": "Sales Team" }
  ],
  "digital_business_card_link" : "https://example_url.com/bcard/XXXX/first_name"
}
```

- `role` is the user's exact role; see Users > Roles.
- `digital_business_card_link` is returned when requested and the user's card is configured and active.
- `GET /me` never returns an activation link. Asking for one with the `activation_link` parameter (any value other than empty, `false`, `0`, `off` or `no`) returns `403` with the message "You do not have permission to create an activation link for this user." A Read-only user's API key gets the Read-only `403` for any `activation_link` value (see Users > Read-only API keys).
