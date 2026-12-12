# Paisa

[![Matrix](https://img.shields.io/matrix/paisa%3Amatrix.org?logo=matrix)](https://matrix.to/#/#paisa:matrix.org)

**Paisa** is a Personal finance manager. It builds on
top of the [ledger](https://www.ledger-cli.org/) double entry accounting tool. Checkout
[documentation](https://paisa.fyi) to get started.

## Architecture

Paisa is a local-first application with a SvelteKit single-page frontend and a
Go backend. The Go process serves the JSON API and, in packaged web/CLI builds,
the statically built frontend. SQLite stores normalized ledger data and
supporting datasets; the accounting journal and YAML configuration remain
files.

### Runtime and deployment

```mermaid
flowchart LR
  subgraph Frontend["SvelteKit frontend"]
    Routes["File-based routes and pages"] --> Components["Reusable components"]
    Routes --> Domain["Domain helpers and Svelte stores"]
    Routes --> Ajax["Typed ajax() helper<br/>fetch + JSON"]
    Build["Static adapter output<br/>web/static"]
  end

  subgraph GoApp["Go application process"]
    Start["CLI: paisa serve"] --> Config["Load and validate YAML config"]
    Config --> DB["Open SQLite with GORM"]
    DB --> Migrate["AutoMigrate database models"]
    Migrate --> Router["Gin router"]
    Router --> Middleware["Logging, recovery,<br/>optional gzip"]
    Middleware --> Auth["Token auth middleware<br/>when user_accounts is configured"]
    Auth --> API["JSON API routes<br/>/api/..."]
    Router --> Static["Embedded frontend assets<br/>and SPA fallback"]
  end

  Browser["Browser"] -->|"Production: same-origin UI and API"| Router
  Browser -->|"Development: frontend"| Vite["Vite dev server"]
  Vite -->|"/api proxy"| GoDev["Go dev server<br/>127.0.0.1:7500"]
  GoDev --> Router
  Build -->|"Embedded at Go build time"| Static

  subgraph Desktop["Desktop distribution"]
    Wails["Wails window / WebView"] --> WailsAssets["Wails asset handler"]
  end
  WailsAssets -->|"Uses the same server.Build handler"| Router
```

In development, Vite serves the frontend and proxies API requests to Go. The
static adapter writes production assets to `web/static`, which Go embeds. The
Wails desktop application also mounts the same Gin handler rather than a
separate API implementation.

### Data and request flow

```mermaid
flowchart TB
  subgraph Files["Local user data"]
    Journal["Ledger journal files<br/>accounting source of truth"]
    YAML["paisa.yaml<br/>paths, engine, currency,<br/>goals, auth, providers"]
    Sheets["Sheets directory"]
  end

  subgraph Engines["Accounting engine adapter"]
    Select["ledger_cli configuration"]
    Ledger["Ledger CLI<br/>embedded fallback"]
    HLedger["hledger<br/>external executable"]
    Beancount["Beancount tools<br/>bean-check / bean-query"]
    Validate["Validate journal"]
    Parse["Normalize postings and prices"]
    Select --> Ledger
    Select --> HLedger
    Select --> Beancount
    Journal --> Validate
    Ledger --> Validate
    HLedger --> Validate
    Beancount --> Validate
    Validate --> Parse
  end

  subgraph Backend["Go backend"]
    Sync["POST /api/sync<br/>or paisa update"]
    JournalSync["SyncJournal"]
    PriceSync["SyncCommodities"]
    Providers["Price, portfolio,<br/>and CII providers"]
    Models["Models and persistence"]
    Query["Query, accounting,<br/>and service calculations"]
    Handlers["Gin API handlers"]
    Editor["Editor API<br/>read / validate / save"]

    Sync --> JournalSync
    Sync --> PriceSync
    JournalSync --> Validate
    Parse --> JournalSync
    PriceSync --> Providers
    Providers --> Models
    JournalSync --> Models
    Models <--> SQLite[("SQLite via GORM<br/>postings, prices, portfolios,<br/>schemes, CII, cache")]
    Models --> Query --> Handlers
    Handlers --> Editor
  end

  YAML --> Select
  YAML --> Backend
  Editor -->|"Validate, save backup,<br/>then re-sync"| Journal
  Editor -->|"Read and save"| Sheets

  subgraph UI["Frontend feature path"]
    Page["Svelte page / route"] --> Ajax["ajax() and typed response"]
    Ajax -->|"HTTP JSON request"| Handlers
    Handlers -->|"JSON response"| Ajax
    Ajax --> Page
    Page --> Shared["Stores, domain helpers,<br/>reusable components"]
  end
```

The journal is the source of accounting truth. Sync validates and parses it
through the configured engine, then stores normalized postings and supporting
datasets in SQLite. Gin endpoints query those models and return JSON through the
frontend's typed `ajax()` helper. Transactions are grouped from postings for
use in API/UI responses; they are not a separate primary ledger table.

### Frontend pages and routing

Routing is SvelteKit's file-based routing under [`src/routes`](src/routes); there
is no separate route table. The root layout initializes the theme, and
[`src/routes/+layout.ts`](src/routes/+layout.ts) disables SSR and prerendering.
The `(app)` route group loads configuration and provides the shared navigation
and loading UI. Login is a separate `/login` route.

Main route groups:

- `/` dashboard
- `/cash_flow/{income_statement,monthly,recurring,yearly}` and
  `/expense/{budget,monthly,yearly}`
- `/assets/{allocation,analysis,balance,gain,investment,networth}` and
  `/assets/gain/[slug]`
- `/liabilities/{balance,credit_cards,interest,repayment}` and
  `/liabilities/credit_cards/[slug]`
- `/income`
- `/ledger/{editor,import,posting,price,transaction}` and
  `/ledger/editor/[slug]`
- `/more/{about,config,doctor,goals,logs,sheets}`, goal and sheet detail routes,
  and `/more/tax/{capital_gains,harvest,schedule_al}`

The navigation is centralized in
[`Navbar.svelte`](src/lib/components/Navbar.svelte). Shared stores are in
[`src/store.ts`](src/store.ts); persisted browser preferences are in
[`src/persisted_store.ts`](src/persisted_store.ts).

### Go backend and frontend communication

The frontend calls same-origin `/api/...` endpoints through the typed
[`ajax()` helper](src/lib/utils.ts). It uses `fetch`, JSON request/response
bodies, optional route-parameter substitution, loading state, and conversion
of date strings to Day.js values. Vite proxies `/api` to
`http://127.0.0.1:7500` in development. In packaged builds, the Go server
serves embedded assets and routes unmatched UI paths to the SPA index.

[`server.Build`](internal/server/server.go) registers the Gin routes and
middleware. For example, `/api/dashboard` calls
[`GetDashboard`](internal/server/dashboard.go), which composes backend query
and domain functions into JSON. A Svelte page requests it with
`ajax("/api/dashboard")`.

### Storage, configuration, and models

- **Configuration:** `paisa.yaml` is loaded, normalized, validated against
  [`internal/config/schema.json`](internal/config/schema.json), and merged with
  defaults by [`internal/config/config.go`](internal/config/config.go).
  Selection order is `PAISA_CONFIG`, `--config`, local `paisa.yaml`, then the
  user's Documents `paisa` directory. Relative journal/database/sheet paths are
  relative to the config directory.
- **Database:** [`utils.OpenDB`](internal/utils/utils.go) opens SQLite through
  GORM. [`model.AutoMigrate`](internal/model/model.go) registers the database
  models.
- **Primary/supporting models:** [`Posting`](internal/model/posting/posting.go)
  stores normalized journal postings with transaction and source-file
  metadata; [`Price`](internal/model/price/price.go) stores price history;
  [`Portfolio`](internal/model/portfolio/portfolio.go) stores investment
  composition; CII and provider scheme tables support tax/market features; and
  [`Cache`](internal/model/cache/cache.go) stores expiring serialized cache
  values.
- **Other persistence:** journal files and their backups stay on disk; sheets
  live in a configured directory; custom import templates are stored in YAML,
  while built-in templates are embedded in the binary.
- **Retrieval:** backend endpoints use the GORM query builder in
  [`internal/query`](internal/query/posting.go), then calculate reports through
  `internal/server`, `internal/accounting`, and `internal/service`.

There are two cache layers: the database-backed model cache and process-local
domain caches cleared during sync.

### Ledger CLI integration

[`ledger.Cli`](internal/ledger/ledger.go) selects Ledger CLI by default or
hledger/Beancount when `ledger_cli` is configured. The adapter validates the
journal, extracts prices, and parses postings into Paisa's shared model:
[`ValidateFile`](internal/ledger/ledger.go),
[`Parse`](internal/ledger/ledger.go), and
[`Prices`](internal/ledger/ledger.go). Ledger output is parsed from CSV;
hledger uses JSON output; Beancount uses `bean-check` and `bean-query`.

The Ledger executable is searched on `PATH` first, then Paisa stages its
embedded binary from [`internal/binary/embed.go`](internal/binary/embed.go).
hledger and Beancount tools are external executables. `SyncJournal` runs
validation, price extraction, parsing, and posting upsert in
[`internal/model/model.go`](internal/model/model.go). Commodity prices,
portfolios, and CII are updated by the adjacent sync functions.

### Authentication and security

Authentication is optional and enabled when `user_accounts` is configured.
The browser stores `username:sha256(password)` in `localStorage` and sends it
in the `X-Auth` header. The server hashes the supplied password digest again
and compares it with the configured hash using constant-time comparisons.
[`TokenAuthMiddleware`](internal/server/server.go) applies to `/api` routes and
uses an in-memory rate limiter. The configured stored hash format is described
in the [configuration reference](docs/reference/config.md).

`readonly` is enforced by mutating API handlers and shown in the UI.
Authentication does not protect journal/database files from someone with
filesystem access. The Go listener does not establish HTTPS; deployments
exposed beyond a trusted local machine should use HTTPS/TLS termination, as
described in the [authentication guide](docs/reference/user-authentication.md).

### Reusable frontend and backend building blocks

Prefer existing code over duplicate implementations:

- Frontend API types and requests: [`src/lib/utils.ts`](src/lib/utils.ts);
  application state: [`src/store.ts`](src/store.ts).
- Domain helpers under [`src/lib`](src/lib), including expense, cash flow,
  net-worth, investment, portfolio, goals, posting, and synchronization.
- UI under [`src/lib/components`](src/lib/components), including `Table`
  (Tabulator), `Modal`, `JsonSchemaForm`, `Spinner`, `ZeroState`, date
  selectors, and posting/balance cards.
- Backend query/report logic in [`internal/query`](internal/query/posting.go),
  `internal/accounting`, `internal/service`, and existing
  [`internal/server`](internal/server) handlers.

### Tests

Go tests use Go's `testing` package (`*_test.go`). Frontend tests use Node's
built-in `node:test` and assertions with `tsx`; `src/happydom.ts` registers a
DOM test environment. Integration/regression tests are under [`tests`](tests).

From the repository's supported development shell:

```sh
go test ./...
npm run check
npm run build
make test
make lint
```

`make test` builds the frontend, runs frontend tests, runs integration tests,
then executes `go test ./...`. CI uses Nix and also runs a Beancount regression
test. Some Makefile test targets use POSIX shell commands (`find`, `unset`);
on Windows, run them in WSL/Git Bash/Nix or use the direct Go/npm commands where
applicable.

### Build and run locally

The project uses Go 1.24 and Node 24 in its build configuration. The SQLite
driver uses CGO, so native Go builds may need a C toolchain. Ledger can use the
embedded fallback; hledger/Beancount require their tools to be installed.

First install the frontend dependencies and build once to create `web/static`
(required by Go's embedded-asset declarations):

```sh
npm install
npm run build
```

For frontend development, run the Go service and Vite in separate terminals:

```sh
go run . serve
npm run dev
```

The Go service defaults to `127.0.0.1:7500`; open the Vite address printed in
the second terminal. Alternatively, `make develop` starts both processes
together after the initial frontend build. Configuration can be selected with
`PAISA_CONFIG` or `--config`. `go run . init` generates a demo journal/config
in the current directory; `go run . update` syncs journal/prices/portfolios
(all syncs by default).

For a CLI binary, build the frontend and then run `go build`. The Dockerfile
uses the same frontend-build then Go-build sequence. Desktop development and
build use Wails targets in [`desktop/Makefile`](desktop/Makefile).

### Recommended workflow for a feature with frontend and backend changes

This is a recommendation based on the current code structure:

1. Determine whether the feature derives from the journal/config or needs new
   persisted data. Reuse existing source data and query paths when possible.
2. Implement backend behavior in the closest existing server, service,
   accounting, or model package. If adding a database model, register it in
   `model.AutoMigrate` and follow existing GORM upsert/query patterns.
3. Register the JSON endpoint in `server.Build`; follow nearby request
   validation, response, read-only, and authentication conventions.
4. Add/update the typed response interface and `ajax()` overload, then build
   the Svelte route using existing stores, domain helpers, and components. Add
   a `Navbar` link for a new top-level page.
5. Add focused Go and/or frontend tests. Run targeted checks, then `make test`
   and `make lint`; update config schema or docs if user-facing settings change.

**Architecture in one line:** journal/config files → Ledger-compatible parser
and external providers → GORM/SQLite projections → Gin JSON API → SvelteKit SPA,
with the same backend available to CLI/web and Wails desktop distributions.

# Demo

A demo of the Web UI can be found at [https://demo.paisa.fyi](https://demo.paisa.fyi)

## Status

I use it to track my personal finance. Most of my personal use cases
are covered. Feel free to open an issue if you found a bug or start a
discussion if you have a feature request. If you have any question,
you can ask on [Matrix chat](https://matrix.to/#/#paisa:matrix.org).

## License

This software is licensed under [the AGPL 3 or later license](./COPYING).
