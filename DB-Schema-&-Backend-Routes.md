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


Notes

GET /api/notes/:user_id
Returns all notes by user_id (notes are private by default, so there is no all_notes route)


POST /api/notes/
Creates a new note


GET /api/notes/:noteId
Returns the information for one note



DELETE /api/notes/:noteId
Deletes a note



Notebooks


GET /api/notebooks/:userId
Returns the information for all notebooks that belong to a user

POST /api/notebooks/
Creates a new notebook



GET /api/notebooks/:notebookId
Returns the information for one notebook


PUT /api/notebooks/:notebookId
Edits the information for one notebooks


DELETE /api/notebooks/:id
Deletes a notebook

Comments
PUT /api/comments/:id

Edits a comment
DELETE /api/comments/:id

Deletes a comment
