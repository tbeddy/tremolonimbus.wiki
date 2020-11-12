# Backend Routes

## HTML

- `GET StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users`
- `POST /api/users`

### `session`
- `POST /api/session`
- `DELETE /api/session`

### `tracks`
- `GET /api/tracks`
- `GET /api/tracks/:id`
- `POST /api/tracks`
- `PATCH /api/tracks/:id`
- `DELETE /api/tracks/:id`

### `comments`
- `GET /api/comments`
- `GET /api/comments/:id`
- `POST /api/comments`
- `PATCH /api/comments/:id`
- `DELETE /api/comments/:id`

### `likes`
- `POST /api/:track_title/likes`
- `DELETE /api/:track_title/likes`