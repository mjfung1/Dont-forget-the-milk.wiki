### Backend routes

## HTML
  * GET / StaticPagesController#root

## API Endpoints

### users
  * GET /api/users - returns the user information of displayed tasks
  * POST /api/users - sign up

### session
  * POST /api/session - log in
  * DELETE /api/session - log out

### tasks
  * GET /api/tasks - return relevant tasks (filtered by data/params)
  * GET /api/tasks/:id - returns task
  * POST /api/tasks - creates a task
  * PATCH /api/tasks/:id - edit a task
  * DELETE /api/tasks/:id - remove a task

### lists
  * POST /api/lists ??????????

