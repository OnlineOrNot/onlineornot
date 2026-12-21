---
"onlineornot": minor
---

feature: Add `--certificate-expiry-alerts` to uptime check create and update commands

`checks http create` and `checks http update` accept `--certificate-expiry-alerts` and `--no-certificate-expiry-alerts`, regenerated from the latest API schema. When alerts are on, the check's alert recipients get an email 14, 7, 3 and 1 day before the TLS certificate served at the check's https URL expires, and again if it expires. Updates send the field only when you pass the flag. Check output includes `certificate_expiry_alerts` and the `certificate_expiry` summary (`host`, `port`, `lookup_status`, `expires_at`, `issuer`, `last_verified_at`, `failure_reason`, `last_attempt_at`), or `null` when alerts are off. Only uptime checks with an https URL support the feature; the API's validation error is printed for other targets.
