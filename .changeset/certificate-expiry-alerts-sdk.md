---
"@onlineornot/api": minor
---

feature: Add certificate expiry alerts to check operations

Refresh the SDK from api-schemas `6c4bdfee566b21c40992a4bb0814e87b24aa114c`. Uptime check create and update bodies (`UptimeCheckInput`, `UptimeCheckPatch`, and the shared `CheckInput` and `CheckPatch`) accept `certificate_expiry_alerts`. Expanded check responses include `certificate_expiry_alerts` and a read-only `certificate_expiry` summary, exported as the `CertificateExpiry` type with `zCertificateExpiry` and `vCertificateExpiry` validators. `certificate_expiry` is `null` when alerts are off, and its `failure_reason` and `last_attempt_at` fields are optional.

Mutation operations now type the API's `415 Unsupported Media Type` response, and the schema documents the `RateLimit-Policy`, `RateLimit` and `Retry-After` headers returned by rate-limited `429` responses.
