# Database schemas

## `auth.db`

```mermaid
erDiagram
    users {
        INTEGER id PK "AUTOINCREMENT"
        TEXT username "UNIQUE"
        TEXT email "UNIQUE"
        TEXT password
        TEXT role "DEFAULT 'user'"
        INTEGER is_2fa_enabled "DEFAULT 0"
        TEXT totp_secret
        TEXT google_id "UNIQUE"
        TEXT school42_id "UNIQUE"
        TEXT oauth_email
        TEXT avatar_url
        DATETIME created_at "DEFAULT CURRENT_TIMESTAMP"
    }
    
    login_tokens {
        TEXT token PK
        INTEGER user_id FK
        DATETIME expires_at
    }
    
    login_token_attempts {
        TEXT token PK,FK "REFERENCES login_tokens(token)"
        INTEGER attempts "DEFAULT 0"
    }
    
    totp_setup_secrets {
        TEXT token PK
        INTEGER user_id FK
        TEXT secret
        DATETIME expires_at
    }

    users ||--o{ login_tokens : "has"
    users ||--o{ totp_setup_secrets : "has"
    login_tokens ||--o| login_token_attempts : "tracks"
```

## `um.db`

```mermaid
erDiagram
    UserProfile {
        Int id PK "autoincrement"
        Int authId "UNIQUE (Soft FK to auth.users.id)"
        DateTime createdAt "default(now())"
        String username "UNIQUE"
        String avatarUrl "nullable"
    }
    
    Friendship {
        Int id PK "autoincrement"
        DateTime createdAt "default(now())"
        String nicknameRequester "nullable"
        String nicknameReceiver "nullable"
        String status
        Int requesterId FK "REFERENCES UserProfile.authId"
        Int receiverId FK "REFERENCES UserProfile.authId"
    }

    UserProfile ||--o{ Friendship : "requested (requesterId)"
    UserProfile ||--o{ Friendship : "received (receiverId)"
```

## `game.bb`

```mermaid
erDiagram
    player {
        INTEGER id PK
        TEXT username
        TEXT avatar
        INTEGER updated_at
    }
    
    tournament {
        INTEGER id PK "AUTOINCREMENT"
        INTEGER creator_id FK
        TEXT status "DEFAULT 'PENDING'"
        INTEGER created_at
    }
    
    tournament_player {
        INTEGER tournament_id PK,FK
        INTEGER player_id PK,FK
        INTEGER final_position
        INTEGER slot
    }
    
    match {
        INTEGER id PK "AUTOINCREMENT"
        INTEGER tournament_id FK "nullable"
        INTEGER player1 FK
        INTEGER player2 FK
        TEXT sessionId "nullable"
        INTEGER score_player1 "DEFAULT 0"
        INTEGER score_player2 "DEFAULT 0"
        INTEGER winner_id FK "nullable"
        TEXT round "nullable"
        INTEGER created_at
    }

    player ||--o{ tournament : "creates"
    tournament ||--o{ tournament_player : "includes"
    player ||--o{ tournament_player : "participates in"
    tournament ||--o{ match : "contains"
    player ||--o{ match : "plays as p1 / p2 / winner"
```

## `blockchain.db`

```mermaid
erDiagram
    snapshot {
        INTEGER id PK "AUTOINCREMENT"
        TEXT tx_hash "UNIQUE"
        TEXT snapshot_hash "UNIQUE"
        INTEGER block_timestamp
        INTEGER tour_id "UNIQUE (Soft FK to game.tournament.id)"
        INTEGER player1
        INTEGER player2
        INTEGER player3
        INTEGER player4
        INTEGER block_number
        TEXT verify_status "DEFAULT 'PENDING'"
        INTEGER verified_at
    }
```