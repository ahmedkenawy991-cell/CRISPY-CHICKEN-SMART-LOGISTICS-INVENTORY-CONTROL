# Smart Logistics & Inventory Control — Project Plan

## Scope
A standalone management system for the Crispy Chicken UAE supply network. It is separate from the customer ordering website and its database.

## Operating network
- One central kitchen/factory in Mussafah. This is a logistics facility, not the Mussafah M4 restaurant.
- Three large vehicles are the confirmed daily distribution baseline. Any additional standby/emergency vehicles must be separately verified and remain inactive until their role and specifications are confirmed.
- Twelve operating receiving/sales sites are confirmed: eleven restaurant branches plus the Silicon Oasis delivery-only cloud kitchen. Silicon Oasis is included in the twelve and has its own stock account.
- Silicon Oasis cloud kitchen is treated as a branch-equivalent inventory and receiving site with its own stock account. It handles online delivery orders only and performs no manufacturing or production.
- Ajman Al Nuaimiya is the planned thirteenth branch. Do not mark it operating until opening is confirmed.

## Operating rules
1. Dispatch is continuous and flexible according to demand, stock, vehicle capacity and practical route conditions.
2. Urgent replenishment is prioritized and assigned to the nearest suitable vehicle when capacity and product compatibility permit.
3. Ordinary requests have a maximum fulfilment target of 36 hours. This is a service limit, not a reason to hold a ready dispatch.
4. Keep factory stock, allocated/loaded stock, in-transit stock and branch-received stock as separate states.
5. A branch receipt is recorded only after confirmation/proof of delivery.
6. Use FEFO for perishable stock. Product-specific temperature limits must be configured from approved food-safety requirements; do not apply one assumed temperature to all products.
7. Driver coverage is shift-based across 24 hours. Include rest, handover and backup arrangements.
8. GPS is planned for a later integration; it is not active in this prototype.\n9. Hamdan Street and Electra Street are at least 8 km apart according to management. They must not be treated as adjacent or as one local coverage zone. Their exact coordinates and actual route distance must be verified before routing or dispatch decisions.\n10. The factory must publish a live-readiness breakdown: distribution-ready stock, frozen stock awaiting approved thawing, and other stock not ready for dispatch. Frozen stock awaiting thawing is not available stock and cannot be allocated or loaded.\n11. Complete a daily factory vehicle audit after loading. Record each vehicle's roadworthiness/operational efficiency, fuel level, refrigeration readiness and any defects. Any defect must be escalated immediately and the affected vehicle held from dispatch until cleared.\n12. A standby/emergency vehicle must have a recorded vehicle profile, driver/shift assignment, capacity, refrigeration status, fuel and pre-dispatch inspection before use.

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
1. Central kitchen: SKU master, inventory, preparation, lot/expiry and loading; daily visibility of ready-to-distribute vs frozen-awaiting-thaw stock.
2. Inventory control: branch balances, consumption, forecasting and replenishment.
3. Dispatch control: request queue, urgency, vehicle allocation and route planning.
4. Fleet management: vehicle capacity, refrigeration compartments, drivers, shifts, maintenance, emergency vehicle activation, daily post-loading audits and GPS integration.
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
- Keep audit history for stock movements, dispatch changes, approvals and branch receipts.\n- Keep a daily factory readiness snapshot and vehicle audit log; defect escalation must be timestamped and traceable.\n- Never classify frozen stock awaiting thawing as ready, available, allocated or loaded inventory.

## Deferred master-data categories
Chicken, sauces and packaging supplies are intentionally left for the development stage. The SKU model must support configurable categories, units, pack sizes, storage conditions, batches, expiry dates and supplier references without requiring those item details to be supplied now.

## Non-negotiable control principle
**NO BRANCH OUT OF STOCK — NO UNTRACKED DELIVERY — NO UNCONTROLLED INVENTORY.**


## Stock movement and proof-of-delivery control
- A dispatch/load transaction reserves the quantity against the selected ready factory lot and removes it from the factory's unallocated available balance.
- Loaded quantity is recorded as vehicle custody / in-transit stock. It is not branch stock.
- Branch inventory increases only from a receipt confirmation tied to the original movement and a unique proof-of-delivery (POD) reference.
- Partial receipts are supported. The unreceived balance remains in transit; accepted quantity cannot exceed the remaining quantity.
- Reused load references and reused POD references must be rejected. Movement, dispatch, receipt and discrepancy events require timestamps and audit history.
- Shortage, damage or rejection is recorded as an exception and must not silently increase branch on-hand stock.
- The prototype currently demonstrates these rules in browser-local storage only. Production implementation requires authenticated users, server-side atomic transactions, row-level permissions, immutable movement/receipt ledger, concurrency-safe idempotency keys and controlled correction/reversal workflows.
