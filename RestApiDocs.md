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

### Get a user's profile info

`GET /api/user/{userId}`

This will return a user object in JSON format or a 404 Not Found response if no user with that id exists.

## Session Management (Login/Logout)

An Access Token object is used for authenticating a user with the API. Its fields are:

* accessToken : UUID String
* userId : Integer
* creationTime : DateTime (unix timestamp in milliseconds)
* lastAccessTime : DateTime (unix timestamp in milliseconds)

To get an access token, you need to send a post request to the login API call.

### Login 

`POST /api/session/login`

Its input (post body) is a JSON object with e-mail and password fields. It will return an access token object if login is successful, or will return a 401 Unauthorized response if email and/or password is incorrect

### Logout

`POST /api/session/logout`

This API call doesn't take any input but the authorization header. It will invalidate the access token and return an empty response if logout is successful, or will return a 401 Unauthorized response if the token is already invalid

### Access Token Usage

To authenticate for the API, you need to get an access token with the login API call. The accessToken field of the object is the token you'll use for authentication.

You need to set the HTTP `Authorization` header to `Bearer <your access token>` for authentication.

## Recipes
An example recipe object is as follows:

`[{"id":2,"userId":6,"name":"bofstroganof","ingredients":[{"ingredientId":"xdxdxd","name":"et","amount":200,"unit":"gram"}],"description":"aaa"}]`

description field is optional

ingredientId field is what's returned by the ingredient search api call (not autocomplete)

### Add a Recipe
`POST /api/recipe`

You need to be logged in, id and userId fields are auto-assigned, description is optional
The response is the created recipe object

### View a Recipe
`GET /api/recipe/view/{id}`

Returns the recipe with the given id.

### Get all Recipes
`GET /api/recipe/all`

Returns the list of all recipes in the system

### Get all Recipes by a user
`GET /api/recipe/user/{userId}`

Returns the list of all recipes by the given user.

## Ingredients

The ingredient subsystem mirrors nutritionix APIs, so documentation on these specific API calls can be found at https://developer.nutritionix.com/docs/v1_1 and https://developer.nutritionix.com/docs/v2

The calls are

`GET /api/ingredient/autocomplete/{query}`

`GET /api/ingredient/search/{query}`

`GET /api/ingredient/item/{itemId}`
