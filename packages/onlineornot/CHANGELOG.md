# onlineornot

## 2.2.1

### Patch Changes

- [#160](https://github.com/OnlineOrNot/onlineornot/pull/160) [`374c0ba`](https://github.com/OnlineOrNot/onlineornot/commit/374c0baff7fa03c7b90a1abb70578ca378e076fb) Thanks [@dolly-session-bot](https://github.com/apps/dolly-session-bot)! - docs: Refresh the published command catalog

  The `onlineornot cli commands` catalog now reflects the public schema snapshot and describes the log and trace permissions for `onlineornot tokens create`. No commands or flags are added.

- Updated dependencies [[`374c0ba`](https://github.com/OnlineOrNot/onlineornot/commit/374c0baff7fa03c7b90a1abb70578ca378e076fb)]:
  - @onlineornot/api@0.16.0

## 2.2.0

### Minor Changes

- [#156](https://github.com/OnlineOrNot/onlineornot/pull/156) [`e652eb6`](https://github.com/OnlineOrNot/onlineornot/commit/e652eb67bb3722125b9803b864eccd28971b80f6) Thanks [@dolly-session-bot](https://github.com/apps/dolly-session-bot)! - feature: Add `--certificate-expiry-alerts` to uptime check create and update commands

  `checks http create` and `checks http update` accept `--certificate-expiry-alerts` and `--no-certificate-expiry-alerts`, regenerated from the latest API schema. When alerts are on, the check's alert recipients get an email 14, 7, 3 and 1 day before the TLS certificate served at the check's https URL expires, and again if it expires. Updates send the field only when you pass the flag. Check output includes `certificate_expiry_alerts` and the `certificate_expiry` summary (`host`, `port`, `lookup_status`, `expires_at`, `issuer`, `last_verified_at`, `failure_reason`, `last_attempt_at`), or `null` when alerts are off. Only uptime checks with an https URL support the feature; the API's validation error is printed for other targets.

### Patch Changes

- Updated dependencies [[`e652eb6`](https://github.com/OnlineOrNot/onlineornot/commit/e652eb67bb3722125b9803b864eccd28971b80f6)]:
  - @onlineornot/api@0.15.0

## 2.1.0

### Minor Changes

- [#153](https://github.com/OnlineOrNot/onlineornot/pull/153) [`eba72a1`](https://github.com/OnlineOrNot/onlineornot/commit/eba72a1709702bdba4329dc120c548a7a7379eb6) Thanks [@dolly-session-bot](https://github.com/apps/dolly-session-bot)! - feature: Add `--domain-expiry-alerts` to check create and update commands

  `checks http|dns|tcp create` and `update` accept `--domain-expiry-alerts` and `--no-domain-expiry-alerts`. When alerts are on, the check's alert recipients get an email 30, 14, 7 and 1 day before the target's registered domain expires, and again if it expires. Updates send the field only when you pass the flag. Check output includes `domain_expiry_alerts` and the `domain_expiry` summary. If the target has no registered domain, the API's validation error is printed. Browser checks run scripts, so `checks browser` commands do not offer the flag.

### Patch Changes

- Updated dependencies [[`eba72a1`](https://github.com/OnlineOrNot/onlineornot/commit/eba72a1709702bdba4329dc120c548a7a7379eb6)]:
  - @onlineornot/api@0.14.0

## 2.0.4

### Patch Changes

- [#148](https://github.com/OnlineOrNot/onlineornot/pull/148) [`cc1a8eb`](https://github.com/OnlineOrNot/onlineornot/commit/cc1a8ebe56cc4c3dbadfe4bb803604404dbc20d8) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: Remove the `--project-id` flag from check update commands

  The API rejects `project_id` on check updates, so the flag always failed. Use `onlineornot checks move` (or `resources move`) to change a check's project.

- Updated dependencies [[`cc1a8eb`](https://github.com/OnlineOrNot/onlineornot/commit/cc1a8ebe56cc4c3dbadfe4bb803604404dbc20d8), [`ffeaff7`](https://github.com/OnlineOrNot/onlineornot/commit/ffeaff7e89a09c3659f9345364d3e7f4318bc0b2)]:
  - @onlineornot/api@0.13.0

## 2.0.3

### Patch Changes

- Updated dependencies [[`976ecf7`](https://github.com/OnlineOrNot/onlineornot/commit/976ecf7fb173cfaea2e2aa8efe1c15976704c094)]:
  - @onlineornot/api@0.12.0

## 2.0.2

### Patch Changes

- [#144](https://github.com/OnlineOrNot/onlineornot/pull/144) [`129df6e`](https://github.com/OnlineOrNot/onlineornot/commit/129df6ed1b49a0fc85e8a52b01b5dc65a44ed4e3) Thanks [@open-session-jcjv](https://github.com/apps/open-session-jcjv)! - FIX: Skip first-check creation for accounts that already have uptime checks

  Check the authenticated account before prompting for a URL or resuming saved setup state, including accounts with only DNS or TCP checks. Returning users see the command to list checks instead of creating an unwanted check. Explicit `setup --url` requests still work, without incorrectly describing an additional check as the first.

## 2.0.1

### Patch Changes

- [#142](https://github.com/OnlineOrNot/onlineornot/pull/142) [`abee4a6`](https://github.com/OnlineOrNot/onlineornot/commit/abee4a61ed81727b31ab64a08ca24f8019625727) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: Explain MCP client setup and make bridge failures actionable.

  Expand `onlineornot mcp --help` with authentication prerequisites, launch examples,
  client JSON configuration, hosted tool capabilities and normal silent stdio behavior.
  Add credential-specific authentication recovery and connection/permission diagnostics
  without writing non-protocol output to stdout during MCP sessions.

## 2.0.0

### Major Changes

- [#136](https://github.com/OnlineOrNot/onlineornot/pull/136) [`2495df3`](https://github.com/OnlineOrNot/onlineornot/commit/2495df35993bc492a4e634563c555f1de31fc13d) Thanks [@open-session-jcjv](https://github.com/apps/open-session-jcjv)! - BREAKING: Replace legacy check commands with generated, type-specific commands and consistent resource behavior.

  Remove `checks create <name> <url>`, `checks update <id>` and `checks view <id>` without compatibility aliases. Use `checks http|browser|dns|tcp create` and `update`, and shared `checks get <id>`. Each type also supports results and incidents; shared `checks move` handles project assignment.

  Generate `checks list` and `checks delete`. Check resource commands output JSON without `--json`, banners or tables. Lists return one page with `--page` and `--per-page`; pagination metadata is on stderr. Check deletion requires interactive confirmation or `--force` in unattended scripts. Validation, authentication and API errors exit nonzero.

  Use `--body` for inline/file/stdin API JSON, `--http-body` for the monitored HTTP payload, `--headers` JSON instead of repeated `--header`, and `--runtime` for the browser runtime. Omitted creation fields use API defaults, including HIGH alert priority and enabled HTTP TLS verification. Reject empty resource updates while preserving explicit false/null/zero/empty values and omitted fields. Support validated, redacted previews and organization selection.

  See `BREAKING_CHANGES.md` for migration examples. Authentication flows, first-check setup, the SDK and the public API remain unchanged.

### Minor Changes

- [#139](https://github.com/OnlineOrNot/onlineornot/pull/139) [`4d69ff2`](https://github.com/OnlineOrNot/onlineornot/commit/4d69ff2e4130b523006d4f14cba1c191ba5054a7) Thanks [@open-session-jcjv](https://github.com/apps/open-session-jcjv)! - FEATURE: Group authentication commands under `onlineornot auth`.

  Use `auth login`, `auth logout` and `auth whoami`. Keep the previous top-level names as hidden compatibility aliases, show only the canonical names in command search, and use them in authentication recovery messages. Keep `setup` top-level and preserve existing OAuth, API token and credential behavior.

- [#140](https://github.com/OnlineOrNot/onlineornot/pull/140) [`832f396`](https://github.com/OnlineOrNot/onlineornot/commit/832f39658934a285e420a984d944709c83d35343) Thanks [@open-session-jcjv](https://github.com/apps/open-session-jcjv)! - FEATURE: Generate webhook diagnostics, audit history and atomic project moves.

  Add `webhooks deliveries list|get|activity|summary`, `audit-logs list` and `resources move` through Forge and the existing SDK. Preserve cursor and numbered pagination, organization selection, JSON stdout and nonzero API failures.

  Require confirmation or `--force` for bulk moves, with a move-specific prompt and credential-free previews. Keep webhook delivery-detail payloads out of debug diagnostics while returning the API result to the command caller.

- [#135](https://github.com/OnlineOrNot/onlineornot/pull/135) [`04c1dcd`](https://github.com/OnlineOrNot/onlineornot/commit/04c1dcdb2e529f68c8d8450b9a54f60c769e84e7) Thanks [@rozenmd](https://github.com/rozenmd)! - FEAT: Connect MCP clients with `onlineornot mcp` using the existing CLI OAuth login.

- [#138](https://github.com/OnlineOrNot/onlineornot/pull/138) [`df44dc1`](https://github.com/OnlineOrNot/onlineornot/commit/df44dc1a59a28550093e50a9d151b93669962c99) Thanks [@open-session-jcjv](https://github.com/apps/open-session-jcjv)! - FEATURE: Match Cloudflare-style local command search with MiniSearch.

  Add prefix matching, fuzzy matching at 0.2, and weighted ranking for command names (8), summaries (5), descriptions (2), keywords (5), and parent/argument/flag context (0.5). Search visible utility commands alongside generated API commands, retain group aliases, exclude hidden or opted-out entries, and return at most five matches.

  Preserve the existing JSON command metadata in search results and add summaries. Keep the full API catalog available through `cli commands`. Discovery runs locally without login, API requests, AI services, or search telemetry.

## 1.9.0

### Minor Changes

- [#133](https://github.com/OnlineOrNot/onlineornot/pull/133) [`b3a6aef`](https://github.com/OnlineOrNot/onlineornot/commit/b3a6aef90bd4c4117b4d9beba4f7ed42e7627596) Thanks [@open-session-jcjv](https://github.com/apps/open-session-jcjv)! - FEATURE: Generate status page, webhook, environment variable, maintenance window, project and API token commands with Forge.

  Add 63 commands, including status page components, groups, subscribers, incidents, incident updates, scheduled maintenance and public summaries. Use `env`, `maintenance` and `status-pages` as the command groups for environment variables, maintenance windows and status pages. Also accept `environment-variables` and `maintenance-windows` as aliases, including in help and command search. Support project moves, JSON input and output, request previews, deletion confirmation and nested command discovery. Redact environment values and status page passwords in previews, and preserve omitted notification settings. Keep checks, authentication and heartbeat behavior unchanged; webhook delivery diagnostics remain unavailable.

## 1.8.1

### Patch Changes

- [#131](https://github.com/OnlineOrNot/onlineornot/pull/131) [`156fa89`](https://github.com/OnlineOrNot/onlineornot/commit/156fa8980d459452813ee55cef01ec2001fbccb4) Thanks [@open-session-jcjv](https://github.com/apps/open-session-jcjv)! - fix: Exit cleanly after browser login completes

  Close leftover OAuth callback connections, including unused browser preconnections, without dropping the browser redirect. Repeated cleanup calls now wait for the same shutdown to finish, preventing the CLI from hanging after a successful login.

## 1.8.0

### Minor Changes

- [#129](https://github.com/OnlineOrNot/onlineornot/pull/129) [`33edd9f`](https://github.com/OnlineOrNot/onlineornot/commit/33edd9fb7f8d1e3ec39c66dcdc558ccc1560fd9c) Thanks [@rozenmd](https://github.com/rozenmd)! - FEATURE: Generate heartbeat management commands from the pinned OpenAPI schema with Forge.

  Add heartbeat list, get, create, update, delete and project-move commands with generated flags, JSON output, file/stdin bodies, validated request previews, explicit deletion confirmation and command discovery. Keep existing checks and authentication commands unchanged. Heartbeat ping is not exposed.

## 1.7.11

### Patch Changes

- Updated dependencies [[`029aaa8`](https://github.com/OnlineOrNot/onlineornot/commit/029aaa8265979e19207cebcfa88165036bb7e04b)]:
  - @onlineornot/api@0.11.0

## 1.7.10

### Patch Changes

- [#121](https://github.com/OnlineOrNot/onlineornot/pull/121) [`8f723bf`](https://github.com/OnlineOrNot/onlineornot/commit/8f723bf556933701b729f758a11af266c67ada7c) Thanks [@rozenmd](https://github.com/rozenmd)! - FEAT: Update the bundled SDK to the latest API schema with maintenance window project ownership, project filtering, and move operations.
- Updated dependencies [[`8f723bf`](https://github.com/OnlineOrNot/onlineornot/commit/8f723bf556933701b729f758a11af266c67ada7c)]:
  - @onlineornot/api@0.10.0

## 1.7.9

### Patch Changes

- Updated dependencies [[`aaacd8c`](https://github.com/OnlineOrNot/onlineornot/commit/aaacd8ce1e1e17899b107fb0fa3267c1d9f4612b)]:
  - @onlineornot/api@0.9.0

## 1.7.8

### Patch Changes

- Updated dependencies [[`3cf277f`](https://github.com/OnlineOrNot/onlineornot/commit/3cf277f70ac854e578854db71e9d3ca74b611080)]:
  - @onlineornot/api@0.8.0

## 1.7.7

### Patch Changes

- Updated dependencies [[`1448dbe`](https://github.com/OnlineOrNot/onlineornot/commit/1448dbe1115df03e248d6eccfc47ddb85c25f9bf)]:
  - @onlineornot/api@0.7.0

## 1.7.6

### Patch Changes

- Updated dependencies [[`17ba776`](https://github.com/OnlineOrNot/onlineornot/commit/17ba77660a3c7735014877040736edad0fe23ab0)]:
  - @onlineornot/api@0.6.0

## 1.7.5

### Patch Changes

- [#111](https://github.com/OnlineOrNot/onlineornot/pull/111) [`2e3cf77`](https://github.com/OnlineOrNot/onlineornot/commit/2e3cf77d5622265b62918dc74ff204881a7ea352) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: align the SDK and bundled CLI with the latest API schema

  Regenerate the SDK from api-schemas commit `3e0c8e6964938c98b08a9f1a86226f32c190d9b3`, including nullable status-page custom domains, corrected list query parameters, scheduled-maintenance IDs, and updated environment-variable errors and permission documentation. All 98 operation names are unchanged.

  The CLI bundles the refreshed SDK; its existing check and token adapters remain compatible without command changes. SDK callers should remove unsupported `search` parameters from audit-log, user, invitation, and status-page resource list requests.

- Updated dependencies [[`2e3cf77`](https://github.com/OnlineOrNot/onlineornot/commit/2e3cf77d5622265b62918dc74ff204881a7ea352)]:
  - @onlineornot/api@0.5.2

## 1.7.4

### Patch Changes

- [#107](https://github.com/OnlineOrNot/onlineornot/pull/107) [`30be346`](https://github.com/OnlineOrNot/onlineornot/commit/30be3469a7a36bc0ab1dab0f7ff6e7e8c9c3c7c5) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: Refresh the SDK for webhook URL environment variable templates.

  Pin OnlineOrNot/api-schemas commit 2bed27dfa7b21c8d5366a25aab83d12af149ab98 and regenerate TypeScript, Zod, and Valibot outputs. Webhook response, create, and update validators now accept URL templates such as `{{WEBHOOK_URL}}` and `https://api.example.com/hooks/{{WEBHOOK_TOKEN}}`. Generated validators enforce the published string contract; template syntax and resolved URL validation remain server responsibilities.

  The snapshot also adds environment variable name search, documents Basic Auth environment variable references and expired token behavior, and limits status page passwords to 4096 characters. All 98 operation names remain unchanged. Refresh the CLI's bundled SDK with the same contract and stop offering the retired `NODE20_PLAYWRIGHT` update option.

- Updated dependencies [[`30be346`](https://github.com/OnlineOrNot/onlineornot/commit/30be3469a7a36bc0ab1dab0f7ff6e7e8c9c3c7c5)]:
  - @onlineornot/api@0.5.0

## 1.7.3

### Patch Changes

- Updated dependencies [[`30586a5`](https://github.com/OnlineOrNot/onlineornot/commit/30586a5883d36894638ed79db9310fbc9f360c7c)]:
  - @onlineornot/api@0.4.0

## 1.7.2

### Patch Changes

- Updated dependencies [[`53daa80`](https://github.com/OnlineOrNot/onlineornot/commit/53daa806b18fb17bff8777b247c6d239bdfee782)]:
  - @onlineornot/api@0.3.0

## 1.7.1

### Patch Changes

- [#94](https://github.com/OnlineOrNot/onlineornot/pull/94) [`bf86e0a`](https://github.com/OnlineOrNot/onlineornot/commit/bf86e0a8af3720bd7475f636a9c99b33d014e010) Thanks [@rozenmd](https://github.com/rozenmd)! - Regenerate the TypeScript SDK from the audited OpenAPI schema, preserving all 93 operation names. Response types now describe HTTP 200 success/failure unions, canonical error envelopes, corrected monitor and status-page fields, and empty heartbeat ping responses with text errors.

  Pagination inputs such as `page` and `per_page` now take numbers instead of strings. Update callers accordingly, and check `data.success` before accessing success-only fields because an HTTP 200 response can contain an API failure. The CLI now passes numeric pagination inputs.

- [#92](https://github.com/OnlineOrNot/onlineornot/pull/92) [`341f3d1`](https://github.com/OnlineOrNot/onlineornot/commit/341f3d1da7147e5642776e74ce2174338be6d187) Thanks [@rozenmd](https://github.com/rozenmd)! - Preserve successful API response types when the generated SDK includes typed errors, including HTTP 200 failure envelopes. Retain API error codes when failure responses omit result.
- Updated dependencies [[`bf86e0a`](https://github.com/OnlineOrNot/onlineornot/commit/bf86e0a8af3720bd7475f636a9c99b33d014e010)]:
  - @onlineornot/api@0.2.0

## 1.7.0

### Minor Changes

- [#88](https://github.com/OnlineOrNot/onlineornot/pull/88) [`5853e70`](https://github.com/OnlineOrNot/onlineornot/commit/5853e7034dd34e05208e7dcf9fe24838003e64ed) Thanks [@rozenmd](https://github.com/rozenmd)! - Use the generated `@onlineornot/api` SDK for checks and token API requests while preserving CLI authentication, errors, logging, and pagination.

## 1.6.6

### Patch Changes

- [#82](https://github.com/OnlineOrNot/onlineornot/pull/82) [`552148f`](https://github.com/OnlineOrNot/onlineornot/commit/552148f08c4a09fa9c08117a44ac73997edcc4d8) Thanks [@rozenmd](https://github.com/rozenmd)! - Update the CLI's runtime and development dependencies.

## 1.6.5

### Patch Changes

- [`292136d3c53cb4299725169dd6e1cf9797736cc1`](https://github.com/OnlineOrNot/onlineornot/commit/292136d3c53cb4299725169dd6e1cf9797736cc1) Thanks [@rozenmd](https://github.com/rozenmd)! - Accept check URLs without an explicit scheme by defaulting to HTTPS.

## 1.6.4

### Patch Changes

- [`e0f7ebad7553b45ef00d79f194eb7a0d8a8178b5`](https://github.com/OnlineOrNot/onlineornot/commit/e0f7ebad7553b45ef00d79f194eb7a0d8a8178b5) Thanks [@rozenmd](https://github.com/rozenmd)! - Fix release patch verification on Node.js 26.

## 1.6.3

### Patch Changes

- [`cf5be4e59b89c3c76ffe41c58634d3519a04cfd4`](https://github.com/OnlineOrNot/onlineornot/commit/cf5be4e59b89c3c76ffe41c58634d3519a04cfd4) Thanks [@rozenmd](https://github.com/rozenmd)! - Fix standalone binary releases for Intel macOS.

## 1.6.2

### Patch Changes

- [#75](https://github.com/OnlineOrNot/onlineornot/pull/75) [`a048244c23144307c99e8a82851bbf5f67411f72`](https://github.com/OnlineOrNot/onlineornot/commit/a048244c23144307c99e8a82851bbf5f67411f72) Thanks [@rozenmd](https://github.com/rozenmd)! - Build standalone release binaries with Node.js 26.

## 1.6.1

### Patch Changes

- [#72](https://github.com/OnlineOrNot/onlineornot/pull/72) [`0aab41be0f4a7876483c26db9c1f1d6398e83d47`](https://github.com/OnlineOrNot/onlineornot/commit/0aab41be0f4a7876483c26db9c1f1d6398e83d47) Thanks [@rozenmd](https://github.com/rozenmd)! - Retry flaky standalone binary builds before publishing a release.

- [#74](https://github.com/OnlineOrNot/onlineornot/pull/74) [`e92ac835629f622823285e5f49e4e036d8dfe8ef`](https://github.com/OnlineOrNot/onlineornot/commit/e92ac835629f622823285e5f49e4e036d8dfe8ef) Thanks [@rozenmd](https://github.com/rozenmd)! - Let guided setup choose Google or GitHub in the terminal, then open that provider automatically while preserving account creation and CLI authorization.

## 1.6.0

### Minor Changes

- [#69](https://github.com/OnlineOrNot/onlineornot/pull/69) [`0c89d0c5ec30e4a2d96223158f9bf1bf64273262`](https://github.com/OnlineOrNot/onlineornot/commit/0c89d0c5ec30e4a2d96223158f9bf1bf64273262) Thanks [@rozenmd](https://github.com/rozenmd)! - Use verified binary delta patches for standalone CLI updates, with a checksum-verified full download fallback. npm installations continue to support Node.js 22; Node.js 25 is only required when building standalone executables.

### Patch Changes

- [#71](https://github.com/OnlineOrNot/onlineornot/pull/71) [`2064d5476b7bd5f92fc35b3ae0bf9c3364993710`](https://github.com/OnlineOrNot/onlineornot/commit/2064d5476b7bd5f92fc35b3ae0bf9c3364993710) Thanks [@rozenmd](https://github.com/rozenmd)! - Open guided setup on account creation while keeping the login command focused on existing accounts.

## 1.5.0

### Minor Changes

- [#67](https://github.com/OnlineOrNot/onlineornot/pull/67) [`6dc492c6a4956def1d98bdf8e0bdfbefbde5e4e9`](https://github.com/OnlineOrNot/onlineornot/commit/6dc492c6a4956def1d98bdf8e0bdfbefbde5e4e9) Thanks [@rozenmd](https://github.com/rozenmd)! - Add browser-assisted setup, resumable first-check creation, and checksum-verified standalone installation.

## 1.4.1

### Patch Changes

- [`776317f248d8d5350d0ed0b55d139fe7ee77165a`](https://github.com/OnlineOrNot/onlineornot/commit/776317f248d8d5350d0ed0b55d139fe7ee77165a) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: stop sending sourcemaps to npm

## 1.4.0

### Minor Changes

- [`ce3254a3dafccb7bc6b53fbfb6c343816ab7f0fa`](https://github.com/OnlineOrNot/onlineornot/commit/ce3254a3dafccb7bc6b53fbfb6c343816ab7f0fa) Thanks [@rozenmd](https://github.com/rozenmd)! - feat: add the ability to install specific versions of the cli

### Patch Changes

- [`80652ef9d277b1c459ffe6280f94efb966cfea8b`](https://github.com/OnlineOrNot/onlineornot/commit/80652ef9d277b1c459ffe6280f94efb966cfea8b) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: show a progress bar when updating the cli

## 1.3.0

### Minor Changes

- [`b1ea4a7a5bc6ab1c44a750d836cfe6f975ee88e6`](https://github.com/OnlineOrNot/onlineornot/commit/b1ea4a7a5bc6ab1c44a750d836cfe6f975ee88e6) Thanks [@rozenmd](https://github.com/rozenmd)! - feat: add uninstall command to CLI

## 1.2.5

### Patch Changes

- [`05063b92dfc8c34c78431dd35abe8a1c0e714886`](https://github.com/OnlineOrNot/onlineornot/commit/05063b92dfc8c34c78431dd35abe8a1c0e714886) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: tweak install script

- [`4093274b53c20088321b222ca1b6f35e6a68c891`](https://github.com/OnlineOrNot/onlineornot/commit/4093274b53c20088321b222ca1b6f35e6a68c891) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: make the installer work for real this time

## 1.2.4

### Patch Changes

- [#61](https://github.com/OnlineOrNot/onlineornot/pull/61) [`0a947d1ff16ebd54ea77911347105d708b28dcf6`](https://github.com/OnlineOrNot/onlineornot/commit/0a947d1ff16ebd54ea77911347105d708b28dcf6) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: publish releases to the right version number

## 1.2.3

### Patch Changes

- [`df1fe2f8453d3f66e07ac6cfc865c5f59e4fbc62`](https://github.com/OnlineOrNot/onlineornot/commit/df1fe2f8453d3f66e07ac6cfc865c5f59e4fbc62) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: make the build work for intel-based macs

## 1.2.2

### Patch Changes

- [#57](https://github.com/OnlineOrNot/onlineornot/pull/57) [`ed6b614d473e18101b69c7017adef6d6c5e7dabc`](https://github.com/OnlineOrNot/onlineornot/commit/ed6b614d473e18101b69c7017adef6d6c5e7dabc) Thanks [@rozenmd](https://github.com/rozenmd)! - chore: set-up CI-based auto-updating

## 1.2.1

### Patch Changes

- [#55](https://github.com/OnlineOrNot/onlineornot/pull/55) [`ffc625bd8602523e207ea912c44533330e285e33`](https://github.com/OnlineOrNot/onlineornot/commit/ffc625bd8602523e207ea912c44533330e285e33) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: minimise roundtrips for list commands

  This PR ensures all list endpoints now request 100 items per page instead of the API default, reducing the number of API calls needed for large datasets.

## 1.2.0

### Minor Changes

- [`a0725f3bd52e21ef8bff38b42eb945ee725934f2`](https://github.com/OnlineOrNot/onlineornot/commit/a0725f3bd52e21ef8bff38b42eb945ee725934f2) Thanks [@rozenmd](https://github.com/rozenmd)! - feat: add OAuth login support
  - Added `onlineornot login` command with OAuth 2.0 + PKCE authentication flow
  - Added `onlineornot logout` command to revoke tokens and clear credentials
  - Credentials are stored locally with automatic token refresh
  - `onlineornot whoami` updated to handle OAuth
  - Existing `ONLINEORNOT_API_TOKEN` environment variable still works and takes precedence

## 1.1.0

### Minor Changes

- [#49](https://github.com/OnlineOrNot/onlineornot/pull/49) [`fe00959b501a049d2655e6941436687331feeb30`](https://github.com/OnlineOrNot/onlineornot/commit/fe00959b501a049d2655e6941436687331feeb30) Thanks [@rozenmd](https://github.com/rozenmd)! - Add `checks update` command and display all API fields in check output
  - Add new `checks update <id>` command with all API options (test-interval, timeout, headers, regions, alerts, etc.)
  - Update `checks create`, `checks view`, and `checks update` to display all fields returned by the API
  - Fix Check type to use snake_case matching actual API response format
  - Add CheckListItem type for list endpoint which returns fewer fields

### Patch Changes

- [#50](https://github.com/OnlineOrNot/onlineornot/pull/50) [`f4f0141ccbb8692ec9790986909dd911b87ec636`](https://github.com/OnlineOrNot/onlineornot/commit/f4f0141ccbb8692ec9790986909dd911b87ec636) Thanks [@rozenmd](https://github.com/rozenmd)! - Fix `checks delete` error handling to show clear "not found" message instead of generic error

## 1.0.2

### Patch Changes

- [#42](https://github.com/OnlineOrNot/onlineornot/pull/42) [`380da57`](https://github.com/OnlineOrNot/onlineornot/commit/380da57b63a9c04a9e37da68a2418776191a63b6) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: make it possible for `onlineornot checks delete` to output json

  Closes #41

## 1.0.1

### Patch Changes

- [#40](https://github.com/OnlineOrNot/onlineornot/pull/40) [`ae309ff`](https://github.com/OnlineOrNot/onlineornot/commit/ae309ff10c16293c82f622c120d9e5d51df59392) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: improve error when token isn't authorized to create checks

- [#37](https://github.com/OnlineOrNot/onlineornot/pull/37) [`c1d7f82`](https://github.com/OnlineOrNot/onlineornot/commit/c1d7f82d7298ef1bc49a2d08ae81489c2e112e3e) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: print banner before fetching API

## 1.0.0

### Major Changes

- [#35](https://github.com/OnlineOrNot/onlineornot/pull/35) [`472b104`](https://github.com/OnlineOrNot/onlineornot/commit/472b1046c5282aa43db55e4742bb3eac4fbcdd50) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: make `onlineornot login` checked if you're logged in before doing anything

  Releasing this as onlineornot v1.0.0 as it's ready for prime time.

  Closes #34

### Patch Changes

- [#32](https://github.com/OnlineOrNot/onlineornot/pull/32) [`4f20e80`](https://github.com/OnlineOrNot/onlineornot/commit/4f20e8039885c9d1ead19f0acb20f35cee772bdd) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: improve `onlineornot checks create` errors

## 0.0.16

### Patch Changes

- [#29](https://github.com/OnlineOrNot/onlineornot/pull/29) [`4a2a7e5`](https://github.com/OnlineOrNot/onlineornot/commit/4a2a7e5d369cc3f8f363b6b1ac994ff01edf6134) Thanks [@rozenmd](https://github.com/rozenmd)! - feat: make it possible to create uptime checks via `onlineornot checks create`

## 0.0.15

### Patch Changes

- [#27](https://github.com/OnlineOrNot/onlineornot/pull/27) [`1786959`](https://github.com/OnlineOrNot/onlineornot/commit/1786959bf9c9112b4a392915947f6a22bbc40dc1) Thanks [@rozenmd](https://github.com/rozenmd)! - feat: implement `onlineornot checks delete <id>`

- [#26](https://github.com/OnlineOrNot/onlineornot/pull/26) [`652b5a8`](https://github.com/OnlineOrNot/onlineornot/commit/652b5a8e039f8c38b82c28d8bf4abd50d91b948d) Thanks [@rozenmd](https://github.com/rozenmd)! - feat: implement login command

## 0.0.14

### Patch Changes

- [#24](https://github.com/OnlineOrNot/onlineornot/pull/24) [`b220c88`](https://github.com/OnlineOrNot/onlineornot/commit/b220c885c375bb7563b9ba88df494c5e2f0e94a0) Thanks [@rozenmd](https://github.com/rozenmd)! - feat: add docs and billing commands

## 0.0.13

### Patch Changes

- [#22](https://github.com/OnlineOrNot/onlineornot/pull/22) [`905d695`](https://github.com/OnlineOrNot/onlineornot/commit/905d695329031ca8b596c82b73d3ae9e301a61bb) Thanks [@rozenmd](https://github.com/rozenmd)! - chore: create a checks subcommand, move commands under it

  BREAKING CHANGE: This PR moves `onlineornot checks` and `onlineornot check <id>` to `onlineornot checks list` and `onlineornot checks view <id>`

## 0.0.12

### Patch Changes

- [#20](https://github.com/OnlineOrNot/onlineornot/pull/20) [`5d75685`](https://github.com/OnlineOrNot/onlineornot/commit/5d75685e62f85a60b96733d00be60eb40f6118fd) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: check API token before running commands

  This PR makes the error more intuitive when you run commands that call the API without a valid API token.

## 0.0.11

### Patch Changes

- [#18](https://github.com/OnlineOrNot/onlineornot/pull/18) [`6214750`](https://github.com/OnlineOrNot/onlineornot/commit/6214750fc5b91f21d20b3f1704dafd2271516a0a) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: improve whoami output

  This PR adds permission scopes to `onlineornot whoami` output, so you know what your token can do:

  ```bash
   ✅ onlineornot 0.0.10
  ----------------------
  Getting User settings...
  👋 You are logged in with an API Token.
  🔓 Token Permissions:
  Scope (Access)
  - uptime_checks (read)
  ```

## 0.0.10

### Patch Changes

- [`507d3df`](https://github.com/OnlineOrNot/onlineornot/commit/507d3df1ef33c90b96f449d1918ddefa0905ab56) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: make it possible to pick onlineornot's logLevel

## 0.0.9

### Patch Changes

- [#12](https://github.com/OnlineOrNot/onlineornot/pull/12) [`994a3ef`](https://github.com/OnlineOrNot/onlineornot/commit/994a3ef3c4e022653178a41f9c7c815d042b99c9) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: make `onlineornot checks` return the full result, even with pagination

## 0.0.8

### Patch Changes

- [`9779fde`](https://github.com/OnlineOrNot/onlineornot/commit/9779fde153930817954bd1e29b96c86ebffce76e) Thanks [@rozenmd](https://github.com/rozenmd)! - feat: make it possible to fetch a specific uptime check via `onlineornot check <id>`

## 0.0.7

### Patch Changes

- [#6](https://github.com/OnlineOrNot/onlineornot/pull/6) [`451af20`](https://github.com/OnlineOrNot/onlineornot/commit/451af204412131e6998d43915f4d01e92ae58e75) Thanks [@rozenmd](https://github.com/rozenmd)! - feat: make it possible to fetch a list of uptime checks

## 0.0.6

### Patch Changes

- [#4](https://github.com/OnlineOrNot/onlineornot/pull/4) [`6ad7c48`](https://github.com/OnlineOrNot/onlineornot/commit/6ad7c489f455b784a4f58ee78607a9369646a79d) Thanks [@rozenmd](https://github.com/rozenmd)! - fix: add readme and publish from github
