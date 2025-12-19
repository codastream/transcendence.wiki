**Presentation**: GitHub Action is a continuous integration and continuous delivery platform to automate build, tests and deployment.

In the context of Transcendence project, it is especially helpful for: 
- code quality: automation of linters, compilation and tests on pushed and PR to main
- portability: allows testing in a clean Ubuntu environment

Alternatives : Jenkins

# Setup

## Prerequisites

Our project should define
- Make rules

- Scripts (in `package.json` and to a certain extent separate files). 

```json
  "build": "tsc",
  "lint": "eslint .",
  "test": "vitest",
  "postinstall": "prisma generate",
```

## Configuration

At the project root, in a .yml file
```bash
.github/
└── workflows/
    └── ci.yml
```

## Matrixes

Can execute in parallel a job on different configuration (ex: different Node versions or OS)

## CLI



# Use cases

## Continuous integration workflow

```yaml
name: CI Pipeline

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build-and-test:
    name: Build & Test
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [24.x]

    steps:
      # Check out the repository code = clone it
      - name: Checkout Code
        uses: actions/checkout@v4

      # Setup Node.js environment
      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm' # Automatically caches node_modules

      # Install Dependencies
      # This will also trigger 'npx prisma generate' if defined in postinstall
      # Using ci = clean install from the package-lock.json rather than i
      - name: Install Dependencies
        run: npm ci

      # Linting
      - name: Run Linter
        run: npm run lint

      # Build Project
      - name: Build
        run: npm run build

      # Run Tests
      # Ensure required env vars is set for tests (dummy value for schema validation)
      - name: Run Tests
        env:
          UM_DB_URL: "file:./test.db" 
        run: npm test
```

## Deployment workflow

No attempt yet

## Do's & Don'ts

| ✅ Do | ❌ Don't |
| :--- | :--- |
| Cache dependencies | - |
| Use GitHub Secrets | Commit .env files |
| Always include npx prisma generate before building or testing | - |
| Separate jobs : split linting, building, testing | - |
| Pin action versions on a SHA| Not pin or pin on a tag such as `@v1` |

> [!TIP]
> To get a tag SHA `gh api repos/actions/checkout/commits/v4 --jq .sha`

## Resources

| Type | Ressource | Notes |
| :---: | :--- | :--- |
| 📄 | [Official Docs](https://docs.github.com/en/actions) | - |
| 📄 | [Starter workflow](https://github.com/actions/starter-workflows/blob/main/ci/node.js.yml) | - |
| 📦 | [Official CLI](https://cli.github.com/) | - |
| 📦 | [ACT](https://github.com/nektos/act) | Test workflows locally |
| 💡 | [Good intro](https://blog.stephane-robert.info/docs/pipeline-cicd/github/) | - |
| 💡 | [Sécurité GHA](https://blog.stephane-robert.info/docs/pipeline-cicd/github/securite/) | - |

Legend: 📄 Doc, 📘 Book, 🎥 Video, 💻 GitHub, 📦 Package, 💡 Blog