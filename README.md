# awesome-go

Curated Go packages, selection notes and a practical evaluation exercise.

**Developer preview · MIT**

## Selection guide

| Dependency | Use case | Installation starting point |
|---|---|---|
| [github.com/go-chi/chi/v5](https://pkg.go.dev/github.com/go-chi/chi/v5) | Compose net/http middleware | `go get github.com/go-chi/chi/v5` |
| [github.com/gin-gonic/gin](https://pkg.go.dev/github.com/gin-gonic/gin) | Group JSON routes | `go get github.com/gin-gonic/gin` |
| [github.com/jackc/pgx/v5](https://pkg.go.dev/github.com/jackc/pgx/v5) | Access PostgreSQL | `go get github.com/jackc/pgx/v5` |
| [github.com/spf13/cobra](https://pkg.go.dev/github.com/spf13/cobra) | Build command trees | `go get github.com/spf13/cobra` |
| [go.uber.org/zap](https://pkg.go.dev/go.uber.org/zap) | Log typed fields | `go get go.uber.org/zap` |
| [github.com/stretchr/testify](https://pkg.go.dev/github.com/stretchr/testify) | Compare fixtures | `go get github.com/stretchr/testify` |

## Evaluation exercise

Run the same handler through Chi and a standard ServeMux. Compare cancellation propagation and allocations per request.

The [machine-readable list](packages.json) is a shortlist. Check the upstream release, license, platform support and setup steps before adopting. Replace version markers with a compatible release. The offline check validates structure only.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
