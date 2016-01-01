 _For the sake of simplicity you can use this [JSON Formatter](http://www.jsoneditoronline.org/)_

### POST api/recipe
{
  "name": "chrismast pizza",
  "ingredients": [
    {
      "ingredientId": "4asdas",
      "name": "mercimek",
      "amount": 3   
    },
    {
      "ingredientId": "9ada",
      "name": "domates",
      "amount": 4
    }
  ],
  "description": "benim pizza",
  "tags":["merci","ye","pizza","bul"],
  "nutritions":{
        "calories":6.2,
        "carbohydrate":2.2,
        "fats":8.0,
        "proteins":5.1,
        "sodium":9.5,
        "fiber":1.1,
        "cholesterol":3.2,
        "sugars":0.0,
        "iron":2.0  
  }
}


### POST api/user
{"email":"onurmusa2","password":"mama","fullName":"onurgörkem","location":"bingol","dateOfBirth":"2001-09-28","isRestaurant":false}

### POST api/allergy
{   "ingredientId" : "asdasdasdasdas" }


### POST api/menu
{
"name" : "Gorkem's Special Vol 2",
"period" : "weekly",
"recipeIds" : [7,8],
"description" : "Gorkem rocks"
}