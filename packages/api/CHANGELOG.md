# @onlineornot/api

## 0.16.0

### Minor Changes

- [#160](https://github.com/OnlineOrNot/onlineornot/pull/160) [`374c0ba`](https://github.com/OnlineOrNot/onlineornot/commit/374c0baff7fa03c7b90a1abb70578ca378e076fb) Thanks [@dolly-session-bot](https://github.com/apps/dolly-session-bot)! - feature: Add `getLogsHistogram` and `listTraceSummaries`

  Log and trace search support 30-day windows and repeatable attribute and exclusion filters. Log search accepts `trace_id`, `span_id`, and a comma-separated `level` value. Span search and trace summaries accept `name` and `min_duration_ms`.

## 0.15.0

### Minor Changes

- [#156](https://github.com/OnlineOrNot/onlineornot/pull/156) [`e652eb6`](https://github.com/OnlineOrNot/onlineornot/commit/e652eb67bb3722125b9803b864eccd28971b80f6) Thanks [@dolly-session-bot](https://github.com/apps/dolly-session-bot)! - feature: Add certificate expiry alerts to check operations

  Refresh the SDK from api-schemas `6c4bdfee566b21c40992a4bb0814e87b24aa114c`. Uptime check create and update bodies (`UptimeCheckInput`, `UptimeCheckPatch`, and the shared `CheckInput` and `CheckPatch`) accept `certificate_expiry_alerts`. Expanded check responses include `certificate_expiry_alerts` and a read-only `certificate_expiry` summary, exported as the `CertificateExpiry` type with `zCertificateExpiry` and `vCertificateExpiry` validators. `certificate_expiry` is `null` when alerts are off, and its `failure_reason` and `last_attempt_at` fields are optional.

  Mutation operations now type the API's `415 Unsupported Media Type` response, and the schema documents the `RateLimit-Policy`, `RateLimit` and `Retry-After` headers returned by rate-limited `429` responses.

## 0.14.0

### Minor Changes

- [#153](https://github.com/OnlineOrNot/onlineornot/pull/153) [`eba72a1`](https://github.com/OnlineOrNot/onlineornot/commit/eba72a1709702bdba4329dc120c548a7a7379eb6) Thanks [@dolly-session-bot](https://github.com/apps/dolly-session-bot)! - feature: Add domain expiry alerts to check operations

  Refresh the SDK from api-schemas `bfd036c129f89be960839dfa0530082a1aa724a1`. Uptime, TCP, DNS and generic check create and update bodies accept `domain_expiry_alerts`; browser check bodies do not, since browser checks run scripts. Expanded check responses include `domain_expiry_alerts` and a read-only `domain_expiry` summary, exported as the `DomainExpiry` type (with `zDomainExpiry` and `vDomainExpiry` validators). `domain_expiry` is `null` when alerts are off.

  The optional Zod validators now accept RFC 3339 numeric offsets (such as `+01:00`) in every `date-time` field, not only `Z`, matching the OpenAPI format and the Valibot validators. Timestamps without a timezone are still rejected.

## 0.13.0

### Minor Changes

- [#148](https://github.com/OnlineOrNot/onlineornot/pull/148) [`cc1a8eb`](https://github.com/OnlineOrNot/onlineornot/commit/cc1a8ebe56cc4c3dbadfe4bb803604404dbc20d8) Thanks [@rozenmd](https://github.com/rozenmd)! - feature: Refresh the SDK from the latest API schema

  Expose span usage and pay-as-you-go budget fields in log usage responses, and include user agents in audit log entries.

  The SDK no longer accepts request fields the API always rejects. `project_id` is removed from check, heartbeat, maintenance window, webhook and environment variable update bodies; use the move operations to change a resource's project.

- [#152](https://github.com/OnlineOrNot/onlineornot/pull/152) [`ffeaff7`](https://github.com/OnlineOrNot/onlineornot/commit/ffeaff7e89a09c3659f9345364d3e7f4318bc0b2) Thanks [@dolly-session-bot](https://github.com/apps/dolly-session-bot)! - feature: Add Teams and organisation access settings operations

  Refresh the SDK from the latest API schema. New operations manage teams (`listTeams`, `createTeam`, `getTeam`, `updateTeam`, `deleteTeam`), team membership (`listTeamMembers`, `setTeamMember`, `removeTeamMember`, `joinTeam`, `leaveTeam`), join requests (`listTeamJoinRequests`, `approveTeamJoinRequest`, `deleteTeamJoinRequest`), and team–project links (`listTeamProjects`, `listProjectTeams`, `addProjectTeam`, `removeProjectTeam`). `getOrganisationAccessSettings` reads the organisation's open-membership setting and the caller's capabilities. API token grants accept the new `TEAMS` scope.

## 0.12.0

### Minor Changes

- [#146](https://github.com/OnlineOrNot/onlineornot/pull/146) [`976ecf7`](https://github.com/OnlineOrNot/onlineornot/commit/976ecf7fb173cfaea2e2aa8efe1c15976704c094) Thanks [@rozenmd](https://github.com/rozenmd)! - feature: Regenerate the SDK and treat resource IDs as opaque strings

  Update the pinned API schema and generated operations. Remove resource-ID length, pattern and encoding checks from optional Zod and Valibot validators while retaining string types, declared nullability and collection limits. Leave resource-ID validation to the API. Protocol-specific trace and span ID validation is unchanged.

  Preserve trace attribute, resource and scope maps, including nested arrays and null values, when using the optional Valibot validators.

## 0.11.0

### Minor Changes

- [#127](https://github.com/OnlineOrNot/onlineornot/pull/127) [`029aaa8`](https://github.com/OnlineOrNot/onlineornot/commit/029aaa8265979e19207cebcfa88165036bb7e04b) Thanks [@rozenmd](https://github.com/rozenmd)! - feature: Regenerate the SDK with multi-project list filters and project name conflicts.

  List queries for checks, heartbeats, webhooks, environment variables, and maintenance windows now accept either a single project ID or up to 100 project IDs as a string array, including `unassigned`. Arrays are sent as repeated `project_id` parameters; existing single-string filters continue to work. Project creation and updates expose the documented `project_name_taken` HTTP 409 error response.

  The schema snapshot also adds `exportOtlpLogs` and `getLogUsage` operations and status code assertion types.

## 0.10.2

### Patch Changes

- [#125](https://github.com/OnlineOrNot/onlineornot/pull/125) [`9699de9`](https://github.com/OnlineOrNot/onlineornot/commit/9699de9843d4adb232be1cc1c125025aea451f95) Thanks [@open-session-jcjv](https://github.com/apps/open-session-jcjv)! - fix: regenerate the SDK with lowercase unassigned descriptions.

  Update the pinned API schema, including generated log sending and search operations and their optional validators. Accept valid hexadecimal trace and span IDs in both optional validators.

## 0.10.1

### Patch Changes

- [#123](https://github.com/OnlineOrNot/onlineornot/pull/123) [`3f334a1`](https://github.com/OnlineOrNot/onlineornot/commit/3f334a1d35c0e404a3247d0800daa78ed9dba305) Thanks [@rozenmd](https://github.com/rozenmd)! - feature: support log sending permissions and token project assignments.

  Regenerate the SDK from the published API schema. Token operations and optional validators support LOGS:SEND alongside other explicit grants, with project metadata for sending credentials.

  Preserve grant validation and inferred grant types in all optional Valibot token schemas, including invalid scope/permission rejection.

## 0.10.0

### Minor Changes

- [#121](https://github.com/OnlineOrNot/onlineornot/pull/121) [`8f723bf`](https://github.com/OnlineOrNot/onlineornot/commit/8f723bf556933701b729f758a11af266c67ada7c) Thanks [@rozenmd](https://github.com/rozenmd)! - FEAT: Update the bundled SDK to the latest API schema with maintenance window project ownership, project filtering, and move operations.

## 0.9.0

### Minor Changes

- [#119](https://github.com/OnlineOrNot/onlineornot/pull/119) [`aaacd8c`](https://github.com/OnlineOrNot/onlineornot/commit/aaacd8ce1e1e17899b107fb0fa3267c1d9f4612b) Thanks [@rozenmd](https://github.com/rozenmd)! - FEAT: Regenerate the API SDK without the legacy Default project flag. Project types and validators now match the deployed contract, while nullable resource assignments and all 112 operations remain supported.

## 0.8.0

### Minor Changes

- [#117](https://github.com/OnlineOrNot/onlineornot/pull/117) [`3cf277f`](https://github.com/OnlineOrNot/onlineornot/commit/3cf277f70ac854e578854db71e9d3ca74b611080) Thanks [@rozenmd](https://github.com/rozenmd)! - FEAT: Regenerate the SDK from the latest published API schema, adding webhook, environment variable, and atomic resource moves, nullable assignment inputs, and Unassigned list filters.

## 0.7.0

### Minor Changes

- [#115](https://github.com/OnlineOrNot/onlineornot/pull/115) [`1448dbe`](https://github.com/OnlineOrNot/onlineornot/commit/1448dbe1115df03e248d6eccfc47ddb85c25f9bf) Thanks [@rozenmd](https://github.com/rozenmd)! - FEAT: Accept nullable project assignments in resource responses and an optional legacy Default project flag in generated types, Zod validators and Valibot validators. Request project IDs remain unchanged during the compatibility rollout.

## 0.6.0

### Minor Changes

- [#113](https://github.com/OnlineOrNot/onlineornot/pull/113) [`17ba776`](https://github.com/OnlineOrNot/onlineornot/commit/17ba77660a3c7735014877040736edad0fe23ab0) Thanks [@rozenmd](https://github.com/rozenmd)! - FEAT: Regenerate the API SDK from the deployed Projects contract, including project CRUD, resource project selectors, and dedicated check and heartbeat move operations. The refreshed snapshot also includes webhook delivery operations and enabled webhook metadata.

## 0.5.2

### Patch Changes

- [#111](https://github.com/OnlineOrNot/onlineornot/pull/111) [`2e3cf77`](https://github.com/OnlineOrNot/onlineornot/commit/2e3cf77d5622265b62918dc74ff204881a7ea352) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: align the SDK and bundled CLI with the latest API schema

  Regenerate the SDK from api-schemas commit `3e0c8e6964938c98b08a9f1a86226f32c190d9b3`, including nullable status-page custom domains, corrected list query parameters, scheduled-maintenance IDs, and updated environment-variable errors and permission documentation. All 98 operation names are unchanged.

  The CLI bundles the refreshed SDK; its existing check and token adapters remain compatible without command changes. SDK callers should remove unsupported `search` parameters from audit-log, user, invitation, and status-page resource list requests.

## 0.5.1

### Patch Changes

- [#109](https://github.com/OnlineOrNot/onlineornot/pull/109) [`6c21da6`](https://github.com/OnlineOrNot/onlineornot/commit/6c21da627403d41160a1937cc537c51df575f92b) Thanks [@rozenmd](https://github.com/rozenmd)! - feature: Update the API schema with status page image fields.

  Regenerate the SDK types and optional validators to support favicon, logo, and dark mode logo inputs and their response URLs. Refresh webhook association and event documentation while preserving all 98 operation names.

## 0.5.0

### Minor Changes

- [#107](https://github.com/OnlineOrNot/onlineornot/pull/107) [`30be346`](https://github.com/OnlineOrNot/onlineornot/commit/30be3469a7a36bc0ab1dab0f7ff6e7e8c9c3c7c5) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: Refresh the SDK for webhook URL environment variable templates.

  Pin OnlineOrNot/api-schemas commit 2bed27dfa7b21c8d5366a25aab83d12af149ab98 and regenerate TypeScript, Zod, and Valibot outputs. Webhook response, create, and update validators now accept URL templates such as `{{WEBHOOK_URL}}` and `https://api.example.com/hooks/{{WEBHOOK_TOKEN}}`. Generated validators enforce the published string contract; template syntax and resolved URL validation remain server responsibilities.

  The snapshot also adds environment variable name search, documents Basic Auth environment variable references and expired token behavior, and limits status page passwords to 4096 characters. All 98 operation names remain unchanged. Refresh the CLI's bundled SDK with the same contract and stop offering the retired `NODE20_PLAYWRIGHT` update option.

## 0.4.0

### Minor Changes

- [#103](https://github.com/OnlineOrNot/onlineornot/pull/103) [`30586a5`](https://github.com/OnlineOrNot/onlineornot/commit/30586a5883d36894638ed79db9310fbc9f360c7c) Thanks [@rozenmd](https://github.com/rozenmd)! - Refresh the generated API client and validation schemas from the latest published OnlineOrNot API schema, including environment variable operations and the corrected default for SSL verification.

## 0.3.1

### Patch Changes

- [#101](https://github.com/OnlineOrNot/onlineornot/pull/101) [`8258049`](https://github.com/OnlineOrNot/onlineornot/commit/825804927bfe3027d4daa01babc31af527cfb431) Thanks [@rozenmd](https://github.com/rozenmd)! - Refresh the TypeScript, Zod, and Valibot SDK outputs from OnlineOrNot/api-schemas commit cd4dd1109039ce731bcddbb44303f15859535f82.

## 0.3.0

### Minor Changes

- [#99](https://github.com/OnlineOrNot/onlineornot/pull/99) [`53daa80`](https://github.com/OnlineOrNot/onlineornot/commit/53daa806b18fb17bff8777b247c6d239bdfee782) Thanks [@open-session-jcjv](https://github.com/apps/open-session-jcjv)! - Add generated Zod and Valibot request, response, and model schemas through the optional `@onlineornot/api/zod` and `@onlineornot/api/valibot` entrypoints.

## 0.2.1

### Patch Changes

- [#95](https://github.com/OnlineOrNot/onlineornot/pull/95) [`5d17a8a`](https://github.com/OnlineOrNot/onlineornot/commit/5d17a8a93107b506e31190864f441d9452ba63b3) Thanks [@rozenmd](https://github.com/rozenmd)! - Refresh the SDK from OnlineOrNot/api-schemas commit 14d505afb15e62969e21f8c497a45199f7f4a050. Document HIGH as the API default for omitted check creation alert priority and preserve omission on PATCH. Add the documented heartbeat lookup 404 error type.

## 0.2.0

### Minor Changes

- [#94](https://github.com/OnlineOrNot/onlineornot/pull/94) [`bf86e0a`](https://github.com/OnlineOrNot/onlineornot/commit/bf86e0a8af3720bd7475f636a9c99b33d014e010) Thanks [@rozenmd](https://github.com/rozenmd)! - Regenerate the TypeScript SDK from the audited OpenAPI schema, preserving all 93 operation names. Response types now describe HTTP 200 success/failure unions, canonical error envelopes, corrected monitor and status-page fields, and empty heartbeat ping responses with text errors.

  Pagination inputs such as `page` and `per_page` now take numbers instead of strings. Update callers accordingly, and check `data.success` before accessing success-only fields because an HTTP 200 response can contain an API failure. The CLI now passes numeric pagination inputs.

## 0.1.0

### Minor Changes

- [#84](https://github.com/OnlineOrNot/onlineornot/pull/84) [`34a89f9`](https://github.com/OnlineOrNot/onlineornot/commit/34a89f96db2f4e1cffdce9418b03f5b8493176e7) Thanks [@rozenmd](https://github.com/rozenmd)! - Add the initial generated, typed OnlineOrNot REST API client.
