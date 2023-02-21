## Note Garden Schema

<img width="1425" alt="Screen Shot 2023-02-21 at 12 51 11 PM" src="https://user-images.githubusercontent.com/109265344/220422009-c5da7c74-20ed-4586-a3f2-af03458778ae.png">


## Backend Routes

Users
GET /api/users/

Returns the information for all users
GET /api/users/:id

Returns the information for one user
Sessions
GET /api/auth/

Returns the information for the logged in user
POST /api/auth/signup

Signs a new user up
POST /api/auth/login

Logs in a user
DELETE /api/auth/

Logs out a user
Systems
GET /api/systems/

Returns the information for all systems
POST /api/systems/

Creates a new system
GET /api/systems/:id

Returns the information for one system
DELETE /api/systems/:id

Deletes a system
Characters
GET /api/characters/

Returns the information for all characters
POST /api/characters/

Creates a new character
GET /api/characters/:id

Returns the information for one character
PUT /api/characters/:id

Edits the information for one character
DELETE /api/characters/:id

Deletes a character
POST /api/characters/:id/comments/

Creates a new comment for a specific character
Comments
PUT /api/comments/:id

Edits a comment
DELETE /api/comments/:id

Deletes a comment
Images
POST /api/images/

Creates a new image
DELETE /api/images/:id

Deletes an image