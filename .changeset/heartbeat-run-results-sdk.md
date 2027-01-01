---
"@onlineornot/api": minor
---

feature: Type the latest heartbeat run result

Heartbeat responses include `last_signal`, `last_signal_at`, `last_exit_code`, and `last_duration_ms`. The fields are required but can be `null`. If you construct heartbeat fixtures or validate older stored responses, include all four fields. Status page create and update now type the `413` response for requests that exceed the upload size limit.
