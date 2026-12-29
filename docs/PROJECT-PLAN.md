# Smart Logistics & Inventory Control — Project Plan

## Scope
A standalone management system for the Crispy Chicken UAE supply network. It is separate from the customer ordering website and its database.

## Operating network
- One central kitchen/factory in Mussafah. This is a logistics facility, not the Mussafah M4 restaurant.
- Three large refrigerated distribution vehicles.
- Twelve existing branches are reported by management; eleven restaurant locations are currently named in the supplied directory. The unnamed twelfth branch must be confirmed before it is added.
- Silicon Oasis is a delivery-only cloud kitchen with its own inventory account; it is not a dine-in branch.
- Ajman Al Nuaimiya is the planned thirteenth branch. Do not mark it operating until opening is confirmed.

## Operating rules
1. Dispatch is continuous and flexible according to demand, stock, vehicle capacity and practical route conditions.
2. Urgent replenishment is prioritized and assigned to the nearest suitable vehicle when capacity and product compatibility permit.
3. Ordinary requests have a maximum fulfilment target of 36 hours. This is a service limit, not a reason to hold a ready dispatch.
4. Keep factory stock, allocated/loaded stock, in-transit stock and branch-received stock as separate states.
5. A branch receipt is recorded only after confirmation/proof of delivery.
6. Use FEFO for perishable stock. Product-specific temperature limits must be configured from approved food-safety requirements; do not apply one assumed temperature to all products.
7. Driver coverage is shift-based across 24 hours. Include rest, handover and backup arrangements.
8. GPS is planned for a later integration; it is not active in this prototype.

## Replenishment model
Q = max(0, D × T + S − A − I)

- Q: suggested replenishment quantity
- D: forecast consumption rate
- T: target coverage period
- S: safety stock
- A: available branch stock
- I: confirmed in-transit quantity

Suggested priority bands (configurable):
- P1: zero/critical stock of an essential SKU — immediate alert and dispatch assessment.
- P2: less than 12 hours of coverage — next suitable trip.
- P3: less than 24 hours of coverage — planned trip.
- P4: stable — no unnecessary replenishment.

## Modules
1. Central kitchen: SKU master, inventory, preparation, lot/expiry and loading.
2. Inventory control: branch balances, consumption, forecasting and replenishment.
3. Dispatch control: request queue, urgency, vehicle allocation and route planning.
4. Fleet management: vehicle capacity, refrigeration compartments, drivers, shifts, maintenance and GPS integration.
5. Branch operations: requests, receiving, shortages, returns and stock confirmation.
6. Management reporting: availability, fulfilment, accuracy, waste and delivery performance.

## Initial implementation stages
1. Confirm site register and logistics zones.
2. Define SKU and stock data model.
3. Configure branch and factory inventory accounts.
4. Build replenishment and approval workflows.
5. Build dispatch, loading, proof-of-delivery and returns.
6. Configure fleet, driver shifts and cold-chain logs.
7. Integrate GPS and route services after provider selection.
8. Pilot real deliveries, reconcile results, then roll out.

## Data and integration safeguards
- Prototype screens use illustrative data only.
- No live GPS, routing, inventory, driver, temperature or order feeds are connected.
- Do not reuse the customer ordering project's Supabase database or credentials without separate explicit approval.
- No live stock, route ETA, vehicle location or driver availability may be inferred from demo values.
- Keep audit history for stock movements, dispatch changes, approvals and branch receipts.

## Deferred master-data categories
Chicken, sauces and packaging supplies are intentionally left for the development stage. The SKU model must support configurable categories, units, pack sizes, storage conditions, batches, expiry dates and supplier references without requiring those item details to be supplied now.

## Non-negotiable control principle
**NO BRANCH OUT OF STOCK — NO UNTRACKED DELIVERY — NO UNCONTROLLED INVENTORY.**
