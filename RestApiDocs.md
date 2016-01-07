## User

A User object has the following fields:

* id : Integer
* email : String
* isRestaurant : Boolean
* password : String (only used for setting a value, never returned)
* fullName : String (Optional)
* location : String (Optional)
* dateOfBirth : Date (Either as a millisecond unix timestamp, or in "YYYY-MM-DD" format) (Optional)
* rating : Float(optional)

### List All Users

`GET /api/user`

returns a list of user objects as defined above.

### Add a user

`POST /api/user`

The post body should contain a user object in JSON format as described above (including password, but not including id, which will be auto-generated). The response is the saved user object, that includes the auto-generated id.

### Get a user's profile info

`GET /api/user/{userId}`

This will return a user object in JSON format or a 404 Not Found response if no user with that id exists.

### Update a user
`POST /api/user/update`

The post body should contain a user object in JSON format as described above (including password and id). The response is the updated user object.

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

### Nutrition

A Nutrition object has the following fields:

* id : Integer
* calories : Float
* carbohydrate : Float
* fats : Float
* proteins : Float
* sodium : Float
* fiber : Float
* cholesterol : Float
* sugars : Float
* iron : Float

## Ingredient

A Ingredient object has the following fields:

* ingredientId : String
* name : String
* amount : Integer
* nutritions : Nutrition

ingredientId field is what's returned by the ingredient search api call (not autocomplete)

The ingredient subsystem mirrors nutritionix APIs, so documentation on these specific API calls can be found at https://developer.nutritionix.com/docs/v1_1 and https://developer.nutritionix.com/docs/v2

The calls are

`GET /api/ingredient/autocomplete/{query}`

`GET /api/ingredient/search/{query}`

`GET /api/ingredient/item/{itemId}`

## Recipe

A Recipe object has the following fields:

* id : Integer
* userId : Integer
* name : String
* description : String
* createdAt : Date
* tags : String[]
* ingredients : Ingredient[]
* nutritions : Nutrition
* rating : Float

description field is optional

### Add a Recipe

`POST /api/recipe`

You need to be logged in, id and userId fields are auto-assigned, description is optional, rating is not required.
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

### Get all Tags by a user

`GET /api/recipe/tags/{id}`

Returns the array of all tags by the given user.

### Get recommended recipes for a recipe

`GET /api/recipe/recommend/{id}/

Returns an array of recipes similar to the one with given id.


### Get recommended recipes for user

`GET /api/recipe/recommend/

Returns all recommended recipes for user

### Update a recipe
`POST /api/recipe/update`

The post body should contain a Recipe object in JSON format as described above (including password and id). The response is the updated Recipe object.

## Menu

A Menu object has the following fields:

* id : Integer
* name : String
* userId : Integer
* period : String (Can be "daily" | "weekly" | "monthly")
* recipeIds : Integer[]
* recipeNames : String[] (Only available in response from server, Maps with recipeIds)
* description : String
* createdAt : Integer
* rating  : Float(optional)

### Get all Menus

`GET /api/menu`

Exclude field id on body.

### Make a Menu

`POST /api/menu`

Exclude field id on body.
Exclude field userId(You need to be logged in, userId field is auto-assigned from the authorization token).
Exclude field recipeNames.

### View a Menu

`GET /api/menu/{id}`

### View Recipes of Menu

`GET /api/menu/{id}/recipes`

### View Menus of User

`GET /api/menu/user/{id}`

## Comment

A Comment object has the following fields:

* id : Integer
* userId : Integer
* userFullName : String
* type : String (Can be "user" | "recipe" | "menu")
* parentId : Integer
* body : String
* createdAt : Date

parentId is the id of the item that the user has commented on. If the type is "recipe", parentId indicates recipe id.

### List All Comments

`GET /api/comment/{type}/{parentId}`

### List Comments By A User

`GET /api/comment/{type}/{parentId}/{userId}`

### Make a Comment

`POST /api/comment/`

Exclude field id and userFullName on body. You need to be logged in, userId field is auto-assigned from the authorization token.

### Delete a Comment

`POST /api/comment/delete`

You need to be logged in, userId field is auto-assigned from the authorization token.

## Rating

A Rating object has the following fields:

* id : Integer
* userId : Integer
* type : String (Can be "user" | "recipe" | "menu")
* parentId : Integer
* rating : Float (between 0 and 5)
* createdAt : Date

parentId is the id of the item that the user has rated. If the type is "recipe", parentId indicates recipe id.

### Rate an item

`POST /api/rate`

Exclude field id on body. You need to be logged in, userId field is auto-assigned from the authorization token.

### Get Average Rating of An Item

`GET /api/rate/{type}/{parentId}`

### Get the rating by a specific user

`GET /api/rate/{type}/{parentId}/{userId}`

## Search

User can make basic search in recipes and menus.

### Search in recipes

`GET /api/search/recipe/{q}`

Query will search in names and tags of recipes and returns array of recipes.

### Search in Menus

`GET /api/search/menu/{q}`

Query will search in names and returns array of menus.

## User Consumption

The user_consumption table has the following fields.

* id : Integer
* userId : Integer
* recipeId : Integer
* createdAt : Date

User can inform the system that he/she has eaten the food given in a recipe. 

### Consume

`POST /api/consume`

User needs to be logged in. Put the whole recipe object in the postbody and post it. INCLUDE the field id in the body.

### Get Daily Average Nutrition Consumption of a User

`GET /api/consume/daily/average/{userId}`

Query will return a nutrition object with the daily average values.

### Get All Recipes Consumed by a User

`GET /api/consume/{userId}`

Query will return a list recipes consumed by the given user. (Even if the user has consumed a recipe more than once, that recipe will be shown in the returned list only once.)


##USER ALLERGY

The user_allergy table has the following fields.

* userId : Integer
* ingredientId : String

User can inform the system about what ingredients he/she has allergy to.
### Add User Allergy

`POST /api/allergy`

You need to be logged in. Give just ingredientId field, userId field is auto-assigned from the authorization token.

### Get User Allergy

`GET /api/allergy/user/{userId}`

Query will return list of allergy objects.


##ADVANCED SEARCH

User can make advanced search. clients should be able to filter allergens in clients side.

### Get Advanced Search Results

`GET /api/search/advancedSearch/recipe/{query}?parameters`

`GET /api/search/advancedSearch/menu/{query}?parameters`

#### parameters
* minRating: Float
* maxRating: Float
* period: String
* wantedIngredients: String ; ingredients should be comma separated
* notWantedIngredients: String ; ingredients should be comma separated
* minCalories: Float
* maxCalories: Float
* minCarbohydrate : Float
* maxCarbohydrate : Float
* minFats : Float
* maxFats : Float
* minProteins : Float
* maxProteins : Float
* minSodium : Float
* maxSodium : Float
* minFiber : Float
* maxFiber : Float
* minCholesterol : Float
* maxCholesterol : Float
* minSugars : Float
* maxSugars : Float
* minIron : Float
* maxIron : Float

##SEMANTIC SEARCH

User can perform semantic search. There shouldn't be any new screen for this but instead this API should be used additionally whenever a basic search is performed.

### Get Semantic Search Results For Recipes

`GET /api/search/semanticSearch/recipe/{query}`

### Get Semantic Search Results For Menus

`GET /api/search/semanticSearch/menu/{query}`