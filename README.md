# legecy007 — Frontend / Dashboard Lead

| | |
|---|---|
| **Weight** | 15% |
| **GitHub** | [@legecy007](https://github.com/legecy007) |
| **Role** | Frontend / Dashboard Lead |
| **Component** | React 19 + 21 screens + PWA + 4 themes |
| **Full project** | [`project/`](project/) — complete pipeline, runs standalone |

---

## 1. Executive summary

legecy007 owns the **face of the project**: the React 19 + TypeScript + Tailwind dashboard that turns
the warehouse and the REST API into a product people can actually use. He built **21 screens** —
dashboard KPIs, catalog and product detail, change feeds, analytics, forecasting, DQ quality, pipeline
control, sources, reports, the query lab and the builder — plus the design system that makes them feel
native: **light / dark / midnight / high-contrast themes** with a zero-flash pre-paint script, a
mobile-first layout (drawer sidebar, phone tab bar, safe areas), a **PWA** packaging, a command palette,
silent-reload data policy and modern scrollbars.

The design principle he enforces: **instant, quiet, and readable everywhere** — data refreshes without
flicker, themes never flash on load, and every screen works from a phone to a wide desktop.

```mermaid
flowchart TB
    subgraph APP["React 19 app — frontend/src"]
        MAIN["main.tsx"] --> ROUTER["App.tsx<br/>router + layout shell"]
        ROUTER --> PAGES["21 screens (pages/)"]
        ROUTER --> COMP["components/<br/>sidebar · theme switcher · command palette · charts"]
        PAGES --> HOOKS["hooks/<br/>data hooks · silent reload"]
        HOOKS --> LIB["lib/<br/>API client · formatters · helpers"]
    end
    COMP --> THEMES["styles/<br/>light · dark · midnight · high-contrast"]
    LIB -->|"/api/v1 REST + SSE stream"| API["FastAPI platform 👑"]
```

---

## 2. The 21 screens

| # | Screen | What it shows |
|---|--------|---------------|
| 1 | `Dashboard` | KPI cards, pipeline health, movers at a glance |
| 2 | `Catalog` | import & manage the project's own catalog |
| 3 | `Products` | searchable product list across all sources |
| 4 | `ProductDetail` | one product: history, price chart, events, availability |
| 5 | `Categories` | category tree, price index, concentration |
| 6 | `Changes` | price-change & lifecycle-event feed |
| 7 | `Analytics` | market analytics (volatility, positioning, overlap) |
| 8 | `Forecast` | forecasting & anomaly detection |
| 9 | `Quality` | DQ score, 6 dimensions, per-rule results |
| 10 | `Pipeline` | run control, history, timings, counters |
| 11 | `Sources` | 34 sources, probes, compliance posture |
| 12 | `Alerts` | alert rules and notification feed |
| 13 | `Reports` | report generation (CSV / PDF) |
| 14 | `QueryLab` | guarded SQL query lab |
| 15 | `Builder` (incl. AggregateBuilder) | aggregate builder: grouping, multi-level sorting, pins |
| 16 | `Features` | the 476-feature catalogue, rendered live from `/meta/features` |
| 17 | `Webhooks` | webhook config + delivery history |
| 18 | `Audit` | platform audit log |
| 19 | `Users` | user & role administration |
| 20 | `Account` | profile, password, 2FA, sessions |
| 21 | `Settings` | application settings |

Plus utility pages: `Login` (JWT + 2FA flow) and `NotFound` (404).

---

## 3. Theme system — four themes, zero flash

```mermaid
flowchart LR
    PRE["Pre-paint inline script<br/>reads saved theme BEFORE React mounts"] --> LS[("localStorage")]
    LS --> SW["Theme switcher in the sidebar"]
    SW --> T1["light"]
    SW --> T2["dark"]
    SW --> T3["midnight"]
    SW --> T4["high-contrast"]
    T1 & T2 & T3 & T4 --> CSS["Tailwind tokens in styles/"]
    CSS --> SCREENS["all 21 screens re-skin instantly"]
```

- The saved theme is applied **before first paint** — no white flash, ever.
- Tailwind design tokens keep the four palettes consistent across every component.
- High-contrast mode targets accessibility; midnight reduces blue light.

---

## 4. Mobile-first & PWA

```mermaid
flowchart LR
    M["Phone viewport"] --> DRAWER["Drawer sidebar"]
    M --> TAB["Phone tab bar"]
    M --> SAFE["Safe-area insets<br/>notches · home indicator"]
    PWA["public/ — manifest + icons"] --> INSTALL["Installable PWA"]
    COMP["Command palette"] --> JUMP["Jump to any of the 21 screens"]
```

| Concern | Solution |
|---------|----------|
| Small screens | drawer sidebar + bottom tab bar instead of a squeezed desktop layout |
| Notched phones | safe-area insets on all fixed chrome |
| Installability | PWA manifest + icons in `frontend/public/` |
| Speed | Vite build, code-splitting per screen |
| Long lists | modern, theme-aware scrollbars |

---

## 5. Data policy — instant but quiet

```mermaid
sequenceDiagram
    autonumber
    participant UI as Screen
    participant H as hooks/
    participant API as /api/v1

    UI->>H: mount / focus / poll tick
    H->>API: fetch (cache-aware)
    alt unchanged
        API-->>H: 304 / identical payload
        H-->>UI: keep current state — no flicker, no scroll jump
    else fresh data
        API-->>H: new payload
        H-->>UI: update in place, preserve scroll & selection
    end
```

- **Silent reload**: screens refresh in place — the user never sees a spinner flash mid-read.
- **Realtime**: the SSE stream router (`stream`) pushes pipeline and change events to the UI.
- **Command palette**: keyboard-first navigation across all screens.

---

## 6. Files he delivered (inside `project/`)

| Path | Deliverable |
|------|-------------|
| `frontend/src/App.tsx`, `main.tsx` | router + app shell |
| `frontend/src/pages/` | 21 screens + `Login` / `NotFound` |
| `frontend/src/components/` | sidebar, theme switcher, command palette, charts, tables |
| `frontend/src/hooks/` | data fetching, silent reload, polling |
| `frontend/src/lib/` | API client, formatting, helpers |
| `frontend/src/styles/` | Tailwind tokens, 4 themes, scrollbars |
| `frontend/public/` | PWA manifest, icons, static assets |
| `frontend/` | Vite config, ESLint, Tailwind, Dockerfile, nginx.conf |
| `frontend/src/test/` | `Dashboard.test.tsx`, `screens.test.tsx`, `Sources.test.tsx` |

> `node_modules/` and `dist/` are excluded from the copy — run `npm install && npm run build` inside
> `frontend/` to regenerate.

## 7. Responsibilities (from `app/core/team.py`)

- React 19 + TypeScript + Tailwind + ReCharts dashboard (21 screens)
- Light/dark/midnight/high-contrast themes, zero-flash pre-paint
- Mobile-first: drawer sidebar, phone tab bar, safe areas, PWA
- Silent-reload data policy, command palette, modern scrollbars

## 8. Run & verify

```bash
cd project/frontend
npm install
npm run dev        # local dev server with HMR
npm run build      # production build served by Nginx in the Docker stack
npm test           # vitest: Dashboard · screens · Sources
```

Then open `http://localhost:8080` on the Docker stack (Nginx serves the built app).
