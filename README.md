<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/dark/header.svg"><img src="docs/assets/light/header.svg" alt="SirenGrid on the real streets of Nasr City, Cairo. The engine sends an ambulance 3:43 away instead of the nearest one at 3:16, which would leave a coverage gap. 416 population zones, 36 benchmark scenarios, 686 backend tests." width="100%"></picture>

SirenGrid turns one emergency report into a coordinated response: which units to send, which streets they take, what the rest of the city loses while they are gone, and which hospital to warn. When something breaks, it plans again. A human approves every critical step.

<sub><code>FastAPI</code> <code>SQLite</code> <code>WebSockets</code> <code>React</code> <code>TypeScript</code> <code>MapLibre</code> <code>Flutter</code> <code>OSMnx</code></sub>

> Built by team **Code Titans** for the **IMPACT ECU 2026** hackathon. This is my fork of the [team repository](https://github.com/MahmoudNagiubX/SirenGrid). I worked mainly on the backend decision engine: [see my part](#my-part).

[The decision](#the-decision-that-matters) · [One incident](#one-incident-start-to-finish) · [Citizen app](#the-citizen-app) · [Benchmark](#does-it-beat-sending-the-nearest-unit) · [Architecture](#architecture) · [Real or simulated](#what-is-real-and-what-is-simulated) · [Run it](#run-it)

## The decision that matters

The obvious move is to send the nearest ambulance. In this run, SirenGrid did not.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/dark/tradeoff.svg"><img src="docs/assets/light/tradeoff.svg" alt="Two maps of Nasr City for the same incident. Nearest ambulance: 3:16 to arrive, 63 zones lose cover, 710K people covered. SirenGrid choice: 3:43 to arrive, 24 zones lose cover, 731K people covered." width="100%"></picture>

It chose a unit that arrives **27 seconds later** and keeps about **21,000 more people** within ten minutes of help if a second emergency happens. The operator sees both options and makes the call.

Every option gets a score, and the lowest wins:

| What it weighs | Weight | Question it answers |
| :-- | --: | :-- |
| **Coverage** | 0.40 | How many people can still be reached in ten minutes? |
| **Arrival time** | 0.35 | How soon does the last required unit arrive? |
| **Reserves** | 0.20 | Is any type of unit now fully used up? |
| **Repositioning** | 0.05 | How far must another unit move to fill the gap? |

These weights are prototype settings chosen by the team, not values from an emergency service.

## One incident, start to finish

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/dark/story.svg"><img src="docs/assets/light/story.svg" alt="Report: collision with two casualties. Plan: six options scored. Approve: a human commits the units. Breakdown: the ambulance fails on the way. Replan: a new unit is proposed, 4:28 away, and waits for approval." width="100%"></picture>

**The plan.** One recommendation, with the alternatives open beside it. Nothing is dispatched yet.

<img src="docs/assets/command-center-plan.webp" alt="Command center showing three response plans for a collision on Ibn El Nafis St, with arrival times, coverage and the recommended route on the map." width="100%">

**The replan.** The assigned ambulance goes out of service mid-route. A replacement is ready, but the current response stays active until the operator approves the change.

<img src="docs/assets/command-center-replan.webp" alt="Command center after the ambulance becomes unavailable, showing a pending replacement at 4:28, two alternatives and the approval buttons." width="100%">

<sub>Screenshots and figures come from a local run of this code with the seeded demo units. Travel times use OpenStreetMap base speeds, without live traffic. The street-tile background is not shown.</sub>

## The citizen app

A request can also start on a phone. The citizen confirms once, then follows the same response the operator sees.

<table>
<tr>
<td align="center" width="25%"><img src="docs/assets/readme/mobile-home.webp" alt="Home screen with ambulance, fire, police and general buttons." width="100%"><br><sub><b>1.</b> Choose a service</sub></td>
<td align="center" width="25%"><img src="docs/assets/readme/mobile-confirm.webp" alt="A sheet asking the citizen to confirm the ambulance request." width="100%"><br><sub><b>2.</b> Confirm once</sub></td>
<td align="center" width="25%"><img src="docs/assets/readme/mobile-review.webp" alt="The request was received and the command center is reviewing it." width="100%"><br><sub><b>3.</b> An operator reviews it</sub></td>
<td align="center" width="25%"><img src="docs/assets/readme/mobile-tracking.webp" alt="Map with the ambulance on its way, four minutes away." width="100%"><br><sub><b>4.</b> Track the ambulance</sub></td>
</tr>
</table>

**The other side.** An app request in the command center, with its ambulance on the way.

<img src="docs/assets/readme/web-citizen-request.webp" alt="Command center showing an ambulance request from the citizen app, its route on the map and the ambulance 34% along the route." width="100%">

<sub>Images in this section are from the team repository and use made-up people and incidents. The command center layout has changed slightly since. © OpenStreetMap contributors.</sub>

## Does it beat sending the nearest unit?

Sometimes. The benchmark runs 36 fixed scenarios against a greedy baseline that always sends the nearest suitable units.

- In **28 of the 31** solvable scenarios, both pick the same units.
- In the other **3**, SirenGrid accepts a slower arrival to protect coverage:

| Scenario | Arrival | Covered: nearest | Covered: SirenGrid |
| :-- | --: | --: | --: |
| Public alert | +55 s | 95.5% | **98.6%** |
| Two incidents at once | +2 s | 94.3% | **98.6%** |
| Unit out of service | +52 s | 94.3% | **95.5%** |

In the remaining **5** scenarios there are not enough units, and both engines say so instead of inventing a plan.

The "covered" columns show the share of people still within ten minutes of a unit after dispatch. The scenarios are synthetic, on real roads and population data. Raw results are in [`data/evaluation/phase08`](data/evaluation/phase08).

<details>
<summary><b>Averages and test layers</b></summary>

| Mean over the 31 solvable scenarios | Nearest unit | SirenGrid |
| :-- | --: | --: |
| Arrival time | 166.4 s | 169.9 s |
| Population covered after dispatch | 91.6% | 91.9% |

The averages are close because most scenarios have the same answer.

The system features a decoupled, two-layer evaluation suite:
- **Layer A (Comparative Benchmark):** 36 deterministic scenarios comparing greedy baseline dispatch against SirenGrid's joint coverage-aware optimization. Evaluated across multi-dimensional metrics (ETA, coverage preservation, reserve resilience, hospital outcomes, replan response, failure handling).
- **Layer B (Production Acceptance):** 10 end-to-end integration scenarios verifying REST API lifecycle transitions, optimistic concurrency versioning, and database persistence.

</details>

## Architecture

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/dark/system.svg"><img src="docs/assets/light/system.svg" alt="The Flutter citizen app and the React command center both use one FastAPI backend with intake, planning, routing, coverage, hospitals and replanning. It is built on OpenStreetMap roads, WorldPop population zones and optional TomTom traffic." width="100%"></picture>

| Piece | What it does | Code |
| :-- | :-- | :-- |
| **Routing** | Shortest paths on the Nasr City road graph, with live traffic when it is available | [`routing.py`](backend/app/routing.py) |
| **Coverage** | Checks all 416 population zones against a ten-minute target for every unit type needed | [`coverage.py`](backend/app/coverage.py) |
| **Planning** | Generates, scores and compares up to 50 unit combinations | [`candidate_evaluation.py`](backend/app/candidate_evaluation.py) |
| **Replanning** | Decides whether a change matters, then proposes a replacement without touching the live plan | [`replanning.py`](backend/app/replanning.py) |
| **Hospitals** | Ranks hospitals by the trip from the patient, then sends a simulated pre-alert | [`hospital_api.py`](backend/app/hospital_api.py) |
| **Safety** | Version checks and write locks, so two operators cannot approve conflicting plans | [`planning.py`](backend/app/planning.py) |

<details>
<summary><b>Operational hardening</b></summary>

- **Single-Worker FastAPI Backend:** Local in-memory graph state and WebSocket coordination are owned by a single-process runtime.
- **SQLite Concurrency Safeguards:** Explicit 5000ms busy timeout and `BEGIN IMMEDIATE` write serialization prevent lock contention under concurrent operations.
- **Referential Integrity:** Domain relationships and state transitions are strictly enforced via application validations and lifecycle guards.
- **Non-Blocking Operations Stream:** WebSocket broadcasts are fire-and-forget; stalled client sockets never block API transactions, and REST serves as the canonical state recovery path.
- **Strict Security Fences:** Explicit credentialed CORS allowlists (wildcards rejected) and media file signature validation.

</details>

## What is real and what is simulated

| Real | Simulated |
| :-- | :-- |
| Nasr City road network (OpenStreetMap) | Emergency units and their movement |
| Population per zone (WorldPop 2025) | Hospital load, capacity and pre-alerts |
| Hospital locations | Traffic-light priority and driver alerts |
| Live traffic, when a TomTom key is set | Citizen identity: demo accounts only |

SirenGrid supports decisions. It is not connected to any real emergency service, and no government partnership is claimed.

<details>
<summary><b>Product boundary</b></summary>

SirenGrid is a **decision-support and coordination system**, not an autonomous emergency commander.

The AI can understand, correlate, simulate, compare, recommend, and explain. Critical operational actions remain under **human approval**.

Government dispatch systems, physical traffic-light control, live hospital-capacity systems, and citywide public alerts are treated as **simulated integrations** unless a real authorized connection is available.

The Citizen Mobile App request flow is a **real prototype flow** against this backend, but citizen identity is **synthetic/demo** (no real National-ID/KYC), Police/General requests are **operator handoff/review** (no invented police optimizer), and Device GPS and registered address remain **separate** concepts. **Firebase/FCM is citizen notification transport only** — not operational truth and not an authentication replacement.

</details>

## My part

SirenGrid is a team project. I wrote 108 commits, mostly in the backend:

- the planning engine: candidate generation, coverage scoring and repositioning
- replanning after a unit, hospital or route problem
- traffic-aware routing data, hospital selection and the simulated corridor and driver alerts
- the incident intake and evidence review APIs
- the 36-scenario benchmark

Teammates built the command center interface and the Flutter app, and contributed across the backend. The full history is in the commits.

## Run it

You need Python 3.12 and Node.js.

**1. Backend**

```bash
git clone https://github.com/karimsamer100/SirenGrid.git
cd SirenGrid/backend
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m app.seed             # adds the demo units
uvicorn app.main:app --port 8000
```

**2. Command center**, in a second terminal

```bash
cd SirenGrid/frontend
npm install
npm run dev                    # http://localhost:5173
```

The API docs are at `http://localhost:8000/docs`. Generating plans can take around 20 seconds, because every option is checked against the whole city.

<details>
<summary><b>Create a test incident</b></summary>

```bash
curl -X POST http://localhost:8000/api/v1/intake/manual \
  -H "Content-Type: application/json" \
  -d '{
    "incident_type": "traffic_collision",
    "severity": "HIGH",
    "confidence_level": "HIGH",
    "location": {"lat": 30.0585, "lon": 31.3500},
    "location_text": "Ibn El Nafis St, Nasr City",
    "casualty_count": 2,
    "transport_required": true,
    "required_resources": [
      {"resource_type": "AMBULANCE", "count": 1},
      {"resource_type": "FIRE_RESCUE", "count": 1}
    ],
    "operator_reference": "demo-operator"
  }'
```

Then generate its plans, using the `id` from the response:

```bash
curl -X POST http://localhost:8000/api/v1/incidents/INCIDENT_ID/plans/generate-candidates
```

</details>

<details>
<summary><b>Simulation controls</b></summary>

For demonstration and testing, minimal gated controls exist under `/api/v1/simulation` (`/reset`, `/load/{scenario_id}`, `/events`, `/status`).
- Disabled by default via `SIMULATION_CONTROLS_ENABLED=false` (returns `403 SIMULATION_DISABLED` when disabled).
- Local demo use only; contains no background scheduler, worker loop, or external side effects.
- All simulation outputs are explicitly labeled `SYNTHETIC` or `SIMULATED`.

</details>

<details>
<summary><b>Tests</b></summary>

```bash
python -m pytest backend/tests
```

Run it from the repository root. The last full run on this code, in December 2026, had 686 passed and 0 failed. The [hardening report](docs/SIRENGRID_POST_AUDIT_HARDENING_REPORT.md) covers what the suite checks.

</details>

## More about the project

<details>
<summary><b>The two apps in detail</b></summary>

SirenGrid is a **two-sided digital emergency-response platform** for Egypt:

1. **Citizen Mobile App** — a citizen-facing **Flutter** app for one-tap **Ambulance / Fire / Police / General Emergency** requests. A pre-registered citizen confirms once; the app sends the requested service plus **fresh Device GPS**, which is the emergency operational location. The registered address is **account context only**, never a dispatch location. The app shows tracking / status / ETA when the backend has valid data and receives **FCM** notifications (including citizen-facing Clear-the-Way where applicable).
2. **Institutional Command Center** — the government / authorized-facility web application (this repo's `frontend/`), **preserved and upgraded**. It turns an incident report — from the Citizen App, an operator, or an emergency-call channel — into a coordinated response across responders, roads, emergency coverage, and receiving hospitals.

The **FastAPI backend is the single operational source of truth** for both surfaces; critical response changes remain **human-approved**. Citizen identity is synthetic/demo for the hackathon (no real National-ID/KYC and no real emergency-service integration). See `docs/MASTER_PLAN.md` §4.7 and PD-081 / PD-082 / PD-083 in `docs/DECISIONS.md`.

</details>

<details>
<summary><b>Everything it coordinates</b></summary>

**Report → Understand → Activate → Coordinate → Approve → Route → Preserve Coverage → Prepare Hospital → Replan**

A single credible urgent report can activate the response workflow immediately. The system does **not** wait for multiple independent reports before beginning response planning.

- Egyptian Arabic voice/text emergency intake with optional image and location
- Immediate incident activation and continuous evidence updates
- Ambulance and fire/rescue resource coordination
- Traffic-aware dynamic routing
- Emergency corridor / traffic-priority simulation
- Location-relevant clear-the-way driver alert simulation
- City emergency coverage and resource-resilience analysis
- Response-plan simulation and comparison
- Human approval for critical operational actions
- Hospital selection using ETA + modeled capacity/capability
- Hospital pre-alert before arrival
- Dynamic replanning when roads, resources, hospitals, or incident conditions change
- Confidence, evidence provenance, explainability, and data freshness
- Minimal multi-incident resource contention awareness

#### Bonus after the core is stable

- Social Media Intelligence for unverified public emergency signals and evidence fusion

</details>

<details>
<summary><b>Scope</b></summary>

- **MVP:** Nasr City, Cairo
- **Initial working/demo zone:** Rabaa → Tayaran → Abbas El Akkad → Makram Ebeid → El Nasr Road
- **Long-term vision:** Greater Cairo
- **Users:** citizens (Mobile App — end users / beneficiaries) and the Emergency Control Room Operator / Dispatcher + authorized institutional staff (Command Center — customer/payer side)
- **Final demo scenario:** not locked yet

</details>

<details>
<summary><b>Business positioning</b></summary>

SirenGrid is a **B2G platform with a citizen-facing access layer**: citizens are free end users / beneficiaries; government, city authorities, and authorized emergency institutions are the payer / customer. Value model: deployment / integration + annual platform licensing / support + optional modules / integrations. No official Egyptian government partnership is claimed.

</details>

<details>
<summary><b>Repository structure</b></summary>

```text
SirenGrid/
├── frontend/               # Institutional Command Center (web)
├── backend/                # APIs (institutional + mobile), AI/decision logic, routing and optimization
├── mobile/                 # Citizen Mobile App (Flutter)
├── data/                   # Public, simulated and synthetic project data
├── docs/
│   ├── MASTER_PLAN.md      # Product source of truth (v1.3 — two-sided platform)
│   └── DECISIONS.md        # Approved project/architecture decisions (through PD-083)
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
├── CONTRIBUTING.md
├── .gitignore
└── README.md
```

The detailed product contract lives in [`docs/MASTER_PLAN.md`](docs/MASTER_PLAN.md). Contributors must not silently change product scope or behavior.

</details>

<details>
<summary><b>Development rules</b></summary>

- Keep the implementation focused on the approved Master Plan.
- Do not add features just because they are technically interesting.
- Search relevant public repositories before rebuilding solved subsystems from scratch.
- Reuse useful code/reference implementations when they are understood and clearly fit SirenGrid.
- Never present simulated data or integrations as live/official.
- Work in focused branches and keep unrelated changes out of the same task.

</details>

**Documents:** [Master plan](docs/MASTER_PLAN.md) · [Decisions](docs/DECISIONS.md) · [Technical architecture](docs/TECHNICAL_ARCHITECTURE_PLAN.md) · [API contract](docs/FRONTEND_BACKEND_API_CONTRACT.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

---

<div align="center">

**Code Titans** · IMPACT ECU 2026 · Egyptian Chinese University

<sub>Map data © OpenStreetMap contributors. Population data from WorldPop.</sub>

</div>
