# Route Planning Engine — Stage 1

## Purpose
Establish a controlled readiness gate for daily factory-to-site distribution. This stage does not claim to calculate routes or connect live GPS.

## Fixed operating model
- Every route starts at FAC-01, Mussafah Central Kitchen / Factory, and returns to FAC-01.
- The fleet register contains five delivery vehicles.
- The Mussafah M4 restaurant is a separate destination from FAC-01.
- Hamdan Street and Electra Street are separate destinations. Management reports at least 8 km between them; this is a constraint, not a substitute for verified coordinates or road routing.
- Silicon Oasis Cloud Kitchen (CK-01) is delivery-only, has its own inventory account, and performs no manufacturing or production.
- Twelve operating restaurant branches are reported, but only eleven have names in the current register. BR-12 remains blocked pending identification.
- Al Nuaimiya, Ajman (BR-13) is planned and excluded from active dispatch until opening is confirmed.

## Required data before route optimization
For each vehicle: assigned driver, payload capacity, usable volume, fuel consumption, refrigeration capability, roadworthiness and availability window.

For each destination: verified coordinates, delivery window, daily demand by SKU and unit, unloading/service time, and active status.

For each route: road-network distance and duration from an approved routing provider. Straight-line distance is not an acceptable route distance. Traffic and fuel savings must not be fabricated.

## Inventory and cold-chain safeguards
1. Factory available-to-load stock excludes frozen stock awaiting approved thawing.
2. A confirmed load moves quantity from factory available stock into an in-transit balance.
3. In-transit quantity is not branch stock.
4. Branch stock increases only after a receiving user confirms actual quantity.
5. Partial receipts leave the remainder in transit and require reconciliation.
6. Every movement uses a unique reference; duplicate references must be rejected.
7. Refrigeration compatibility and roadworthiness are mandatory gates.

## Dispatch controls
- Urgent replenishment ranks ahead of ordinary requests.
- Ordinary requests have a maximum fulfilment window of 36 hours.
- No dispatch is committed until a manager approves the proposed loading and route.
- Failed readiness gates produce a blocked plan with explicit missing fields, never a guessed route.

## Current stage status
Blocked pending verified master data and provider selection. The machine-readable checklist is in `data/route-planning-readiness.json`.

## Next implementation sequence
1. Complete BR-12 identity and verify all active destination coordinates.
2. Enter and verify the five vehicle specifications and driver roster.
3. Connect daily SKU demand and delivery windows.
4. Select and configure an approved road-routing provider.
5. Build route scoring and capacity allocation against verified inputs.
6. Add manager approval and immutable dispatch snapshots.
7. Pilot with supervised real deliveries before enabling operational use.
