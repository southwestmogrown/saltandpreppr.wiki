<a href="https://ibb.co/YDpgMLb"><img src="https://i.ibb.co/vsZ9GjD/saltnprepprdb.png" alt="saltnprepprdb" border="0"></a>

# Backend Routes

## Users
`GET /api/users`

- Returns the information for all users

`GET /api/users/:id`

- Returns the information for a single user

## Sessions
`GET /api/auth/`

- Returns the information for the logged-in user

`POST /api/auth/signup`

- Signs a new user up

`POST /api/auth/login`

- Logs a user in

`DELETE /api/auth/`

- Logs a user out

## Recipes

`GET /api/users/:id/recipes`

- Returns all recipes associated with the user

`GET /api/users/:id/recipes/:id`

- Returns a specific recipe associated with the user

`POST /api/users/:id/recipes`

- Creates a new recipe

`PATCH /api/users/:id/recipes/:id`

- Allows user to edit an existing recipe

`DELETE /api/users/:id/recipes/:id`

- Deletes a recipe associated with a user by its id

## Ingredients

`GET /api/users/:id/recipes/:id/ingredients`

- Returns the information for all ingredients associated with the user

`GET /api/users/:id/recipes/:id/ingredients/:id`

- Returns the information for a specific ingredient

`POST /api/users/:id/recipes/:id/ingredients/:id`

- Creates a new ingredient

`PATCH /api/users/:id/recipes/:id/ingredients/:id`

- Allows a user to edit a specific ingredient

`DELETE /api/users/:id/recipes/:id/ingredients/:id`

- Deletes an ingredient

## Allergies

`GET /api/allergies`

- Returns information on all allergies

`GET /api/allergies/:id`

- Returns information on a single allergy

`GET /api/users/:id/allergies`

- Returns information on all allergies associated with a user

`GET /api/users/:id/allergies/:id`

- Returns information on a single allergy associated with a user

`POST /api/users/:id/allergies`

- Creates an allergy association with the user

`DELETE /api/users/:id/allergies/:id`

- Deletes an allergy from the user's list

## Dislikes

`GET /api/dislikes`

- Returns information on all dislikes

`GET /api/dislikes/:id`

- Returns information on a single dislike

`GET /api/users/:id/dislikes/`

- Returns information on all user dislikes

`GET /api/users/:id/dislikes/:id`

- Returns information on a single dislike associated with a user

`POST /api/users/:id/dislikes`

- Adds a dislike associated with a user

'DELETE /api/users/:id/dislikes/:id`

- Deletes a dislike associated with a user

## Meal Plan

`GET /api/users/:id/mealplans`

- Returns information on all meal plans associated with the user

`GET /api/users/:id/mealplans/:id`

- Returns information on a single meal plan associated with the user

`POST /api/users/:id/mealplans`

- Creates a new meal plan associated with the user

`PATCH /api/users/:id/mealplans/:id`

- Updates a meal plan associated with the user

`DELETE /api/users/:id/mealplans/:id` 

- Deletes a meal plan associated with a user

