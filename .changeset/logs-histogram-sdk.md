---
"@onlineornot/api": minor
---

feature: Add `getLogsHistogram` and more log and trace search filters

Refresh the SDK from api-schemas `1499931377c34737d8b9d686fbce9c4933135e6f`. The new `getLogsHistogram` operation (`GET /v1/logs/histogram`, requires `LOGS:READ`) counts matching logs by UTC receipt time and returns `LogHistogramResponse` (`bucket_seconds` of 60, 600, 3,600 or 86,400 depending on the window, `buckets` with `start`, `count` and `error_count`, and `scanned_bytes`), with matching `zLogHistogramResponse`/`vLogHistogramResponse` validators. `searchLogs` accepts optional `span_id`, `attribute`, `not_attribute`, `not_service` and `not_environment` query parameters. `searchTraces` and `listTraceSummaries` accept optional `attribute`, `not_attribute`, `not_service`, `not_environment`, `name` and `min_duration_ms` query parameters, and their receipt window can now span up to 30 days.
