---
"@onlineornot/api": minor
---

feature: Add `getLogsHistogram` and `listTraceSummaries`

Log and trace search support 30-day windows and repeatable attribute and exclusion filters. Log search accepts `trace_id`, `span_id`, and a comma-separated `level` value. Span search and trace summaries accept `name` and `min_duration_ms`.
