# Plan 0001 — Make the engine safe for fully parallel evaluation

Status: Draft
Branch: `parallel-eval`
Author: csells (fork of `foochu/bgweb-api`)
Intended upstream: PR back to `foochu/bgweb-api` under the project's GPL terms (engine is a port of GNU Backgammon).

## 1. Goal

Allow a single `bgweb-api` process to serve **many `/api/v1/getmoves` requests truly in parallel** — i.e. multiple concurrent evaluation "sessions" running on different goroutines/cores at the same time — with:

- **No data races** (clean under `go test -race` and `go build -race`).
- **Identical move/equity results** to the current single-threaded engine (bit-for-bit where the engine is deterministic; `fDeterministic: true` is already set).
- **Linear-ish throughput scaling** with available cores.
- **No change to the public HTTP API** or to the `internal/gnubg` exported surface used by `internal/api`.

This unblocks the intended deployment (one endpoint, one process, many simultaneous games) without having to fan out to N single-process replicas purely to dodge the races.

## 2. Problem statement (why it's broken today)

The HTTP layer (`echo`, see `cmd/bgweb-api/main.go`) dispatches every request on its own goroutine, and `internal/api.GetMoves` → `gnubg.FindMoves` is re-entered concurrently. The engine, however, keeps **mutable evaluator caches in package-level globals that are read and written during every evaluation with no synchronization.**

Confirmed empirically. A 16-goroutine × 50-call concurrency test over `gnubg.FindMoves` (standard opening position, `scoreMoves=true`, `cubeful=false`) under `go test -race` reports a data race:

```
WARNING: DATA RACE
Read at  ... cacheLookup()  internal/gnubg/cache.go:71
Previous write ... cacheAdd() internal/gnubg/cache.go:131
  -> evaluatePositionCache  internal/gnubg/eval.go:2517 / :2528
  -> generalEvaluationEPlied / scoreMove / scoreMoves / findnSaveBestMoves
  -> FindMoves              internal/gnubg/gnubg.go:77
```

A `grep` of `internal/` and `cmd/` finds **zero** `sync.*`, `Mutex`, `RWMutex`, or `atomic.*` usages. The failure mode is not a clean crash — it is torn reads / corrupted cache entries, i.e. occasional **wrong or sub-optimal moves and garbage equities** under load, which is worse than an error for a "world-class engine" feature.

## 3. Root-cause inventory: all package-global state

Audited every package-level `var` in `internal/gnubg`. Three buckets:

### 3a. Mutable, written during evaluation — THE race sources (must fix)
- `eval.go:372  var cEval  _EvalCache` — main evaluation cache. Written by `cacheAdd` (`eval.go:2528`), read by `cacheLookup` (`eval.go:2517`).
- `eval.go:373  var cpEval _EvalCache` — prune-net cache. Written by `cacheAdd` (`eval.go:1529`), read by `cacheLookup` (`eval.go:1490`).

### 3b. Lazy-initialized on first use — latent first-call race (must fix)
- `positionid.go:99-100  var anCombination [_MAX_N][_MAX_R]int` + `var fCalculated bool`. `combination()` (`positionid.go:121`) calls `initCombination()` the first time it sees `!fCalculated`. Two concurrent first requests can both enter `initCombination()` and race on `anCombination`/`fCalculated`.

### 3c. Written only during `gnubg.Init(...)`, read-only afterward — safe for concurrent reads (verify, do not change)
- Neural nets: `nnContact/nnRace/nnCrashed`, `nnpContact/nnpRace/nnpCrashed` (`eval.go:363-364`), loaded in `evalInitialise`.
- Bearoff DBs: `pbcOS/pbcTS/pbc1/pbc2/apbcHyper` (`eval.go:366-370`).
- Match-equity tables: `aafMET`, `aafMETPostCrawford`, `aaaafGammonPrices*` (`matchequity.go:21-25`), filled by `initMatchEquity`.
- Escape tables `anEscapes`/`anEscapes1` (`eval.go:358-359`); `cCache` (`eval.go:374`, config int set once); `fInterrupt` (`eval.go:375`, always false here).
- Pure constant/lookup tables (never written): `_MOVEFILTER_*` (`movefilters.go`), `inpvec`/`inpvecb` (`inputs.go`), `sigmoid.e` (`sigmoid/sigmoid.go`), all `bearoffgammon.go` tables, `acef`/`ecBasic`/`defaultFilters`/`anPoint`/`anChequers` (`eval.go`).

### Already correct (per-call) — no change needed
- `_ThreadLocalData` / `tld` (`eval.go:12`, created fresh in `FindMoves`/`findnSaveBestMoves`), including its `pnnState [3]_NNState` incremental-eval scratch. This is the model we extend.

**Net:** parallelism is blocked by exactly two things — the two global caches (3a) and one lazy-init flag (3b). Everything else is read-only after `Init`.

## 4. Design options considered

### Option A — Lock the global caches
Wrap `cacheLookup`/`cacheAdd` (or each cache) in a `sync.Mutex`/`RWMutex`, or port gnubg's own per-slot multithread locking.
- ➖ A single lock on the hottest path (every node of every ply) serializes the engine — kills the parallelism we're adding. Per-slot/striped locking reduces but doesn't remove contention and is the most error-prone to port. Rejected as primary.

### Option B — Per-call fresh caches (no pool)
Move `cEval`/`cpEval` into `_ThreadLocalData`; allocate per `FindMoves` call.
- ➕ Zero sharing → zero locks → full parallelism. ➕ Within-search transposition hits (the bulk of the cache's value for a single 2-ply search) are preserved.
- ➖ The default cache is `1<<19` (`_CACHE_SIZE_DEFAULT=19`) → on the order of tens of MB **per call**. Allocating + zeroing that per request is prohibitive.

### Option C — Full engine-instance refactor
Introduce an `Engine`/`Evaluator` struct holding all state; instantiate N; route requests to instances.
- ➕ Cleanest "correct" architecture long-term.
- ➖ Large, invasive diff touching every global reference across `eval.go` (~4k lines). High review cost for upstream; high regression risk. Out of scope for this change (note as possible follow-up).

### Option D — Pooled per-call caches (CHOSEN)
Move `cEval`/`cpEval` out of globals and into `_ThreadLocalData`; supply each call a `_ThreadLocalData` (with its two caches) drawn from a `sync.Pool`, returned on completion.
- ➕ Full parallelism, no locks on the hot path. ➕ Preserves cache size and within-search hit rate. ➕ Bounded memory: pool holds ~`GOMAXPROCS` live caches, not one-per-in-flight-request unbounded. ➕ **No flush required for correctness** — cache entries are deterministic functions of `(positionKey, evalContext)`; a leftover entry from a previous request is still a *correct* cached evaluation, so reuse is safe and even yields occasional free cross-request hits. ➕ Smallest correct diff: the cache call sites already receive `tld`, so changing `&cEval`→`tld.cEval` is local.

**Decision: Option D.**

## 5. Implementation steps

All changes in `internal/gnubg` plus one in `internal/api` (pool checkout). No public HTTP API change.

### Step 1 — Move the caches into thread-local state
In `eval.go`:
- Add cache fields to `_ThreadLocalData` (`eval.go:12`):
  ```go
  type _ThreadLocalData struct {
      pnnState [3]_NNState
      cEval    _EvalCache
      cpEval   _EvalCache
  }
  ```
- Delete package globals `cEval`, `cpEval` (`eval.go:372-373`). Keep `cCache` (read-only config) global.
- In `evalInitialise` (`eval.go:452`), stop calling `cacheCreate(&cEval, ...)` / `cacheCreate(&cpEval, ...)` against globals. Cache creation moves to the pool's `New` (Step 3). Keep `cCache = 0x1 << _CACHE_SIZE_DEFAULT` (still read as the "is caching on" flag and size source).

### Step 2 — Thread the caches through the two cache call sites
Both call sites already have `tld` in scope:
- `evaluatePositionCache` (`eval.go:2505`): `cacheLookup(&cEval, …)` → `cacheLookup(&tld.cEval, …)`; `cacheAdd(&cEval, …)` → `cacheAdd(&tld.cEval, …)` (`eval.go:2517`, `:2528`).
- `findBestMoveInEval` (`eval.go:1407`): `cacheLookup(&cpEval, …)` / `cacheAdd(&cpEval, …)` → `tld.cpEval` (`eval.go:1490`, `:1529`).
- Verify no other references after the global is removed (compiler will enforce; cross-check with `grep -n "cEval\|cpEval"`).
- `cacheFlush`/`cacheCreate`/`cacheDestroy` in `cache.go` already take `*_EvalCache` — unchanged.

### Step 3 — Pool the thread-local data
New small file `internal/gnubg/pool.go`:
- A `sync.Pool` whose `New` allocates a `*_ThreadLocalData` and calls `cacheCreate(&tld.cEval, cCache)` and `cacheCreate(&tld.cpEval, 0x1<<16)` (mirroring today's sizes; make the size a named const so it's tunable).
- Exported helpers `acquireTLD() *_ThreadLocalData` / `releaseTLD(*_ThreadLocalData)` (internal to the package).
- **Memory note:** `_CACHE_SIZE_DEFAULT=19` ⇒ `cEval` allocates `1<<18` `_CacheNode`s (~tens of MB; measure exact `_CacheNode` size and record it here). With pooling, live memory ≈ `min(maxInFlight, pool high-water) × (cEval+cpEval)`. **Add a tunable `parallelCacheSizeShift` (default e.g. `16`) for the pooled instances** — a single position's 2-ply search has a small working set and does not need the GUI-scale `1<<19` cache. Validate the strength/perf tradeoff in Step 6's benchmark before settling the default.

### Step 4 — Use the pool in the entry points
- `FindMoves` (`gnubg.go:47`) currently constructs `tld` inline in the non-scoring branch and indirectly via `findnSaveBestMoves` in the scoring branch. Refactor so the **one** `tld` for the whole call is acquired from the pool at the top of `FindMoves` and `defer releaseTLD(tld)`, then passed down. Specifically:
  - Pass `tld` into `findnSaveBestMoves` (`eval.go:1624`) instead of it allocating its own `tld := _ThreadLocalData{}` (`eval.go:1635`).
  - Replace the inline `var tld = _ThreadLocalData{}` in `FindMoves`'s non-scoring branch (`gnubg.go:84`).
- `internal/api.GetMoves` needs no change (it only calls `FindMoves`).

### Step 5 — Fix the lazy-init race (bucket 3b)
- In `gnubg.Init` (`gnubg.go:33`), call `initCombination()` explicitly (before any request can run), so `fCalculated`/`anCombination` are fully populated at startup and `combination()` never writes them concurrently. Leave the lazy guard in place as a fallback. (Optionally make `initCombination` idempotent/guarded, but eager init in `Init` is sufficient and keeps the diff tiny.)

### Step 6 — Confirm bucket 3c is genuinely read-only
- Static check: grep that none of the 3c globals are assigned outside `Init`/`evalInitialise`/`initMatchEquity`/`bearoffInit`. Document the result in the PR. No code change expected.

## 6. Testing & acceptance criteria

Add `internal/gnubg/parallel_test.go` (and keep it in the contribution — it's the regression guard):

1. **Race gate (must pass):** 16 goroutines × N calls through `FindMoves` over a spread of positions/dice, run in CI with `-race`. Acceptance: no `DATA RACE`, no failures. (This is the exact harness that currently fails; it must go green.)
2. **Determinism / correctness parity (must pass):** for a fixed corpus of positions+dice, assert the **top move and equities are identical** whether evaluated single-threaded or under heavy concurrency, and identical to a pre-change baseline captured from `main`. Guards against pooled-cache contamination or accidental behavior change.
3. **Throughput benchmark (informational):** `go test -bench` comparing serial vs `GOMAXPROCS`-parallel evaluations/sec; record speedup and per-instance memory. Used to choose `parallelCacheSizeShift`.
4. **Full suite:** existing `*_test.go` (`eval_test.go`, `bearoff_test.go`, etc.) and `go vet ./...` pass; `go build -race ./...` clean.

CI: add a `-race` job (e.g. `go test -race ./...`) so regressions can't merge.

## 7. License / contribution-back compliance

- The engine in `internal/gnubg` is a port of **GNU Backgammon (GPL)**; we are contributing these changes **back upstream to `foochu/bgweb-api` under the project's existing license terms**, satisfying GPL copyleft (changes shared, same license, attribution preserved).
- Do not remove or alter existing GNU Backgammon attribution/headers. Where the locking/caching design mirrors gnubg's own multithreading approach, note the provenance in comments/commit message.
- Keep the change self-contained and reviewable (no unrelated refactors) to maximize the chance of upstream merge. Open as a PR from `csells/bgweb-api:parallel-eval` → `foochu/bgweb-api:main` with: the problem (race-detector output), the design (this plan), and the new tests.

## 8. Risks & mitigations

- **Pooled-cache contamination → wrong evals.** Mitigated by determinism parity test (6.2) and by the correctness argument (entries are pure functions of key+context). If ever in doubt, `cacheFlush` on `releaseTLD` (cheap-ish, O(size)) is a safe fallback at a small perf cost.
- **Memory blow-up under high concurrency.** Bounded by `sync.Pool` + smaller `parallelCacheSizeShift`; measured in 6.3. Document recommended `GOMAXPROCS`/memory sizing in the README.
- **A missed global writer in 3c.** Mitigated by Step 6 audit + the `-race` gate across a broad position corpus.
- **Hidden mutable state inside `_NeuralNet`/SSE eval.** `neuralNetEvaluate`/`neuralNetEvaluateSSE` take `pnState *_NNState` (per-`tld`); confirm they don't write the shared `_NeuralNet` weights. Covered by the `-race` gate.

## 9. Out of scope (possible follow-ups)
- Full `Engine`-instance refactor (Option C) for multi-config / multi-MET hosting.
- Cubeful/rollout endpoints, batching, or an in-process work queue.
- Cross-request shared cache with proper striped locking (only worth it if a real cross-request hit rate is ever measured — expected near-zero in normal play).

## 10. Step checklist
- [ ] Step 1: caches → `_ThreadLocalData`; remove globals
- [ ] Step 2: retarget the 4 cache call sites to `tld`
- [ ] Step 3: `pool.go` with sized `cacheCreate` + `parallelCacheSizeShift`
- [ ] Step 4: acquire/release pool in `FindMoves`; thread `tld` into `findnSaveBestMoves`
- [ ] Step 5: eager `initCombination()` in `Init`
- [ ] Step 6: audit 3c read-only; document
- [ ] Tests: race gate + determinism parity + benchmark; `-race` CI job
- [ ] PR upstream with race-detector evidence and this plan
