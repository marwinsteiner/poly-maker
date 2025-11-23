<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

### 1. Product Overview

This PRD defines how to evolve `poly-maker` into a **fully automated prediction-market market selection and quoting system**, where: selection of markets to quote is automated by heuristics, and humans supervise, configure, and monitor via a UI, rather than manually choosing markets in Google Sheets.[^1][^2]

The scope is **prediction markets on Polymarket only** for this iteration; the design is structured to later support crypto and sports instruments without re-architecting core components.[^3][^1]

***

### 2. Goals \& Non‑Goals

#### 2.1 Goals

- Replace Google Sheets–driven market choice with an **automated selection engine** that continuously chooses which Polymarket markets to quote based on configurable heuristics.[^2][^1]
- Provide a **backend API** plus **UI** so users can:
    - Inspect all markets and their metrics.
    - Understand *why* a market was auto‑selected or dropped.
    - Configure global selection heuristics and per‑market MM parameters.
- Keep the existing `poly-maker` execution pipeline intact (order placement, merging, stats) and **integrate via clear configuration and data boundaries**.[^1]


#### 2.2 Non‑Goals (for this phase)

- No support yet for non‑Polymarket venues (centralized exchanges, sports books) — just design for them.[^3][^1]
- No ML/AI selection; heuristics are rule/weight based, explainable, and easy to tune.[^2]
- No multi‑user auth/permissions; assume a single trusted operator.[^1]

***

### 3. Existing System Summary (integration anchors)

From the current README and structure:[^1]

- `poly_data`: Core data management and market‑making logic (MM engine reads selected markets and hyperparameters from Google Sheets).[^1]
- `poly_merger`: Node.js position‑merging utility based on Polymarket code; reduces fragmentation and gas costs.[^1]
- `poly_stats`: Tracks account statistics (PnL, exposure, etc.).[^1]
- `poly_utils`: Shared utilities (sheets access, config helpers, Polymarket client pieces, etc.).[^1]
- `data_updater`:
    - Fetches all markets from Polymarket.
    - Maintains Google Sheets tabs: `All Markets`, `Volatility Markets`, `Selected Markets`, `Hyperparameters`.[^1]

**Critical dependencies to respect:**

- The MM engine (`main.py` / `poly_data`) expects a *source of truth* for:
    - Selected markets.
    - Per‑market hyperparameters.[^1]
- `data_updater` currently populates Sheets, which human operators then edit; this human edit loop is what will be replaced by an automated selection module while keeping a straightforward interface to `poly_data`.[^1]

***

### 4. Product Requirements

#### 4.1 Automated Market Selection Engine

**R1.1 Fetch \& maintain Polymarket universe**

- The system shall periodically fetch all active Polymarket markets from the Gamma API (`/events` and `/markets` endpoints) and maintain a local representation.[^4][^5][^3]
- Market representation must include:
    - IDs (market id, CLOB pair token ids).
    - Event metadata (title, category, negRisk, event type).[^6][^7]
    - Status (active/closed, enableOrderBook flag).
    - Prices, spreads, volume metrics (24h/7d), and open interest where available.[^8][^4][^3]

**R1.2 Metric \& feature computation**

- For each market, compute:
    - 24h and 7‑day volume (in USDC terms).
    - Average/median bid‑ask spread over a rolling window (from order book snapshots or trades).[^3][^2]
    - Volatility estimate over a configurable lookback (e.g., realized vol of midprice).[^8][^2]
    - Time to resolution (current time vs market end time).[^3]
    - Liquidity depth around mid (e.g., sum of depth within ±x% of mid).[^8][^3]

**R1.3 Heuristic scoring**

- Implement a configurable scoring function, e.g.:
    - Score = weighted sum of normalized volume, spread (inverted), volatility, time‑to‑resolution desirability, and optionally reward signals (if accessible).[^9][^2]
- Scores must be:
    - Deterministic for given inputs.
    - Configurable via global weight parameters exposed in the UI and stored in config.[^2]

**R1.4 Automated selection logic**

- The engine **must automatically select** which markets will be “active for MM” based on score thresholds and guardrails (min volume, max time to expiry, etc.).[^2][^1]
- The selection algorithm shall:
    - Enforce a global max number of active markets (e.g., top N by score subject to constraints).[^2]
    - Automatically **add** markets entering the eligible region and **drop** markets falling below a lower threshold (hysteresis to avoid churn).
    - Support exclusion rules (blacklist) for markets that should *never* be quoted (user‑configurable).[^1]

**R1.5 Integration with `poly-maker` core**

- The output of the selection engine shall be a **structured config** consumable by the existing MM pipeline, replacing the Sheets `Selected Markets` tab.[^1]
- For backward compatibility, a transitional mode can:
    - Either write back into Google Sheets (so `poly_data` remains unchanged initially).
    - Or, in later phase, have `poly_data` read from a local DB/JSON/CSV source via a new config loader in `poly_utils`.[^1]

**R1.6 Automatic parameterization**

- For each auto‑selected market, default MM hyperparameters shall be assigned based on:
    - Global templates (e.g., “conservative”, “baseline”, “aggressive”).[^2]
    - Market category (sports, politics, crypto‑related events, etc.) and liquidity attributes, using heuristics similar to those described in the original write‑up (tighter spreads in liquid markets, wider in volatile ones).[^2]
- These parameters are written to the same source `poly_data` reads from (initially Sheets, later DB).[^1]

***

#### 4.2 Backend API Layer

**R2.1 Read APIs (monitoring \& analytics)**
Provide REST (or GraphQL) endpoints:

- `GET /markets`
    - Returns list of all known markets with:
        - Core metadata and metrics.
        - Current score and status (`eligible`, `active`, `excluded`).[^4][^3]
- `GET /markets/active`
    - Subset of markets the engine currently instructs `poly-maker` to quote.[^1]
- `GET /markets/{id}`
    - Detailed view for a single market:
        - Raw metrics.
        - Scoring breakdown (contribution of each factor).
        - Current MM parameters and engine decision (why active/inactive).[^2]
- `GET /selection/config`
    - Current global selection config: weights, thresholds, max markets, exclusion lists, refresh interval, etc.[^2]

**R2.2 Write APIs (configuration, not manual selection)**

- `POST /selection/config`
    - Update global selection weights and thresholds (with validation and versioning).[^2]
- `POST /markets/{id}/override`
    - Optional, but if included should only support:
        - Overrides of MM parameters (e.g., adjust spread, inventory cap).
        - Explicit exclusion or forced inclusion flags *with clear warnings*; the default mode is still auto‑selection, but this endpoint allows advanced users to override.[^2][^1]

**R2.3 Process control hooks (later phases)**

- `GET /bot/status`
    - Reflects MM engine status (running/stopped) and last sync with selection engine.[^1]
- `POST /bot/pause` / `POST /bot/resume`
    - High‑level controls, integrated with the MM main loop.

***

#### 4.3 UI Requirements

**R3.1 Market universe explorer**

- Screen shows table/grid of all markets from `GET /markets`, with columns:
    - Title, event category, negRisk indicator.
    - 24h/7d volume, current spread, time to resolution, volatility proxy, open interest if available.[^6][^8][^3]
    - Engine score, active/eligible flags.
- User can:
    - Sort and filter by any metric.
    - Toggle filters (e.g., “only candidate markets”, “only active markets”).

**R3.2 Selection engine transparency view**

- For any market, clicking opens a detail drawer:
    - Shows scoring formula and contributions.
    - Lists reasons for inclusion/exclusion (“Below min volume”, “Blacklisted”, “Score < lower threshold”).[^2]
- Provides visibility into the current global selection config (weights, thresholds).

**R3.3 No manual checkbox selection as default mode**

- The primary user interaction is tuning **selection heuristics**, not manually ticking boxes of markets to trade.
- UI may show counts like “Total markets”, “Eligible”, “Active”, with time series of active market count and realized PnL by market cohort; user sees but does not micro‑select.

**R3.4 Parameter inspection \& tuning**

- For each active market, display current MM hyperparameters (spread, size, inventory caps, etc.) loaded from the same source `poly_data` reads.[^1]
- Allow:
    - Editing parameter templates and applying them to multiple markets by rule (e.g., apply “baseline template” to all markets with volume between X and Y).
    - Optional per‑market overrides for advanced users.

***

### 5. Technical Design \& Phased Plan (for codegen agents)

#### Phase 0 – Analysis \& Integration Contract (1–2 days)

**Objectives**

- Understand the exact contract between `poly_data` and Google Sheets today.
- Define replacement data source format and adapters.

**Tasks**

1. **Code inspection tasks**
    - Locate where `Selected Markets` and `Hyperparameters` are read in `poly_data` / `poly_utils`.[^1]
    - Document expected schema: column names, datatypes, required vs optional fields.
2. **Config abstraction design**
    - Define Python interface:
        - `ConfigProvider.get_selected_markets()`
        - `ConfigProvider.get_hyperparams()`
        - `ConfigProvider.set_hyperparams()`
    - Provide two implementations:
        - `SheetsConfigProvider` (current).
        - `LocalConfigProvider` (new, DB/JSON backed).
3. **Non‑functional requirements spec**
    - Latency needs for selection updates vs MM loop.
    - Failure modes (e.g., selection engine down → keep last known set).

**Deliverables**

- Design doc with interface signatures and schemas.
- Stubs for `config_provider.py` and unit tests.

***

#### Phase 1 – Market Data \& Local Store (backend service) (3–5 days)

**Objectives**

- Build a dedicated service to fetch, enrich, and persist Polymarket markets independent of Sheets.[^5][^4][^3]

**Tasks**

1. **Gamma API client**
    - Implement Python client for:
        - `GET /events` and `GET /markets` to fetch all active markets (as per Gamma “Fetch markets” guide).[^5][^4][^3]
    - Handle pagination, retries, and rate limits.
2. **Data model \& local DB**
    - Define SQL schema (SQLite/Postgres):
        - `events`, `markets`, `metrics`, `scores`.
    - Write migration/DDL scripts.
3. **Metric computation worker**
    - Job to:
        - Pull order book / trade data where accessible (via Gamma or other documented endpoints).[^8][^3]
        - Compute volume, spreads, volatility, depth.
        - Store metrics in DB with timestamped snapshots.
4. **Integration point**
    - Expose internal Python function `get_market_universe()` used by later selection engine and by API layer.

**Deliverables**

- `market_data_service` module, database migrations, and tests.

***

#### Phase 2 – Selection Engine Core (3–5 days)

**Objectives**

- Implement scoring and selection logic, decoupled from UI, integrated with DB and `ConfigProvider`.

**Tasks**

1. **Scoring implementation**
    - Implement `score_market(market, metrics, config)` returning scalar score and factor breakdown.
    - Support configurable weights, normalization, and thresholds stored in a `selection_config` table.
2. **Selection loop**
    - A periodic job (e.g., every minute):
        - Fetch all candidate markets from DB.
        - Compute scores.
        - Apply rules to compute:
            - Active set.
            - Candidate/eligible set.
            - Excluded set.
    - Persist decisions in `selection_state` table.
3. **ConfigProvider integration**
    - Implement `LocalConfigProvider` that:
        - Reads `selection_state` → active markets.
        - Generates or updates `hyperparameters` rows for each active market from templates.
    - Provide a compatibility layer that can:
        - Either write this into Sheets (transitional).
        - Or, once wired, serves as the *primary* config source for `poly_data`.
4. **Logging \& observability**
    - Log selection changes with reasons (added/removed and key metrics).

**Deliverables**

- `selection_engine` module with unit tests.
- Updated config layer with both providers and a feature flag to switch providers.

***

#### Phase 3 – API Layer (FastAPI or similar) (3–4 days)

**Objectives**

- Provide a well‑documented HTTP interface that surfaces all needed data to the UI and operators.

**Tasks**

1. **Service skeleton**
    - Implement FastAPI app with routers for:
        - `/markets`
        - `/markets/active`
        - `/markets/{id}`
        - `/selection/config`
2. **DTOs \& serialization**
    - Define Pydantic models for:
        - `MarketDTO` (fields from DB + selection state + config).
        - `SelectionConfigDTO`.
        - `SelectionDecisionDTO`.
3. **Config endpoints**
    - Implement `GET` and `POST` for selection config:
        - Load from `selection_config`.
        - Validate and write updates; trigger reload in selection engine.
4. **Security \& access**
    - For now, implement a minimal API key / token guard from env.

**Deliverables**

- Running API service, OpenAPI docs, and integration tests hitting DB.

***

#### Phase 4 – UI Layer (Dashboard for Monitoring \& Config) (5–7 days)

**Objectives**

- Provide a lightweight web UI for monitoring market selection and configuration; no direct market checkbox selection as default mode.

**Tasks**

1. **UI framework setup**
    - Choose React + Next.js or similar SPA, with a service file calling the backend API.
2. **Market explorer page**
    - Table of markets from `/markets`:
        - Sorting, filtering, column visibility.
    - Indicators for status (`active`, `eligible`, `excluded`) and score.
3. **Market detail view**
    - Drawer or page that:
        - Shows metrics charts (volume, spread, score over time).
        - Provides scoring factor breakdown and explanation of decision.
4. **Selection config page**
    - UI to view and edit global selection weights and thresholds via `/selection/config`.
    - Provide previews/estimates: “With this configuration, N markets would be active.”
5. **Parameter templates page**
    - For now, static JSON templates editable in UI, saved into DB and applied by selection engine.

**Deliverables**

- UI project with 3 core pages, integrated via API, plus tests for basic flows.

***

#### Phase 5 – Wiring to `poly-maker` Main Loop (2–4 days)

**Objectives**

- Replace Google Sheets as the operational source of truth (or wrap them) and connect MM runtime to the new engine.

**Tasks**

1. **ConfigProvider switch**
    - Modify `poly_data` initialization to call `ConfigProvider` instead of directly using Sheets utilities.
    - Add a configuration flag: `CONFIG_BACKEND = sheets|local`.
2. **Runtime validation**
    - Ensure:
        - `main.py` correctly receives active market IDs and hyperparameters from `LocalConfigProvider`.
    - Add health check:
        - If selection engine fails, the MM loop continues with the last known set for a grace period, then pauses gracefully.
3. **Migration strategy**
    - Provide a script to:
        - Export current Sheets config and import into DB.
        - Write initial templates based on November defaults that were included in the original Google Sheets.[^1]

**Deliverables**

- Updated `poly_data` and `poly_utils` code; migration script; end‑to‑end test scenario with paper/sandbox mode.

***

### 6. Future Extensions (Design Hooks Only, No Immediate Implementation)

- **Instrument abstraction**:
    - Define a base `Instrument` and `VenueAdapter` interface used already by the selection engine and config provider, so future crypto/sports adapters can plug into the same mechanism.[^10][^11]
- **Strategy libraries**:
    - Store multiple strategy templates per instrument type and timeframe (HFT/MFT/LFT) and link them to selection outputs.
- **Advanced analytics**:
    - Enrich `poly_stats` integration for attribution by market, selection cohort, and day, then surface in the UI for “market health” and “engine performance” dashboards.[^9][^2][^1]

***

### 7. Acceptance Criteria Summary

- The MM bot can run **with zero manual editing of Google Sheets** while still selecting profitable, liquid markets via heuristics based solely on Polymarket data.[^3][^2][^1]
- Operators have a dashboard to:
    - See every active market, its metrics, and engine decision rationale.
    - Adjust global selection knobs and parameter templates without editing spreadsheets.
- Swapping back to the legacy Sheets config is possible via a config flag during initial rollout, but the **default and supported path** is the automated selection + local config pipeline.
<span style="display:none">[^12][^13][^14][^15][^16][^17][^18][^19][^20]</span>

<div align="center">⁂</div>

[^1]: https://github.com/warproxxx/poly-maker

[^2]: https://news.polymarket.com/p/automated-market-making-on-polymarket

[^3]: https://docs.polymarket.com/developers/gamma-markets-api/overview

[^4]: https://docs.polymarket.com/developers/gamma-markets-api/fetch-markets-guide

[^5]: https://docs.polymarket.com/developers/gamma-markets-api/get-markets

[^6]: https://docs.polymarket.com/developers/gamma-markets-api/gamma-structure

[^7]: https://docs.polymarket.com/developers/neg-risk/overview

[^8]: https://docs.bitquery.io/docs/examples/polymarket-api/

[^9]: https://www.linkedin.com/posts/dmitry-belaventsev_why-polymarket-needs-market-makers-and-how-activity-7394741975767330816-Xgau

[^10]: https://github.com/Polymarket/poly-market-maker

[^11]: https://news.polymarket.com/p/meet-your-market-maker

[^12]: https://github.com/warproxxx

[^13]: https://github.com/warproxxx/poly_data

[^14]: https://x.com/defiance_cr

[^15]: https://github.com/warproxxx/poly-maker/security

[^16]: https://x.com/AlexLau01508216

[^17]: https://github.com/warproxxx/poly_data/activity

[^18]: https://help.polkamarkets.com/how-polkamarkets-works/automated-market-maker-(amm)

[^19]: https://x.com/0x9seed?lang=en

[^20]: https://github.com/warproxxx/poly_data/actions

