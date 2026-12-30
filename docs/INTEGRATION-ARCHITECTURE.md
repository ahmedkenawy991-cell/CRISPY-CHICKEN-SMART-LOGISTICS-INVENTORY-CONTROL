# Crispy Chicken Smart Operations — Integration Architecture

## Purpose

Unify the existing Smart Logistics & Inventory Control prototype with the UAE branch map and agent field-visit workflow. The customer ordering website remains separate. This document records the first integration design and source-code audit; it does not activate production integrations or change live stock.

## Confirmed operating model

- One central kitchen/factory: Mussafah (FAC-01). It is the sole production and dispatch origin.
- Twelve operating receiving/sales sites: eleven restaurant branches plus Silicon Oasis Cloud Kitchen (CK-01).
- Silicon Oasis is branch-equivalent for inventory, dispatch, receiving, reconciliation and delivery-only sales. It has its own stock account and does not manufacture or produce food.
- Al Nuaimiya, Ajman is planned branch #13; it is not an operating destination until opening is confirmed.
- The daily distribution operation uses three large vehicles. The existing prototype also contains five generic vehicle slots; this discrepancy must be reconciled before vehicle master data is finalized. Do not infer that the two extra slots are active delivery trucks.
- The factory is separate from the Mussafah M4 restaurant.

## Source audit findings

1. `data/site-register.json` defines eleven restaurants plus the Silicon Oasis cloud kitchen, the separate Mussafah factory and planned Ajman.
2. `stock-movements.html` demonstrates factory-to-vehicle-to-site movements, partial receipts and unique POD checks, but stores data in browser localStorage.
3. `factory-control.html` also uses browser localStorage for factory stock, vehicle profiles, audits and defects. It is not a shared production ledger.
4. `index.html` currently labels the fleet as five delivery vehicles, while `docs/PROJECT-PLAN.md` specifies three large refrigerated distribution vehicles and an additional standby/emergency vehicle when required.
5. `map-3d.html` uses a schematic/approximate coordinate set. Hamdan and Electra currently share effectively the same map point, despite the management requirement that they are at least 8 km apart. Map coordinates must be verified before route optimization or distance-based dispatch.
6. The uploaded `locations.zip` contains a MapLibre branch locator and local map assets. Its branch points are explicitly marked approximate. It can inform the map presentation, but must not override the confirmed site register or be used as a route authority.

## Target application modules

### 1. UAE operations map
- Show FAC-01 as the single factory/dispatch origin.
- Show the twelve operating sites, including CK-01 Silicon Oasis as a normal stock-receiving and sales site with a delivery-only badge.
- Show BR-13 Al Nuaimiya as planned, visually distinct and excluded from active dispatch.
- Show vehicles only with verified status. Until GPS is connected, display trip status and last confirmed event rather than fabricated live positions.
- Mark unverified coordinates as approximate and disable route-distance claims for them.

### 2. Inventory and dispatch
- Keep the factory's distribution-ready, frozen-awaiting-thaw and other unavailable stock separate.
- Dispatch/load allocates stock once from the factory's ready lot.
- Loaded stock moves to vehicle custody / in-transit; it does not increase branch stock.
- Branch stock increases only after a receipt linked to the original movement and a unique POD reference.
- Partial receipt leaves the balance in transit. Shortage, damage, rejection and returns are explicit exception/reversal events.
- Silicon Oasis uses the same branch stock and receipt workflow as the restaurants.

### 3. Fleet
- Configure the three large daily distribution vehicles as the confirmed operating fleet baseline.
- Keep any additional/standby vehicle inactive until its existence, role and specifications are verified.
- Capture vehicle, driver/shift, capacity, refrigeration readiness, fuel, pre-dispatch audit, defects and maintenance.
- GPS integration is a later phase and requires an approved provider, access controls and driver notice/consent.

### 4. Agent field visits
- Role-separated manager and agent access.
- Visit record: assigned agent, site, check-in/check-out timestamps, GPS captured only with permission, visit purpose, notes, photos and follow-up status.
- A visit check-in is not a stock receipt and must never create or modify inventory.
- Manager reports: planned vs completed visits, missed visits, site coverage and follow-up actions.
- Do not enable continuous background tracking by default. If introduced, restrict it to authorized working periods with explicit notice and controls.

## Production data model (design only)

Recommended entities:
- `sites`: canonical site register and site type/status.
- `inventory_accounts`: one account per factory or operating site.
- `vehicles`, `drivers`, `driver_shifts`, `vehicle_audits`, `vehicle_defects`.
- `dispatches`, `dispatch_lines`, `trip_stops`.
- `stock_ledger`: immutable signed movements with source/destination, SKU/lot, quantity, unit, event type and idempotency key.
- `proof_of_delivery`, `receipt_lines`, `discrepancy_events`, `returns`.
- `agents`, `visit_assignments`, `site_visits`, `visit_media`, `follow_up_actions`.
- `vehicle_location_events`: only after GPS provider and retention policy are approved.

Use server-side atomic transactions and row-level permissions. Enforce unique dispatch references, unique POD references and idempotency keys. Do not implement stock updates as independent client-side writes.

## Delivery phases

1. Reconcile site and fleet master data; verify all branch coordinates, especially Hamdan and Electra.
2. Build a shared authenticated backend and immutable stock ledger in a separate development environment.
3. Connect factory stock readiness and branch inventory accounts.
4. Connect dispatch, vehicle custody, partial receipt, POD, discrepancy and return workflows.
5. Add the operations map and agent visit module using the same site register and role model.
6. Add approved GPS/routing integration; pilot with a small controlled group and reconcile every stock movement before rollout.

## Existing backend baseline (read-only audit, 2026-12-30)

A separate Supabase project named `CRISPY-CHICKEN-LOGISTICS` already exists and is healthy. It is separate from the customer-ordering project.

- Nine public logistics tables exist and RLS is enabled on each: sites, vehicles, products, inventory balances, dispatches, dispatch lines, stock movements, audit events and user/site access.
- `logistics_sites` currently has 14 records: eleven restaurant sites, Silicon Oasis Cloud Kitchen, Mussafah Central Kitchen / Factory, and planned Al Nuaimiya.
- `logistics_vehicles` has five placeholder records (VH-01 through VH-05). Driver, capacity, volume, fuel and refrigeration details are unset; all five availability and roadworthiness states are unverified. Do not infer that all five are active daily large vehicles. The user-confirmed daily baseline is three large vehicles.
- Products, inventory balances, dispatches, dispatch lines, stock movements, audit events and user/site access currently contain zero records.
- The database migration history currently reports no recorded migrations, and no Edge Functions are deployed.
- The inspected public-table RLS policies are SELECT policies only. Authenticated insert/update workflows, role assignments and operational RPCs are not yet present in the inspected schema.
- The Supabase advisor reports six performance warnings where auth/JWT expressions in RLS policies may be evaluated per row. These are performance findings, not evidence of a confirmed access-control bypass; review and optimize them before scaling.

This is an inspection snapshot only. No SQL, policy, user, seed-data or production changes were made during the audit.

## Explicit non-actions

- No connection to the customer-ordering database or its credentials.
- No production migration, live stock write, GPS activation, customer data access or live dispatch action.
- No deployment or merge without management approval.
- Demo/localStorage records must never be presented as live balances, live vehicle locations or official proof of delivery.
