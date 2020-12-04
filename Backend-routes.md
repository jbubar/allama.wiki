# Backend routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/team/:id/users` - returns users on a team information
* `GET /api/users/:id` - returns a single user's info
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `projects`
* `GET /api/projects/:id` - returns project information
* `GET /api/teams/:id/projects` - returns all of the team's projects
* `POST /api/teams/:id/projects` - creates a project
* `PATCH /api/projects/:id` - updates a project
* `DELETE /api/projects/:id` - remove a project


### `teams`
* `GET /api/teams/:id/` - returns all of the team's info
* `POST /api/teams` - creates a team
* `PATCH /api/teams/:id` - updates a team
* `DELETE /api/teams/:id` - remove a team

### `tasks`
* `GET /api/tasks/:id` - returns task info
* `GET /api/user/:id/tasks` - returns all user's tasks
* `POST /api/tasks` - creates a task
* `PATCH /api/tasks/:id` - updates a task
* `DELETE /api/tasks/:id` - remove a task

..._more coming soon_