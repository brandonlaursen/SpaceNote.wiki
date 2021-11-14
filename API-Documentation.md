
## Notebooks
Gets all notebooks of a specific user
* `GET /api/notebooks/:userId`

Read a notebook 
* `GET /api/notebooks/:notebookId`

Create notebook 
* `POST /api/notebooks`

Update notebook 
* `PUT /api/notebooks/:notebookId`

Delete notebook 
* `DELETE /api/notebooks/:notebookId`

Get notes of a notebook
* `GET /api/notebooks/:notebookId/notes`



## Notes
Get all notes of a user
* `GET /api/note/:userId`

Read note
* `GET /api/note/:noteId`

Create note
* `POST /api/note`

Update note
* `PUT /api/note/:noteId`

Delete note
* `DELETE /api/note/:noteId`




## Users
Get all users
* `GET /api/users`

Get a user
* `GET /api/users/:userId`

Sign up
* `POST /api/users`

## Session
Log in
* `POST /api/session`

Log Out
* `DELETE /api/users/session`




## Search
* `POST /api/search`