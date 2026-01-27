# Gateway Service

La Gateway est le point d'entrée unique (single entry point) de l'architecture microservices. Elle gère la sécurité, le routage, la validation JWT, et l'ajout automatique des headers d'identité pour les services internes.

## 📋 Table des matières

- [Vue d'ensemble](#vue-densemble)
- [Architecture](#architecture)
- [Technologies utilisées](#technologies-utilisées)
- [Configuration](#configuration)
- [Structure du projet](#structure-du-projet)
- [Fonctionnalités](#fonctionnalités)
- [Routage](#routage)
- [Authentification JWT](#authentification-jwt)
- [Proxy vers les services](#proxy-vers-les-services)
- [Sécurité](#sécurité)
- [WebSockets](#websockets)
- [Tests et validation](#tests-et-validation)

---

## Vue d'ensemble

### Principe de la Gateway

La Gateway agit comme un **reverse proxy intelligent** :

```
Client (Browser) → Gateway → Services internes (auth, users, game, blockchain)
                     ↓
                  Validation JWT
                  Rate limiting
                  Logging
                  Headers d'identité
```

### Responsabilités

✅ **Ce que fait la Gateway** :
- Validation des JWT (pour routes `/api`)
- Ajout des headers `x-user-id`, `x-user-name`, `x-user-role`
- Routage vers les services appropriés
- Rate limiting global
- Gestion CORS
- Logging centralisé
- Propagation des cookies (notamment `Set-Cookie`)
- Support WebSockets

❌ **Ce que la Gateway ne fait PAS** :
- Logique métier
- Accès direct à la base de données
- Modification des données

---

## Architecture

### Pattern API Gateway

```mermaid
graph LR
    A[Client/Browser] -->|HTTP/WS| B[Gateway :80/443]
    B -->|JWT valide| C[Auth Service :3001]
    B -->|JWT valide| D[Users Service :3002]
    B -->|JWT valide| E[Game Service :3003]
    B -->|JWT valide| F[Blockchain Service :3004]

    B -->|Extrait JWT| G[JWT Payload]
    G -->|Ajoute headers| C
    G -->|Ajoute headers| D
    G -->|Ajoute headers| E
    G -->|Ajoute headers| F
```

### Flux de requête

#### 1. Requête publique (`/health`, `/help`)
```
Client → Gateway → Réponse directe
```

#### 2. Requête protégée (`/api/users/me`)
```
Client → Gateway → Validation JWT → Ajout headers → Users Service → Réponse
         ↓ (si JWT invalide)
         401 Unauthorized
```

---

## Technologies utilisées

| Technologie | Usage | Documentation |
|-------------|-------|---------------|
| **Fastify** | Framework web | [[Fastify]] |
| **TypeScript** | Typage statique | [[TypeScript]] |
| **@fastify/jwt** | Validation JWT | [GitHub](https://github.com/fastify/fastify-jwt) |
| **@fastify/cookie** | Gestion cookies | [GitHub](https://github.com/fastify/fastify-cookie) |
| **@fastify/cors** | Configuration CORS | [GitHub](https://github.com/fastify/fastify-cors) |
| **@fastify/rate-limit** | Protection anti-abus | [GitHub](https://github.com/fastify/fastify-rate-limit) |
| **@fastify/websocket** | Support WebSockets | [GitHub](https://github.com/fastify/fastify-websocket) |
| **@fastify/http-proxy** | Proxy HTTP | [GitHub](https://github.com/fastify/fastify-http-proxy) |

---

## Configuration

### Variables d'environnement

Fichier : `srcs/.env.gateway`

```bash
# Port d'écoute
PORT=3000

# Secret JWT (DOIT être identique au service Auth)
JWT_SECRET=your-super-secret-key-here-min-32-chars

# Environnement
NODE_ENV=production  # ou development

# URLs des services internes (Docker Compose)
AUTH_SERVICE_URL=http://auth:3001
USERS_SERVICE_URL=http://users:3002
GAME_SERVICE_URL=http://game:3003
BLOCKCHAIN_SERVICE_URL=http://blockchain:3004
```

⚠️ **IMPORTANT** :
- Le `JWT_SECRET` **DOIT** être identique à celui du service Auth
- Les URLs internes utilisent les noms de service Docker Compose

---

## Structure du projet

```
srcs/gateway/
├── src/
│   ├── index.ts                    # Point d'entrée, configuration Fastify
│   ├── controllers/
│   │   ├── auth.controller.ts      # Proxy vers Auth service
│   │   ├── um.controller.ts        # Proxy vers Users service
│   │   ├── game.controller.ts      # Proxy vers Game service
│   │   ├── block.controller.ts     # Proxy vers Blockchain service
│   │   ├── gateway.controller.ts   # Routes gateway (/, /help)
│   │   └── health.controller.ts    # Health checks
│   ├── routes/
│   │   ├── gateway.routes.ts       # Enregistrement des routes
│   │   └── health.routes.ts        # Routes de santé
│   ├── types/
│   │   ├── types.d.ts              # Types globaux
│   │   └── params.types.ts         # Types de paramètres
│   └── utils/
│       ├── proxy.ts                # Utilitaire de proxy
│       ├── jwt.service.ts          # Validation JWT locale
│       ├── logger.ts               # Configuration logs
│       └── constants.ts            # Constantes (routes publiques, etc.)
├── Dockerfile
├── package.json
└── tsconfig.json
```

---

## Fonctionnalités

### 1. Validation JWT automatique

Pour toutes les routes `/api/*` (sauf les routes publiques), la Gateway :
1. Extrait le token du cookie `token`
2. Valide la signature avec `JWT_SECRET`
3. Vérifie l'expiration
4. Attache les données utilisateur à `request.user`

```typescript
// Hook onRequest dans index.ts
app.addHook('onRequest', async (request, reply) => {
  const url = request.url;

  // Routes non /api : pas de validation
  if (!url.startsWith('/api')) return;

  // Routes publiques : pas de validation
  if (PUBLIC_ROUTES.includes(url)) return;

  // Validation JWT
  const verification = verifyRequestJWT(app, request);

  if (!verification.valid) {
    return reply.code(401).send({
      error: {
        message: verification.errorMessage || 'Unauthorized',
        code: verification.errorCode
      }
    });
  }

  // Attache l'utilisateur à la requête
  request.user = verification.user;
});
```

### 2. Ajout des headers d'identité

La Gateway ajoute automatiquement ces headers lors des appels aux services internes :

| Header | Description | Exemple |
|--------|-------------|---------|
| `x-user-id` | ID unique de l'utilisateur | `123` |
| `x-user-name` | Nom d'utilisateur | `alice` |
| `x-user-role` | Rôle de l'utilisateur | `USER` ou `ADMIN` |
| `cookie` | Cookie original (avec JWT) | `token=eyJhbGc...` |

**Implémentation** :

```typescript
// Décorateur fetchInternal
app.decorate('fetchInternal', async (request, url, init = {}) => {
  const userName = request.user?.username || '';
  const userId = request.user?.sub || request.user?.id || '';
  const userRole = request.user?.role || 'USER';

  const headers = {
    ...init.headers,
    'x-user-name': userName,
    'x-user-id': String(userId),
    'x-user-role': userRole,
    'cookie': request.headers?.cookie || '',
  };

  return fetch(url, { ...init, headers });
});
```

### 3. Propagation des cookies

Lorsqu'un service interne (ex: Auth) retourne un `Set-Cookie`, la Gateway le propage automatiquement au client.

```typescript
// Dans proxyRequest (utils/proxy.ts)
export async function proxyRequest(
  app: FastifyInstance,
  request: FastifyRequest,
  reply: FastifyReply,
  targetUrl: string
) {
  const response = await app.fetchInternal(request, targetUrl, {
    method: request.method,
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify(request.body)
  });

  // Propager Set-Cookie
  const setCookie = response.headers.get('set-cookie');
  if (setCookie) {
    reply.header('set-cookie', setCookie);
  }

  const data = await response.json();
  return reply.code(response.status).send(data);
}
```

### 4. Rate Limiting global

Protection contre les abus :

```typescript
app.register(fastifyRateLimit, {
  max: 100,              // 100 requêtes max
  timeWindow: '1 minute', // Par minute
  keyGenerator: (request) => request.ip || 'unknown',
  errorResponseBuilder: (req, context) => ({
    error: {
      message: 'Too many requests, please try again later',
      code: 'RATE_LIMIT_EXCEEDED',
      retryAfter: context.after
    }
  })
});
```

### 5. Logging centralisé

Tous les événements sont loggés avec un format structuré :

- Requêtes entrantes (method, url, user)
- Réponses (status, duration)
- Authentifications réussies/échouées
- Erreurs

Voir [[Logging and Error management]] pour plus de détails.

---

## Routage

### Routes publiques (sans JWT)

```typescript
GET  /              # Message de bienvenue
GET  /help          # Aide sur les endpoints
GET  /health        # Health check
```

### Routes authentifiées (nécessitent JWT)

#### Auth Service (`/api/auth`)

```typescript
POST   /api/auth/login              # Connexion
POST   /api/auth/register           # Inscription
POST   /api/auth/logout             # Déconnexion
GET    /api/auth/me                 # Infos utilisateur connecté
POST   /api/auth/2fa/setup          # Configurer 2FA
POST   /api/auth/2fa/verify-setup   # Valider 2FA
POST   /api/auth/2fa/verify         # Code 2FA au login
POST   /api/auth/2fa/disable        # Désactiver 2FA
```

#### Users Service (`/api/users`)

```typescript
GET    /api/users/me                # Profil utilisateur
PUT    /api/users/me                # Modifier profil
GET    /api/users/:id               # Voir un utilisateur
GET    /api/users/:id/friends       # Amis d'un utilisateur
POST   /api/users/:id/friends       # Ajouter un ami
DELETE /api/users/:id/friends/:friendId  # Retirer un ami
GET    /api/users/:id/history       # Historique de parties
```

#### Game Service (`/api/game`)

```typescript
WS     /api/game/ws                 # WebSocket Pong
GET    /api/game/state              # État du jeu
POST   /api/game/start              # Démarrer une partie
POST   /api/game/move               # Mouvement de paddle
```

#### Blockchain Service (`/api/block`)

```typescript
GET    /api/block/tournaments       # Liste des tournois
POST   /api/block/tournaments       # Créer un tournoi
GET    /api/block/tournaments/:id   # Détails tournoi
POST   /api/block/tournaments/:id/scores  # Enregistrer scores
```

### Configuration des routes

Fichier : `src/routes/gateway.routes.ts`

```typescript
export async function apiRoutes(app: FastifyInstance) {
  app.register(registerAuthRoutes, { prefix: '/auth' });
  app.register(registerUsersRoutes, { prefix: '/users' });
  app.register(registerGameRoutes, { prefix: '/game' });
  app.register(registerBlockRoutes, { prefix: '/block' });
}

export async function publicRoutes(app: FastifyInstance) {
  app.register(healthRoutes);
  app.get('/', { config: { isPublic: true } }, rootHandler);
  app.get('/help', { config: { isPublic: true } }, helpHandler);
}
```

---

## Authentification JWT

### Validation locale

La Gateway valide les JWT **localement** (pas d'appel au service Auth) pour des raisons de performance.

**Service** : `src/utils/jwt.service.ts`

```typescript
export function verifyRequestJWT(
  app: FastifyInstance,
  request: FastifyRequest
): JWTVerification {
  try {
    // 1. Extraire le token du cookie
    const token = request.cookies?.token;
    if (!token) {
      return {
        valid: false,
        errorCode: 'MISSING_TOKEN',
        errorMessage: 'No token provided'
      };
    }

    // 2. Décoder et valider avec fastify-jwt
    const decoded = app.jwt.verify(token) as UserPayload;

    // 3. Vérifier les champs requis
    if (!decoded.sub || !decoded.username) {
      return {
        valid: false,
        errorCode: 'INVALID_TOKEN',
        errorMessage: 'Token payload is incomplete'
      };
    }

    return {
      valid: true,
      user: decoded
    };

  } catch (error) {
    return {
      valid: false,
      errorCode: 'INVALID_TOKEN',
      errorMessage: error.message
    };
  }
}
```

### Format du payload

```typescript
interface UserPayload {
  sub: number;        // User ID
  username: string;   // Nom d'utilisateur
  role: string;       // USER ou ADMIN
  iat: number;        // Issued at
  exp: number;        // Expiration
}
```

---

## Proxy vers les services

### Pattern de proxy

Chaque controller implémente un pattern similaire pour proxyfier vers un service :

**Exemple** : `src/controllers/auth.controller.ts`

```typescript
import { FastifyInstance } from 'fastify';
import { proxyRequest } from '../utils/proxy.js';

const AUTH_SERVICE = 'http://auth:3001';

export async function registerAuthRoutes(app: FastifyInstance) {
  // Login
  app.post('/login', async (request, reply) => {
    return proxyRequest(app, request, reply, `${AUTH_SERVICE}/login`);
  });

  // Me
  app.get('/me', async (request, reply) => {
    return proxyRequest(app, request, reply, `${AUTH_SERVICE}/me`);
  });

  // ... autres routes
}
```

### Utilitaire proxyRequest

**Fichier** : `src/utils/proxy.ts`

```typescript
export async function proxyRequest(
  app: FastifyInstance,
  request: FastifyRequest,
  reply: FastifyReply,
  targetUrl: string
): Promise<void> {
  try {
    // 1. Appeler le service avec fetchInternal (ajoute les headers)
    const response = await app.fetchInternal(request, targetUrl, {
      method: request.method,
      headers: {
        'content-type': request.headers['content-type'] || 'application/json'
      },
      body: request.method !== 'GET' && request.method !== 'HEAD'
        ? JSON.stringify(request.body)
        : undefined
    });

    // 2. Propager les headers de réponse
    const setCookie = response.headers.get('set-cookie');
    if (setCookie) {
      reply.header('set-cookie', setCookie);
    }

    // 3. Parser et retourner la réponse
    const data = await response.json();
    reply.code(response.status).send(data);

  } catch (error) {
    request.log.error({
      event: 'PROXY_ERROR',
      targetUrl,
      error: error.message
    });

    reply.code(500).send({
      error: {
        message: 'Service temporarily unavailable',
        code: 'SERVICE_ERROR'
      }
    });
  }
}
```

---

## Sécurité

### Headers de sécurité

```typescript
// À ajouter dans index.ts (roadmap)
app.register(helmet, {
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", 'data:', 'https:']
    }
  }
});
```

### CORS

```typescript
app.register(fastifyCors, {
  origin: [
    'http://localhost:80',    // Dev
    'https://localhost:443'   // Production
  ],
  credentials: true  // Important pour les cookies
});
```

### Protection contre les attaques courantes

| Attaque | Protection | Implémentation |
|---------|-----------|----------------|
| **JWT Replay** | Expiration courte (1h) | ✅ Service Auth |
| **CSRF** | SameSite cookies | ✅ Service Auth |
| **XSS** | HTTP-only cookies | ✅ Service Auth |
| **Brute Force** | Rate limiting | ✅ Gateway + Auth |
| **DDoS** | Rate limiting global | ✅ Gateway |
| **SQL Injection** | N/A (pas de DB) | ✅ Services internes |

### Routes publiques

**Configuration** : `src/utils/constants.ts`

```typescript
export const GATEWAY_CONFIG = {
  PUBLIC_ROUTES: [
    '/api/auth/login',
    '/api/auth/register',
    '/health'
  ],
  RATE_LIMIT: {
    GLOBAL: {
      max: 100,
      timeWindow: '1 minute'
    }
  }
};
```

---

## WebSockets

La Gateway supporte les WebSockets pour le jeu Pong.

### Configuration

```typescript
import websocketPlugin from '@fastify/websocket';

app.register(websocketPlugin);
```

### Proxy WebSocket

**Exemple** : `src/controllers/game.controller.ts`

```typescript
export async function registerGameRoutes(app: FastifyInstance) {
  app.get('/ws', { websocket: true }, async (connection, request) => {
    // Validation JWT
    const verification = verifyRequestJWT(app, request);

    if (!verification.valid) {
      connection.socket.close(1008, 'Unauthorized');
      return;
    }

    // Connexion au service game
    const gameWs = new WebSocket('ws://game:3003/ws', {
      headers: {
        'x-user-id': String(verification.user.sub),
        'x-user-name': verification.user.username
      }
    });

    // Proxy bidirectionnel
    connection.socket.on('message', (msg) => {
      gameWs.send(msg);
    });

    gameWs.on('message', (msg) => {
      connection.socket.send(msg);
    });

    // Gestion des déconnexions
    connection.socket.on('close', () => gameWs.close());
    gameWs.on('close', () => connection.socket.close());
  });
}
```

---

## Tests et validation

### Tests manuels

#### 1. Health check
```bash
curl http://localhost/health
```

#### 2. Login via gateway
```bash
curl -i -X POST http://localhost/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"password123"}' \
  -c cookies.txt
```

#### 3. Appel protégé
```bash
curl -i http://localhost/api/users/me -b cookies.txt
```

#### 4. Vérifier les headers transmis

Côté service interne (ex: Users), logger les headers reçus :

```typescript
app.addHook('onRequest', async (request) => {
  console.log('Headers reçus:', {
    userId: request.headers['x-user-id'],
    userName: request.headers['x-user-name'],
    userRole: request.headers['x-user-role']
  });
});
```

### Validation du JWT

```bash
# Token invalide
curl -i http://localhost/api/users/me \
  -H "Cookie: token=invalid_token"

# Réponse attendue : 401 Unauthorized
```

### Tests cross-service

Script : `test-auth-cross.sh`

```bash
#!/bin/bash
# Test : Register → Login → Me via Gateway

# 1. Register
curl -X POST http://localhost/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"test","email":"test@test.com","password":"test123"}' \
  -c cookies.txt

# 2. Login
curl -X POST http://localhost/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"test","password":"test123"}' \
  -b cookies.txt -c cookies.txt

# 3. Me
curl http://localhost/api/users/me -b cookies.txt

# 4. Cleanup
rm cookies.txt
```

---

## Architecture Docker

### Configuration Docker Compose

```yaml
gateway:
  build:
    context: ./gateway
    dockerfile: Dockerfile.dev
  ports:
    - "3000:3000"
  environment:
    - JWT_SECRET=${JWT_SECRET}
    - NODE_ENV=development
  depends_on:
    - auth
    - users
    - game
    - blockchain
  networks:
    - transcendence-net
```

### Communication inter-services

Les services communiquent via le réseau Docker interne :

```
Gateway (3000)
  ↓
Auth (auth:3001) - Nom d'hôte Docker
Users (users:3002)
Game (game:3003)
Blockchain (blockchain:3004)
```

**Important** : Utiliser les noms de service Docker, **pas** `localhost`.

---

## Logs et monitoring

### Format des logs

```json
{
  "level": 30,
  "time": 1640000000000,
  "event": "REQUEST_START",
  "method": "GET",
  "url": "/api/users/me",
  "user": "alice",
  "ip": "172.18.0.1"
}
```

### Événements loggés

- `REQUEST_START` : Début de requête
- `REQUEST_END` : Fin de requête (avec status)
- `AUTH_SUCCESS` : JWT validé
- `AUTH_FAILURE` : JWT invalide
- `PROXY_ERROR` : Erreur lors du proxy
- `RATE_LIMIT_EXCEEDED` : Limite dépassée

### Debugging

```bash
# Logs en temps réel
docker logs -f gateway

# Logs avec niveau debug
docker exec gateway sh -c "LOG_LEVEL=debug node dist/index.js"
```

---

## Roadmap

### À implémenter

- [ ] **Circuit breaker** : Gérer les services indisponibles
- [ ] **Load balancing** : Plusieurs instances d'un service
- [ ] **Request timeout** : Timeout pour les appels internes
- [ ] **Retry logic** : Réessayer en cas d'échec temporaire
- [ ] **Request tracing** : Trace ID pour suivre les requêtes
- [ ] **Metrics** : Prometheus, Grafana
- [ ] **Caching** : Redis pour les réponses fréquentes
- [ ] **GraphQL Gateway** : Support GraphQL

---

## Ressources

### Documentation officielle

- [API Gateway Pattern](https://microservices.io/patterns/apigateway.html)
- [Fastify Proxy Plugin](https://github.com/fastify/fastify-http-proxy)
- [JWT Best Practices](https://datatracker.ietf.org/doc/html/rfc8725)

### Liens internes

- [[Auth Service]] - Service d'authentification
- [[API Documentation]] - Documentation complète de l'API
- [[Fastify]] - Guide Fastify du projet
- [[Logging and Error management]] - Gestion des logs

---

## Guide pour les développeurs

### Ajouter une nouvelle route

1. **Créer le controller** dans `src/controllers/`

```typescript
// src/controllers/new.controller.ts
import { FastifyInstance } from 'fastify';
import { proxyRequest } from '../utils/proxy.js';

const NEW_SERVICE = 'http://new-service:3005';

export async function registerNewRoutes(app: FastifyInstance) {
  app.get('/endpoint', async (request, reply) => {
    return proxyRequest(app, request, reply, `${NEW_SERVICE}/endpoint`);
  });
}
```

2. **Enregistrer dans les routes** (`src/routes/gateway.routes.ts`)

```typescript
import { registerNewRoutes } from '../controllers/new.controller.js';

export async function apiRoutes(app: FastifyInstance) {
  // ... autres routes
  app.register(registerNewRoutes, { prefix: '/new' });
}
```

3. **Tester**

```bash
curl http://localhost/api/new/endpoint -b cookies.txt
```

### Déclarer une route publique

Dans `src/utils/constants.ts` :

```typescript
export const GATEWAY_CONFIG = {
  PUBLIC_ROUTES: [
    '/api/auth/login',
    '/api/auth/register',
    '/api/new/public-endpoint'  // Nouvelle route publique
  ]
};
```

---

## Troubleshooting

### Problème : 401 Unauthorized sur toutes les requêtes

**Causes possibles** :
1. JWT_SECRET différent entre Auth et Gateway
2. Token expiré
3. Cookie non envoyé

**Solution** :
```bash
# Vérifier les variables d'env
docker exec gateway env | grep JWT_SECRET
docker exec auth env | grep JWT_SECRET

# Doivent être identiques !

# Tester avec un nouveau login
curl -X POST http://localhost/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}' \
  -c cookies.txt -v
```

### Problème : Service unavailable

**Causes** :
1. Service interne down
2. URL de service incorrecte
3. Réseau Docker mal configuré

**Solution** :
```bash
# Vérifier que les services sont up
docker ps

# Tester la connectivité
docker exec gateway ping auth -c 1

# Vérifier les logs du service cible
docker logs auth
```

### Problème : Headers d'identité non reçus

**Solution** : Vérifier que `fetchInternal` est utilisé dans `proxyRequest`.

```typescript
// Bon ✅
const response = await app.fetchInternal(request, targetUrl, {...});

// Mauvais ❌ (pas de headers ajoutés)
const response = await fetch(targetUrl, {...});
```

---

## Contact et support

Pour toute question :
1. Consultez les logs : `docker logs gateway`
2. Vérifiez la configuration : `srcs/.env.gateway`
3. Lisez la documentation : `docs/gateway-guide.md`
4. Ouvrez une issue GitHub si nécessaire
