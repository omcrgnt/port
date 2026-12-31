# port — developer guide

Status: draft. Generated for org-wide developer automation; review before turning this into a PR.

## Purpose

An org-wide outbound port for application orchestration: transaction boundaries. The package defines the contract that domain and orchestration layers depend on, isolating them from database implementation details.

## Core types

| Entity | Role |
| --- | --- |
| `Transactor` | Runs `fn` inside a local ACID transaction boundary |

```go
// Transactor runs fn inside a local ACID transaction boundary.
// Postgres implementations delegate to conn-sql; in-memory adapters may run fn directly.
type Transactor interface {
    WithinTransaction(ctx context.Context, fn func(ctx context.Context) error) error
}
```

## Usage

Repositories and orchestrators declare a dependency on `port.Transactor`:

```go
type UserRepo struct {
    tx port.Transactor
}

func NewUserRepo(tx port.Transactor) *UserRepo {
    return &UserRepo{tx: tx}
}

func (r *UserRepo) CreateUser(ctx context.Context, user User) error {
    return r.tx.WithinTransaction(ctx, func(ctx context.Context) error {
        return r.insert(ctx, user)
    })
}
```

Inject either a `conn-sql` `*DB` (which implements the port) or a per-app memory adapter. Call `WithinTransaction` to execute domain logic within a transaction boundary.

## Rules

1. Domain code depends only on the `port.Transactor` interface.
2. The error returned from `fn` controls commit/rollback semantics: returning `nil` commits, returning a non-nil error rolls back.
3. Use a per-app memory adapter for local development and tests.

## Integration

- Postgres implementation: `conn-sql` package provides `BEGIN/COMMIT/ROLLBACK` support with compile-time assertion `var _ port.Transactor = (*DB)(nil)`.
- Memory implementation: per-app adapters run `fn(ctx)` directly without transaction overhead.
- Future: saga/TCC orchestrators (documented in package README).
- Zero dependencies: standard library `context` only.
