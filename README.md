# Family Movie Watchlist API

My solution to the freeCodeCamp **Back-End Development and APIs** certification project
[Build a Family Movie Watchlist API](https://www.freecodecamp.org/learn/back-end-development-and-apis-v9/lab-family-movie-watchlist-api/build-a-family-movie-watchlist-api).

An Express 5 API with JWT authentication and role-based authorization. Parents can manage every family member's watchlist; children can read every watchlist but only change their own.

## Endpoints

| Method | Route | Auth | Result |
| --- | --- | --- | --- |
| `POST` | `/api/auth/login` | none | `200 { token }`; `400` if `username`/`password` is missing, `401` if they are wrong |
| `GET` | `/api/watchlist/:userId` | any signed-in user | `200` with that user's movies |
| `POST` | `/api/watchlist/:userId/movies` | parent, or the child who owns the list | `201` with the new movie (`{ title, genre }`) |
| `PUT` | `/api/watchlist/:userId/movies/:movieId` | parent, or the child who owns the list | `200` with the updated movie (`title`, `genre`, `watched`) |
| `DELETE` | `/api/watchlist/:userId/movies/:movieId` | parent, or the child who owns the list | `200` |

Send the token as `Authorization: Bearer <token>`. A missing token returns `401 { "error": "No token provided." }`, a bad or expired one `401 { "error": "Invalid or expired token." }`, and a child changing someone else's list `403 { "error": "Access denied" }`.

- `middleware/authenticate.js` verifies the bearer token and puts the decoded payload on `req.user`.
- `middleware/authorize.js` (`authorizeModification`) lets parents through and children only for their own `:userId`.

## Run it

```bash
npm install
cp .env.example .env   # then set JWT_SECRET to a long random string
npm start
```

The server listens on `PORT` (3000). Seeded users are in `data/users.json`, e.g. `dad_miller` / `parent456` (parent) and `jake_miller` / `child123` (child).

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"dad_miller","password":"parent456"}'
```

## How it was built

Built with the freeCodeCamp course runner (Local Setup, `freeCodeCamp/back-end-development-and-apis`); all project tests pass.
