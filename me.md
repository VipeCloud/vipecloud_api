Me (GET / PUT)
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

### PUT set your own profile photo from a URL

```
PUT /me
PATCH /me
```

Sets the authenticated user's profile photo from an image URL. `PUT` and `PATCH` behave the same. The request body, the response and the errors are the same as `PUT /users/:id` for your own user id; see [Users](users.md#put-set-a-users-profile-photo-from-a-url) for the full reference, including the error codes.

VipeCloud fetches the image once and stores two re-encoded copies on its CDN: `full_size_photo_url` (original size) and `photo_url` (150px, shown as your avatar). The source URL is not stored or returned. Any API key may set its own user's photo; keys of Read-only users cannot.

#### Request Parameters

Attribute | Type | Required | Description
--- | --- | --- | ---
photo_url | string | **yes** | An `http://` or `https://` URL of a publicly readable JPEG, PNG or GIF image, at most 2048 characters, 25MB and 40 megapixels. It is the only field accepted.

#### Sample Request
```bash
curl -X PUT https://v.vipecloud.com/api/v3.1/me \
  -u "wiley.coyote@acme.com:YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "photo_url" : "https://example.com/photos/wiley.jpg" }'
```

#### Success Response (200)
```json
{
  "status" : "success",
  "user_id" : 12345,
  "photo_url" : "https://cdn.vipecloud.com/...",
  "full_size_photo_url" : "https://cdn.vipecloud.com/..."
}
```
