# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` -sign up
* `GET /api/users` -returns list of users
* `GET /api/users/:id` -returns specific user
* `PATCH /api/users/:id` -update user (guild)
### `session`
* `POST /api/session` -log in
* `DELETE /api/session` -log out
### `quests`
* `GET /api/quests` -returns list of all quests
* `GET /api/quests/:id` -returns specific quest
* `PATCH /api/quests/:id` -update quest
* `DELETE /api/quests/:id` -delete quest
* `POST /api/users/:id/quests` -create new quest
* `GET /api/users/:id/quests` -returns list of user quests
### `follows`
* `POST /api/follows` -create new follow
* `DELETE /api/follows/:id` -delete follow
### `likes`
* `POST /api/quests/:id/likes` -create new like
* `DELETE /api/quests/:id/likes` -delete like
### `reblogs`
* `POST /api/quests/:id/reblogs` -create new reblog
* `PATCH /api/quests/:id/reblogs` -update reblog
* `DELETE /api/quests/:id/reblogs` -delete reblog
### `tags`
* `POST /api/tags` -create new tag
* `DELETE /api/tags/:id` -delete tag