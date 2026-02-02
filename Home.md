
<img width="337" height="337" alt="image" src="https://github.com/user-attachments/assets/280b102a-dc81-455c-a992-58a3f9d095a4" />

<br />
<br />

> **ft_transcendence** project gives the opportunity to make a custom project, by picking from a range of modules.
> We try to documen
<img width="337" height="337" alt="image" src="https://github.com/user-attachments/assets/280b102a-dc81-455c-a992-58a3f9d095a4" />

<br />
<br />

> **ft_transcendence** project gives the opportunity to make a custom project, by picking from a range of modules.
> We try to documenion

| Category | Pages |
|----------|-------|
| **🏗️ Architecture** | [[Gateway Service]], [[Auth Service]], [[API Documentation]] |
| **🔐 Security** | [[Logging and Error management]], [[OAuth 2.0]], [[Two-factor authentication]] |
| **🌐 Web** | [[Fastify]], [[React]], [[Prisma]], [[WebSockets]], [[Restful API]] |
| **⛓️ Blockchain** | [[Avalanche]], [[Hardhat]], [[Solidity]], [[Open Zeppelin]] |
| **🤖 AI & ML** | [[AI Service]], [[Python]], [[Reinforcement Learning]], [[PPO Algorithm]]
| **🛠️ Dev Tools** | [[TypeScript]], [[Zod]], [[ESLint]], [[Vitest]], [[GitHub Actions]] |

---

# 🏗️ Architecture

## Microservices Overview

The project follows a **microservices architecture** with an **API Gateway pattern** for security and routing:

```
Client → Gateway → [Auth | Users | Game | Blockchain] Services
         ↓                           ↕
      JWT Validation            [AI Service]
      Rate Limiting             (Python/PPO)
      Header Injection
```

### Services

| Service | Port | Description | Documentation |
|---------|------|-------------|---------------|
| **Gateway** | 3000 | API Gateway, JWT validation locale, routage | [[Gateway Service]] |
| **Auth** | 3001 | Authentification, 2FA/TOTP, génération JWT | [[Auth Service]] |
| **Users** | 3002 | Profils utilisateurs, amis, historique matchs | *À documenter* |
| **Game** | 3003 | Jeu Pong, WebSockets en temps réel | *À documenter* |
| **Blockchain** | 3004 | Scores de tournois sur Avalanche | *À documenter* |
| **AI-opponent** | 3005 | Opposant IA (PPO Model) | [[AI Service]]

</body></html>

### Common Service Architecture

Most services follow a **layered architecture** pattern:

```bash
.
├── src/
│   ├── index.ts           # Entry point, Fastify setup
│   ├── controllers/       # HTTP handlers
│   ├── services/          # Business logic
│   ├── routes/            # Route definitions + rate limiting
│   ├── types/             # TypeScript types & DTOs
│   ├── config/            # Environment & logger config
│   ├── utils/             # Constants, validation, helpers
│   └── data/ (optional)   # Database access layer
├── tests/
├── Dockerfile
├── package.json
└── tsconfig.json
```

**Principles:**
- **Separation of concerns**: Routes → Controllers → Services → Data
- **Type safety**: TypeScript + Zod validation
- **Error handling**: Structured logging with Pino
- **Security**: JWT, rate limiting, prepared statements

📖 Read more: [[API Documentation]], [[Logging and Error management]]

---

# 🔐 Security

We address common web security risks:

| Risk | Protection | Implementation |
|------|-----------|----------------|
| **XSS** | HTTP-only cookies | [[Auth Service]] |
| **SQL Injection** | Prepared statements | SQLite, Prisma |
| **CSRF** | SameSite cookies | Auth Service |
| **Brute Force** | Rate limiting | [[Gateway Service]] |
| **JWT Replay** | Short expiration (1h) | Auth Service |
| **Vulnerabilities** | Regular audits | `npm audit` |

### Authentication Flow

1. **Login** → [[Auth Service]] validates credentials
2. **JWT Generation** → Signed with HS256 algorithm
3. **Cookie Storage** → HTTP-only, Secure, SameSite=strict
4. **Gateway Validation** → Local JWT verification (no network call)
5. **Header Injection** → `x-user-id`, `x-user-name`, `x-user-role`
6. **Service Access** → Protected endpoints receive user context

📖 Read more: [[Auth Service]], [[OAuth 2.0]], [[Two-factor authentication]]

---

# 🛠️ Quality & Development Tools

## Static Analysis & Linting
- **TypeScript** → Type safety defined in `tsconfig.json` ([[TypeScript]])
- **ESLint** → Code quality rules ([[ESLint]])
- **Prettier** → Consistent formatting

## Testing
- **Unit Tests** → [[Vitest]]
- **Integration Tests** → Test scripts (`test-auth.sh`, `test-game.sh`)
- **Manual Tests** → `curl` examples in service documentation

## Git Workflow
- **Commit Linting** → Conventional commits
- **Pre-commit Hooks** → [[Husky, Commit lints and git hooks]]
- **CI/CD** → [[GitHub Actions]] (lint, test, build)

---

# 🌐 Web Technologies

## Backend Stack

| Technology | Purpose | Documentation |
|------------|---------|---------------|
| **[[Fastify]]** | High-performance web framework | Routes, plugins, decorators |
| **[[Prisma]]** | Type-safe ORM | Schema, migrations, queries |
| **[[WebSockets]]** | Real-time bidirectional communication | Game state synchronization |
| **[[Restful API]]** | API design principles | HTTP methods, status codes |
| **[[Zod]]** | Schema validation | Request/response validation |

### Key Features
- **JSON Schema Validation** → Automatic request validation with Fastify
- **Rate Limiting** → `@fastify/rate-limit` per endpoint
- **Cookie Management** → `@fastify/cookie` for JWT storage
- **Logging** → Structured logs with Pino (JSON format)

## Frontend Stack

| Technology | Purpose | Documentation |
|------------|---------|---------------|
| **[[React]]** | UI library | Components, hooks, state |
| **[[CSS]]** | Styling | Layout, animations |
| **[[Tailwind]]** | Utility-first CSS framework | Rapid UI development |
| **[[Accessibility]]** | WCAG compliance | Screen readers, keyboard nav |

### Public API
- **OpenAPI/Swagger** → Auto-generated docs at `/documentation`
- **API Structure** → See [[API Documentation]]
- **Endpoint Testing** → Swagger UI on `http://localhost/documentation`

--⛓️ Blockchain Module

## Stack

| Technology | Purpose | Documentation |
|------------|---------|---------------|
| **[[Avalanche]]** | L1 blockchain network | Fast, low-cost transactions |
| **[[Hardhat]]** | Ethereum development environment | Testing, deployment, debugging |
| **[[Solidity]]** | Smart contract language | Contract logic, state management |
| **[[Open Zeppelin]]** | Secure contract library | Battle-tested security standards |

## Use Case: Tournament Scores
- **Smart Contract** → Stores tournament results immutably
- **Integration** → Blockchain service (port 3004)
- **Security** → OpenZeppelin SafeMath, access control
- **Network** → Avalanche C-Chain (EVM compatible)

📖 Read more: [[Avalanche]], [[Hardhat]], [[Solidity]]

--🤖 AI & Machine Learning

## Stack
Technology | Purpose | Documentation
[[Python]] | AI runtime environment | Data processing, model execution
[[Stable Baselines3]] | RL Algorithms (PPO) | Model training & loading
[[Gymnasium]] | Pong Environment | Game simulation for training
[[FastAPI]] | AI Microservice API | Serving the model to Game Service
[[NumPy]] | Data Manipulation | Tensor/Array processing

## Architecture & Integration

[Game Service]  ---(POST state)-->  [AI Service]
     ^                                    |
     |                               (PPO Model)
     |                                    |
     <--(JSON action)---------------------/

## Key Features
-- Algorithm: Proximal Policy Optimization (PPO) optimized for discrete action spaces.
-- Training: Trained on 2M+ steps using PongNoFrameskip-v4 env.
-- Inference: Real-time decision making (<50ms latency) via FastAPI.
-- State: Stateless API; receives game coordinates, returns paddle movement.

---

# 🚀 DevOps & Monitoring

## Logging & Monitoring
- **[[ELK]]** → Elasticsearch, Logstash, Kibana stack
- **Structured Logs** → JSON format with Pino
- **Error Tracking** → Centralized error management
- **Health Checks** → `/health` endpoints on all services

## Infrastructure
- **[[Nginx]]** → Reverse proxy configuration
- **Docker Compose** → Multi-container orchestration
- **Microservices** → Independent deployment & scaling
- **Volume Persistence** → Data persistence across restarts

---

# 📋 Project Modules Implemented

## ✅ Implemented Modules

### User Management (UM)
- ✅ **Basic user management** → Registration, login, profiles
- ✅ **Game statistics** → Match history via Users Service
- ✅ **OAuth 2.0** → Standard authentication flows ([[OAuth 2.0]])
- ✅ **2FA** → TOTP with QR codes ([[Two-factor authentication]])
- 🚧 **Advanced permissions** → Role-based access (USER, ADMIN)

### Game
- ✅ **Pong** → Classic Pong implementation
- ✅ **Remote players** → Real-time multiplayer via WebSockets
- ✅ **Tournament system** → Bracket management + blockchain scores
- 🚧 **Customization** → Game themes, paddle styles

### DevOps
- ✅ **ELK Stack** → Centralized logging
- ✅ **Microservices** → Independent services with API Gateway

### Blockchain
- ✅ **Smart Contracts** → Tournament score storage
- ✅ **Avalanche Integration** → Blockchain connectivity

### Accessibility
- 🚧 **WCAG Compliance** → Keyboard navigation, screen readers

### AI
- 🚧 **AI Opponent** → Intelligent bot player by PPO

### Optional Modules (Choices)
- 📝 **Score display with LEDs** → Not implemented
- 📝 **VR Pong** → Not implemented

---

# 📚 Documentation Index

## By Category

### Architecture & Services
- [[Gateway Service]] → API Gateway, routing, JWT validation
- [[Auth Service]] → Authentication, 2FA, user management
- [[API Documentation]] → OpenAPI/Swagger specs

### Backend Technologies
- [[Fastify]] → Web framework
- [[Prisma]] → ORM
- [[WebSockets]] → Real-time features
- [[Restful API]] → API standards

### Frontend Technologies
- [[React]] → UI library
- [[CSS]] → Styling basics
- [[Tailwind]] → Utility CSS
- [[Accessibility]] → WCAG guidelines

### Core Technologies
- [[TypeScript]] → Language guide
- [[Zod]] → Validation
- [[Nginx]] → Reverse proxy

### Security
- [[Logging and Error management]] → Observability
- [[OAuth 2.0]] → Auth flows
- [[Two-factor authentication]] → TOTP/2FA

### Blockchain
- [[Avalanche]] → Network
- [[Hardhat]] → Development
- [[Solidity]] → Smart contracts
- [[Open Zeppelin]] → Security

AI & Data Science
- [[AI Service]] → API reference & integration guide
- [[Reinforcement Learning]] → Training process & PPO details
- [[Python]] → Environment setup & dependencies

### Dev Tools
- [[ESLint]] → Linting
- [[Vitest]] → Testing
- [[GitHub Actions]] → CI/CD
- [[Husky, Commit lints and git hooks]] → Git hooks
- [[ELK]] → Logging stack

---

## 🆘 Getting Started

1. **Read Architecture** → [[Gateway Service]], [[Auth Service]]
2. **Setup Environment** → Docker Compose setup
3. **Run Services** → `make up` or `docker-compose up`
4. **Access Documentation** → `http://localhost/documentation` (Swagger UI)
5. **Test Endpoints** → Use provided `test-*.sh` scripts

---

**Last Updated**: 02/02/2026