# Configuration

## Introduction

Configuration is managed through `pydantic-settings`, which loads values from environment variables and `.env` files in priority order. Sensitive values (passwords, keys) are resolved at runtime through the secret manager (HashiCorp Vault by default).

This is the Python equivalent of `appsettings.json` + `IOptions<T>` in dotnet.

---

## Settings Hierarchy

```
Settings
├── app                  AppSettings (name, code, version, environment)
├── database
│   ├── postgresql       PostgresqlSettings
│   └── redis            RedisSettings
├── jwt                  JwtSettings
├── keycloak             KeycloakSettings
├── cors                 CorsSettings
├── secret               SecretManagerSettings (provider, vault address)
└── logging              LoggingSettings
```

---

## Settings Classes

```python
# pyboilerplate/shared/config/settings.py
from functools import lru_cache
from typing import Literal

from pydantic import Field, computed_field
from pydantic_settings import BaseSettings, SettingsConfigDict


class PostgresqlSettings(BaseSettings):
    host: str = "localhost"
    port: int = 5432
    database: str = ""
    username: str = ""
    password: str = ""
    min_pool_size: int = 5
    max_pool_size: int = 50
    connection_timeout: int = 30
    echo: bool = False

    @computed_field  # type: ignore[prop-decorator]
    @property
    def connection_string(self) -> str:
        return (
            f"postgresql+asyncpg://{self.username}:{self.password}"
            f"@{self.host}:{self.port}/{self.database}"
        )


class RedisSettings(BaseSettings):
    server: str = "localhost"
    port: int = 6379
    password: str = ""
    database: int = 0
    ssl: bool = False

    @computed_field  # type: ignore[prop-decorator]
    @property
    def connection_string(self) -> str:
        scheme = "rediss" if self.ssl else "redis"
        auth = f":{self.password}@" if self.password else ""
        return f"{scheme}://{auth}{self.server}:{self.port}/{self.database}"


class DatabaseSettings(BaseSettings):
    postgresql: PostgresqlSettings = Field(default_factory=PostgresqlSettings)
    redis: RedisSettings = Field(default_factory=RedisSettings)


class JwtSettings(BaseSettings):
    secret_key: str = ""
    issuer: str = ""
    audience: str = ""
    expires_in_hours: int = 8


class KeycloakSettings(BaseSettings):
    base_url: str = ""
    realm: str = ""
    client_id: str = ""
    client_secret: str = ""
    redirect_uris: dict[str, str] = Field(default_factory=dict)


class CorsSettings(BaseSettings):
    origins: list[str] = Field(default_factory=lambda: ["*"])


class SecretManagerSettings(BaseSettings):
    provider: Literal["", "vault"] = ""
    vault_address: str = ""
    vault_token: str = ""
    secret_name: str = ""


class LoggingSettings(BaseSettings):
    level: Literal["DEBUG", "INFO", "WARNING", "ERROR"] = "INFO"
    format: Literal["json", "text"] = "json"


class AppSettings(BaseSettings):
    name: str = "pyboilerplate"
    code: str = "000"
    version: str = "0.1.0"
    environment: Literal["development", "staging", "production"] = "development"


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env.development",
        env_file_encoding="utf-8",
        env_nested_delimiter="__",
        extra="ignore",
    )

    app: AppSettings = Field(default_factory=AppSettings)
    database: DatabaseSettings = Field(default_factory=DatabaseSettings)
    jwt: JwtSettings = Field(default_factory=JwtSettings)
    keycloak: KeycloakSettings = Field(default_factory=KeycloakSettings)
    cors: CorsSettings = Field(default_factory=CorsSettings)
    secret: SecretManagerSettings = Field(default_factory=SecretManagerSettings)
    logging: LoggingSettings = Field(default_factory=LoggingSettings)


@lru_cache(maxsize=1)
def get_settings() -> Settings:
    return Settings()
```

---

## Environment Variable Format

The `env_nested_delimiter="__"` setting allows nested settings to be set via environment variables using a double underscore:

```bash
APP__CODE=015
APP__ENVIRONMENT=production

DATABASE__POSTGRESQL__HOST=db.example.com
DATABASE__POSTGRESQL__PORT=5432
DATABASE__POSTGRESQL__DATABASE=app015_prod
DATABASE__POSTGRESQL__USERNAME=app015
DATABASE__POSTGRESQL__PASSWORD=<<resolved-from-vault>>

DATABASE__REDIS__SERVER=redis.example.com
DATABASE__REDIS__PORT=6379
DATABASE__REDIS__PASSWORD=<<resolved-from-vault>>

JWT__SECRET_KEY=<<resolved-from-vault>>
JWT__ISSUER=pyboilerplate-app015
JWT__AUDIENCE=app015-clients

KEYCLOAK__BASE_URL=https://sso.example.com
KEYCLOAK__REALM=corp
KEYCLOAK__CLIENT_ID=app015
KEYCLOAK__CLIENT_SECRET=<<resolved-from-vault>>

SECRET__PROVIDER=vault
SECRET__VAULT_ADDRESS=https://vault.example.com
SECRET__VAULT_TOKEN=<<bootstrap-token>>
SECRET__SECRET_NAME=app015
```

---

## `.env.example`

A template committed to source control:

```bash
# .env.example
APP__CODE=015
APP__ENVIRONMENT=development

DATABASE__POSTGRESQL__HOST=localhost
DATABASE__POSTGRESQL__PORT=5432
DATABASE__POSTGRESQL__DATABASE=app015_dev
DATABASE__POSTGRESQL__USERNAME=postgres
DATABASE__POSTGRESQL__PASSWORD=postgres

DATABASE__REDIS__SERVER=localhost
DATABASE__REDIS__PORT=6379
DATABASE__REDIS__PASSWORD=

JWT__SECRET_KEY=dev-secret-change-me
JWT__ISSUER=pyboilerplate-app015
JWT__AUDIENCE=app015-clients

KEYCLOAK__BASE_URL=http://localhost:8080
KEYCLOAK__REALM=master
KEYCLOAK__CLIENT_ID=app015
KEYCLOAK__CLIENT_SECRET=

CORS__ORIGINS=["http://localhost:3000"]

SECRET__PROVIDER=
```

`.env.development` is gitignored and contains the actual local-dev values.

---

## Secret Resolution at Startup

When `SECRET__PROVIDER=vault`, the connection managers fetch credentials from Vault during startup:

```python
# bootstrap.py
async def init_secrets(container: Container) -> None:
    settings = container.config.provided
    if settings.secret.provider == "vault":
        await container.postgres_manager().fetch_secret()
        await container.redis_manager().fetch_secret()
        await container.jwt_secret_resolver().fetch_secret()
```

See [Secret Management](#) for details.

---

## Reading Configuration

Inside services / routers, configuration is accessed through the container:

```python
from typing import Annotated
from fastapi import Depends, Request

from pyboilerplate.shared.config import Settings


def get_app_settings(request: Request) -> Settings:
    return request.app.state.container.config.provided


@router.get("/health")
async def health(settings: Annotated[Settings, Depends(get_app_settings)]):
    return {
        "name": settings.app.name,
        "code": settings.app.code,
        "version": settings.app.version,
        "environment": settings.app.environment,
    }
```

---

## Configuration per Environment

| File                  | Loaded When                              | Source Control |
| --------------------- | ---------------------------------------- | -------------- |
| `.env.example`        | Reference only — never auto-loaded       | ✅ Committed    |
| `.env.development`    | When `APP__ENVIRONMENT=development`      | ❌ Gitignored   |
| `.env.staging`        | When `APP__ENVIRONMENT=staging`          | ❌ Gitignored   |
| `.env.production`     | Should not exist — use container env vars| ❌ Never        |

In production, all values come from container environment variables (set by orchestrator) or Vault. Never ship a `.env.production`.

---

## Related Documentation

- [Architecture Overview](01-overview.md)
- [Project Setup](02-project-setup.md)
- [Dependency Injection](07-dependency-injection.md)
- [External Connections](12-external-connections.md)
- [Secret Management](#)
