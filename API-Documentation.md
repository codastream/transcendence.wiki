# API Documentation

Documentation of API Endpoints

## Table of Contents

- [Overview Table](#overview-table)
- [Gateway Service](#-gateway-service)
  - [Gateway Routes](#gateway-routes)
  - [Service Health Checks](#service-health-checks)
- [�🔐 Auth Service](#-auth-service)
  - [Public Routes](#public-routes)
  - [Authentication Routes](#authentication-routes)
  - [Profile Management](#profile-management)
  - [2FA Routes](#2fa-routes)
  - [User Status Routes](#user-status-routes)
  - [OAuth Routes](#oauth-routes)
  - [Admin Routes](#admin-routes)
- [🎮 Game Service](#-game-service)
  - [Health & Session Management](#health--session-management)
  - [Tournament Routes](#tournament-routes)
  - [Match Resolution](#match-resolution)
  - [Stats & History](#stats--history)
  - [WebSocket Connection](#websocket-connection)
  - [AI/RL Routes (Dev Only)](#airl-routes-dev-only)
- [👥 Users Service](#-users-service)
  - [Health Check](#health-check)
  - [Profile Management Routes](#profile-management-routes)
  - [Friends Management Routes](#friends-management-routes)
- [⛓️ Blockchain Service](#️-blockchain-service)
  - [Health Check](#health-check-1)
  - [Blockchain Data Access](#blockchain-data-access)
  - [Tournament Snapshot Storage](#tournament-snapshot-storage)
  - [Implementation Architecture](#implementation-architecture)
- [🤖 AI Service (Pong AI)](#-ai-service-pong-ai)
  - [Health Checks](#health-checks)
  - [AI Game Integration](#ai-game-integration)
  - [Session Management](#session-management)
  - [Architecture](#architecture)

| Service     | Method | Endpoint                                      | Description                                  | Auth        | Status |
| ----------- | ------ | --------------------------------------------- | -------------------------------------------- | ----------- | ------ |
| **Gateway** | GET    | `/`                                           | Gateway welcome message                      | 🌍 Public   | ✅     |
| **Gateway** | GET    | `/help`                                       | List of available routes                     | 🌍 Public   | ✅     |
| **Gateway** | GET    | `/health`                                     | Gateway health check                         | 🌍 Public   | ✅     |
| **Gateway** | GET    | `/health/:name`                               | Specific service health check                | 🌍 Public   | ✅     |
| **Gateway** | GET    | `/healthAll`                                  | Health check for all services                | 🌍 Public   | ✅     |
| **Auth**    | GET    | `/api/auth/`                                  | Auth service status                          | 🌍 Public   | ✅     |
| **Auth**    | GET    | `/api/auth/health`                            | Auth service health check                    | 🌍 Public   | ✅     |
| **Auth**    | POST   | `/api/auth/register`                          | Register a new user                          | 🌍 Public   | ✅     |
| **Auth**    | POST   | `/api/auth/login`                             | User login                                   | 🌍 Public   | ✅     |
| **Auth**    | POST   | `/api/auth/logout`                            | User logout                                  | 🔒 JWT      | ✅     |
| **Auth**    | GET    | `/api/auth/verify`                            | Verify JWT token validity                    | 🔒 JWT      | ✅     |
| **Auth**    | GET    | `/api/auth/me`                                | Get current user info                        | 🔒 JWT      | ✅     |
| **Auth**    | PATCH  | `/api/auth/email`                             | Update user email                            | 🔒 JWT      | ✅     |
| **Auth**    | PATCH  | `/api/auth/username`                          | Update user username                         | 🔒 JWT      | ✅     |
| **Auth**    | DELETE | `/api/auth/user`                              | Delete current user account                  | 🔒 JWT      | ✅     |
| **Auth**    | POST   | `/api/auth/oauth/:provider/callback`          | OAuth 2.0 callback (Google / 42)             | 🌍 Public   | ✅     |
| **Auth**    | POST   | `/api/auth/heartbeat`                         | Send heartbeat (online status update)        | 🔒 JWT      | ✅     |
| **Auth**    | GET    | `/api/auth/is-online/:name`                   | Check if a specific user is online           | 🔒 JWT      | ✅     |
| **Auth**    | POST   | `/api/auth/2fa/setup`                         | Initialize 2FA setup (returns QR code)       | 🔒 JWT      | ✅     |
| **Auth**    | POST   | `/api/auth/2fa/setup/verify`                  | Verify OTP code and enable 2FA               | 🔒 Temp     | ✅     |
| **Auth**    | POST   | `/api/auth/2fa/verify`                        | Verify 2FA code during login step            | 🔒 Temp     | ✅     |
| **Auth**    | POST   | `/api/auth/2fa/disable`                       | Disable 2FA for the current user             | 🔒 JWT      | ✅     |
| **Auth**    | GET    | `/api/auth/2fa/status`                        | Get 2FA enablement status                    | 🔒 JWT      | ✅     |
| **Auth**    | GET    | `/api/auth/admin/users`                       | List all users                               | 🔒 Admin    | ✅     |
| **Auth**    | PUT    | `/api/auth/admin/users/:id`                   | Update a user (role, email, username)        | 🔒 Admin    | ✅     |
| **Auth**    | DELETE | `/api/auth/admin/users/:id`                   | Delete a specific user                       | 🔒 Admin    | ✅     |
| **Auth**    | POST   | `/api/auth/admin/users/:id/disable-2fa`       | Force disable 2FA for a user                 | 🔒 Admin    | ✅     |
| **Users**   | GET    | `/api/users/health`                           | Users service health check                   | 🌍 Public   | ✅     |
| **Users**   | POST   | `/api/users/`                                 | Create a user profile                        | 🔒 Internal | ✅     |
| **Users**   | GET    | `/api/users/`                                 | Search profiles (via querystring)            | 🔒 JWT      | ✅     |
| **Users**   | GET    | `/api/users/username/:username`               | Get a profile by username                    | 🔒 JWT      | ✅     |
| **Users**   | PATCH  | `/api/users/:username/username`               | Update profile username                      | 🔒 JWT      | ✅     |
| **Users**   | PATCH  | `/api/users/:username/avatar`                 | Update user avatar (multipart upload)        | 🔒 JWT      | ✅     |
| **Users**   | DELETE | `/api/users/:username`                        | Delete a profile by username                 | 🔒 JWT      | ✅     |
| **Users**   | DELETE | `/api/users/users/:userId`                    | Delete profile by ID                         | 🔒 Internal | ✅     |
| **Users**   | GET    | `/api/users/friends`                          | List friends of current user                 | 🔒 JWT      | ✅     |
| **Users**   | POST   | `/api/users/friends`                          | Send a friend request                        | 🔒 JWT      | ✅     |
| **Users**   | DELETE | `/api/users/friends/:targetUsername`          | Remove a friendship relation                 | 🔒 JWT      | ✅     |
| **Users**   | PATCH  | `/api/users/friends/:targetUsername/status`   | Update friendship status (accept/block)      | 🔒 JWT      | ✅     |
| **Users**   | PATCH  | `/api/users/friends/:targetUsername/nickname` | Set custom nickname for a friend             | 🔒 JWT      | ✅     |
| **Game**    | GET    | `/api/game/health`                            | Game service health check                    | 🌍 Public   | ✅     |
| **Game**    | GET    | `/api/game/sessions`                          | List active game sessions                    | 🌍 Public   | ✅     |
| **Game**    | POST   | `/api/game/create-session`                    | Initialize a new game session                | 🔒 JWT      | ✅     |
| **Game**    | DELETE | `/api/game/del/:sessionId`                    | Delete a specific game session               | 🔒 JWT      | ✅     |
| **Game**    | POST   | `/api/game/settings`                          | Update game configuration settings           | 🔒 JWT      | ✅     |
| **Game**    | GET    | `/api/game/ws/:sessionId`                     | WebSocket real-time game connection          | 🔒 JWT      | ✅     |
| **Game**    | POST   | `/api/game/create-tournament`                 | Create a new tournament                      | 🔒 JWT      | ✅     |
| **Game**    | GET    | `/api/game/tournaments`                       | List all available tournaments               | 🔒 JWT      | ✅     |
| **Game**    | POST   | `/api/game/tournaments/:id`                   | Join an existing tournament                  | 🔒 JWT      | ✅     |
| **Game**    | GET    | `/api/game/tournaments/:id`                   | View players of a tournament                 | 🔒 JWT      | ✅     |
| **Game**    | GET    | `/api/game/tournaments/:id/match-to-play`     | Get current user's next tournament match     | 🔒 JWT      | ✅     |
| **Game**    | GET    | `/api/game/tournaments/:id/state`             | Get full tournament state and bracket        | 🔒 JWT      | ✅     |
| **Game**    | GET    | `/api/game/matches/:matchId/session`          | Get session info mapped to a match ID        | 🔒 JWT      | ✅     |
| **Game**    | GET    | `/api/game/stats`                             | Get global player stats                      | 🔒 JWT      | ✅     |
| **Game**    | GET    | `/api/game/history`                           | Get match history log                        | 🔒 JWT      | ✅     |
| **Game**    | POST   | `/api/game/ai/reset`                          | Reset a game instance (for RL training)      | 🌍 Public   | 🚧     |
| **Game**    | POST   | `/api/game/ai/step`                           | Advance game physics step (for RL training)  | 🌍 Public   | 🚧     |
| **Game**    | GET    | `/api/game/ai/state`                          | Get current raw game state (for RL training) | 🔒 JWT      | 🚧     |
| **AI**      | GET    | `/api/pong-ai/join-game`                      | Join an AI game via querystring `sessionId`  | 🔒 JWT      | ✅     |
| **AI**      | POST   | `/api/pong-ai/join-game`                      | Join an AI game via body `sessionId`         | 🔒 JWT      | ✅     |
| **AI**      | GET    | `/api/pong-ai/health`                         | AI service health check with model status    | 🌍 Public   | ✅     |
| **AI**      | HEAD   | `/api/pong-ai/health`                         | AI service health check (HEAD method)        | 🌍 Public   | ✅     |
| **AI**      | GET    | `/api/pong-ai/active-games`                   | List currently active AI game sessions       | 🔒 JWT      | ✅     |
| **Block**   | GET    | `/api/block/health`                           | Blockchain service health check              | 🌍 Public   | ✅     |
| **Block**   | GET    | `/api/block/blockchain`                       | Internal UI view of generated blocks         | 🔒 JWT      | ✅     |
| **Block**   | GET    | `/api/block/blockchain/tournaments`           | List saved tournament snapshots              | 🔒 JWT      | ✅     |
| **Block**   | POST   | `/api/block/blockchain/tournaments`           | Save a new tournament snapshot               | 🔒 JWT      | ✅     |
| **Block**   | GET    | `/api/block/blockchain/tournaments/:tour_id`  | Details of a specific snapshot               | 🔒 JWT      | ✅     |
| **Block**   | POST   | `/api/block/blockchain/tournamentspub`        | Asynchronous blockchain publish              | 🔒 Internal | ✅     |

**Legend:**

- 🌍 **Public** : Accessible without authentication
- 🔒 **JWT** : Requires a valid JWT token
- 🔒 **Temp** : Requires a temporary token (2FA)
- 🔒 **Admin** : Requires administrator (or moderator) role depending on the route
- 🔒 **Internal** : Internal route between services (strict mTLS)
- ✅ **Implemented** | 👷 **In development** | 🚧 **DEV ONLY**

### Statistics

- **Total routes** : 76 (including 5 Gateway routes + 5 AI routes)
- **Public routes** : 23 (Gateway and AI health checks included)
- **Authenticated routes (JWT)** : 46
- **Admin routes** : 4
- **Temporary routes (2FA)** : 2
- **Internal routes** : 3
- **Services** : 7 (Gateway, Auth, Users, Game, AI, Blockchain, and nginx frontend)

---

## 🚪 Gateway Service

API Gateway service acting as the main entry point for the ft_transcendence platform. Handles reverse proxying, JWT verification, rate limiting, CORS, SSL/TLS termination, and service health monitoring.

### Gateway Routes

<details>
  <summary>GET <code>/</code></summary>

#### Description

Welcome endpoint providing a basic message and link to help documentation.

#### Rate Limit

Global rate limit applies (1000/min prod, 10000/min dev)

#### Authentication

🌍 Public - No authentication required

#### Headers

```text
None
```

#### Response 200

```json
{
  "message": "Welcome to the Gateway API, check /help"
}
```

#### Notes

- Entry point for the platform
- Provides friendly welcome message
- Suggests users check `/help` for available routes

</details>

<details>
  <summary>GET <code>/help</code></summary>

#### Description

List all available routes and their brief descriptions organized by access level (public, JWT-protected).

#### Rate Limit

Global rate limit applies (1000/min prod, 10000/min dev)

#### Authentication

🌍 Public - No authentication required

#### Headers

```text
None
```

#### Response 200

```json
{
  "routes": {
    "public": {
      "/": "GET - Welcome message",
      "/help": "GET - This help message",
      "/healthAll": "GET - Health check all services",
      "/health/:name": "GET - Health check service by name",
      "/auth/health": "GET - Health check auth service",
      "/auth/login": "POST - User login",
      "/auth/register": "POST - User registration",
      "/block/health": "GET - Health check blockchain service",
      "/users/doc": "GET - User documentation"
    },
    "private": {
      "/auth/logout": "POST - User logout",
      "/auth/me": "GET - Get current user info (DEV ONLY)"
    }
  }
}
```

#### Notes

- Routes organized by access level
- Public routes accessible without authentication
- Private routes require JWT token
- Useful for API discovery
- Used for documentation purposes

</details>

### Service Health Checks

<details>
  <summary>GET <code>/health</code></summary>

#### Description

Gateway health check endpoint. Indicates that the Gateway service itself is operational.

#### Rate Limit

Global rate limit applies (1000/min prod, 10000/min dev)

#### Authentication

🌍 Public - No authentication required

#### Headers

```text
None
```

#### Response 200

```json
{
  "status": "healthy"
}
```

#### Notes

- Simple health check for the Gateway service
- Returns immediately without checking upstream services
- Used for uptime monitoring and load balancer health checks

</details>

<details>
  <summary>GET <code>/health/:name</code></summary>

#### Description

Health check for a specific upstream service. Verifies the service is operational by connecting to it via internal mTLS.

#### Rate Limit

Global rate limit applies (1000/min prod, 10000/min dev)

#### Authentication

🌍 Public - No authentication required

#### URL Parameters

- **name** (string, required): Service name to check. Valid values:
  - `auth` - Auth service (port 3001)
  - `user` - Users service (port 3002)
  - `game` - Game service (port 3003)
  - `blockchain` - Blockchain service (port 3005)

#### Headers

```text
None
```

#### Response 200

When service is operational:

```json
{
  "status": "healthy"
}
```

#### Error Responses

- **404 Not Found**: Service name is invalid

```json
{
  "error": {
    "message": "Service not found",
    "code": "SERVICE_NOT_FOUND"
  }
}
```

- **500 Internal Server Error**: Service is unreachable or unhealthy

```json
{
  "status": "unhealthy (error: ECONNREFUSED)"
}
```

#### Notes

- Connects to the specified service using mTLS (mutual TLS)
- Timeout occurs if service doesn't respond within a reasonable time
- Non-200 response from service means the service is unhealthy
- **Services checked**:
  - `auth`: https://auth-service:3001/health
  - `user`: https://user-service:3002/health
  - `game`: https://game-service:3003/health
  - `blockchain`: https://blockchain-service:3005/health
- Errors include connection refused, timeouts, and certificate issues

</details>

<details>
  <summary>GET <code>/healthAll</code></summary>

#### Description

Perform health checks on all upstream services in parallel and return the status of each.

#### Rate Limit

Global rate limit applies (1000/min prod, 10000/min dev)

#### Authentication

🌍 Public - No authentication required

#### Headers

```text
None
```

#### Response 200

Returns health status for all known services:

```json
{
  "auth": "healthy",
  "user": "healthy",
  "game": "healthy",
  "blockchain": "healthy"
}
```

When some services are unhealthy:

```json
{
  "auth": "healthy",
  "user": "unhealthy (error: ECONNREFUSED)",
  "game": "unhealthy (error: ETIMEDOUT)",
  "blockchain": "healthy"
}
```

#### Notes

- **Parallel execution**: All services checked simultaneously (not sequentially)
- **Always returns 200**: Status code is 200 even if some services are down
- **Connection details**: Uses mTLS for secure internal communication
- **Timeout handling**: Captures timeout errors and includes them in the response
- **Use case**: Dashboard monitoring, orchestration systems, alerting
- **Response time**: Limited by the slowest service's response time (usually ~1-2 seconds)

</details>


---

## �🔐 Auth Service

Service d'authentification gérant les utilisateurs, JWT, 2FA, OAuth et statuts en ligne.

### Public Routes

<details>
  <summary>GET <code>/api/auth/</code></summary>

#### Description

Check the general status of the auth service.

#### Rate Limit

1000 requests/min (prod), 10000/min (dev) - _Global Limit_

#### Headers

```text
None
```

#### Response 200

```json
{
  "message": "Auth service is running"
}
```

</details>

<details>
  <summary>GET <code>/api/auth/health</code></summary>

#### Description

Health check endpoint for the Auth service.

#### Rate Limit

1000 requests/min (prod), 10000/min (dev) - _Global Limit_

#### Headers

```text
None
```

#### Response 200

```json
{
  "status": "healthy"
}
```

</details>

### Authentication Routes

<details>
  <summary>POST <code>/api/auth/register</code></summary>

#### Description

Register a new local user account.

#### Rate Limit

5 requests/5min (prod), 1000/5min (dev)

#### Validation

- **username**: 4-20 alphanumerical chars (\_- authorized), pattern: `/^[a-zA-Z0-9_]+$/`
- **email**: Valid email format, max 100 chars
- **password**: Min 8 chars, max 100 chars, 1+ uppercase, 1+ lowercase, 1+ number

#### Headers

```text
Content-Type: application/json
```

#### Request Body

```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePassword123!"
}
```

#### Response 201

```json
{
  "message": "Register success",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

#### Error Responses

- **400 Bad Request**: Validation error (e.g., weak password, invalid format)

```json
{
  "error": {
    "message": "Données d'inscription invalides",
    "code": "VALIDATION_ERROR",
    "details": [
      {
        "field": "password",
        "message": "Password must contain at least one uppercase letter",
        "reason": "validation_error"
      }
    ],
    "fields": {
      "password": ["Password must contain at least one uppercase letter"]
    }
  }
}
```

- **409 Conflict**: Username or email already taken

```json
{
  "error": {
    "message": "Ce nom d'utilisateur est déjà pris",
    "code": "USERNAME_EXISTS"
  }
}
```

- **429 Too Many Requests**: Rate limit exceeded
- **500 Internal Server Error**: Server error during account creation

</details>

<details>
  <summary>POST <code>/api/auth/login</code></summary>

#### Description

Log in an existing user. Sets a JWT cookie on success, or returns a temporary 2FA token if 2FA is enabled.

#### Rate Limit

5 requests/5min (prod), 1000/5min (dev)

#### Headers

```text
Content-Type: application/json
```

#### Request Body

You can login with either username or email:

```json
{
  "username": "john_doe",
  "password": "SecurePassword123!"
}
```

Or:

```json
{
  "email": "john@example.com",
  "password": "SecurePassword123!"
}
```

#### Response 200 (Success - No 2FA)

```json
{
  "message": "Login success"
}
```

_(Includes `Set-Cookie: token=<JWT>; HttpOnly; Secure; SameSite=Strict`)_

#### Response 200 (2FA Required)

When 2FA is enabled for the user:

```json
{
  "require2FA": true,
  "message": "2FA code required"
}
```

_(Includes temporary cookie: `Set-Cookie: 2fa_login_token=<temp_token>`)_

#### Error Responses

- **400 Bad Request**: Missing or invalid fields

```json
{
  "error": {
    "message": "Veuillez entrer votre nom d'utilisateur ou votre adresse email.",
    "code": "VALIDATION_MANDATORY",
    "details": [{ "field": "identifier" }]
  }
}
```

- **401 Unauthorized**: Invalid credentials

```json
{
  "error": {
    "message": "Identifiants invalides",
    "code": "INVALID_CREDENTIALS"
  }
}
```

- **429 Too Many Requests**: Rate limit exceeded
- **500 Internal Server Error**: Server error during login

#### Notes

- After successful login without 2FA, a JWT is set as an HttpOnly cookie
- With 2FA enabled, you must call `/api/auth/2fa/verify` with the temporary token and OTP code

</details>

<details>
  <summary>POST <code>/api/auth/logout</code></summary>

#### Description

Log out the current user and clear the JWT cookie.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Cookie: token=<JWT>
```

Or:

```text
Authorization: Bearer <JWT>
```

#### Response 200

```json
{
  "result": {
    "message": "Logged out successfully"
  }
}
```

#### Notes

- The JWT cookie is cleared
- User's online status is updated to offline

</details>

<details>
  <summary>GET <code>/api/auth/verify</code></summary>

#### Description

Verify the validity of a JWT token. Used by the gateway to authenticate requests.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Cookie: token=<JWT>
```

Or:

```text
Authorization: Bearer <JWT>
```

#### Response 200

```json
{
  "user": {
    "id": 42,
    "username": "john_doe"
  },
  "valid": true
}
```

#### Error Responses

- **401 Unauthorized**: No token provided

```json
{
  "error": {
    "message": "No token provided",
    "code": "UNAUTHORIZED"
  }
}
```

- **401 Unauthorized**: Invalid or expired token

```json
{
  "error": {
    "message": "Invalid or expired token",
    "code": "INVALID_TOKEN"
  }
}
```

</details>

<details>
  <summary>GET <code>/api/auth/me</code></summary>

#### Description

Get information about the currently authenticated user.

> ⚠️ **DEV ONLY** - To be removed in production

#### Rate Limit

Global rate limit applies

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Response 200

```json
{
  "user": {
    "id": 42,
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "is2FAEnabled": true
  }
}
```

#### Error Responses

- **401 Unauthorized**: Authentication required

```json
{
  "error": {
    "message": "Authentication required",
    "code": "UNAUTHORIZED"
  }
}
```

- **404 Not Found**: User not found
- **500 Internal Server Error**: Server error

</details>

### Profile Management

<details>
  <summary>PATCH <code>/api/auth/email</code></summary>

#### Description

Update the email address of the current user.

#### Rate Limit

Global rate limit applies

#### Validation

- **newEmail**: Valid email format, max 100 chars
- Protected accounts (admin, invite, pong_ai) cannot change their email

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Request Body

```json
{
  "newEmail": "newemail@example.com"
}
```

#### Response 200

```json
{
  "message": "Update success",
  "user": {
    "id": 42,
    "username": "john_doe",
    "email": "newemail@example.com",
    "role": "user"
  }
}
```

#### Error Responses

- **400 Bad Request**: Validation error
- **403 Forbidden**: Protected accounts cannot change their email

```json
{
  "error": {
    "message": "Protected accounts cannot change their email",
    "code": "SELF_UPDATE_FORBIDDEN"
  }
}
```

- **409 Conflict**: Email already in use
- **500 Internal Server Error**: Server error

</details>

<details>
  <summary>PATCH <code>/api/auth/username</code></summary>

#### Description

Update the username of the current user.

#### Rate Limit

Global rate limit applies

#### Validation

- **newUsername**: 4-20 alphanumerical chars (\_- authorized), pattern: `/^[a-zA-Z0-9_]+$/`
- Protected accounts (admin, invite, pong_ai) cannot change their username

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Request Body

```json
{
  "newUsername": "new_username"
}
```

#### Response 200

```json
{
  "message": "Update success",
  "user": {
    "id": 42,
    "username": "new_username",
    "email": "john@example.com",
    "role": "user"
  }
}
```

_(A new JWT with the updated username is set as cookie)_

#### Error Responses

- **400 Bad Request**: Validation error
- **401 Unauthorized**: Missing token
- **403 Forbidden**: Protected accounts cannot change their username

```json
{
  "error": {
    "message": "Protected accounts cannot change their username",
    "code": "SELF_UPDATE_FORBIDDEN"
  }
}
```

- **409 Conflict**: Username already taken
- **500 Internal Server Error**: Server error

#### Notes

- A new JWT is issued with the updated username
- The old JWT is invalidated

</details>

<details>
  <summary>DELETE <code>/api/auth/user</code></summary>

#### Description

Delete the current user's account permanently. This also triggers deletion of the user profile in the Users service.

#### Rate Limit

2 requests/5min (prod), 100/5min (dev)

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Response 200

```json
{
  "message": "Compte supprimé avec succès"
}
```

#### Error Responses

- **401 Unauthorized**: Authentication required
- **500 Internal Server Error**: Server error during deletion

```json
{
  "error": {
    "message": "Erreur lors de la suppression du compte",
    "code": "INTERNAL_ERROR"
  }
}
```

#### Notes

- The user account is permanently deleted from the Auth service
- The Users service is notified to delete the associated profile
- The JWT cookie is cleared
- This action cannot be undone

</details>

### 2FA Routes

<details>
  <summary>POST <code>/api/auth/2fa/setup</code></summary>

#### Description

Initialize 2FA setup for the current user. Returns a TOTP secret and QR code to scan with an authenticator app.

#### Rate Limit

5 requests/5min (prod), 100/5min (dev)

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Response 200

```json
{
  "secret": "JBSWY3DPEHPK3PXP",
  "qrCode": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
  "message": "Scan QR code with authenticator app, then verify"
}
```

_(Includes temporary cookie: `Set-Cookie: 2fa_setup_token=<temp_token>`)_

#### Error Responses

- **401 Unauthorized**: Authentication required
- **409 Conflict**: 2FA already enabled

```json
{
  "error": {
    "message": "2FA déjà activée",
    "code": "CONFLICT"
  }
}
```

- **500 Internal Server Error**: Server error

#### Notes

- The secret is temporarily stored and not yet activated
- User must call `/api/auth/2fa/setup/verify` with a valid OTP code to activate 2FA
- The temporary setup token expires after 10 minutes
- **TOTP Configuration**: Window: ±1 (±30s), Step: 30s, Digits: 6, Algorithm: SHA1

</details>

<details>
  <summary>POST <code>/api/auth/2fa/setup/verify</code></summary>

#### Description

Verify the TOTP code during 2FA setup and permanently enable 2FA for the user.

#### Rate Limit

5 requests/5min (prod), 100/5min (dev)

#### Headers

```text
Content-Type: application/json
Cookie: 2fa_setup_token=<temp_token>
```

#### Request Body

```json
{
  "code": "123456"
}
```

#### Response 200

```json
{
  "message": "2FA activée avec succès"
}
```

_(The setup token cookie is cleared, user remains logged in with their regular JWT)_

#### Error Responses

- **400 Bad Request**: Missing or invalid code

```json
{
  "error": {
    "message": "Code manquant ou token de setup invalide",
    "code": "BAD_REQUEST"
  }
}
```

- **400 Bad Request**: Invalid code format

```json
{
  "error": {
    "message": "Le code doit être composé de 6 chiffres",
    "code": "VALIDATION_ERROR"
  }
}
```

- **401 Unauthorized**: Invalid setup token or code verification failed

```json
{
  "error": {
    "message": "Code invalide ou expiré",
    "code": "INVALID_CODE"
  }
}
```

- **500 Internal Server Error**: Server error

#### Notes

- The code must be a valid 6-digit TOTP code
- Once verified, 2FA is permanently enabled
- The temporary setup token is cleared
- User should save backup codes (if implemented)

</details>

<details>
  <summary>POST <code>/api/auth/2fa/verify</code></summary>

#### Description

Verify the 2FA code during login. Called after successful username/password login when 2FA is enabled.

#### Rate Limit

5 requests/5min (prod), 100/5min (dev)

#### Headers

```text
Content-Type: application/json
Cookie: 2fa_login_token=<temp_token>
```

#### Request Body

```json
{
  "code": "123456"
}
```

#### Response 200

```json
{
  "message": "Login success"
}
```

_(Includes `Set-Cookie: token=<JWT>; HttpOnly; Secure; SameSite=Strict` and clears the temporary login token)_

#### Error Responses

- **400 Bad Request**: Missing code or token

```json
{
  "error": {
    "message": "Code et token de login requis",
    "code": "BAD_REQUEST"
  }
}
```

- **400 Bad Request**: Invalid code format

```json
{
  "error": {
    "message": "Le code doit être composé de 6 chiffres",
    "code": "VALIDATION_ERROR"
  }
}
```

- **401 Unauthorized**: Invalid or expired code

```json
{
  "error": {
    "message": "Code invalide ou expiré",
    "code": "INVALID_CODE"
  }
}
```

- **500 Internal Server Error**: Server error

#### Notes

- This endpoint is called after a successful `/api/auth/login` when 2FA is enabled
- The temporary login token is issued by `/api/auth/login` and expires after 5 minutes
- Upon successful verification, a regular JWT is issued

</details>

<details>
  <summary>POST <code>/api/auth/2fa/disable</code></summary>

#### Description

Disable 2FA for the current user.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Response 200

```json
{
  "message": "2FA désactivée avec succès"
}
```

#### Error Responses

- **401 Unauthorized**: Authentication required
- **404 Not Found**: 2FA not enabled

```json
{
  "error": {
    "message": "2FA non activée",
    "code": "NOT_FOUND"
  }
}
```

- **500 Internal Server Error**: Server error

#### Notes

- This permanently disables 2FA for the user
- User can re-enable 2FA at any time by calling `/api/auth/2fa/setup` again

</details>

<details>
  <summary>GET <code>/api/auth/2fa/status</code></summary>

#### Description

Get the 2FA enablement status for the current user.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Response 200

```json
{
  "enabled": true
}
```

#### Error Responses

- **401 Unauthorized**: Authentication required
- **500 Internal Server Error**: Server error

</details>

### User Status Routes

<details>
  <summary>POST <code>/api/auth/heartbeat</code></summary>

#### Description

Send a heartbeat signal to mark the user as online. The online status expires after 30 seconds without a heartbeat.

#### Rate Limit

10 requests/10 seconds

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

```json
{
  "online": true
}
```

#### Error Responses

- **401 Unauthorized**: Authentication required

```json
{
  "error": {
    "message": "Authentication required",
    "code": "UNAUTHORIZED"
  }
}
```

- **500 Internal Server Error**: Server error

#### Notes

- The online status expires after 30 seconds
- Clients should send a heartbeat every 20-25 seconds to maintain online status
- The heartbeat is stored in Redis with a TTL of 30 seconds

</details>

<details>
  <summary>GET <code>/api/auth/is-online/:name</code></summary>

#### Description

Check if a specific user is currently online.

#### Rate Limit

200 requests/min (prod), 1000/min (dev)

#### URL Parameters

- **name** (string, required): Username to check

#### Headers

```text
Cookie: token=<JWT>
```

#### Response 200

```json
{
  "username": "john_doe",
  "online": true
}
```

Or when offline:

```json
{
  "username": "john_doe",
  "online": false
}
```

#### Error Responses

- **400 Bad Request**: Missing username parameter

```json
{
  "error": {
    "message": "Username parameter required",
    "code": "BAD_REQUEST"
  }
}
```

- **401 Unauthorized**: Authentication required
- **500 Internal Server Error**: Server error

#### Notes

- Returns the current online status based on the last heartbeat
- A user is considered online if they sent a heartbeat within the last 30 seconds

</details>

### OAuth Routes

<details>
  <summary>POST <code>/api/auth/oauth/:provider/callback</code></summary>

#### Description

Handle OAuth 2.0 callback from external providers (Google, 42 School). The frontend sends the authorization code received from the provider.

#### Rate Limit

20 requests/min (prod), 1000/min (dev)

#### URL Parameters

- **provider** (string, required): OAuth provider name (`google` or `42`)

#### Headers

```text
Content-Type: application/json
```

#### Request Body

```json
{
  "code": "authorization_code_from_provider",
  "state": "optional_state_parameter"
}
```

#### Response 200 (New User)

When the OAuth user doesn't exist and a new account is created:

```json
{
  "message": "OAuth login success",
  "user": {
    "id": 42,
    "username": "john_doe",
    "email": "john@example.com",
    "isNewUser": true
  }
}
```

_(Includes `Set-Cookie: token=<JWT>; HttpOnly; Secure; SameSite=Strict`)_

#### Response 200 (Existing User)

When the OAuth user already exists:

```json
{
  "message": "OAuth login success",
  "user": {
    "id": 42,
    "username": "john_doe",
    "email": "john@example.com",
    "isNewUser": false
  }
}
```

_(Includes `Set-Cookie: token=<JWT>; HttpOnly; Secure; SameSite=Strict`)_

#### Error Responses

- **400 Bad Request**: Missing or invalid parameters

```json
{
  "error": {
    "message": "Paramètres OAuth invalides",
    "code": "VALIDATION_ERROR",
    "details": [
      {
        "field": "code",
        "message": "Authorization code required"
      }
    ]
  }
}
```

- **400 Bad Request**: Unsupported provider

```json
{
  "error": {
    "message": "Provider non supporté",
    "code": "OAUTH_UNSUPPORTED_PROVIDER"
  }
}
```

- **401 Unauthorized**: Invalid authorization code

```json
{
  "error": {
    "message": "Code d'autorisation invalide",
    "code": "OAUTH_INVALID_CODE"
  }
}
```

- **500 Internal Server Error**: OAuth token exchange failed or server error

```json
{
  "error": {
    "message": "Erreur OAuth",
    "code": "OAUTH_ERROR"
  }
}
```

#### Notes

- Supported providers: `google`, `42`
- The authorization code is exchanged for an access token with the provider
- User information is fetched from the provider's API
- If the user doesn't exist, a new account is created automatically
- The username is generated from the OAuth profile (email prefix or provider username)
- No password is set for OAuth accounts (they can only login via OAuth)

</details>

### Admin Routes

> ⚠️ All admin routes require the `ADMIN` role. The `X-User-Role` header is injected by the Gateway after JWT validation.

<details>
  <summary>GET <code>/api/auth/admin/users</code></summary>

#### Description

List all users in the system with pagination and filtering options.

#### Rate Limit

50 requests/min

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <admin_user_id>      (injected by Gateway)
X-User-Name: <admin_username>   (injected by Gateway)
X-User-Role: admin               (injected by Gateway)
```

#### Query Parameters

All parameters are optional:

- **page** (number): Page number (default: 1)
- **limit** (number): Results per page (default: 50, max: 100)
- **search** (string): Search by username or email
- **role** (string): Filter by role (`user`, `admin`)

#### Response 200

```json
{
  "users": [
    {
      "id": 1,
      "username": "john_doe",
      "email": "john@example.com",
      "role": "user",
      "twoFactorEnabled": true,
      "createdAt": "2026-01-15T10:30:00Z"
    },
    {
      "id": 2,
      "username": "admin",
      "email": "admin@example.com",
      "role": "admin",
      "twoFactorEnabled": false,
      "createdAt": "2026-01-10T08:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 50,
    "total": 150,
    "pages": 3
  }
}
```

#### Error Responses

- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Admin role required

```json
{
  "error": {
    "message": "Admin access required",
    "code": "FORBIDDEN"
  }
}
```

- **500 Internal Server Error**: Server error

</details>

<details>
  <summary>PUT <code>/api/auth/admin/users/:id</code></summary>

#### Description

Update a user's information (email, username, role).

#### Rate Limit

20 requests/min

#### URL Parameters

- **id** (number, required): User ID to update

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
X-User-Id: <admin_user_id>      (injected by Gateway)
X-User-Name: <admin_username>   (injected by Gateway)
X-User-Role: admin               (injected by Gateway)
```

#### Request Body

All fields are optional. Only include fields you want to update:

```json
{
  "email": "newemail@example.com",
  "username": "new_username",
  "role": "admin"
}
```

#### Response 200

```json
{
  "message": "User updated successfully",
  "user": {
    "id": 42,
    "username": "new_username",
    "email": "newemail@example.com",
    "role": "admin"
  }
}
```

#### Error Responses

- **400 Bad Request**: Validation error
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Admin role required
- **404 Not Found**: User not found

```json
{
  "error": {
    "message": "User not found",
    "code": "NOT_FOUND"
  }
}
```

- **409 Conflict**: Email or username already taken
- **500 Internal Server Error**: Server error

#### Notes

- Only send the fields you want to update
- Email and username must be unique
- Changing a user's role takes effect immediately

</details>

<details>
  <summary>DELETE <code>/api/auth/admin/users/:id</code></summary>

#### Description

Delete a user account (admin action).

#### Rate Limit

10 requests/min

#### URL Parameters

- **id** (number, required): User ID to delete

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <admin_user_id>      (injected by Gateway)
X-User-Name: <admin_username>   (injected by Gateway)
X-User-Role: admin               (injected by Gateway)
```

#### Response 200

```json
{
  "message": "User deleted successfully"
}
```

#### Error Responses

- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Admin role required
- **404 Not Found**: User not found

```json
{
  "error": {
    "message": "User not found",
    "code": "NOT_FOUND"
  }
}
```

- **500 Internal Server Error**: Server error

#### Notes

- This permanently deletes the user account
- The Users service should also be notified to delete the profile
- This action cannot be undone

</details>

<details>
  <summary>POST <code>/api/auth/admin/users/:id/disable-2fa</code></summary>

#### Description

Force disable 2FA for a specific user (admin action). Useful when a user loses access to their authenticator app.

#### Rate Limit

10 requests/min

#### URL Parameters

- **id** (number, required): User ID

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <admin_user_id>      (injected by Gateway)
X-User-Name: <admin_username>   (injected by Gateway)
X-User-Role: admin               (injected by Gateway)
```

#### Response 200

```json
{
  "message": "2FA disabled for user successfully"
}
```

#### Error Responses

- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Admin role required
- **404 Not Found**: User not found or 2FA not enabled

```json
{
  "error": {
    "message": "User not found or 2FA not enabled",
    "code": "NOT_FOUND"
  }
}
```

- **500 Internal Server Error**: Server error

#### Notes

- This is an admin override to help users who lost access to their authenticator
- The user can re-enable 2FA at any time
- This action should be logged for security audit purposes

</details>

---

## 🎮 Game Service

Service de jeu gérant les sessions de Pong, les tournois, les matchs, le WebSocket temps réel, et les statistiques.

### Health & Session Management

<details>
  <summary>GET <code>/api/game/health</code></summary>

#### Description

Health check endpoint for the Game service.

#### Rate Limit

Global rate limit applies

#### Headers

```text
None
```

#### Response 200

```json
{
  "status": "healthy",
  "service": "websocket-game-service",
  "activeSessions": 3,
  "timestamp": "2026-03-08T12:00:00.000Z"
}
```

</details>

<details>
  <summary>GET <code>/api/game/sessions</code></summary>

#### Description

List all active game sessions (remote mode only).

#### Rate Limit

Global rate limit applies

#### Headers

```text
None (Public endpoint)
```

#### Response 200

```json
{
  "status": "success",
  "count": 2,
  "sessions": [
    {
      "sessionId": "remote-1709899200000",
      "sessionName": "Remote Game #1",
      "state": {
        "ball": { "x": 400, "y": 300, "radius": 5 },
        "paddles": {
          "left": { "y": 250, "height": 100 },
          "right": { "y": 250, "height": 100 }
        },
        "scores": { "left": 0, "right": 0 },
        "status": "waiting",
        "cosmicBackground": null
      },
      "playerCount": 1,
      "hasInterval": false,
      "gameMode": "remote",
      "players": [
        {
          "role": "A",
          "type": "human",
          "userId": 42,
          "username": "john_doe"
        }
      ]
    }
  ]
}
```

#### Notes

- Only shows `remote` mode sessions (public lobbies)
- `local`, `tournament`, and `ai` sessions are not listed

</details>

<details>
  <summary>POST <code>/api/game/create-session</code></summary>

#### Description

Create a new game session. Supports local, remote, tournament, and AI game modes.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Request Body

**For local/remote/ai mode:**

```json
{
  "gameMode": "remote"
}
```

**For tournament mode:**

```json
{
  "gameMode": "tournament",
  "tournamentId": 1
}
```

**Validation:**

- **gameMode** (string, required): One of `local`, `remote`, `tournament`, `ai`
- **tournamentId** (number, required for tournament mode): Positive integer

#### Response 200

```json
{
  "status": "success",
  "message": "Game session created",
  "sessionId": "remote-1709899200000",
  "sessionName": "Remote Game #42",
  "wsUrl": "/game/ws/remote-1709899200000"
}
```

#### Error Responses

- **400 Bad Request**: Invalid game mode or tournamentId

```json
{
  "status": "failure",
  "message": "tournamentId must be a positive integer"
}
```

- **400 Bad Request**: Tournament-related errors (already started, user already in match, etc.)

```json
{
  "status": "failure",
  "message": "Tournament already started"
}
```

#### Notes

- For tournament mode, you must join the tournament first via `/api/game/tournaments/:id`
- The game loop starts automatically after session creation
- Use the returned `wsUrl` to connect via WebSocket

</details>

<details>
  <summary>DELETE <code>/api/game/del/:sessionId</code></summary>

#### Description

Delete a specific game session and stop its game loop.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **sessionId** (string, required): Session ID to delete

#### Headers

```text
Cookie: token=<JWT>
```

#### Response 200

```json
{
  "status": "success",
  "message": "Session deleted"
}
```

#### Error Responses

- **400 Bad Request**: Missing session ID

```json
{
  "status": "error",
  "message": "Session ID required"
}
```

- **404 Not Found**: Session doesn't exist

```json
{
  "status": "failure",
  "message": "No session for this id"
}
```

#### Notes

- The session is destroyed and removed from memory
- All connected WebSocket clients are disconnected
- The game loop is stopped

</details>

<details>
  <summary>POST <code>/api/game/settings</code></summary>

#### Description

Update game settings for a specific session. Only works when game status is `waiting`.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
```

#### Request Body

```json
{
  "sessionId": "remote-1709899200000",
  "settings": {
    "ballRadius": 5,
    "ballSpeed": 7,
    "ballMass": 1,
    "paddleSpeed": 10,
    "microWaveSize": 15,
    "maxScore": 3
  }
}
```

**Validation:**

- **sessionId** (string, required): Target session ID
- **settings** (object, required): Game settings to apply
  - **ballRadius** (number): Ball size in pixels
  - **ballSpeed** (number): Ball velocity
  - **ballMass** (number): Ball mass (affects bounces)
  - **paddleSpeed** (number): Paddle movement speed
  - **microWaveSize** (number): Special effect size
  - **maxScore** (number): Score to win the game

#### Response 200

```json
{
  "status": "success",
  "message": "Settings applied",
  "sessionId": "remote-1709899200000",
  "appliedSettings": {
    "ballRadius": 5,
    "ballSpeed": 7,
    "ballMass": 1,
    "paddleSpeed": 10,
    "microWaveSize": 15,
    "maxScore": 3
  }
}
```

#### Error Responses

- **400 Bad Request**: Missing required fields

```json
{
  "status": "failure",
  "message": "sessionId is required"
}
```

- **404 Not Found**: Session not found

```json
{
  "status": "failure",
  "message": "Session remote-1709899200000 not found"
}
```

- **409 Conflict**: Game already started or finished

```json
{
  "status": "failure",
  "message": "Game is running or finished"
}
```

#### Notes

- Settings can only be changed when game status is `waiting`
- All settings are optional - only send the ones you want to change
- Default settings are applied if not specified

</details>

### Tournament Routes

<details>
  <summary>POST <code>/api/game/create-tournament</code></summary>

#### Description

Create a new tournament. The creator automatically joins as the first player.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

```json
{
  "id": 1
}
```

#### Error Responses

- **401 Unauthorized**: Authentication required

```json
{
  "status": "failure",
  "message": "Authentication required"
}
```

#### Notes

- Tournament capacity is 4 players (semi-finals → finals)
- The creator is automatically added as the first player
- Tournament status starts as `pending`

</details>

<details>
  <summary>GET <code>/api/game/tournaments</code></summary>

#### Description

List all tournaments with their current status and player count.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

```json
[
  {
    "id": 1,
    "status": "pending",
    "players": [
      { "id": 42, "username": "john_doe" },
      { "id": 43, "username": "jane_doe" }
    ],
    "createdAt": "2026-03-08T10:00:00.000Z"
  },
  {
    "id": 2,
    "status": "in_progress",
    "players": [
      { "id": 44, "username": "player1" },
      { "id": 45, "username": "player2" },
      { "id": 46, "username": "player3" },
      { "id": 47, "username": "player4" }
    ],
    "createdAt": "2026-03-08T09:00:00.000Z"
  }
]
```

#### Notes

- **Status values**: `pending` (waiting for players), `in_progress` (matches ongoing), `finished` (completed)
- Tournaments with 4 players automatically start

</details>

<details>
  <summary>POST <code>/api/game/tournaments/:id</code></summary>

#### Description

Join an existing tournament. Tournament must be in `pending` status and not full.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **id** (number, required): Tournament ID

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

```json
{
  "joining": 1
}
```

#### Error Responses

- **401 Unauthorized**: Authentication required
- **404 Not Found**: Tournament doesn't exist
- **409 Conflict**: Tournament is full

```json
{
  "message": "Tournament is full (max 4 players)"
}
```

- **409 Conflict**: Tournament already started or finished
- **409 Conflict**: User already in another active match of this tournament

#### Notes

- Maximum 4 players per tournament
- Tournament automatically starts when 4th player joins
- You cannot join if you're already in another active match of the same tournament

</details>

<details>
  <summary>GET <code>/api/game/tournaments/:id</code></summary>

#### Description

Get all players in a specific tournament.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **id** (number, required): Tournament ID

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

```json
[
  {
    "user_id": 42,
    "username": "john_doe",
    "joined_at": "2026-03-08T10:00:00.000Z"
  },
  {
    "user_id": 43,
    "username": "jane_doe",
    "joined_at": "2026-03-08T10:05:00.000Z"
  }
]
```

#### Error Responses

- **404 Not Found**: Tournament doesn't exist

```json
"tournament don't exist"
```

#### Notes

- Returns list of all registered players
- Includes join timestamp for each player

</details>

<details>
  <summary>GET <code>/api/game/tournaments/:id/match-to-play</code></summary>

#### Description

Get the current user's next match to play in a tournament. Used by the frontend to know which match to navigate to.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **id** (number, required): Tournament ID

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

When a match is available:

```json
{
  "matchId": 1,
  "tournamentId": 1,
  "round": "semi-final",
  "opponent": {
    "id": 43,
    "username": "jane_doe"
  },
  "sessionId": "tournament-1-match-1"
}
```

When no match to play (user eliminated or waiting for next round):

```json
null
```

#### Notes

- Returns `null` (200 status) when no match is available - this is polling-friendly
- Frontend typically polls this endpoint to detect when a match is ready
- Use the returned `sessionId` to connect via WebSocket

</details>

<details>
  <summary>GET <code>/api/game/tournaments/:id/state</code></summary>

#### Description

Get the complete tournament state including all matches, scores, and bracket structure.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **id** (number, required): Tournament ID

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

```json
{
  "id": 1,
  "status": "in_progress",
  "players": [
    { "id": 42, "username": "john_doe" },
    { "id": 43, "username": "jane_doe" },
    { "id": 44, "username": "player3" },
    { "id": 45, "username": "player4" }
  ],
  "matches": [
    {
      "id": 1,
      "round": "semi-final",
      "player1": 42,
      "player2": 43,
      "username_player1": "john_doe",
      "username_player2": "jane_doe",
      "score_player1": 5,
      "score_player2": 3,
      "winner_id": 42,
      "finished": true,
      "sessionId": "tournament-1-match-1"
    },
    {
      "id": 2,
      "round": "semi-final",
      "player1": 44,
      "player2": 45,
      "username_player1": "player3",
      "username_player2": "player4",
      "score_player1": 2,
      "score_player2": 1,
      "winner_id": null,
      "finished": false,
      "sessionId": "tournament-1-match-2"
    }
  ],
  "createdAt": "2026-03-08T10:00:00.000Z"
}
```

#### Error Responses

- **404 Not Found**: Tournament doesn't exist

```json
{
  "message": "Tournament not found"
}
```

#### Notes

- Used by the frontend to render the tournament bracket
- Shows all matches with current scores and completion status
- **Round values**: `semi-final`, `final`

</details>

### Match Resolution

<details>
  <summary>GET <code>/api/game/matches/:matchId/session</code></summary>

#### Description

Resolve a match ID to its session information. Used to find the WebSocket session for a specific tournament match.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **matchId** (number, required): Match ID to resolve

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

```json
{
  "matchId": 1,
  "sessionId": "tournament-1-match-1",
  "tournamentId": 1,
  "round": "semi-final",
  "player1": 42,
  "player2": 43,
  "username_player1": "john_doe",
  "username_player2": "jane_doe",
  "score_player1": 5,
  "score_player2": 3,
  "winner_id": 42,
  "finished": true
}
```

#### Error Responses

- **400 Bad Request**: Invalid match ID

```json
{
  "message": "matchId must be a positive integer"
}
```

- **404 Not Found**: Match doesn't exist

```json
{
  "message": "Match not found"
}
```

#### Notes

- Used to map tournament match IDs to WebSocket session IDs
- Frontend uses this when navigating to `/game/:matchId`

</details>

### Stats & History

<details>
  <summary>GET <code>/api/game/stats</code></summary>

#### Description

Get tournament statistics. Without query parameters, returns global leaderboard. With parameters, returns stats for a specific user.

#### Rate Limit

Global rate limit applies

#### Query Parameters

All parameters are optional:

- **username** (string): Get stats for a specific username
- **userId** (number): Get stats for a specific user ID

If neither is provided, returns global leaderboard for all players.

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200 (Global Leaderboard)

```json
[
  {
    "userId": 42,
    "username": "john_doe",
    "wins": 15,
    "losses": 5,
    "winRate": 0.75,
    "totalGames": 20,
    "tournamentsWon": 3,
    "tournamentsPlayed": 8
  },
  {
    "userId": 43,
    "username": "jane_doe",
    "wins": 12,
    "losses": 8,
    "winRate": 0.6,
    "totalGames": 20,
    "tournamentsWon": 2,
    "tournamentsPlayed": 6
  }
]
```

#### Response 200 (Specific User)

```json
{
  "userId": 42,
  "username": "john_doe",
  "wins": 15,
  "losses": 5,
  "winRate": 0.75,
  "totalGames": 20,
  "tournamentsWon": 3,
  "tournamentsPlayed": 8,
  "recentMatches": [
    {
      "matchId": 123,
      "opponent": "jane_doe",
      "result": "win",
      "score": "5-3",
      "date": "2026-03-08T11:00:00.000Z"
    }
  ]
}
```

#### Error Responses

- **400 Bad Request**: Invalid userId format

```json
{
  "status": "failure",
  "message": "userId must be a positive integer"
}
```

- **404 Not Found**: User not found

```json
{
  "status": "failure",
  "message": "User john_doe not found in game service"
}
```

#### Notes

- Without parameters, returns leaderboard sorted by win rate
- With `username` parameter, returns stats for that specific user
- Authenticated users can query their own stats without parameters (uses their own user ID)

</details>

<details>
  <summary>GET <code>/api/game/history</code></summary>

#### Description

Get match history for a user. Returns list of past matches with results.

#### Rate Limit

Global rate limit applies

#### Query Parameters

- **username** (string, optional): Get history for specific username
- **userId** (number, optional): Get history for specific user ID
- **limit** (number, optional): Max matches to return (default: 100, max: 200)

If neither username nor userId is provided, returns history for the authenticated user.

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

```json
[
  {
    "matchId": 123,
    "tournamentId": 1,
    "round": "final",
    "player1": 42,
    "player2": 43,
    "username_player1": "john_doe",
    "username_player2": "jane_doe",
    "score_player1": 5,
    "score_player2": 3,
    "winner_id": 42,
    "playedAt": "2026-03-08T11:00:00.000Z"
  },
  {
    "matchId": 122,
    "tournamentId": 1,
    "round": "semi-final",
    "player1": 42,
    "player2": 44,
    "username_player1": "john_doe",
    "username_player2": "player3",
    "score_player1": 5,
    "score_player2": 2,
    "winner_id": 42,
    "playedAt": "2026-03-08T10:30:00.000Z"
  }
]
```

#### Error Responses

- **400 Bad Request**: Invalid parameters

```json
{
  "status": "failure",
  "message": "userId must be a positive integer"
}
```

- **404 Not Found**: User not found

```json
{
  "status": "failure",
  "message": "User john_doe not found in game service"
}
```

#### Notes

- Matches are returned in reverse chronological order (most recent first)
- Limit is capped at 200 to prevent performance issues
- Only returns finished matches

</details>

### WebSocket Connection

<details>
  <summary>GET <code>/api/game/ws/:sessionId</code> (WebSocket)</summary>

#### Description

Establish a WebSocket connection to a game session for real-time gameplay.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **sessionId** (string, required): Session ID to connect to

#### Headers

```text
Upgrade: websocket
Connection: Upgrade
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Connection Establishment

Upgrade from HTTP to WebSocket protocol:

```javascript
const ws = new WebSocket('wss://localhost/api/game/ws/remote-1709899200000');
```

#### Client → Server Messages

**Paddle Movement:**

```json
{
  "type": "paddle",
  "paddle": "left",
  "direction": "up"
}
```

- **type**: `"paddle"`
- **paddle**: `"left"` or `"right"`
- **direction**: `"up"`, `"down"`, or `"stop"`

**Ready Signal (for tournaments/remote):**

```json
{
  "type": "ready"
}
```

**Start Game:**

```json
{
  "type": "start"
}
```

**Ping:**

```json
{
  "type": "ping"
}
```

#### Server → Client Messages

**Connected:**

```json
{
  "type": "connected",
  "sessionId": "remote-1709899200000",
  "sessionName": "Remote Game #42",
  "player": {
    "role": "A",
    "username": "john_doe",
    "userId": 42,
    "ready": false
  }
}
```

**Player Joined:**

```json
{
  "type": "player_joined",
  "player": {
    "role": "B",
    "username": "jane_doe",
    "userId": 43,
    "ready": false
  }
}
```

**Ready Check:**

```json
{
  "type": "ready_check",
  "players": [
    {
      "role": "A",
      "username": "john_doe",
      "userId": 42,
      "ready": true
    },
    {
      "role": "B",
      "username": "jane_doe",
      "userId": 43,
      "ready": false
    }
  ]
}
```

**Game State Update:**

```json
{
  "type": "state",
  "data": {
    "ball": {
      "x": 420,
      "y": 310,
      "radius": 5,
      "vx": 5,
      "vy": 3
    },
    "paddles": {
      "left": { "y": 250, "height": 100 },
      "right": { "y": 260, "height": 100 }
    },
    "scores": { "left": 2, "right": 1 },
    "status": "playing",
    "cosmicBackground": null
  }
}
```

**Game Over:**

```json
{
  "type": "gameOver",
  "gameOverData": {
    "scores": { "left": 5, "right": 3 },
    "winner": "left",
    "winnerUserId": 42,
    "status": "finished"
  }
}
```

**Player Disconnected:**

```json
{
  "type": "player_disconnected",
  "message": "Player B (jane_doe) disconnected"
}
```

**Error:**

```json
{
  "type": "error",
  "message": "Session not found"
}
```

**Pong (response to ping):**

```json
{
  "type": "pong"
}
```

#### Game Flow

1. **Connection**: Client connects via WebSocket
2. **Player Assignment**: Server assigns role (`A` or `B`) and sends `connected` message
3. **Waiting for Players**: In remote/tournament mode, wait for second player
4. **Ready Check**: Players send `{"type": "ready"}` when ready
5. **Game Start**: When all players ready, game starts automatically
6. **Gameplay**: Server broadcasts `state` messages at ~60 FPS
7. **Game Over**: Server sends `gameOver` when a player wins
8. **Disconnection**: If a player disconnects, other players are notified

#### Notes

- Game state is broadcast to all connected clients at 60 FPS during gameplay
- In `local` mode, one player controls both paddles (single-player practice)
- In `remote` mode, two players control separate paddles
- In `tournament` mode, only tournament participants can connect
- In `ai` mode, the AI service connects and controls one paddle
- Paddle controls are processed immediately (no input lag)
- Game physics runs server-side to prevent cheating

</details>

### AI/RL Routes (Dev Only)

> ⚠️ **DEV ONLY** - These routes are for Reinforcement Learning training and should not be used in production.

<details>
  <summary>POST <code>/api/game/ai/reset</code></summary>

#### Description

Reset a game session to initial state. Used for RL training episodes.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Content-Type: application/json
```

#### Request Body

```json
{
  "sessionId": "ai-1709899200000"
}
```

#### Response 200

```json
{
  "status": "success",
  "state": {
    "ball": { "x": 400, "y": 300, "radius": 5 },
    "paddles": {
      "left": { "y": 250, "height": 100 },
      "right": { "y": 250, "height": 100 }
    },
    "scores": { "left": 0, "right": 0 },
    "status": "waiting",
    "cosmicBackground": null
  }
}
```

#### Error Responses

- **400 Bad Request**: Missing sessionId
- **404 Not Found**: Session not found

#### Notes

- Resets ball position, paddle positions, and scores
- Used at the start of each training episode

</details>

<details>
  <summary>POST <code>/api/game/ai/step</code></summary>

#### Description

Advance the game by one physics step with a specific action. Used for RL training.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Content-Type: application/json
```

#### Request Body

```json
{
  "sessionId": "ai-1709899200000",
  "action": "up",
  "paddle": "right"
}
```

**Validation:**

- **sessionId** (string, required): Target session
- **action** (string, required): One of `"up"`, `"down"`, `"stop"`
- **paddle** (string, optional): `"left"` or `"right"` (default: `"right"`)

#### Response 200

```json
{
  "status": "success",
  "state": {
    "ball": { "x": 405, "y": 303, "radius": 5 },
    "paddles": {
      "left": { "y": 250, "height": 100 },
      "right": { "y": 242, "height": 100 }
    },
    "scores": { "left": 0, "right": 0 },
    "status": "playing",
    "cosmicBackground": null
  },
  "reward": 0,
  "done": false
}
```

**When game ends:**

```json
{
  "status": "success",
  "state": {
    /* ... */
  },
  "reward": 1,
  "done": true
}
```

#### Error Responses

- **400 Bad Request**: Missing required fields
- **404 Not Found**: Session not found

#### Notes

- **reward**: `0` during play, `1` for win, `-1` for loss (right paddle perspective)
- **done**: `true` when game is finished
- Physics step is executed immediately
- Used for step-by-step RL training

</details>

<details>
  <summary>GET <code>/api/game/ai/state</code></summary>

#### Description

Get the current game state without advancing the simulation. Used for RL observation.

#### Rate Limit

Global rate limit applies

#### Query Parameters

- **sessionId** (string, required): Session ID

#### Headers

```text
Cookie: token=<JWT>
```

#### Response 200

```json
{
  "status": "success",
  "state": {
    "ball": { "x": 400, "y": 300, "radius": 5, "vx": 5, "vy": 3 },
    "paddles": {
      "left": { "y": 250, "height": 100 },
      "right": { "y": 250, "height": 100 }
    },
    "scores": { "left": 0, "right": 0 },
    "status": "playing",
    "cosmicBackground": null
  }
}
```

#### Error Responses

- **400 Bad Request**: Missing sessionId
- **404 Not Found**: Session not found

#### Notes

- Returns current state snapshot without side effects
- Does not advance the game
- Used for RL agent observation

</details>

---

## 👥 Users Service

User management service

>[!TIP]
>Live Swagger documentation also available in prod at `https://localhost:4430/users/doc`

### Health Check

<details>
  <summary>GET <code>/api/users/health</code></summary>

#### Description

Health check endpoint for the Users service.

#### Rate Limit

Global rate limit applies

#### Headers

```text
None (Public endpoint)
```

#### Response 200

```json
{
  "status": "healthy"
}
```

</details>

### Profile Management Routes

<details>
  <summary>POST <code>/api/users/</code></summary>

#### Description

Create a new user profile. This is an internal endpoint called by the Auth service when a new user registers.

> 🔒 **Internal** - This endpoint is restricted to internal service-to-service communication (mTLS).

#### Rate Limit

Global rate limit applies

#### Headers

```text
Content-Type: application/json
```

#### Request Body

```json
{
  "authId": 42,
  "username": "john_doe",
  "avatarUrl": "https://example.com/avatar.jpg"
}
```

**Validation:**

- **authId** (number, required): User ID from Auth service
- **username** (string, required): Username (4-20 alphanumerical chars, \_- allowed)
- **avatarUrl** (string, optional): Avatar URL

#### Response 201

```json
{
  "username": "john_doe",
  "avatarUrl": "https://example.com/avatar.jpg"
}
```

#### Error Responses

- **400 Bad Request**: Validation error

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Invalid input data",
  "details": [
    {
      "field": "username",
      "message": "Username must be between 4 and 20 characters"
    }
  ]
}
```

- **409 Conflict**: Profile already exists

```json
{
  "error": "CONFLICT",
  "message": "Profile already exists for this user"
}
```

#### Notes

- This endpoint is automatically called by the Auth service after successful registration
- Creates the profile entry in the Users service database
- Links the profile to the authId from the Auth service

</details>

<details>
  <summary>GET <code>/api/users/</code></summary>

#### Description

Search for user profiles by username pattern. Returns profiles matching the query string.

#### Rate Limit

Global rate limit applies

#### Query Parameters

- **query** (string, required): Search pattern (minimum 2 characters)

#### Headers

```text
Cookie: token=<JWT>
X-User-Name: <username>     (injected by Gateway, optional)
```

#### Response 200

```json
[
  {
    "username": "john_doe",
    "avatarUrl": "https://example.com/avatars/john_doe.jpg"
  },
  {
    "username": "john_smith",
    "avatarUrl": null
  }
]
```

Empty array when no matches:

```json
[]
```

#### Error Responses

- **400 Bad Request**: Query too short

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Query must be at least 2 characters long"
}
```

#### Notes

- Case-insensitive search
- Searches for usernames containing the query string (not just prefix)
- Returns simple profile info (username + avatar) for all users
- Used for user search/autocomplete features

</details>

<details>
  <summary>GET <code>/api/users/username/:username</code></summary>

#### Description

Get a user profile by username. Returns full profile if requested by the owner, or public profile otherwise.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **username** (string, required): Target username

#### Headers

```text
Cookie: token=<JWT>
X-User-Name: <username>     (injected by Gateway)
```

#### Response 200 (Own Profile)

When requesting your own profile:

```json
{
  "username": "john_doe",
  "avatarUrl": "https://example.com/avatars/john_doe.jpg"
}
```

#### Response 200 (Other User's Profile)

When requesting another user's profile:

```json
{
  "username": "jane_doe",
  "avatarUrl": "https://example.com/avatars/jane_doe.jpg"
}
```

#### Error Responses

- **400 Bad Request**: Invalid username format

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Invalid username format"
}
```

- **404 Not Found**: User not found

```json
{
  "error": "NOT_FOUND",
  "message": "Profile not found"
}
```

#### Notes

- Public endpoint - returns basic profile information
- Currently returns same information for both own and other profiles
- Future versions may include additional private fields for own profile

</details>

<details>
  <summary>PATCH <code>/api/users/:username/username</code></summary>

#### Description

Update a user's username. User can only update their own username.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **username** (string, required): Current username

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
X-User-Id: <user_id>        (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Request Body

```json
{
  "newUsername": "new_username"
}
```

**Validation:**

- **newUsername** (string, required): New username (4-20 alphanumerical chars, \_- allowed, pattern: `/^[a-zA-Z0-9_]+$/`)

#### Response 200

```json
{
  "username": "new_username",
  "avatarUrl": "https://example.com/avatars/john_doe.jpg"
}
```

#### Error Responses

- **400 Bad Request**: Validation error

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Invalid username format",
  "details": [
    {
      "field": "newUsername",
      "message": "Username must be between 4 and 20 characters"
    }
  ]
}
```

- **404 Not Found**: Profile not found

```json
{
  "error": "NOT_FOUND",
  "message": "Profile not found"
}
```

- **409 Conflict**: Username already taken

```json
{
  "error": "CONFLICT",
  "message": "Username already exists"
}
```

#### Notes

- This triggers an update event to the Auth service to sync the username
- User must be authenticated and can only change their own username
- Username must be unique across the platform

</details>

<details>
  <summary>PATCH <code>/api/users/:username/avatar</code></summary>

#### Description

Update a user's avatar by uploading an image file.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **username** (string, required): Current username

#### Headers

```text
Content-Type: multipart/form-data
Cookie: token=<JWT>
X-User-Id: <user_id>        (injected by Gateway)
```

#### Request Body

Multipart form data with file upload:

```
--boundary
Content-Disposition: form-data; name="file"; filename="avatar.jpg"
Content-Type: image/jpeg

[binary image data]
--boundary--
```

**Validation:**

- **file** (file, required): Image file
  - Supported formats: JPEG, PNG, GIF, WebP
  - Recommended max size: 5MB

#### Response 200

```json
{
  "username": "john_doe",
  "avatarUrl": "https://example.com/uploads/avatars/john_doe_1709899200000.jpg"
}
```

#### Error Responses

- **400 Bad Request**: No file provided or invalid file type

```json
{
  "error": "INVALID_TYPE",
  "message": "Invalid multipart body",
  "field": "multipart body"
}
```

- **404 Not Found**: Profile not found

```json
{
  "error": "NOT_FOUND",
  "message": "Profile not found"
}
```

#### Notes

- File is stored in the `uploads/` directory on the server
- Generates unique filename to prevent collisions
- Old avatar file is not automatically deleted (consider implementing cleanup)
- User can only update their own avatar

</details>

<details>
  <summary>DELETE <code>/api/users/:username</code></summary>

#### Description

Delete a user profile. User can only delete their own profile.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **username** (string, required): Username to delete

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>        (injected by Gateway)
```

#### Response 200

```json
{
  "username": "john_doe",
  "avatarUrl": "https://example.com/avatars/john_doe.jpg"
}
```

#### Error Responses

- **400 Bad Request**: Invalid username format

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Invalid username format"
}
```

- **404 Not Found**: Profile not found

```json
{
  "error": "NOT_FOUND",
  "message": "Profile not found"
}
```

#### Notes

- User can only delete their own profile
- This triggers a deletion event
- All associated friendships are also deleted
- This should typically be called by the Auth service when a user account is deleted

</details>

<details>
  <summary>DELETE <code>/api/users/users/:userId</code></summary>

#### Description

Delete a user profile by user ID. This is an internal endpoint used by the Auth service.

> 🔒 **Internal** - This endpoint is restricted to internal service-to-service communication.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **userId** (number, required): User ID from Auth service

#### Headers

```text
None (Internal mTLS authentication)
```

#### Response 204

No content (successful deletion)

#### Error Responses

- **400 Bad Request**: Invalid user ID

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Invalid user ID format"
}
```

- **404 Not Found**: Profile not found

```json
{
  "error": "NOT_FOUND",
  "message": "Profile not found"
}
```

#### Notes

- Called by the Auth service when a user account is deleted
- Cascade deletes all associated data (friendships, etc.)
- Uses 204 No Content instead of 200 to indicate successful deletion without body

</details>

### Friends Management Routes

<details>
  <summary>GET <code>/api/users/friends</code></summary>

#### Description

Get the list of friends for the current authenticated user.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>        (injected by Gateway)
```

#### Response 200

```json
[
  {
    "id": 1,
    "status": "ACCEPTED",
    "nickname": "My Best Friend",
    "friend": {
      "username": "jane_doe",
      "avatarUrl": "https://example.com/avatars/jane_doe.jpg"
    }
  },
  {
    "id": 2,
    "status": "PENDING",
    "nickname": null,
    "friend": {
      "username": "bob_smith",
      "avatarUrl": null
    }
  },
  {
    "id": 3,
    "status": "BLOCKED",
    "nickname": null,
    "friend": {
      "username": "troll_user",
      "avatarUrl": "https://example.com/avatars/troll.jpg"
    }
  }
]
```

Empty array when no friends:

```json
[]
```

#### Error Responses

- **400 Bad Request**: Invalid request
- **401 Unauthorized**: Authentication required

#### Notes

- **Status values**: `PENDING`, `ACCEPTED`, `BLOCKED`, `REJECTED`
- Returns a unified view of friendships where the current user is either requester or receiver
- `nickname` is the custom nickname the current user assigned to their friend
- Includes all friendship statuses (pending, accepted, blocked)

</details>

<details>
  <summary>POST <code>/api/users/friends</code></summary>

#### Description

Send a friend request to another user.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
X-User-Id: <user_id>        (injected by Gateway)
X-User-Name: <username>     (injected by Gateway)
```

#### Request Body

```json
{
  "targetUsername": "jane_doe"
}
```

**Validation:**

- **targetUsername** (string, required): Username of the user to add as friend

#### Response 201

```json
{
  "id": 1,
  "status": "PENDING",
  "nicknameRequester": null,
  "nicknameReceiver": null,
  "requester": {
    "username": "john_doe",
    "avatarUrl": "https://example.com/avatars/john_doe.jpg"
  },
  "receiver": {
    "username": "jane_doe",
    "avatarUrl": "https://example.com/avatars/jane_doe.jpg"
  }
}
```

#### Error Responses

- **400 Bad Request**: Validation error

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Invalid username format"
}
```

- **404 Not Found**: Target user not found

```json
{
  "error": "NOT_FOUND",
  "message": "User not found"
}
```

- **409 Conflict**: Friendship already exists

```json
{
  "error": "CONFLICT",
  "message": "Users are already friends"
}
```

- **422 Unprocessable Entity**: Cannot add yourself

```json
{
  "error": "UNPROCESSABLE_ENTITY",
  "message": "You cannot add yourself as a friend"
}
```

#### Notes

- Creates a friendship with status `PENDING`
- The target user must accept the request to change status to `ACCEPTED`
- You cannot send a friend request to yourself
- Duplicate friend requests are rejected

</details>

<details>
  <summary>DELETE <code>/api/users/friends/:targetUsername</code></summary>

#### Description

Remove a friendship with another user. Works for any friendship status.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **targetUsername** (string, required): Username of the friend to remove

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>        (injected by Gateway)
```

#### Response 200

```json
{
  "id": 1,
  "status": "ACCEPTED",
  "nicknameRequester": "My Friend",
  "nicknameReceiver": null,
  "requester": {
    "username": "john_doe",
    "avatarUrl": "https://example.com/avatars/john_doe.jpg"
  },
  "receiver": {
    "username": "jane_doe",
    "avatarUrl": "https://example.com/avatars/jane_doe.jpg"
  }
}
```

#### Error Responses

- **400 Bad Request**: Invalid username format

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Invalid username format"
}
```

- **404 Not Found**: Friendship doesn't exist

```json
{
  "error": "NOT_FOUND",
  "message": "Users are not friends"
}
```

#### Notes

- Permanently deletes the friendship record
- Works regardless of friendship status (pending, accepted, blocked)
- Both users can remove a friendship
- After removal, either user can send a new friend request

</details>

<details>
  <summary>PATCH <code>/api/users/friends/:targetUsername/status</code></summary>

#### Description

Update the status of a friendship. Used to accept, reject, or block friend requests.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **targetUsername** (string, required): Username of the friend

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
X-User-Id: <user_id>        (injected by Gateway)
```

#### Request Body

```json
{
  "status": "ACCEPTED"
}
```

**Validation:**

- **status** (string, required): One of `ACCEPTED`, `REJECTED`

#### Response 200

```json
{
  "id": 1,
  "status": "ACCEPTED",
  "nicknameRequester": null,
  "nicknameReceiver": null,
  "requester": {
    "username": "jane_doe",
    "avatarUrl": "https://example.com/avatars/jane_doe.jpg"
  },
  "receiver": {
    "username": "john_doe",
    "avatarUrl": "https://example.com/avatars/john_doe.jpg"
  }
}
```

#### Error Responses

- **400 Bad Request**: Invalid status value

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Status must be either ACCEPTED or REJECTED"
}
```

- **404 Not Found**: Friendship doesn't exist

```json
{
  "error": "NOT_FOUND",
  "message": "Users are not friends"
}
```

#### Notes

- **ACCEPTED**: Confirms the friendship (typically done by the receiver)
- **REJECTED**: Rejects the friend request
- Only the receiver of a pending request should accept/reject
- Status changes are permanent until another update

</details>

<details>
  <summary>PATCH <code>/api/users/friends/:targetUsername/nickname</code></summary>

#### Description

Set or update a custom nickname for a friend. This is a personal label only visible to you.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **targetUsername** (string, required): Username of the friend

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
X-User-Id: <user_id>        (injected by Gateway)
```

#### Request Body

```json
{
  "nickname": "My Best Gaming Buddy"
}
```

**Validation:**

- **nickname** (string, required): Custom nickname (max length defined by schema)

#### Response 200

```json
{
  "id": 1,
  "status": "ACCEPTED",
  "nicknameRequester": "My Best Gaming Buddy",
  "nicknameReceiver": null,
  "requester": {
    "username": "john_doe",
    "avatarUrl": "https://example.com/avatars/john_doe.jpg"
  },
  "receiver": {
    "username": "jane_doe",
    "avatarUrl": "https://example.com/avatars/jane_doe.jpg"
  }
}
```

#### Error Responses

- **400 Bad Request**: Validation error (nickname too long, etc.)

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Nickname exceeds maximum length"
}
```

- **404 Not Found**: Friendship doesn't exist

```json
{
  "error": "NOT_FOUND",
  "message": "Users are not friends"
}
```

#### Notes

- Nickname is personal and only visible to the user who set it
- The friend doesn't see or know about the nickname you assigned them
- To remove a nickname, send an empty string or null (implementation dependent)
- Useful for remembering who contacts are or organizing friends

</details>

---

## ⛓️ Blockchain Service

Service de stockage des résultats de tournoi sur la blockchain Avalanche. Fournit une preuve immuable des résultats de tournoi via smart contract.

### Health Check

<details>
  <summary>GET <code>/api/block/health</code></summary>

#### Description

Health check endpoint for the Blockchain service.

#### Rate Limit

Global rate limit applies

#### Headers

```text
None (Public endpoint)
```

#### Response 200

```json
{
  "status": "healthy"
}
```

</details>

### Blockchain Data Access

<details>
  <summary>GET <code>/api/block/blockchain</code></summary>

#### Description

Render an HTML interface displaying all tournament snapshots stored on the blockchain. This is an internal UI endpoint for visualization and debugging.

#### Rate Limit

Global rate limit applies

#### Headers

```text
None
```

#### Response 200

Returns HTML page with:

- Title: "Blockchain Service"
- Message: "It's better when there's proof!"
- Table/list of all tournament snapshots with their verification status
- Links to individual tournament details

#### Notes

- This is an HTML-based UI endpoint, not a JSON API
- Used internally for monitoring and verification
- Displays all snapshots from the off-chain database

</details>

<details>
  <summary>GET <code>/api/block/blockchain/tournaments</code></summary>

#### Description

Get a list of all tournament snapshots stored on the blockchain service. Returns JSON data compatible with other service APIs.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

```json
[
  {
    "id": 1,
    "tour_id": 1,
    "player1": 42,
    "player2": 43,
    "player3": 44,
    "player4": 45,
    "tx_hash": "0x1234567890abcdef...",
    "snapshot_hash": "0xabcdef1234567890...",
    "block_number": 12345678,
    "block_timestamp": 1709899200,
    "verify_status": "OK",
    "verified_at": 1709899210
  },
  {
    "id": 2,
    "tour_id": 2,
    "player1": 50,
    "player2": 51,
    "player3": 52,
    "player4": 53,
    "tx_hash": null,
    "snapshot_hash": null,
    "block_number": null,
    "block_timestamp": null,
    "verify_status": "PENDING",
    "verified_at": null
  }
]
```

#### Error Responses

- **500 Internal Server Error**: Database error

#### Notes

- Returns snapshots in order of creation (newer last)
- **verify_status** indicates if the snapshot has been verified on-chain:
  - `PENDING`: Awaiting blockchain confirmation
  - `OK`: Successfully verified on blockchain
  - `MISMATCH`: Data doesn't match blockchain (alert!)
- Blockchain fields (tx_hash, block_number) are null until the transaction is confirmed

</details>

<details>
  <summary>GET <code>/api/block/blockchain/tournaments/:tour_id</code></summary>

#### Description

Get detailed tournament snapshot information and render an HTML page with proof details. Shows specific tournament data stored on the blockchain.

#### Rate Limit

Global rate limit applies

#### URL Parameters

- **tour_id** (number, required): Tournament ID to retrieve

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

Returns HTML page with:

- Title: "Tournament details"
- Message: "proof of tournament"
- Detailed snapshot information:
  - Tournament ID and players
  - Transaction hash (if published)
  - Snapshot hash (cryptographic verification)
  - Block information (number, timestamp)
  - Verification status

#### Error Responses

- **404 Not Found**: Tournament snapshot doesn't exist

```json
{
  "statusCode": 404,
  "error": "Not Found",
  "message": "No data with id 999"
}
```

#### Notes

- This is an HTML-based UI endpoint for detailed proof viewing
- Shows cryptographic verification data including:
  - **snapshot_hash**: Hash of off-chain data (for integrity verification)
  - **tx_hash**: Ethereum transaction hash on Avalanche
  - **block_number**: Avalanche block containing the tournament data
  - **block_timestamp**: When the block was mined
- Used to provide users with verifiable proof of tournament results

</details>

### Tournament Snapshot Storage

<details>
  <summary>POST <code>/api/block/blockchain/tournaments</code></summary>

#### Description

Save a new tournament snapshot to the blockchain service. This creates an immutable record of tournament participants on the Avalanche blockchain.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Request Body

```json
{
  "tour_id": 1,
  "player1": 42,
  "player2": 43,
  "player3": 44,
  "player4": 45
}
```

**Validation:**

- **tour_id** (number, required): Tournament ID (positive integer, unique)
- **player1** (number, required): First player ID (positive integer)
- **player2** (number, required): Second player ID (positive integer)
- **player3** (number, required): Third player ID (positive integer)
- **player4** (number, required): Fourth player ID (positive integer)

#### Response 200

When blockchain is available and transaction is successful:

```json
{
  "id": 1,
  "tour_id": 1,
  "player1": 42,
  "player2": 43,
  "player3": 44,
  "player4": 45,
  "tx_hash": "0x1234567890abcdef...",
  "snapshot_hash": "0xabcdef1234567890...",
  "block_number": 12345678,
  "block_timestamp": 1709899200,
  "verify_status": "OK",
  "verified_at": 1709899210
}
```

When blockchain is not ready (fallback to off-chain only):

```json
{
  "id": 1,
  "tour_id": 1,
  "player1": 42,
  "player2": 43,
  "player3": 44,
  "player4": 45,
  "tx_hash": null,
  "snapshot_hash": null,
  "block_number": null,
  "block_timestamp": null,
  "verify_status": "PENDING",
  "verified_at": null
}
```

#### Error Responses

- **400 Bad Request**: Validation error

```json
{
  "error": {
    "message": "tour_id must be a positive integer",
    "code": "VALIDATION_ERROR"
  }
}
```

- **406 Not Acceptable**: Blockchain error or duplicate transaction

```json
{
  "error": {
    "message": "Transaction failed: nonce too low",
    "code": "BLOCKCHAIN_INSERT_TOURNAMENT_ERR"
  }
}
```

#### Notes

- **Dual-layer storage**: Data is stored both in off-chain database (fast) and on-chain (immutable)
- **BLOCKCHAIN_READY flag**: If not enabled, data is stored off-chain only with PENDING status
- **Snapshot Hash**: Cryptographic hash (SHA256) of the tournament data used for integrity verification
- **Transaction Hash**: Ethereum transaction ID on Avalanche network
- **Block Timestamp**: Unix timestamp when the data was permanently recorded on-chain
- **Verification Status**:
  - `PENDING`: Waiting for blockchain confirmation
  - `OK`: Successfully verified and stored on-chain
  - `MISMATCH`: Data integrity issue detected
- Called by the Game service after a tournament completes
- Smart contract ensures immutability and prevents tampering
- Tournament data is final and cannot be modified once stored

</details>

<details>
  <summary>POST <code>/api/block/blockchain/tournamentspub</code></summary>

#### Description

Asynchronously publish tournament results to a message queue (Redis) for downstream processing. Internal service endpoint.

> **Internal** - This endpoint is restricted to internal service-to-service communication.

#### Rate Limit

Global rate limit applies

#### Headers

```text
Content-Type: application/json
```

#### Request Body

```json
{
  "tour_id": 1,
  "player1": 42,
  "player2": 43,
  "player3": 44,
  "player4": 45,
  "tx_hash": "0x1234567890abcdef...",
  "snapshot_hash": "0xabcdef1234567890...",
  "block_timestamp": 1709899200
}
```

#### Response 200

```json
{
  "status": "published"
}
```

#### Notes

- Posts tournament data to Redis stream `tournament.results`
- Used for asynchronous event delivery to other services
- Does not wait for consumer acknowledgment
- Useful for notifying other services without blocking
- Redis stream ensures message durability

</details>

---

## 🤖 AI Service (Pong AI)

Python-based server providing reinforcement learning (RL) AI players for Pong games. Uses PPO (Proximal Policy Optimization) model trained via self-play to control the right paddle with intelligent strategy.

### Health Checks

<details>
  <summary>GET <code>/api/pong-ai/health</code></summary>

#### Description

Health check endpoint for the AI service. Verifies the service is operational and that the AI model is loaded and ready.

#### Rate Limit

Global rate limit applies (1000/min prod, 10000/min dev)

#### Authentication

🌍 Public - No authentication required

#### Headers

```text
None
```

#### Response 200

When AI model is successfully loaded:

```json
{
  "status": "healthy",
  "model_loaded": true
}
```

#### Error Responses

- **503 Service Unavailable**: AI model not loaded or missing

```json
{
  "detail": "AI model not found: models/best_model.zip"
}
```

```json
{
  "detail": "Failed to load AI model: [error details]"
}
```

#### Notes

- Service starts with asynchronous model loading
- Returns 503 until model loading completes
- Model location: `models/best_model.zip`
- Uses stable-baselines3 PPO format
- Critical dependency for any AI game plays

</details>

<details>
  <summary>HEAD <code>/api/pong-ai/health</code></summary>

#### Description

Light-weight HEAD request health check. Returns only headers without response body.

#### Rate Limit

Global rate limit applies (1000/min prod, 10000/min dev)

#### Authentication

🌍 Public - No authentication required

#### Response 200

Returns empty response with status 200 when healthy.

#### Error Responses

- **503 Service Unavailable**: AI model not loaded

#### Notes

- Used for fast health checks (no JSON parsing needed)
- Preferred for monitoring systems and load balancers
- Lower latency than GET /health

</details>

### AI Game Integration

<details>
  <summary>POST <code>/api/pong-ai/join-game</code></summary>

#### Description

AI player joins an active game session. Creates an AI player instance that connects to the game via WebSocket and plays autonomously using the trained RL model.

#### Rate Limit

Global rate limit applies (1000/min prod, 10000/min dev)

#### Authentication

🔒 JWT - Requires valid JWT token

#### Headers

```text
Content-Type: application/json
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Request Body

```json
{
  "sessionId": "abc-123-def-456"
}
```

**Validation:**

- **sessionId** (string, required): Valid game session ID from `/api/game/create-session`

#### Response 200

When AI successfully joins:

```json
{
  "status": "success",
  "session_id": "abc-123-def-456",
  "message": "AI player joined the game",
  "paddle": "right"
}
```

When AI is already in the session:

```json
{
  "status": "already_playing",
  "session_id": "abc-123-def-456",
  "message": "AI is already in this game"
}
```

#### Error Responses

- **400 Bad Request**: Missing or invalid sessionId

```json
{
  "detail": "sessionId is required"
}
```

- **503 Service Unavailable**: AI model not loaded

```json
{
  "detail": "AI model not loaded"
}
```

#### Notes

- AI joins as **right paddle** player
- Connection established via WebSocket to `/api/game/ws/{sessionId}`
- AI plays asynchronously (non-blocking)
- Uses trained PPO model for decision-making
- **FRAME_SKIP=4**: AI receives state every ~66ms (covers latency and forces planning)
- **Observation Vector** (6 features):
  - Ball X position (pixels)
  - Ball Y position (pixels)
  - Ball velocity X (pixels/frame)
  - Ball velocity Y (pixels/frame)
  - Left paddle Y position (pixels)
  - Right paddle Y position (pixels)
- **Actions** (discrete):
  - 0: Stop paddle
  - 1: Move up
  - 2: Move down

</details>

<details>
  <summary>GET <code>/api/pong-ai/join-game</code></summary>

#### Description

AI player joins a game using query string parameter instead of request body. Same functionality as POST version.

#### Rate Limit

Global rate limit applies (1000/min prod, 10000/min dev)

#### Authentication

🔒 JWT - Requires valid JWT token

#### Query Parameters

- **sessionId** (string, required): Valid game session ID

#### Example Request

```
GET /api/pong-ai/join-game?sessionId=abc-123-def-456
```

#### Response 200

```json
{
  "status": "success",
  "session_id": "abc-123-def-456",
  "message": "AI player joined the game",
  "paddle": "right"
}
```

#### Notes

- GET version internally converts to POST request to AI service
- Useful for simple integration and testing
- Same response as POST /join-game

</details>

### Session Management

<details>
  <summary>GET <code>/api/pong-ai/active-games</code></summary>

#### Description

List all currently active AI game sessions. Returns which games the AI is currently playing in.

#### Rate Limit

Global rate limit applies (1000/min prod, 10000/min dev)

#### Authentication

🔒 JWT - Requires valid JWT token

#### Headers

```text
Cookie: token=<JWT>
X-User-Id: <user_id>       (injected by Gateway)
```

#### Response 200

```json
{
  "active_sessions": ["abc-123-def-456", "xyz-789-uvw-012", "mno-345-pqr-678"],
  "count": 3
}
```

When no games are active:

```json
{
  "active_sessions": [],
  "count": 0
}
```

#### Notes

- Returns list of session IDs currently running AI
- Useful for monitoring and debugging
- Sessions auto-cleanup when game ends
- Tracks active AI player instances

</details>