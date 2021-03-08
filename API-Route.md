| Action | URL                     | Options                                                                                          | Details | Implemented |
|--------|-------------------------|--------------------------------------------------------------------------------------------------|---------|-------------|
| POST   | /api/messages           | message(required), replyTo(optional)                                                             |         |             |
| GET    | /api/messages/home      | page(optional), filter(optional)                                                                 |         |             |
| GET    | /api/messages/discover  | page(optional), filter(optional)                                                                 |         |             |
| GET    | /api/messages/id        |                                                                                                  |         |             |
| POST   | /api/like               | messageID(required)                                                                              |         |             |
| DELETE | /api/like               | messageID(required)                                                                              |         |             |
| GET    | /api/users/id           |                                                                                                  |         |             |
| GET    | /api/users/id/messages  | page(optional), filter(optional)                                                                 |         |             |
| GET    | /api/users/id/settings  |                                                                                                  |         |             |
| PATCH  | /api/users/id/settings  | mail(optional), username(optional), password(optional), avatar(optional), description (optional) |         |             |
| GET    | /api/users/id/friends   | page(optional)                                                                                   |         |             |
| GET    | /api/users/id/followers | page(optional)                                                                                   |         |             |
| GET    | /api/users/id/follows   | page(optional)                                                                                   |         |             |
| POST   | /api/follow             | userID(required)                                                                                 |         |             |
| DELETE | /api/follow             | userID(required)                                                                                 |         |             |
| POST   | /api/users              | mail(required), username(required), password(required), firstname(required),  lastname(required) |         |             |
| POST   | /api/users/auth         | username(required), password(required)                                                           |         |             |
| GET    | /api/users/auth         |                                                                                                  |         |             |