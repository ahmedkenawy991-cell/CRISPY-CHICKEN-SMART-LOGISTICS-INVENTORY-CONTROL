# Crispy Chicken — Smart Logistics & Inventory Control

Standalone UAE logistics and inventory management project for the central kitchen, branches, cloud kitchen and refrigerated fleet.

## Prototype
Open `index.html` locally or through GitHub Pages after Pages is configured. The current screen is a responsive bilingual (English/Arabic) control-tower prototype with overview metrics, a schematic UAE network, fleet snapshot, sample site register and navigation placeholders for the next modules.

## Important data notice
All dashboard figures and vehicle statuses are illustrative. No live database, GPS, route engine, stock balances, driver roster or temperature telemetry is connected. The schematic map is not a navigable or geospatially accurate map.

## Current network facts
- Confirmed operating network: 12 sites total — 11 restaurants plus one delivery-only cloud kitchen in Silicon Oasis.
- One central kitchen/factory in Mussafah, separate from the Mussafah M4 restaurant.
- Three large vehicles are the confirmed daily distribution fleet. The dashboard currently contains five generic vehicle slots; reconcile the two additional records and their roles before treating them as active delivery vehicles. Driver, capacity, refrigeration and fuel-consumption specifications remain pending verification.
- The confirmed operating network is 12 sites: 11 restaurant branches plus the Silicon Oasis delivery-only cloud kitchen. All 11 restaurant names are identified in the management-supplied directory.
- Silicon Oasis cloud kitchen is a branch-equivalent inventory/receiving site with its own stock account; online delivery only, no manufacturing.
- Al Nuaimiya, Ajman is the planned thirteenth branch and remains marked planned until opening is confirmed.

- Hamdan and Electra are at least 8 km apart per management; do not treat them as adjacent. Exact map points/routes still require verification.\n- Factory operations require a daily post-loading vehicle audit (efficiency, fuel, defects with immediate escalation) and a stock-readiness split between distribution-ready and frozen-awaiting-thaw quantities. Frozen-awaiting-thaw stock is not loadable.\n\nSee `data/site-register.json`, `docs/PROJECT-PLAN.md` and `docs/INTEGRATION-ARCHITECTURE.md`.

## Stock movement prototype\n- `stock-movements.html` demonstrates factory-to-vehicle-to-branch movement, partial receipt, unique POD reference checks, in-transit balances and CSV export.\n- It shares the local demo factory stock store with `factory-control.html`; loaded stock is deducted from factory available quantity and is not added to branch stock until receipt confirmation.\n- This is browser-local demonstration data, not a production ledger. Production requires server-side atomic transactions, authentication, permissions and immutable audit records.\n\n## Deferred master data
Chicken, sauces and packaging supplies are intentionally deferred to the development stage. The future SKU model will support configurable categories, units, pack sizes, lots, expiry dates and storage requirements.

## Development sequence
1. Confirm site register and zones.
2. Design SKU, inventory and stock-movement schema.
3. Configure factory and branch stock accounts.
4. Implement dynamic replenishment and approvals.
5. Implement dispatch, vehicle allocation and proof of delivery.
6. Add driver shifts, cold-chain records and fleet maintenance.
7. Integrate GPS/routing only after selecting and approving providers.
8. Pilot with real deliveries before rollout.

## Safety and separation
This repository is independent from the Crispy Chicken customer ordering project. Do not reuse its database, credentials or production workflows without separate explicit approval. No production data or secrets belong in this repository.

**NO BRANCH OUT OF STOCK — NO UNTRACKED DELIVERY — NO UNCONTROLLED INVENTORY.**
