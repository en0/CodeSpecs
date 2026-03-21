# Hexagonal Architecture (Ports & Adapters)

## Decision

All applications are structured into three layers — domain, application, and adapters — with a strict one-way dependency rule. The directory layout mirrors the architecture so there is exactly one obvious place for any piece of code.

This pattern applies to applications — servers, CLI tools, consumers, data processors, one-shot scripts. It does not apply to frameworks or libraries, which have different organizational needs (see "Scope" below).

## Why It Matters

When code is organized by technical concern (all models here, all services there, all utils in a junk drawer), it becomes unclear where new code belongs and easy to create hidden coupling. A feature change touches files scattered across the tree, and the dependency graph becomes a web.

Hexagonal architecture solves this by organizing around dependency direction. Each layer has a clear job, a clear set of allowed imports, and a clear boundary. When something breaks, the layer tells you where to look. When something new needs to be built, the layer tells you where to put it.

The directory layout enforcing the architecture is just as important as the architecture itself. If the structure doesn't make the rules visible, people (including future-you with bad memory) will violate them.

## Scope

This pattern applies to applications — servers, CLI tools, message consumers, data processors, one-shot scripts. These have a known composition root, a fixed set of dependencies, and a clear boundary between business logic and I/O.

Frameworks and libraries have different organizational needs and are not the focus of these specs.

## Layers

### Domain (`domain/`)

Pure business logic. Zero external dependencies — no frameworks, no I/O, no third-party libraries.

Contains:
- Value objects (frozen dataclasses) — see **Domain-Value-Objects.md**
- Domain entities — dataclasses with identity, lifecycle, and business behavior (state transitions, validation). Immutability preferred but not required. See **Domain-Entities.md**
- Domain exceptions
- Enums and type definitions

The domain layer knows nothing about how it's used, stored, or transported. It's not just data — it's the authoritative implementation of business rules that the application layer orchestrates.

### Application (`application/`)

Use cases and port definitions. Depends only on the domain layer.

Contains:
- Use cases — one class per business operation
- Ports (`application/ports/`) — Protocol definitions describing what the application needs from the outside world

The application layer defines *what* external capabilities it needs (ports) but never *how* they're implemented. It imports domain types freely but never imports from adapters.

### Adapters (`adapters/`)

Implementations of ports and inbound interfaces. Depends on application and domain.

Contains:
- Outbound adapters — implement ports (REST clients, file I/O, database access, message producers)
- Inbound adapters — translate external input into use case calls (MCP tool registration, CLI argument parsing, HTTP handlers, message consumers)
- Configuration loaders

Adapters are the only layer that touches third-party libraries and external systems. All translation between the outside world and domain types happens here.

## Dependency Rule

```
adapters → application → domain
```

- Domain imports nothing from application or adapters.
- Application imports from domain. Never from adapters.
- Adapters import from application and domain.

This is enforced by convention and verified by code review. If an import violates the direction, the code is in the wrong layer.

## Rules

1. **Directory layout mirrors the architecture.** Every application has `domain/`, `application/`, and `adapters/` directories under the package root. No exceptions, no shortcuts.

2. **One obvious place for everything.** If you're writing a value object, it goes in `domain/`. If you're writing a use case, it goes in `application/`. If you're talking to an external system, it goes in `adapters/`. There is no ambiguity.

3. **Ports live in `application/ports/`.** The application layer owns the interface definitions. Adapters implement them. This keeps the dependency arrow pointing inward.

4. **Third-party libraries stay in adapters.** The domain and application layers never import `requests`, `boto3`, `pika`, `pygame`, or any other external library. If a use case needs something from the outside world, it gets it through a port.

5. **The test directory mirrors the source directory.** `tests/test_domain/`, `tests/test_application/`, `tests/test_adapters/`. Each test file maps to a source file.

6. **Subdivide layers when scale demands it.** The flat layout is the default for small projects. When a layer grows large enough that files become hard to find, add namespace subdivisions *within* the layer. The layer boundary and dependency rule don't change — only the internal organization does.

7. **Inbound and outbound adapters live in the same `adapters/` directory by default.** When the adapter count grows, split into `adapters/inbound/` and `adapters/outbound/`. The distinction is conceptual at small scale, structural at large scale.

## Directory Layout

### Small project (default)

```
src/package_name/
├── __init__.py
├── server.py | main.py | cli.py    # composition root (name varies by app type)
├── domain/
│   ├── __init__.py
│   ├── models.py                    # value objects, entities, enums
│   └── exceptions.py                # domain exception hierarchy
├── application/
│   ├── __init__.py
│   ├── some_use_case.py             # one file per use case
│   └── ports/
│       ├── __init__.py
│       └── some_client.py           # one file per port
└── adapters/
    ├── __init__.py
    ├── some_rest_client.py          # outbound: implements a port
    ├── config_loader.py             # outbound: reads configuration
    └── mcp_tools.py | cli.py        # inbound: translates external input
```

### Small project with many models

When `models.py` grows too large, convert to a sub-module. One file per model, `__init__.py` re-exports all public types so import paths don't change.

```
src/package_name/
├── domain/
│   ├── __init__.py
│   ├── models/
│   │   ├── __init__.py              # re-exports: from .todo_item import TodoItem, etc.
│   │   ├── todo_item.py             # one model per file
│   │   ├── search_query.py
│   │   └── job_info.py
│   └── exceptions.py
```

Consumers still import `from my_app.domain.models import TodoItem` — the split is invisible to the rest of the codebase.

### Larger project (subdivided)

```
src/package_name/
├── __init__.py
├── main.py
├── domain/
│   ├── __init__.py
│   ├── models.py
│   └── exceptions.py
├── application/
│   ├── __init__.py
│   ├── licensed/
│   │   ├── __init__.py
│   │   └── activate_license.py
│   ├── unlicensed/
│   │   ├── __init__.py
│   │   └── start_trial.py
│   └── ports/
│       ├── __init__.py
│       ├── license_store.py
│       └── notification_client.py
└── adapters/
    ├── __init__.py
    ├── inbound/
    │   ├── __init__.py
    │   ├── http_handlers.py
    │   └── cli.py
    └── outbound/
        ├── __init__.py
        ├── postgres_license_store.py
        └── smtp_notification_client.py
```

The flat layout is the starting point. Subdivide when navigating the flat layout becomes painful — not before.

### Test directory (always mirrors source)

```
tests/
├── conftest.py                      # shared fixtures and factories
├── test_domain/
│   └── test_models.py
├── test_application/
│   └── test_some_use_case.py
└── test_adapters/
    └── test_some_rest_client.py
```

## Examples

### Import discipline in a use case

The use case imports from domain and from its own ports. Never from adapters.

```python
from my_app.domain.models import SearchQuery, SearchResult
from my_app.application.ports.search_client import SearchClient

@final
class RunQuery:
    def __init__(self, client: SearchClient) -> None:
        self._client = client

    def execute(self, query: SearchQuery) -> SearchResult:
        ...
```

### Import discipline in an adapter

The adapter imports from application (the port it implements) and domain (the types it translates to/from). It also imports the third-party library it wraps.

```python
import requests
from my_app.application.ports.search_client import SearchClient
from my_app.domain.models import SearchResult
from my_app.domain.exceptions import SearchError

@final
class SomeRestClient(SearchClient):
    ...
```

### What never happens

```python
# WRONG: use case importing an adapter
from my_app.adapters.some_rest_client import SomeRestClient

# WRONG: domain importing a third-party library
import requests

# WRONG: domain importing from application
from my_app.application.ports.search_client import SearchClient
```
