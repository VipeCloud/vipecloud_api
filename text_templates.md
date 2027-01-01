Text Templates (POST / GET)
-------------
If you are migrating from another text sending provider and have more text templates than you can manually transfer over, you can import them using the /text_templates endpoint.

> **Role restrictions:** for a user whose role is limited to lead sources (for example a Lead Capture Manager), updating a text template (`text_template_id` in the request) returns `403` "Automations your role cannot change use this. Ask an Admin to remove those automations first." while a teammate's Booking Agent automation texts from it. Nothing is changed. `503` means the check could not run: try again.

```
POST /text_templates
``` 

Body params

```   
{
  "title" : "My Text Template", //required and used to identify the contact
  "message" : "Hi there, this is my text template mesage....", //required. HTML is *not* allowed.
  "images" : ["https://imageurl1.com","https://imageurl2.com"], //optional, array of image urls
  "text_template_id" : 123, //optional, can be used to update one of your existing text templates
}
```

`message` is stored and sent as plain text. HTML tags are stripped, and HTML
entities are resolved to the characters they represent — so a template submitted
as `you&apos;d like this &amp; more` is stored and texted as `you'd like this & more`.
Send the characters you want the recipient to receive; there is no need to
escape them.

Sample response
```
{
    "status": "success",
    "text_template_id": 123
}
```

#### GET Templates(s)
```
GET /text_templates
```
GET a list of your text templates, search for an text template by title, or a get specific template by id. If no  template is found, the response will be code 422 with the message "No template was found."

A note on access: in the API we only return text templates *owned* by the user. We do not return email templates the user can access via Shared With Me.

Sample responses
```   
GET /text_templates
{ 
  [
    "0" : [
      "text_template_id" : 123
      "title" : "This is my title",
      "update_date" : 2020-01-05 04:00:11
    ]
  ]
}

GET /text_templates?query=title
{ 
  [
    "0" : [
      "text_template_id" : 123
      "title" : "This is my title",
      "update_date" : 2020-01-05 04:00:11
    ]
  ]
}

GET /text_templates/123
{ 
  "text_template_id" : 123
  "title" : "This is my title",
  "message" : "text of your text template here",
  "images" : ["https://imageurl1.com","https://imageurl2.com"], //array of image urls
}

```
