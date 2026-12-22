Users (GET / POST / PUT)
-------------
### GET all active users within your account

```
GET /users
```
The response to this GET will be a list of the currently active VipeCloud users in your account. Users displayed are based on the visibility permission of the authenticated user. For example, an Admin user will see all your account users, and a Member will see themselves plus their teammates on any team that shares member data.

`api_keys` lists every user's API keys when the authenticated user is an account Admin (the account owner included). For any other user role it lists only the authenticated user's own keys, and every other user's `api_keys` is an empty array (`[]`). Use `GET /me` to read your own keys.

```json
{
  [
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
      ]
    },
    {
      ...
    }
  ]
}
```

```
GET /users/:id
```

Getting an individual user will return a single user's information if the calling user has the authorization to view that record.

`api_keys` follows the same rule as the list: an account Admin (the account owner included) sees any user's keys; any other role sees keys only when `:id` is the authenticated user, and an empty array (`[]`) for any other user.

Optional query parameters:
- `activation_link=true` - Include the user's activation link in the response (useful for newly created users who haven't set their password yet). Only agency accounts can request it, and never for the key's own user or for an Admin; see [Activation links](#activation-links). Leaving the parameter out, or sending an empty value, `false`, `0`, `off` or `no`, does not request a link.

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
  "activation_link" : "https://v.vipecloud.com/activate_user/...", // Only if requested and allowed
  "digital_business_card_link" : "https://v.vipecloud.com/bcard/XXXX/first_name" // If configured
}
```

---

### Roles

Every user has one role in your account. `user_role` reports the role's access level (`Admin` or `Member`), and `role` names the exact role:

`role` | `user_role` | What the user can do
--- | --- | ---
`admin` | `Admin` | Everything, including billing and managing users.
`admin_no_billing` | `Admin` | Everything except billing and granting Admin Access.
`member` | `Member` | Works their own records and sees their team's.
`lead_capture_manager` | `Member` | Sets up sign-up forms, schedulers, email parsing and Facebook Lead Ads. Cannot email, text or otherwise contact contacts, and cannot open contact records. Sees totals plus the most recent lead records (3 unless an Admin sets another number). Its automations are limited to lead-source triggers and steps that do not contact anyone. See [Role restrictions](#role-restrictions).
`read_only` | `Member` | Sees their team's records but cannot change anything. Does not use a paid seat. Their API key can read but not change anything; see Read-only API keys below.

#### Read-only API keys

A Read-only user's API key can read data but cannot change it. These requests return `403` with the message "Read-only users cannot make changes. Ask an account admin if you need to.":

- POST, PUT, PATCH and DELETE requests, except `/user_auth`.
- `/tasks`, whatever the method, because it always logs a new task.
- `GET /me`, `GET /users` or `GET /users/:id` with an `activation_link` parameter, whatever its value (even `false` or `0`). Creating an activation link resets the user's activation and returns a link that sets their password, so it counts as a change. Leave the parameter out when you use a Read-only key.
- The v3.0 API used by the Zapier integration, except the calls that only read data (such as getting contact lists, custom fields, pipelines and pipeline stages), whatever the method.

#### Role restrictions

Some roles, such as Lead Capture Manager, do not include every area. With such a user's API key:

- Users whose role does not include contacts or CRM records get `403` with the message "Your role does not include this area." on every request to `/contacts`, `/contact_lists`, `/unsubscribes` and `/tasks`. The v3.0 API used by the Zapier integration refuses its contact and opportunity calls the same way.
- Sending is refused with `403` when the role does not include it: `POST /emails` and `POST /social_connect` ("Your role does not include sending email to contacts."), `POST /texts` ("Your role does not include sending texts to contacts.") and launching a series through the v3.0 API used by the Zapier integration ("Your role does not include sending to lists or series."). Nothing is sent and the request body is not stored.
- Automations are limited to lead-source triggers and steps that do not contact anyone; other creates and updates get `403` with the role's message. See [Automations](automations.md).
- `GET /sign_up_forms/:id/data` returns only the form's most recent submissions; see [Sign Up Forms](sign_up_forms.md).

#### Activation links

An activation link sets a user's password, so it hands over that user's login. An API key can get one only in these cases:

- `GET /me` never returns an activation link. Asking for one (`activation_link` with any value other than empty, `false`, `0`, `off` or `no`) returns `403` with the message "You do not have permission to create an activation link for this user.", whatever the key's role.
- `GET /users/:id` returns one only for an agency account that passes its sub-users their login. These requests return `403` with the message "You do not have permission to create an activation link for this user.":
  - The account is not an agency account.
  - `:id` is the key's own user.
  - The requested user is an Admin (`user_role` `Admin`, so `role` `admin` or `admin_no_billing`), including the account owner.
  - The key's user is not an Admin (`user_role` `Admin`) who can manage users.
  - The requested user has access the key's user does not have.
  - The link could not be created.
- If your permissions cannot be checked at that moment, the request returns `403` with the message "We could not check your permissions. Please try again." Retry the request.
- `POST /users` returns the new user's link in its response; see [POST create a new user](#post-create-a-new-user).

A Read-only user's API key gets the Read-only `403` above instead, for any request that carries the parameter.

---

### PUT set a user's profile photo from a URL

```
PUT /users/:id
PATCH /users/:id
```

Sets the profile photo of user `:id` from an image URL. `PUT` and `PATCH` behave the same. To set your own photo you can also use `PUT /me` (see [Me](me.md)), which takes the same request and gives the same responses.

VipeCloud fetches the image once, when the request is made, and stores two copies on its own CDN:

- `full_size_photo_url`: the image at its original size, re-encoded.
- `photo_url`: a version resized to 150px on its longest side, shown as the user's avatar.

Both copies are re-encoded by VipeCloud, so the stored images are not byte-for-byte the file you supplied. The source URL is not stored and is never returned.

#### Access Control
- Any API key may set its own user's photo.
- Setting another user's photo requires an account Admin whose role includes managing users. Other roles get a 403.
- The user must be an active user in your account. Any other id returns 422 "User not found."
- Keys of Read-only users cannot make this request, as for every write.

#### Request Parameters

`photo_url` is the only field accepted. Any other field returns a 422 naming it; nothing is changed.

Attribute | Type | Required | Description
--- | --- | --- | ---
photo_url | string | **yes** | An `http://` or `https://` URL of a JPEG, PNG or GIF image, at most 2048 characters. The URL must be publicly readable without signing in (for a shared file, use a link anyone can open). The image can be at most 25MB and 40 megapixels (width × height).

#### Sample Request
```bash
curl -X PUT https://v.vipecloud.com/api/v3.1/users/12345 \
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

`GET /users/:id` and `GET /me` return the new `photo_url` straight away.

#### Error Responses

Errors use the standard shape, `{ "status" : "error", "message" : "..." }`. When the image itself could not be used, the response also carries `error_code` and `error_hint`, and the message reads "The photo could not be set (`error_code`): `error_hint`". The user's photo is unchanged after any error.

Status | Message | Description
--- | --- | ---
422 | "A user id is required: PUT /users/{user_id}, or PUT /me for your own user." | `:id` is missing or is not a positive whole number
422 | "Only photo_url can be updated through this endpoint. Unsupported field(s): ..." | The body has a field other than `photo_url`
422 | "photo_url is required: an http(s) URL of a JPEG, PNG or GIF image." | `photo_url` is missing, empty or not a string
422 | "photo_url must be at most 2048 characters." | `photo_url` is too long
422 | "photo_url must be an http:// or https:// URL." | `photo_url` uses another scheme
403 | "Only account admins can set another user's profile photo." | `:id` is another user and your key's user may not manage users
422 | "User not found." | `:id` is not an active user in your account

Error codes returned with `error_code` and `error_hint`:

Status | error_code | Meaning
--- | --- | ---
422 | `download_failed` | The image could not be fetched: an HTTP error, a timeout, more than 25MB, or an address VipeCloud does not fetch from (private and local network addresses are refused).
422 | `source_requires_authentication` | The URL returned a sign-in or consent page instead of the image. Make the file publicly readable and retry.
422 | `not_an_image` | The URL returned something other than a JPEG, PNG or GIF image.
422 | `image_too_large` | The image is larger than 40 megapixels. Resize it and retry.
422 | `image_processing_failed` | The image was fetched but could not be decoded or resized; it may be truncated or corrupt.
422 | `invalid_url_scheme` | Only `http://` and `https://` URLs are fetched.
422 | `record_not_found` | The record no longer exists in this account, or was removed while the request was being processed.
500 | `attach_failed` | An unexpected error occurred while storing the photo. Try again.
500 | `temp_path_failed` | The server could not allocate a temporary file. Try again.

The `error_hint` text is a plain-language explanation and may be reworded; match on `error_code`.

---

### POST create a new user

```
POST /users
```

Create a new user within your VipeCloud account. **Only account owners can use this endpoint.**

#### Access Control
- Only account owners can create users via this endpoint
- The authenticated API user must be the account owner, and must be an Admin
- The API adds Members and Read-only users only. Add Admins on the Users page in the VipeCloud app.

#### Request Parameters

Attribute | Type | Required | Description
--- | --- | --- | ---
first_name | string | **yes** | First name of the new user
last_name | string | **yes** | Last name of the new user
email | string | **yes** | Email address, including a full domain such as `name@example.com` (must be unique across all VipeCloud accounts)
user_role | enum | no | The role for the new user: `Member` (or `member`), `lead_capture_manager` or `read_only` (see [Roles](#roles)). Default: `Member`. `Admin`, `admin` and `admin_no_billing` are refused with `403`; any other value is refused with `422`.
company | string | no | Company name. For non-agency accounts, defaults to the account owner's company name. For agency accounts, this will be blank if not provided.
phone_office | string | no | Office phone number
mobile_phone | string | no | Mobile phone number
title | string | no | Job title
timezone | string | no | Timezone (e.g., "America/New_York", "America/Los_Angeles")
website | string | no | Website URL
address | string | no | Street address (line 1)
address1 | string | no | Street address (line 2)
city | string | no | City
state | string | no | State/Province
zip | string | no | ZIP/Postal code
country | string | no | Country
send_user_activation_email | boolean | no | Whether to send the welcome/activation email to the new user. Default: `true`
teams | array | no | Array of team IDs to add the user to upon creation (e.g., `[123, 456]`)
mergetag_{id} | string | no | Set user merge tag values. Use the format `mergetag_{merge_tag_id}` (e.g., `mergetag_123: "value"`)

#### Sample Request Body (minimal)
```json
{
  "first_name" : "Wiley",
  "last_name" : "Coyote",
  "email" : "wiley.coyote@acme.com"
}
```

#### Sample Request Body (full)
```json
{
  "first_name" : "Wiley",
  "last_name" : "Coyote",
  "email" : "wiley.coyote@acme.com",
  "phone_office" : "123-456-7890",
  "mobile_phone" : "123-456-7891",
  "company" : "Acme Corp",
  "title" : "Sales Manager",
  "user_role" : "Member",
  "timezone" : "America/New_York",
  "website" : "https://acme.com",
  "address" : "123 Main St",
  "address1" : "Suite 100",
  "city" : "New York",
  "state" : "NY",
  "zip" : "10001",
  "country" : "USA",
  "send_user_activation_email" : true,
  "teams" : [123, 456],
  "mergetag_789" : "Custom Value"
}
```

#### Success Response (200)

The response matches the same format as `GET /users/:id`, including the new user's activation link. The agency-only rule for `GET /users/:id` does not apply here: the account owner's key gets the link for the user it just created, on any account.

```json
{
  "user_id" : 12345,
  "account_master_id" : 100,
  "first_name" : "Wiley",
  "last_name" : "Coyote",
  "name" : "Wiley Coyote",
  "email" : "wiley.coyote@acme.com",
  "phone" : "123-456-7890",
  "company" : "Acme Corp",
  "photo_url" : "",
  "perm" : 300,
  "product" : "vipecloud",
  "timezone" : "America/New_York",
  "api_keys" : ["abc123xyz"],
  "user_role" : "Member",
  "role" : "member",
  "team_memberships" : [
    { "team_id": 123, "team_name": "Sales Team" },
    { "team_id": 456, "team_name": "Marketing Team" }
  ],
  "activation_link" : "https://v.vipecloud.com/activate_user/abc123?tk=xyz789",
  "digital_business_card_link" : "https://v.vipecloud.com/bcard/12345/wiley"
}
```

If the link cannot be created, the user is still created and the response has no `activation_link`.

If the user is created but their role cannot be saved, the response carries a `warning` and has no `activation_link`. Check for it and set the role on the Users page in the VipeCloud app. Usually the user was added as Read-only:

```json
{
  "user_id" : 12345,
  "user_role" : "Member",
  "role" : "read_only",
  "warning" : "The user was added as Read-only because their role could not be saved. Edit the user to set it."
}
```

If even the Read-only fallback could not be confirmed, the `warning` is "The user was added, but their role could not be saved or verified. Edit the user to set it now."

#### Error Responses

Status | Message | Description
--- | --- | ---
403 | "Only account owners can create users via API." | The authenticated user is not the account owner
403 | "Only account admins can create users via API." | The account owner is not an Admin
403 | "Admins cannot be added through the API. Add them on the Users page." | `user_role` is `Admin`, `admin` or `admin_no_billing`
403 | "You do not have permission to give that role." | The account owner's own permissions do not allow giving the requested `user_role`
422 | "Invalid request body format." | The request body is not valid JSON
422 | "Missing required field: first_name, last_name, or email." | One or more required fields are missing
422 | "Invalid email address provided." | The email format is invalid, including an address without a full domain (for example `name@example`)
422 | "This email belongs to a deleted user within your account." | The email was previously used by a deleted user in your account
422 | "This email is unavailable. Please contact support." | The email is in use by another account or is otherwise unavailable
422 | "Invalid user_role. Use Member, lead_capture_manager or read_only." | `user_role` is not one of the accepted values (see the `user_role` row above)
422 | "You don't have enough seats available for this product." | No paid user seat is free. A `read_only` user takes no paid seat, so it can usually still be added; this message is returned for `read_only` too when your plan's user limit has also been reached.
422 | "Your plan has reached its user limit. Upgrade to add more users." | `user_role` is `read_only` and your plan already has the most users it allows. Read-only users take no paid seat but still count toward this limit.
422 | "FSE Solo includes one user. Upgrade to FSE Team to add users." | Your account is on FSE Solo, which includes exactly one user, and that user already exists. Upgrade to FSE Team to add users.
422 | "We could not check your plan's seats right now. Please try again in a moment." | The seat check could not read your plan. Nothing was created; retry the request.
422 | "Another user change is in progress on this account. Please try again in a moment." | Another request was adding a user to your account at the same time. Nothing was created; retry the request.
500 | "Failed to create user." | User creation failed unexpectedly, or the account owner or the paid seats could not be read (then nothing was created, and you can retry the request).
500 | "Error creating user, please contact support." | An exception occurred during user creation

#### What Happens When You Create a User

When a user is created via this endpoint, the following actions occur automatically:

1. **User Registration** - A new user record is created with the provided information
4. **Team Memberships** - If `teams` is provided, the user is added to those teams
5. **Activation Email** - If `send_user_activation_email` is true, a welcome email with activation link is sent
6. **API Key** - For agency accounts, an API key is automatically generated
7. **System Folders** - Default system folders are created for the user
8. **Contact Record** - A contact record is created for the user (if one doesn't exist)
9. **Digital Business Card** - If your account has business card settings applied to all users, one is created
10. **Sign-Up Form Copies** - Any "all users" sign-up form automations are applied

