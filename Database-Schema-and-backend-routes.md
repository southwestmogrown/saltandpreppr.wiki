<a href="https://ibb.co/L97GHsk"><img src="https://i.ibb.co/8PZhtQK/saltnprepprdb.png" alt="saltnprepprdb" border="0"></a>

# Backend Routes

## Users
`GET /api/users`

- Returns the information for all users

`GET /api/users/:id`

- Returns the information for a single user

## Sessions
`GET /api/auth/`

- Returns the information for the logged in user

`POST /api/auth/signup`

- Signs a new user up

`POST /api/auth/login`

- Logs in a user

`DELETE /api/auth/`

-Logs out a user