<a href="https://ibb.co/GVDcT8Y"><img src="https://i.ibb.co/553BFSp/saltnprepprdb.png" alt="saltnprepprdb" border="0"></a>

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

`GET /api/users/:id/ingredients`

- Returns the information for all ingredients associated with the user

`GET /api/users/:id/ingredients/:id`

- Returns the information for a specific ingredient

`POST /api/users/:id/ingredients`

- Creates a new ingredient

`PATCH /api/users/:id/ingredients/:id`

- Allows a user to edit a specific ingredient

`DELETE /api/users/:id/ingredients/:id`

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

