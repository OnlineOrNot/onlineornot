---
"@onlineornot/api": minor
---

feature: Add `listTraceSummaries` and a `trace_id` filter for `searchLogs`

Refresh the SDK from api-schemas `f563876fce27dbd134af49de5f099dc0256cba64`. The new `listTraceSummaries` operation (`GET /v1/traces/summaries`, requires `LOGS:READ`) returns one summary per trace for a receipt window of at most one hour, filtered by `project_id`, `service`, `environment` and `status`, and paginated with `limit` and `cursor`. The summary and response are exported as the `TraceSummary` and `TraceSummarySearchResponse` types, with matching `zTraceSummary`/`vTraceSummary` and `zTraceSummarySearchResponse`/`vTraceSummarySearchResponse` validators. `searchLogs` (`GET /v1/logs`) accepts an optional `trace_id` query parameter, a 32-digit hexadecimal trace ID.
