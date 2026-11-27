# FoodWise AI

**AI-Powered Food Waste Prediction and Smart Redistribution**  
Tagline: **Predict • Prevent • Redistribute** | Team **EcoByte**

FoodWise AI is a full-stack institutional food management platform designed to prevent avoidable food waste **before cooking** using trained Scikit-learn demand forecasting models and an interactive **AI What-If Food Waste Simulator**, and to redistribute verified unserved surplus safely to nearby NGOs and food shelters.

---

## Key Features (13 Core Modules)
1. **AI Food Demand Prediction** — Pre-meal demand forecasting per food item (`Rice` in kg, `Dal` in litres, `Chapati` in pieces, `Sabzi` in kg) with uncertainty intervals and shortage/surplus alerts.
2. **Smart Food Preparation** — Multi-item cooking plan generator with configurable safety buffers, overproduction/shortage indicators, cost estimation, and staff approval workflow.
3. **Food & Waste Tracking** — Post-meal entry enforcing non-negative balance equations (`Prepared = Served + Leftover`, `Leftover = Safe Surplus + Discarded`, `Consumed = Served - Plate Waste`) with multi-filter history.
4. **Surplus Food Listings** — Image uploads, allergen/dietary declarations, expiry enforcement, search/filter/sort, edit/cancel, and quantity caps linked to recorded safe surplus.
5. **Smart NGO Matching** — Two-stage matching engine: Stage 1 mandatory eligibility filtering (safety check, expiry, verification, diet, capacity, travel feasibility) + Stage 2 weighted compatibility score (30% distance, 30% quantity, 25% pickup feasibility, 15% unfulfilled need).
6. **Food Safety Verification** — Mandatory 10-point staff attestation checklist before listing publication; strictly blocks plate waste and displays compliance disclaimers.
7. **Smart Notifications** — Persistent in-app notifications with unread badge, mark-read/mark-all-read, and deep-linking to target workflows.
8. **Pickup & Delivery Tracking** — Transactional offer acceptance, volunteer assignment, enforced state transitions (`Accepted by NGO -> Pickup scheduled -> Volunteer assigned -> Pickup in progress -> Collected -> In transit -> Delivered -> Receipt confirmed`), and NGO consumption feedback.
9. **Role-Based Dashboards** — Three authenticated roles (`kitchen`, `ngo`, `admin`) enforced by backend JWT + RBAC decorators, sharing one unified layout.
10. **Waste Analytics & Reports** — Unit-separated charts (`Chart.js`), date/kitchen/meal/item filters, redistribution & environmental impact estimates, printable view, and CSV export.
11. **Location-Based Mapping** — Interactive `React Leaflet` + OpenStreetMap map with Haversine distance calculations, delivery route polylines, and automatic coordinate-list fallback if tiles are offline.
12. **ML Model Comparison & Governance** — Chronological evaluation comparing Linear Regression vs Random Forest Regressor by MAE, RMSE, and R², with Admin-only controlled retraining.
13. **AI What-If Food Waste Simulator** — Interactive sliders, 10 scenario presets, real ML inference comparing baseline vs hypothetical scenarios, 3+ scenario side-by-side comparison charts, saved history, JSON export, and staff-confirmed cooking plan application.

---

## Seven-Stakeholder Architecture
- **Primary Authenticated Roles (3):** Kitchen Staff / Food Provider, NGO / Food Shelter, Administrator (public registration permitted only for Kitchen Staff & NGO, requiring Admin approval).
- **Supporting Stakeholders (4):** Students / Consumers, Delivery Volunteers, Food Safety Officers, Beneficiaries — managed directly inside the unified dashboard and Stakeholders module without separate login portals.

---

## Technology Stack
- **Frontend:** React 18, Vite 6, Tailwind CSS 3, React Router DOM, Axios, Chart.js / `react-chartjs-2`, React Leaflet / Leaflet, React Hook Form, React Hot Toast, Lucide React.
- **Backend:** Python, Flask 3, Flask-SQLAlchemy, Flask-Migrate (Alembic), Flask-JWT-Extended, Flask-CORS, Werkzeug, Python-dotenv.
- **Database:** MySQL 8.0 primary (`PyMySQL`) via `docker-compose.yml` or local MySQL, with automatic SQLite demonstration fallback (`DB_MODE=auto`).
- **AI/ML:** Scikit-learn, Pandas, NumPy, Joblib.
- **Testing:** Pytest, Vitest, React Testing Library, ESLint, End-to-End API & Built-UI Smoke Verification.

---

## Quick Start (Windows PowerShell)

### Option A — Automated Scripts
```powershell
.\scripts\setup.ps1
.\scripts\start.ps1
```

### Option B — Manual Commands
1. **Backend (Flask API on `http://localhost:5000`):**
   ```powershell
   .\.venv\Scripts\python.exe backend\run.py
   ```
2. **Frontend (Vite Dev Server on `http://localhost:5173`):**
   ```powershell
   cd frontend
   npm run dev
   ```
3. **Optional MySQL via Docker:**
   ```powershell
   docker compose up -d
   ```
   Copy `.env.example` to `.env` if you want to customize `DB_MODE`, `DATABASE_URL`, `CORS_ORIGINS`, or optional `SMTP_*` / `ROUTING_PROVIDER_URL`.

### Linux / macOS
```bash
./scripts/setup.sh
./scripts/start.sh
```

---

## Demonstration Credentials (`DEMO_MODE=true`)
| Role | Email | Password |
| --- | --- | --- |
| **Administrator** | `admin@foodwise.demo` | `Admin@12345` |
| **Kitchen Staff (Hostel Mess)** | `kitchen@foodwise.demo` | `Kitchen@12345` |
| **NGO (City Food Bank)** | `ngo@foodwise.demo` | `Ngo@12345` |

Additional seeded accounts: `canteen@foodwise.demo`, `hotel@foodwise.demo` (`Kitchen@12345`); `hope@foodwise.demo`, `seva@foodwise.demo` (`Ngo@12345`).

---

## Hackathon Demonstration Workflow (Hostel Friday Scenario)
1. Sign in as **Kitchen Staff** (`kitchen@foodwise.demo`) to view the Overall Dashboard, KPIs, Available Surplus Meals, and Redistribution Map.
2. Open **AI What-If Simulator** — the Friday Student Absence scenario (500 students, 150 absent, 100 kg planned rice, ₹60/kg) runs live ML inference, showing predicted demand drop, potential surplus, and estimated avoidable cost.
3. Click **Apply Recommended Preparation to Cooking Plan**, confirm as staff, and approve in **Smart Food Preparation**.
4. Open **Food & Waste Tracking** and log `75 kg` prepared, `68 kg` served, `7 kg` unserved leftover, `2 kg` plate waste, `5 kg` safe surplus, `2 kg` discarded.
5. Open **Surplus Food** -> create listing from that `5 kg` record -> complete the 10-point **Food Safety** attestation -> publish.
6. Open **Smart NGO Matching** -> rank eligible NGOs -> send offer to **City Food Bank**.
7. Sign in as **NGO** (`ngo@foodwise.demo`) -> **Pickup & Delivery** -> accept offer -> assign volunteer / advance statuses -> confirm receipt -> submit NGO consumption feedback.
8. Sign in as **Administrator** (`admin@foodwise.demo`) -> inspect **Org & User Admin**, **ML Models Comparison**, and **Reports & Analytics** (including CSV export).

---

## Supporting Documentation
- [System Architecture, ER, Data Flow & Sequence Diagrams](docs/ARCHITECTURE.md)
- [REST API Reference](docs/API_REFERENCE.md)
- [ML Model Evaluation Report](docs/MODEL_EVALUATION.md)

---

## Testing Commands
```powershell
# Backend Pytest suite
.\.venv\Scripts\python.exe -m pytest -q backend\tests

# Frontend unit & component tests + lint + production build
cd frontend
npm test
npm run lint
npm run build
```

## Known Limitations
- Default ML models are trained on a reproducible 8,760-row synthetic institutional dataset (`seed=42`); production deployment requires local historical kitchen data.
- Without an external `ROUTING_PROVIDER_URL`, distance and travel time use Haversine straight-line estimates (explicitly labelled in UI).
- Food safety checks record mandatory staff attestations and do not constitute third-party microbiological certification.
- Without `SMTP_HOST`, password reset uses a clearly labelled development-only local token flow.
