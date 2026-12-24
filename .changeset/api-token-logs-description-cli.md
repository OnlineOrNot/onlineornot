---
"onlineornot": patch
---

docs: Update `tokens create` help for logs grants

`onlineornot tokens create` help, regenerated from the latest API schema, now says `LOGS:SEND` sends logs (plain JSON or OTLP) and traces (OTLP JSON or protobuf), and `LOGS:READ` searches logs and traces and reads ingestion usage. Flags and behaviour are unchanged.
