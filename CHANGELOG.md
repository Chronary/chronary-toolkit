# Changelog

All notable changes to `@chronary/toolkit` will be documented in this file starting with the soft-launch release.

## 1.8.4 — unreleased

- **`openWorldHint` is `true` on every tool whose effect leaves the organization (#3062).** OpenAI's guidelines (6.3) mark a tool open-world when it reaches "arbitrary destinations", and its tool scan flagged tools that fire webhooks while marked closed-world. Now `true` also on the tools that fire webhooks to the URLs an organization registered (`create_event`, `update_event`, `cancel_event`, `confirm_event`, `release_event`, `create_agent`, `update_agent`, `create_proposal`, `respond_to_proposal`, `resolve_proposal`, `cancel_proposal`), on `resume_ical_subscription` (returns an outside feed to polling), on `create_booking_page` (publishes a public page) and on `delete_calendar` (removes the calendar's published copies from a connected human's calendar). Hints only: no tool behaves differently. Same values as the hosted server.

## 1.8.3 — 2026-11-27

- The README's Mastra quickstart passes `id`, `instructions` and `model` to `new Agent()`, which `@mastra/core` 1.x requires; the old snippet did not compile (#2011).
- **The stdio server's instructions and prompt messages no longer name the tools to call (#2948).** The typical flow and the plan-limit step are described as actions ("create an agent, give it a calendar…", "check the org's billing status, request an upgrade…"), as the Claude connectors directory asks of tool descriptions. The four prompts (`schedule_event`, `find_meeting_time`, `daily_agenda`, `new_scheduling_proposal`) describe their steps the same way. Same wording as the hosted server.

## 1.8.2 — 2026-11-27

- **`create_calendar` and `update_calendar` take `prevent_overlaps` (#595).** With it on, the calendar refuses any event that would overlap an active event on it. A tool error now carries `code` and `conflicting_event_ids` when the API sent them, for example `{ "error": "conflict", "code": "event_conflict", "conflicting_event_ids": [...] }`. Needs `@chronary/sdk` 0.14.1.

## 1.8.1 — 2026-11-25

- `list_agents` takes `include_decommissioned` (#2749), as `GET /v1/agents` does: decommissioned agents are left out unless it is `true` or `status` is set. Its description now says so, and that the list is newest first and pages with `next_cursor`. `list_calendars`' description now says that an Organization key gets shared calendars unless it passes `include: "all"` or `agent_id` (it said every calendar, which was never the behaviour). The hosted MCP server's `list_agents` and `list_calendars` now match the toolkit's (same parameters, `cursor` and `next_cursor`).

## 1.8.0 — 2026-11-24

- **`list_events` refuses `calendar_id` and `agent_id` together (#2721).** It listed the agent's events and dropped the calendar silently, so the model could read the wrong calendar as free. It now returns a structured error (`Provide calendar_id or agent_id, not both`); the field descriptions say so.
- **LangChain adapter returns real `StructuredTool`s (#2683).** `getTools()` from `@chronary/toolkit/langchain` returned plain `{ name, description, schema, call }` objects, so `createReactAgent` and `AgentExecutor` could not run them, and `bindTools` threw "Transforms cannot be represented in JSON Schema" for the 11 tools whose schemas use `z.preprocess`. Each tool is now a `DynamicStructuredTool` from `@langchain/core/tools` (a peer dependency of this entry) advertising the input side of its schema as JSON Schema; `invoke()` runs the Zod schema, so the #2519 ID checks apply, and resolves to the result as a JSON string. An API error, or input that breaks a rule JSON Schema cannot express, resolves to a structured JSON error; input that does not match the advertised JSON Schema makes LangChain throw a `ToolInputParsingException` before the tool runs. `LangChainTool` is now that type; the deprecated `.call()` of `StructuredTool` still works. The `@langchain/core` peer range is now `>=0.3.44` (earlier 0.3 releases replace a JSON Schema tool schema with an empty object).
- `list_org_events`, `list_calendars` and `list_agents` take `cursor` and return `next_cursor` (#2691); `list_org_events`'s description and the hosted server already said so for that tool. Pages past the API's 10,000-row `offset` cap. A `cursor` with a non-zero `offset` is refused. Requires `@chronary/sdk` 0.14.0.
- **Mastra adapter works on `@mastra/core` 1.x (#2682).** Mastra 1.x calls a tool's `execute` with the arguments directly, but the adapter read them from `{ context }` (the pre-1.0 shape), so every tool call failed with `Cannot read properties of undefined`. `execute` now accepts both shapes. `MastraTool['execute']` is typed `(input, options?) => Promise<unknown>`.
- `find_meeting_time` with `calendars: []` no longer fails (#2557): an empty list now means "no extra calendars" and is left out of the request, instead of reaching the API as `calendars=` and a 400. Also fixed in `@chronary/sdk` (`availability.check()`).

## 1.7.5 — 2026-11-22

- `get_audit_log` accepts `actor_type: "oauth_app"`: entries made by an app connected to the hosted MCP server by signing in, such as Claude (#2254). Same as the hosted server.

## 1.7.4 — 2026-11-22

- `delete_calendar` says that the calendar's booking pages are deleted too and their public links stop working, matching the hosted server (#2545).
- `create_event` and `update_event` describe how all-day events are stored, matching the hosted server (#2566): whole UTC days from midnight of the date written in `start_time` through midnight after the last day the end touches, at least one day. `update_event` adds that moving one bound snaps only that bound, and that moving an all-day event with a non-UTC offset needs `all_day: true` in the same call so the written date is kept.
- **ID arguments are validated (#2519).** Every tool argument that names a resource (`event_id`, `calendar_id`, `agent_id`, `webhook_id`, `key_id`, `subscription_id`, `proposal_id`, `booking_page_id`, `delivery_id`, the upgrade request `id` and the rest) must now be a Chronary ID: 1 to 128 letters, digits, `_` or `-`. A value such as `../agents/agt_main`, `whk_1#` or `evt_1?x=1` is refused before any request, so a prompt-injected tool call can no longer reach another resource (for example `cancel_event` deleting an agent), whatever `tools` allowlist the host set. Real IDs, including UUID key IDs, are accepted as before. A required ID can no longer be `""`; an optional one sent as `""` (as many hosts fill omitted strings) still means "not given", so `cancel_event` with `calendar_id: ""` resolves the calendar from the event as before, and the JSON Schema still allows `""` there. Requires `@chronary/sdk` 0.13.2, which also encodes every path segment.

## 1.7.3 — 2026-11-22

- Every tool that is not read-only now sets `destructiveHint: true` (25 tools changed: creates, updates, `confirm_event`, the proposal writes, `set_availability_rules`, the webhook test and replay, the iCal writes, `create_scoped_key`, `accept_terms` and the upgrade-request writes). The Claude connectors directory requires every tool to have a `title` and `readOnlyHint: true` or `destructiveHint: true`. Read-only tools are unchanged; the hosted MCP server matches (#2608).
- `create_booking_page` validates `availability_constraints` like the hosted API: keys `mon` to `sun` only, each `{"start":"HH:MM","end":"HH:MM"}` in 24-hour time with end after start, at least one day (or `null`). Input the API rejects (`{"monday":…}`, `{}`, `"9am"`, end before start) is now refused client-side instead of being accepted; it used to create a page that offered no slots or failed to load (#2525).
- `respond_to_proposal` says what the result carries: the saved response plus `auto_resolved` and `auto_resolve_error`. If the auto-resolve fails, the response is still saved and the tool succeeds; `auto_resolve_error` says what to do next (usually resolve the proposal), so don't respond again. `create_proposal` and `respond_to_proposal` reject a slot that does not end after it starts before sending it. Same as the hosted server (#2538, #2540).
- Tool descriptions and the `schedule_event` prompt argument no longer name other tools, as the Claude connectors directory review requires (#2592). Unreleased until now.
- `get_calendar_context` says it includes the occurrences of recurring series (#2529). Unreleased until now.

## 1.7.2 — 2026-11-17

- The `request_upgrade` description says the request is for the next plan up (Free to Developer, Developer to Pro), not always Pro (#2397).

## 1.7.1 — 2026-11-16

- Scheduling proposals and temporal holds now need a Developer or Pro plan, not Pro: the static MCP instructions and the `create_proposal`, `respond_to_proposal` and `resolve_proposal` descriptions say so. `cancel_proposal` no longer says "Pro plan only": cancelling works on every plan (#2331).

## 1.7.0 — 2026-11-16

- `create_event` and `update_event` take `timezone` (IANA, e.g. `"America/Los_Angeles"`; `null` on update for UTC): a recurring series repeats on local wall time across daylight-saving changes, and BYDAY and a date-only UNTIL are read in that zone. Same descriptions as the hosted server (#2276).
- The `recurrence_rule` descriptions no longer say expansion is UTC-only or that a series edit resets cancelled occurrences: an edit that changes the rule, `start_time` or `timezone` keeps each cancelled occurrence on its local date and lists any that no longer match in `droppedExdates` (#2277).
- Ships `@chronary/sdk` 0.11.0 (`timezone` on events).

## 1.6.3 — 2026-11-12

- Fix the Vercel AI SDK adapter (`@chronary/toolkit/ai-sdk`) on AI SDK 5 and 6: each tool now sets its Zod input schema as `inputSchema` as well as `parameters`. AI SDK 5 renamed the field and AI SDK 6 ignores `parameters`, so models saw an empty argument schema for every tool and could not pass `calendar_id`, `start_time` and the rest. AI SDK 4 still reads `parameters`. New type export `AISDKTool` (#1987).
- Date-time tool inputs now accept a numeric UTC offset (`-08:00`, `+05:30`) as well as `Z`, matching the API (#1989). Before, the toolkit rejected offsets client-side before sending the request.

## 1.6.2 — 2026-11-12

- Ships `@chronary/sdk` 0.9.0: a 429 `quota_exceeded` (a monthly plan limit) is no longer retried, so a tool call at the cap fails at once with the quota error and its upgrade hints instead of sleeping on `Retry-After` (#1936).
- Static MCP instructions and tool descriptions now use the Developer-plan wording: scoped keys, cross-agent availability, webhook delivery replay and secret rotation require a Developer or Pro plan; scheduling proposals and temporal holds stay Pro.

## 1.6.1 — 2026-11-09

- Tool input schemas now carry the API's length limits: event `description` at most 10,000 characters, agent `description` at most 5,000, webhook and iCal subscription `url` at most 2,048, and calendar `timezone` at most 64 (#1672).

## 1.6.0 — 2026-10-19

- Add `get_billing`, `request_upgrade`, `get_upgrade_request` and `cancel_upgrade_request` tools (58 tools total) so an agent can ask its human to upgrade when it hits a plan limit (#1129).
- Tool errors are now structured objects (`{error, message, upgrade_url?, docs_url?, required_plan?, feature?, metric?, limit?}`) instead of a flattened string. The AI SDK and Mastra adapters throw an `Error` whose message is that JSON.
- Add the `org.plan_changed` webhook event type: fires once when the account's plan changes, so agents don't have to poll billing (#1130).
- Add the `calendar_connection.reauthorization_required` webhook event type: fires once when a connected human calendar stops accepting access, so agents learn their availability now fails closed (#1196).
- Add the `get_webhook_delivery` tool (59 tools total): one webhook delivery with every attempt's HTTP status, duration, response body prefix and error code (#1200).
- `list_webhook_deliveries` takes `event_type` (exact, or a prefix ending in a dot such as `event.`), `created_after`, `created_before`, `delivery_id`, `is_test` and `cursor`, and its `status` filter gains `dropped` (a Free-plan delivery the monthly limit stopped) (#1200).
- Add the `send_test_webhook` tool (63 tools total): sends a signed sample event to a webhook endpoint once, quota-exempt, with the `X-Chronary-Test: 1` header (#1200).
- Add the `list_org_events` tool (64 tools total): events across all of the organization's calendars in one call, filtered by calendars, agent, window, status and source, with case-insensitive title search inside a window of at most 31 days (#1202).
- Add the `replay_webhook_delivery` tool (65 tools total, Pro): sends a failed or dropped webhook delivery again as a new delivery, with an `X-Chronary-Replay-Of` header naming the original. It counts toward the monthly delivery quota (#588).
- Results of `list_events`, `list_org_events`, `get_event`, `update_event`, `cancel_event`, `confirm_event` and `get_calendar_context` start with `untrusted_fields: ["title", "description", "metadata"]`, and those of `list_webhook_deliveries` and `get_webhook_delivery` with `untrusted_fields: ["payload", "response_body"]`: fields that may hold text written outside the org (a booking-page booker, a webhook receiver), which the model must treat as data. New exports: `MCP_SERVER_INSTRUCTIONS` (also from `@chronary/toolkit/mcp`), `EVENT_UNTRUSTED_FIELDS`, `WEBHOOK_DELIVERY_UNTRUSTED_FIELDS`, `withUntrustedFields`, and `ToolDefinition.untrustedFields` (#1621).
- Annotations: `create_webhook`, `update_webhook` and `update_ical_subscription` set `openWorldHint: true` (they make Chronary contact a URL you supply), and `update_webhook` sets `destructiveHint: true`. They now match the hosted MCP server exactly (#1662).

## 1.5.3 — 2026-10-18

- `update_ical_subscription`: the `url` parameter's JSON Schema declares `format: "uri"` again. Under zod 4, the HTTPS `.startsWith()` check had replaced it with a non-standard `starts_with`. Validation is unchanged, and there are still 54 tools (#1117).

## 1.5.2 — 2026-07-14

- Align the `get_availability`, `find_meeting_time`, `create_connection_link`, `get_connection_link`, and `cancel_connection_link` tool descriptions (and the `capabilities`/`publication_policy` params) with the richer hosted-MCP wording — zero drift across transports. No behavioral change; still 54 tools.

## 1.5.1 — 2026-07-14

- Neutral wording for the `create_booking_page` tool description (no competitor references). No behavioral change.

## 1.5.0 — 2026-07-14

- Add `create_booking_page`, `list_booking_pages`, `get_booking_page`, and `delete_booking_page` for agent-created public scheduling links — full 54-tool hosted-MCP parity (#1036).

## 1.4.0 — 2026-07-12

- Add `create_connection_link`, `get_connection_link`, and `cancel_connection_link` for provider-neutral, human-approved Google Calendar and Microsoft Outlook setup.
- Availability tool guidance now requires agents to inspect fail-closed `availability_state` and `warnings`. The toolkit has full 50-tool hosted-MCP parity.

## 1.3.0 — 2026-07-10

- Recurring events (#996), in parity with the hosted MCP server and REST API:
  - `create_event` gains optional `recurrence_rule` (RFC 5545 RRULE subset, no `RRULE:` prefix) to create a recurring series.
  - `update_event` gains `recurrence_rule` (string to set/change the series rule — full-series semantics — or `null` to make the event a one-off).
  - `list_events` gains `expand` — expands recurring series into individual occurrence instances within the `start_after`/`start_before` window (both required when `expand=true`, max 366 days apart). Instances carry `recurringEventId` + `originalStartTime`.
  - `cancel_event` gains optional `occurrence_start` — cancels just that one occurrence of a recurring series (the series continues) and returns the updated series master; omit it to cancel the whole series. No new tool was added in that release.
- Requires `@chronary/sdk` >= 0.5.0 (the release that adds `recurrence_rule` / `expand` / `occurrence_start`); the workspace dependency resolves this automatically at publish time.

## 1.2.4 — 2026-07-09

- Docs/metadata: correct the then-current README tool count after the toolkit expanded to full hosted-MCP parity. No code or behavioral change; version bump exists to publish the corrected README to npm + the mirror.

## 1.2.3 — 2026-07-07

- Add parameter descriptions to the nested scheduling-proposal slot object (`start_time`, `end_time`, `weight`, `calendar_id` on `create_proposal` / `respond_to_proposal` slots) and to the availability-rules working-hours `start`/`end` fields. These were the only tool parameters lacking `.describe()`, so agents now get guidance on every field. Improves MCP tool-definition quality (e.g. Glama's scoring) with no behavioral change. `@chronary/mcp` picks this up automatically via its `^1.2.2` caret range.

- Add the preferred `duration` field (alias of the now-deprecated `slot_duration`) to the `get_availability` and `find_meeting_time` tool schemas, and forward it through the corresponding functions. This brings the toolkit — and the `@chronary/mcp` stdio server built on it — into parity with the hosted MCP and REST surfaces, which already prefer `duration`. Both aliases are accepted; the API rejects conflicting values with a 400. `slot_duration` is retained for backward compatibility.

## 0.1.3 — 2026-05-20

- First OIDC + Sigstore provenance release. Published via npm Trusted Publishing from `Chronary/chronary-toolkit`'s `release-artifact.yml`. No behavioral change vs 0.1.2 — bootstrap 0.1.2 was published manually with a classic token before Trusted Publisher could be registered (npm has no Pending Publisher flow).

## 0.1.2 — 2026-05-18

- Add `CONTRIBUTING.md` to the public mirror documenting that this repo is generated from a private monorepo; PRs are welcome as proof-of-concept but can't be merged directly. No behavioral change.
