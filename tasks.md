Tasks (POST)
-------------

> **Role restrictions:** users whose role does not include contacts (for example a Lead Capture Manager) get `403` with the message "Your role does not include this area." on this endpoint, whatever the method.

Log a completed task.

```
POST /tasks
``` 

Body params

```   
{
  "contact_email" : "road.runner@acme.com", //required and used to identify the contact
  "subject" : "Started Trial", //required
  "activity_type" : "their_activity", //required. Can be their_activity or your_activity
  "details" : "Created trial via website", 
  "contact_tags" : ["BusinessTrial","Annual"], //VipeCloud will create a contact if it doesn't exist (named from the email address; existing contacts keep their current name). Values must be array
  "source" : "Website signup", //free form
}
```

Sample response
```
{
    "status": "success",
    "contact_tags": "BusinessTrial,Annual",
    "contact_email": "road.runner@acme.com",
    "contact_first_name": "Road",
    "contact_company": "Acme"
}
```
