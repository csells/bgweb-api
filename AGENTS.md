# Shared Agent Guide

This file is the canonical shared project instructions for Codex, Claude Code, and Gemini CLI.

Keep project-wide guidance here. Keep tool-specific leftovers in `CLAUDE.md` or `GEMINI.md` only when they should not apply to the other agents.

## What this is

A Backgammon move-evaluation REST API (and WASM build) that wraps a Go port of the
GNU Backgammon (GPL) neural-net evaluation engine. Given a board position and dice
roll, it returns the best legal moves ranked by equity/winning chance.

## Commands

```sh
# Run the HTTP server (defaults: --port 8080, --datadir ./cmd/bgweb-api/data)
go run ./cmd/bgweb-api
# then browse http://localhost:8080 (redirects to /swagger/)

# Run all unit tests
go test -v ./internal/...

# Run a single package's tests / a single test
go test ./internal/gnubg
go test -run TestName ./internal/gnubg

# Build the WebAssembly bundle -> lib.wasm (logic + runtime + data, single file)
./scripts/buildwasm.sh

# Build & push Docker images (runs tests first; requires docker login)
./scripts/buildpush.sh

# Postman smoke test against a running server (Node >= 10)
npx newman run ./test/bgweb.postman_collection.json
```

### Regenerating OpenAPI boilerplate

`internal/openapi/generated_code.go` (types + Echo routes + embedded spec) is
generated — do not hand-edit it. After changing `api/openapi.yaml`, run:

```sh
oapi-codegen --config configs/oapi-codegen.yaml api/openapi.yaml
```

## Architecture

Two entry points share the same engine and request-handling logic:

- `cmd/bgweb-api/main.go` — Echo HTTP server. Wires OpenAPI request validation
  middleware, registers generated routes, serves Swagger UI. The single endpoint
  `POST /api/v1/getmoves` calls `api.GetMoves`. Loads gnubg data from `--datadir`
  via `os.DirFS`.
- `cmd/wasm/main.go` — WASM build. `//go:embed data` bundles the data files, exposes
  a global JS function `wasm_get_moves(jsonString)`, and routes through the *same*
  `api.GetMoves`.

Layered flow:

```
HTTP / WASM entry point
  -> internal/api.GetMoves         (translate OpenAPI types <-> engine types)
    -> internal/gnubg.FindMoves    (public engine surface: gnubg.go)
      -> findnSaveBestMoves / generateMoves / eval.go  (the GNU Backgammon port)
```

- `internal/api` is the boundary/adapter layer. It converts the OpenAPI
  `MoveArgs`/`CheckerLayout` (point keys `"1".."24"` + `bar`, players `x`/`o`) into
  the engine's `TanBoard` `[2][25]int` representation, calls `FindMoves`, and maps
  results back. Note point/player remapping: API player `x` => engine player `1`,
  `o` => `0`; `from "25"` => `"bar"`, `to "0"` => `"off"`; equities/probabilities are
  rounded to 3 decimals (`fformat`).
- `internal/gnubg` is the engine. `gnubg.go` is the only intended public surface
  (`Init`, `Destroy`, `FindMoves`, and the `MoveList`/`Move` interfaces). Everything
  else (`eval.go` ~4.5k lines, `neuralnet*.go`, `bearoff*.go`, `cache.go`,
  `positionid.go`, `matchequity.go`, etc.) is the port of GNU Backgammon internals
  with `_`-prefixed types/constants mirroring the original C. `gnubg.Init` must be
  called once at startup to load neural nets, bearoff DBs, and the match-equity
  table before any `FindMoves` call.
- Evaluation uses 2-ply search with pruning (`nPlies: 2`, `fUsePrune: true`) and is
  deterministic (`fDeterministic: true`). `scoreMoves=false` skips evaluation and
  just returns legal moves.

### Engine data files

`cmd/bgweb-api/data/` and `cmd/wasm/data/` each hold the gnubg neural-net weights
(`gnubg.weights`), bearoff databases (`gnubg_*.bd`), and match-equity tables
(`met/*.xml`). The two copies are kept in sync because the HTTP build reads from disk
and the WASM build embeds them. The active MET is `met/Kazaross-XG2.xml`
(see `gnubg.Init`).

## Concurrency caveat (important)

The engine currently keeps **mutable evaluator caches in package-level globals**
(`cEval`/`cpEval` in `eval.go`) with no synchronization. The Echo server dispatches
each request on its own goroutine, so concurrent `/getmoves` requests **race** on
these caches (fails `go test -race`), which can produce wrong/sub-optimal moves under
load. Making the engine parallel-safe (pooled per-call caches) is the active work on
the `parallel-eval` branch — see `specs/plans/0001-parallel-evaluation.md` for the
full root-cause inventory and design before touching evaluation/caching code.

## License

The engine is a port of GNU Backgammon (GPL). Preserve existing GNU Backgammon
attribution/headers; changes are intended to be contributed back upstream to
`foochu/bgweb-api` under the same terms.
