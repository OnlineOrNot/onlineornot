---
"onlineornot": patch
---

docs: Update the `tokens create` catalog description for logs grants

The `tokens create` description in the command catalog (shown by `onlineornot cli commands` and used by `onlineornot cli search`), regenerated from the latest API schema, now says `LOGS:SEND` sends logs (plain JSON or OTLP) and traces (OTLP JSON or protobuf), and `LOGS:READ` searches logs and traces and reads ingestion usage. Flags and behaviour are unchanged.
