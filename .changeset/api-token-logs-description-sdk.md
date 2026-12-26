---
"@onlineornot/api": patch
---

docs: Refresh the SDK from api-schemas `8dd85dd2a4b69a6837bfee13ea0e002dfb4024bc`

The `createToken` operation's documentation now says what logs grants permit: `LOGS:SEND` sends logs (plain JSON or OTLP) and traces (OTLP JSON or protobuf), and `LOGS:READ` searches logs and traces and reads ingestion usage. It previously said ingestion and search were not available yet. No types, operations or validators changed.
