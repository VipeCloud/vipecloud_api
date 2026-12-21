Me (GET / PUT)
-------------
### GET the currently authenticated user

```
GET /me
``` 
Returns the currently authenticated user. A the "digital_business_card_link" query parameter can be appended to the call with a value of 1 
in order return a digital_business_card_link for that user if it is configured and active. an activation_link query parameter can also be appended 
to the call with a value of 1 in order to return the 
```
{ 
  "first_name"  : "Wiley", 
  "last_name"  : "Coyote", 
  "email"  : "wiley.coyote@acme.com",
  "phone"  : "123-456-7890",
  "company_name" : "Acme",
  "api_keys" : ["123456XYZ"],
  "user_role" : 'Admin'
  "digital_business_card_link" : "https://example_url.com/bcard/XXXX/first_name" //Link to the user's digital business card (if available, requested, and active)
  "activation_link" : "example_url.com/activation_link_path" // Activiation link if requested and is currently inactive and ready to be activated.
}
```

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
