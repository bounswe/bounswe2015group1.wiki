## Users

A User object has the following fields:

* id : Integer
* email : String
* password : String (only used for setting a value, never returned)
* fullName : String (Optional)
* location : String (Optional)
* dateOfBirth : Date (Either as a millisecond unix timestamp, or in "YYYY-MM-DD" format) (Optional)

### List All Users
`GET /api/user`

returns a list of user objects as defined above.

### Add a user
`POST /api/user`

The post body should contain a user object in JSON format as described above (including password, but not including id, which will be auto-generated). The response is the saved user object, that includes the auto-generated id.
