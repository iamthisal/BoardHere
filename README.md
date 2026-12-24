# BoardHere

BoardHere is a local transport-planning prototype built for **Intellicon '26**, organized by **AIESEC in SLIIT**. It helps bus riders around Orion City and Orugodawatta compare where to board, whether to walk or take a short ride to the stop, and how much time or money each option could save.

The demo compares a full PickMe ride, two buses, a PickMe hop plus a bus, and walking plus a bus. Its seven illustrative destinations are Maharagama, Homagama, Nugegoda, Kottawa, Colombo Fort, Battaramulla, and Kaduwela.

![Desktop journey results with estimated costs and times alongside the journey map](docs/screenshots/desktop-results.png)

Desktop screenshot from an earlier version of the prototype.

## What the prototype does

- Offers searchable starting places and destinations. The starting point can also come from manual coordinates, a map click, or browser geolocation with permission.
- Ranks options by cheapest, fastest, or most comfortable, taking the rider's available minutes into account.
- Shows estimated fares, journey and wait times, walking distance, crowd levels, arrival times, savings versus a full ride, and a score breakdown for each option.
- Filters and sorts the returned options and compares up to three journeys side by side. The API recommendation stays marked when the display order changes.
- Draws the selected journey on a Leaflet map and accepts one-tap crowd reports for bus legs.

## Architecture

The frontend uses React, TypeScript, Vite, and React Leaflet. FastAPI runs on Python 3.12 with Uvicorn and accesses PostgreSQL 17 through Psycopg. Docker Compose runs the API and database. Vite serves the frontend on the host.

```mermaid
flowchart TD
    GPS["Browser geolocation"] -->|Origin coordinates| Web["React and TypeScript frontend"]
    Web <-->|Map selection and journey sketches| Map["Leaflet"]
    OSM["OpenStreetMap tile service"] -->|Basemap tiles| Map
    Web <-->|Stops, recommendations and crowd reports| API

    subgraph Compose["Docker Compose"]
        subgraph App["api service"]
            API["FastAPI REST API"] --> Engine["Recommendation engine"]
            API --> Reports["Crowd report validation and lookup"]
            Engine --> Estimates["Journey estimation"]
            Estimates --> Boarding["Eligible boarding-point selection"]
            Estimates --> Time["Asia/Colombo time model"]
            Estimates --> Fresh["Fresh crowd report selection"]
            Estimates -->|Estimated options| Rank["Weighted scoring and budget-aware ranking"]
        end
        subgraph Storage["db service"]
            DB[("PostgreSQL")]
        end
        API -->|Catalog lookups and health check| DB
        Engine -->|Catalog and recent reports snapshot| DB
        Reports <-->|Write and read bus-leg reports| DB
    end
```

## How recommendations work

**Boarding points.** Browser geolocation supplies origin coordinates. For walk-plus-bus options, the engine looks for the closest boardable stop before the requested alighting stop in the same route pattern. It estimates walking distance as haversine distance multiplied by 1.3 and walking time at 4.5 km/h. Walk access over 2.4 km is excluded.

**Journey time.** The engine uses Sri Lanka time (`Asia/Colombo`) to select weekday morning peak, midday, evening peak, night, or weekend. Hand-set profiles supply travel-time multipliers, waits, and default crowd levels per leg. Total journey time includes walking, riding, and waiting.

**Crowd reports.** The engine uses the latest bus-leg report from the 30 minutes leading up to the selected journey time. A report exactly 30 minutes old has expired. The UI timestamps reports with the selected journey time, and the API rejects future-dated submissions. A fresh report overrides the default crowd estimate and can change the ranking.

**Ranking.** The engine normalizes cost, total time, worst bus-leg crowd, and walking distance across eligible options. It sums the weighted values using the selected preference. Options within the time budget come first, followed by lower scores and then option ID as the tie-breaker. With the same inputs, resolved time, and database snapshot, the result is deterministic. No trained machine-learning model is used.

| Preference | Cost | Time | Crowd | Walking |
| --- | ---: | ---: | ---: | ---: |
| Cheapest | 60% | 15% | 10% | 15% |
| Fastest | 15% | 60% | 10% | 15% |
| Comfortable | 10% | 20% | 45% | 25% |

See the [recommendation rules](docs/rules.md) and [database and API reference](docs/database.md).

## Run locally

Use Node.js 22.6 or later and a running Docker Engine with Docker Compose v2, such as Docker Desktop. Python runs in the API container.

```sh
npm ci
docker compose up -d --wait db
npm run db:seed
docker compose up -d --build api
npm run dev
```

Open [BoardHere](http://localhost:5173/). FastAPI provides [interactive API docs](http://localhost:8000/docs) and a [database health check](http://localhost:8000/health). Optional port and API URL settings are in [.env.example](.env.example). Keep database credentials out of frontend variables.

The demo starts at 08:00 on Wednesday, 14 October 2026. Try 14:00 and 17:00 on the same day to compare time profiles, or turn off the time override to use the API's current time.

To stop, press Ctrl+C in the Vite terminal and run `docker compose down`. The named database volume retains the seeded catalog and crowd reports.

## Verification

Verified locally on Windows with Node.js 22.17.1, Docker Desktop, and Microsoft Edge.

| Check | Passed | Failed | Skipped |
| --- | ---: | ---: | ---: |
| Backend pytest | 175 | 0 | 0 |
| PostgreSQL | 5 | 0 | 0 |
| Frontend API client | 4 | 0 | 0 |
| Frontend components and journey controls | 14 | 0 | 0 |
| Playwright browser scenario | 1 | 0 | 0 |

Playwright runs a single browser scenario covering all seven destinations, nine preference and time combinations, time budgets, filters, sorting, comparison, crowd reporting, retry and empty states, and desktop, tablet, and mobile layouts. Pytest emitted one deprecation warning from Starlette's test client.

The production frontend build and Docker Compose configuration validation passed. The API image built successfully, and `/health` confirmed the connection to the seeded PostgreSQL database.

Run these commands from the repository root after starting and seeding PostgreSQL.

```sh
docker compose run --rm -T --no-deps api python -m pytest -q
npm run test:database
npm test
npm run test:web
npm run build
docker compose config --quiet
```

For the Playwright check, keep both the API and frontend running. On Windows, run `npm run setup:browser` and then `npm run test:e2e`. The setup puts Playwright tooling in `.qa/` and uses installed Microsoft Edge. On other platforms, install Playwright under `.qa/browser` and set `BROWSER_EXECUTABLE` to a Chromium executable. `FRONTEND_URL` can override the local Vite URL. The browser check needs access to OpenStreetMap tiles.

## Limitations and data sources

- BoardHere is a local working prototype intended for demonstration only. It uses a seeded catalog and accepts origins within an estimated 10 km of Orion City, subject to boarding eligibility. Use verified local information for real journeys.
- Fares, durations, waits, crowd estimates, stop coordinates, and route alignments are estimated and unverified. PickMe fares are fixed demo values. The prototype has no live pricing, bookings, or timetables.
- Map lines are journey sketches connecting points. Street directions, walking paths, and crossing conditions are outside the demo's scope.
- Crowd reports are unverified passenger input. The device's location accuracy depends on browser permission and available positioning.

The [source-status sheet](docs/data-sources.md) records the provenance and verification status of the demo data.

## Repository structure

| Path | Contents |
| --- | --- |
| `src/` | React UI, API client, geolocation input, and Leaflet map |
| `backend/app/` | FastAPI endpoints, recommendation rules, and database access |
| `backend/tests/` | Pytest coverage for the API and recommendation engine |
| `database/` | PostgreSQL migrations and estimated demo seeds |
| `tests/` | API client, React rendering, PostgreSQL, and Playwright checks |
| `scripts/` | Local seed and test tooling |
| `docs/` | Data sources, rule details, database reference, and desktop screenshot |
| `compose.yaml` | Local API and PostgreSQL services |
