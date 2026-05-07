# pyboilerplate — Documentation & Skill

This package contains everything you need to start building backend services on the **pyboilerplate** Python framework: full architecture documentation modeled after the .NET reference framework, plus a Claude skill that scaffolds new features in-line with the framework's conventions.

## Contents

```
pyboilerplate/
├── README.md                    ← you are here
├── docs/                        ← framework documentation (18 files)
│   ├── 01-overview.md
│   ├── 02-project-setup.md
│   ├── 03-domain-layer.md
│   ├── 04-infrastructure-layer.md
│   ├── 05-application-layer.md
│   ├── 06-api-layer.md
│   ├── 07-dependency-injection.md
│   ├── 08-authentication-authorization.md
│   ├── 09-middleware-pipeline.md
│   ├── 10-configuration.md
│   ├── 11-database-seeding.md
│   ├── 12-external-connections.md
│   ├── 13-request-response-patterns.md
│   ├── 14-validation.md
│   ├── 15-error-handling.md
│   ├── 16-query-builder.md
│   ├── 17-step-by-step-guide.md
│   └── 18-naming-conventions.md
└── skill/
    └── pyboilerplate/
        └── SKILL.md             ← Claude skill for scaffolding features
```

## What is pyboilerplate?

A Python backend boilerplate built on:

- **FastAPI** (async web framework)
- **SQLAlchemy 2.0** + asyncpg (ORM)
- **Pydantic v2** + `pydantic-settings` (validation + config)
- **Alembic** (migrations)
- **Redis** (cache + RBAC permissions)
- **JWT + Keycloak** (auth)
- **dependency-injector** (DI container)

It enforces **Clean Architecture** with four layers — Domain, Infrastructure, Application, API — and ships with cross-cutting `shared/` packages for auth, exceptions, query building, request/response standardization, and connection management.

## How to use this package

### 1. Read the docs

Start at [`docs/01-overview.md`](docs/01-overview.md). It links to every other document. For the fast path, go to [`docs/17-step-by-step-guide.md`](docs/17-step-by-step-guide.md), which walks through adding a complete CRUD feature end-to-end.

### 2. Install the skill

To use the skill with Claude (Claude Code, claude.ai with skills enabled, or via the API):

1. Copy the `skill/pyboilerplate/` directory into your skills location.
   - For Claude Code: `~/.claude/skills/pyboilerplate/`
   - For project-specific skills: `<project>/skills/pyboilerplate/` (alongside the docs)
2. Place the `docs/` folder somewhere Claude can read it (the SKILL.md references `docs/01-overview.md` etc. as supporting material).

The skill will trigger automatically when you ask Claude to do anything related to the framework — adding entities, scaffolding services, wiring DI, raising the right exceptions, etc.

### 3. Bootstrap your project

Once you've created the boilerplate code that the docs describe, clone it for each new project and follow `docs/02-project-setup.md` for env setup, migrations, and lifespan wiring.

## Recommended next steps

The documentation describes the framework conceptually but doesn't include the actual `pyboilerplate.shared.*` package source. To make this fully usable you'll want to:

1. **Implement `pyboilerplate.shared`** as a separate distributable package containing:
   - `common/` — `BaseEntity`, `BaseRepository`, `BaseCrudService`, `UnitOfWork`, `UserContext`
   - `auth/` — `JwtService`, Keycloak client, dependencies (`require_permission`, `set_page`, `private_scope`, `current_user_*`)
   - `exceptions/` — `BaseAppException` hierarchy + handlers
   - `query_builder/` — `ExpressionBuilder` + `QueryBuilder`
   - `connections/` — `PostgresManager`, `RedisManager`
   - `request_response/` — `BaseRequest`, `BaseResponse`, `PaginationQuery`, `ItemCountResponse`, `response_helper`
   - `validation/` — security/format Pydantic validators
   - `config/` — `Settings` Pydantic model
2. **Create a starter project template** that wires `bootstrap.py`, `main.py`, and one example feature (Example or Product) end-to-end so new projects can `git clone` and go.
3. **Add a CLI scaffolder** (e.g., `pybp new-feature product`) that generates the 13 files from the step-by-step guide automatically.

When you're ready for any of those, the skill in this package will help Claude generate code that matches the framework exactly.
