# ADR-010 API Response

Status

Accepted

---

## Decision

ApiResponse<T> is the shared response contract where controllers explicitly
use it. Movie, Inventory and User controllers mostly return raw success DTOs;
Booking and Payment management/checkout use ApiResponse<T>. Payment audit and
provider webhooks have their own response shapes. No success auto-wrapping
advice enforces one wrapper across all endpoints.

See [FE API contract](../19_FE_API_CONTRACT.md) for the current boundary. Changing
existing response bodies requires a separate compatibility change.

---

## Reason

Consistent API contract.

Easy frontend integration.

Unified error handling.
