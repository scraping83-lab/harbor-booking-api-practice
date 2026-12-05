# harbor-booking-api

The OpenAPI contract (v1.4) of the Harbor Travel Booking API. Three partner teams build clients against it, and last quarter a release silently renamed a field, which broke two of them in production. Today the spec is edited by hand and nothing checks it.

- `openapi.yaml`: the contract (flight search, create booking, look up booking).
- `.spectral.yaml`: the lint ruleset (the standard OpenAPI rules).
- `.github/workflows/contract-gate.yml`: lints every pull request's spec and checks it against main for breaking changes (added in this task).
