# Customer Portal (eLink) Uplift

Branch: `customer-portal`. Plan: [PLAN.md](PLAN.md).

## Scope

eLink is MLI's core system for all policy requests, for current policyholders only. It is built by DXC (DXC Assure). We do not change its logic. We uplift it.

- A skin so eLink looks like MLI on the website and inside the app.
- An embedded mode for the app: no eLink header, menu or footer, opens straight on one service.
- The hand-over: short-lived customer token, origin checks, language sync, messages back to the app (height, success, failure, close).
- Framing allowed for the MLI app only.
- Copy and Arabic fixes, phone-friendly tables.
- The asks for DXC (D1 to D15) and MLI Tech (M1 to M5).

## Entry Points

- Website: Customer Login opens eLink as a full page.
- App: Manage opens eLink in an iframe on the chosen service.

## Starting Point

In `Bob-Elhasan/mli-connect`: `handoff/elink-skin/`, `docs/elink-embed-spec.md`, `docs/elink-fields.md`, `docs/elink-iframe-breakdown.md`, `tools/elink-sandbox/`.
