# REST API Documentation

This could serve as internal documentation.
OpenAPI documentation would document external endpoints, with more details

## Overview
```mermaid
graph TB
    classDef readyext stroke:#28a745,stroke-width:3px,fill:#d4edda,color:#000
    classDef plannedext stroke:#ffc107,stroke-width:3px,fill:#fff3cd,color:#000
    classDef readyint stroke:#28a745,stroke-width:3px,stroke-dasharray:5 5,fill:#6c757d,color:#fff
    classDef plannedint stroke:#ffc107,stroke-width:3px,stroke-dasharray:5 5,fill:#495057,color:#fff

    subgraph Legend
        L1[🟢 Ready External]:::readyext
        L2[🟡 Planned External]:::plannedext
        L3[🟢 Ready Internal]:::readyint
        L4[🟡 Planned Internal]:::plannedint
    end

    subgraph Auth API
        I[POST /api/auth/register]:::readyext
        J[POST /api/auth/login]:::readyext
    end

    subgraph Users API
        A[GET /api/users/:username]:::readyext
        B[GET /api/users/:id]:::readyext
        C[POST /users/]:::readyint
    end
    
    subgraph Friends API
        D[GET /api/users/friends/]:::readyext
        E[POST /api/users/friends/]:::readyext
        F[PATCH /api/users/friends/:id/nickname]:::readyext
        G[PATCH /api/users/friends/:id/status]:::readyext
        H[DELETE /api/users/friends/:id]:::readyext
    end
```

## Endpoints

cf [[OpenAPI]] for RESTful specs

### Auth

### Profile

>[!WARNING]
>Returned `id` is the `authId` in DB. `users/` prefix should perhaps be changed to `users/profiles`

<details>
<summary><b>GET</b> /api/users/:username</summary>

**Description:** Retrieve user by username

**Parameters:**
- `username` (path) - User's username

**Response:** `200 OK`
```json
{
  "id": 123,
  "username": "johndoe",
  "email": "john@example.com",
  "avatarUrl": "default.png"
}
```
</details>

<details>

<summary><b>POST</b> /users/</summary>

**Description:** Add a profile

**Request Body:**
```json
{
  "id": 456,
  "username": "toto",
  "email": "toto@mail.com"
}
```

**Response:** `201 Created`
</details>

## Friends

</details>

<details>
<summary><b>POST</b> /api/users/friends</summary>

**Description:** Add a friend

**Request Body:**
```json
{
  "id": 456
}
```

**Response:** `201 Created`
</details>
