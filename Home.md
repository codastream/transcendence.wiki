
<img width="337" height="337" alt="image" src="https://github.com/user-attachments/assets/280b102a-dc81-455c-a992-58a3f9d095a4" />

<br />
<br />

> ft_transcendence project gives the opportunity to make a custom project, by picking from a range of modules. 
> We try to document here the concepts and lessons learned.

# Languages and generic tools

- [[TypeScript]]
- [[Solidity]] for Blockchain module

- **Embedded Database** with [[Sqlite3]]
- **Schema Validation** with [[Zod]]
- **Bundling** with [[Vite]]

# Architecture

## API documentation

[[Api Documentation]]

## Service common architecture

Most services share a common layered architecture, consisting of

```bash
.
├── src
│   ├── controllers
│   ├── services
│   ├── data (optional)
│   ├── routes
│   ├── types
│   ├── config (optional)
│   └── utils
├── test
├── package.json
├── tsconfig.json
└── Dockerfile
```

## Logs and Error Management
Error management and logging strategies vary by service. However, some common approaches are being implemented to facilitate code readability and app observability.

- [[Logging and Error management]]

---

# Security

Common risks we are addressing are related to
- cross-site scripting (XSS)
- SQL injection
- vulnerable dependencies
- authentication

---

# Quality

## Static Analysis and Linting
- Static analysis options are defined in `tsconfig.json` (see [[TypeScript]]).
- [[ESLint]] offers analysis tools.
- [[Prettier]] helps harmonize formatting.

## Testing
- Unit testing with [[Vitest]]

## Git Hooks and commit lints
- [Husky](https://github.com/codastream/transcendence/wiki/Husky,-Commit-lints-and-git-hooks)

## Continuous Integration
- [[GitHub Actions]]

---

# WEB - Backend framework

- [[Fastify]]

# WEB - Frontend

- [[React]]
- **Styling** with [[CSS]] and [[Tailwind]]

# WEB - Public API

- we tried to build and document using the [[Restful API]] standard
- cf diagram on [[Api Documentation]]
- cf Swagger automated doc on localhost

# WEB - ORM

- [[Prisma]]

# WEB - Real-time features

- [[WebSockets]]

# WEB - Basic user interaction

---

# ACCESS - WCAG Compliance

- We considered [[Accessibility]] while developing frontend, although not aiming at 100% compliance with WCAG

---

# UM - Basic user management

# UM - Game statistics and match history

# UM - Advanced permissions system

# UM - OAuth 2.0

- [[OAuth 2.0]]

# UM - 2FA

- [[Two-factor authentication]]

---

# AI - Opponent

---

# GAME - Pong

# GAME - Remote players

# GAME - Tournament system

# GAME - Customization

---

# DEVOPS - ELK Stak 

- [[ELK]]

# DEVOPS - Backend as microservices

- [[Nginx]] configuration

---

# BLOCKCHAIN

- [[Avalanche]]
- [[Hardhat]]
- [[Solidity]]
- **securing** with [[Open Zeppelin]]

--- 

# CHOICE - Score display with LEDs

# CHOICE - VR Pong

