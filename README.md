# JWT Authentication API

A Node.js and Express learning project that demonstrates registration, bcrypt password hashing, login with a signed JSON Web Token (JWT), and a protected dashboard endpoint backed by MongoDB.

## Run the API locally

Requirements: Node.js 24, npm, and a reachable MongoDB instance for development.

```sh
cd backend
npm ci
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp`. Edit `.env`: set `MONGO_URI` for your local test database and add a unique `JWT_SECRET`. You can generate a secret locally with the following command. Paste it only into your untracked `.env`:

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
npm start
```

The default API address is `http://localhost:5000`. The root route is a simple reachability check; verify the MongoDB connection in the server log before testing registration.

## API at a glance

| Method and path | Send | Expected result |
| --- | --- | --- |
| `POST /api/auth/register` | JSON: `name`, `email`, `password` | Creates a user; does not sign in |
| `POST /api/auth/login` | JSON: `email`, `password` | Returns a JWT valid for one day |
| `GET /api/protected/dashboard` | `Authorization: Bearer <token>` | Returns protected JSON for a valid token |

To try the flow, register a dummy account in your API client, log in, then call the protected endpoint with the returned token. Repeat without a token to check the unauthorized response. Use dummy credentials and keep the API local.

## Repository scope

The runnable code in a standard clone is the [backend](backend/). The `suraj` entry is a Git reference without a submodule URL, so the frontend is not installed by cloning this repository. The separate [React login practice repo](https://github.com/timshatel-byte/loginBasic-day1) is an early browser-only demo, not an integrated client for this API.

This is an authentication prototype, not a production service. It does not provide token revocation, rate limiting, email verification, or password reset.
