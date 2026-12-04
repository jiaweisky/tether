# Tether — go-agent-sdk IM bridge service design

> Project name: **Tether** (independent repository; Python 3.12+ / uv). This document is its design doc.
> Status: **implemented** (the bridge lives in `src/tether/`, Python 3.12+/uv); this document is its design reference.
> Scope: an independent Python service that bridges the bots of IM platforms such as WeCom / Feishu / QQ / WeChat with
> the **HTTP/SSE (and A2A) API** of `go-agent-sdk` (`cmd/agentd`, see `docs/DESIGN-HTTP.md`),
> letting users converse with the Agent in IM conversations (direct chat / group chat).
> Relationship: this document is the downstream consumer design for `docs/DESIGN.md` / `docs/DESIGN-HTTP.md`. The Go-side contract is defined by
> `docs/DESIGN-HTTP.md` and `pkg/server/*`; this document does not modify it; it only describes how the Python side consumes it.
> Convention: the Python code in this document is **illustrative**, expressing type boundaries and contracts, and is not the final signature.

## Table of Contents

- 1. Motivation and Goals
- 2. Terms and Overall Architecture (2.5 Direct chat/Group chat · 2.6 Identity sync · 2.7 Mapping quick reference · 2.8 Project isolation · 2.9 Isolation implementation · 2.9.1 Product comparison [reference] · 2.9.2 Sandbox vs isolation)
- 3. Core abstractions (3.1 Connector · 3.2 Message model · 3.3 Capabilities · 3.4 AgentClient · 3.5 Renderer · 3.6 Router · 3.7 ProjectProvider)
- 4. Agent-side integration (4.1 Endpoints · 4.3 SSE · 4.4/4.5 Media · 4.6 HITL · 4.8 Identity injection)
- 5. IM-side adaptation · 6. User experience design · 7. Files and media · 8. Reliability and concurrency
- 9. Configuration · 10. Security · 11. Observability · 12. Project structure and uv project · 13. Testing strategy
- 14. MVP scope and roadmap · 15. Decision list
- 16. Appendix SSE event mapping · 17. Appendix Sandbox/isolation responsibility boundary and the two designs · 18. Appendix Core type glossary · 19. Appendix SDK dependencies and prerequisites

## Change log

| Date | Change |
|---|---|
| 2026-10-10 | First version: motivation, overall architecture, extensible connector abstraction, Agent client, unified message model, rendering and streaming (UX focus), media send/receive (file focus), HITL, reliability, configuration, security, uv project, MVP/roadmap, decision list, event mapping appendix |
| 2026-10-10 | Made the two conversation forms "direct chat / multi-user group chat" explicit first-class citizens: trigger strategy, conversation granularity, speaker identity injection, cross-user concurrency and ownership, in-group HITL/command authorization (added §2.5, updated §3.6 / §4.2 / §4.6 / §6.8 / §8.1 / §9 / §15, decisions D16–D18) |
| 2026-10-10 | Added **bot identity sync** (injecting the bot's display name / @ mention in the group into the agent context) and the **mapping invariant** (each IM group = one agent session) (added §2.6, §4.8, updated §3.1 / §3.2 / §3.6 / §9 / §14 / §15, decisions D19–D20) |
| 2026-10-10 | Extended identity sync to **name + description/persona**, and added an **alignment strategy** with the agent's own `description` (`identity.source: im/agent/config`), making the bot's external identity consistent with the agent's self-perception (updated §2.6 / §3.2 / §3.6 / §4.2 / §4.8 / §9 / §15, decision D19) |
| 2026-10-10 | Added **project isolation strategy**: when one bot serves multiple groups, **read-only agents may share a project, while writable agents must isolate projects per group**; read/write capability is determined by the real tool set (`GET /api/tool?agent=`) (added §2.8, updated §3.4 / §3.6 / §9 / §14 / §15, decision D21) |
| 2026-10-10 | Expanded **isolation implementation methods**: sharing / git worktree / containers / copy·CoW·namespaces·remote, etc., and introduced the `ProjectProvider` abstraction (added §2.9, §3.7, updated §9 / §14 / §15, decision D22) |
| 2026-10-10 | Added §2.9.1: comparison with the sandbox implementations of Claude Code / Codex CLI / opencode / CodeBuddy (kernel primitives + network + language/broker layer) and their mapping to the bridge's isolation strategy |
| 2026-10-10 | Added §17 appendix: sandbox responsibility boundary with the upstream SDK (discussion draft) — policy/abstraction goes in the SDK, OS enforcement goes in the host/deployment, the heaviest isolation goes out-of-process (pending upstream confirmation) |
| 2026-10-10 | Added §2.9.2 "Sandbox vs project isolation: orthogonal and convergence" — the two are not interchangeable, converging to "one sandbox instance per group" |
| 2026-10-10 | §2.9(4) detailed low-cost isolation: prefer kernel-level CoW (overlayfs/reflink/clonefile/subvolume snapshots), documented the **write-through** and tool semantics pitfalls of symbolic/hardlink farms; added the `overlay` provider and `projects.cow` configuration (§3.7 / §9) |
| 2026-10-10 | Added §2.9.3 "How isolation is shared between agentserve / a2aserve": transport-agnostic `cmd/` project runner (extending `serveconfig`), single owner for writable projects, `ProjectLease.transport`; §17 expanded to "Sandbox and isolation responsibility boundary" (decision D23) |
| 2026-10-10 | Added §17 appendix: writing the two designs separately and clearly — the `Sandbox` hook (SDK, single-process execution boundary) and the Project runner (`cmd/`, project/process isolation), including a comparison table and the red line "isolation must not be made into an SDK hook" |
| 2026-10-10 | Named the project **Tether** (independent repository, Python 3.12+ / uv): unified the title, preface, architecture diagram, package/CLI/dist names (`tether`), project structure and example paths |
| 2026-10-10 | Revised per review: clarified **deny vs HITL** (§9.2 two stances), spool lands inside the working directory (§4.4/§7.5/§10.4), supervisor belongs to the host side (§2.9/§3.7/§8.5/§2.9.3), group mapping changed to "default mapping" (§2.5/§2.7), `Route.scope`/`queue_depth` semantics, removed `last_seq`; completed §9 configuration keys, §4.1/§3.4 endpoints, TOC, type glossary (§19) |
| 2026-10-10 | Second review revision: `server.token_env`, `idle_progress_ms`, `Sandbox` hook reference redirected to §17.2, `identity()` comment includes description, media wording ("reject and give a link"), QQ `channel` isomorphic to `group`, `worktree` provider wording; `Project` term added to the table |
| 2026-10-10 | §2.4 clarified media sources: `inline` (small) / `url` (public network) / `file` (**large media**, requires `MediaUploader`) pick one of three + spool fallback; `MediaUploader` is the "large-media transfer channel", not a precondition for modality support |
| 2026-10-10 | Clarified the platform **delivery model**: `Capabilities` adds `direct_delivery`/`group_delivery` (always/mention_only/on_session/unknown); §2.5 explains that `respond_on` can only **narrow**, not widen; §3.3 capability table adds a delivery column, unconfirmed items marked **pending integration testing**; §5 adds delivery semantics for each platform; added **§13.1 capability integration-testing checklist** (to be backfilled after on-device verification) |
| 2026-10-10 | **Removed `respond_on` (trigger strategy) and `scope.group` (conversation granularity)**: changed to "**platform delivers, i.e. forward** (no secondary filtering), **one IM conversation = one agent session** (key includes thread)"; commands are still intercepted locally by the bridge. Synced §2.5/§2.7/§3.3/§3.6/§4.2/§6.6/§6.8/§8.1/§9/§13 and decisions D5/D16/D17 (`direct_delivery`/`group_delivery` retained as **facts**, used only for documentation/integration testing) |
| 2026-10-10 | Clarified **in-group authorization data**: `Capabilities` adds `callback_actor_identity` (whether callbacks carry the clicker's identity) and `member_roles` (whether the platform exposes group roles); §2.5(3) explains that `initiator`/`participants` are implementable, and `admins` falls back to the configured `group.admins` (platforms mostly don't provide roles); §3.3 adds an authorization data table; §9 adds `group.admins`; §13.1 adds integration-testing item 9 |
| 2026-10-10 | Streamlined the command layer: **keep only `/stop`** (cancel the current turn); removed `/new` `/reset` `/compact` `/agent` `/model` `/status` `/help` (in IM "one conversation = one session", context is managed by automatic compaction, and switching agent/model is an operational concern). Synced §1.3/§2.3/§2.5(3)/§4.2/§6.6/§6.8/§9/§12/§13/§14 and D18 |
| 2026-10-10 | Detailed **streaming throttling** (§6.2): trailing-edge + drop-if-busy + boundary/trailing flush + adaptive backoff + single snapshot, including pseudocode; added **§6.7 Runtime status and usage display** (reasoning collapse, usage line, channel feasibility/degradation); configuration adds `boundary_flush`/`max_live_chars`/`rate_limit_backoff`/`reasoning_style`/`show_usage` |
| 2026-10-10 | **Merged** §2.9.3 "cross-transport shared isolation" **into §17.3** (its content duplicated the responsibility-boundary appendix, and placing it under "isolation mechanism" was semantically misaligned): §2.9 leaves only a one-line pointer at the end; corrected all references to §2.9.3 throughout to §17.3 |
| 2026-10-10 | §4.4 clarified the **three "transfers/fetches"** (① IM download `download` / ② Provider upload `POST …/file` / ③ IM upload `upload`) and added a "fetch bytes" step; added **§7.7 per-IM download/upload capabilities** table (including pending integration-testing items) |
| 2026-10-10 | §4.6 opening added "what an IM card is / why use it" + permission-card/question-card examples + click-loop closure and two uses (interactive/updatable) |
| 2026-10-10 | Review §1: §1.1 "three things" → "four things" (+ conversation mapping/HITL); §1.3 added supporting-design guidance; §1.4 rewrote the "multi-tenant SaaS" wording, simplified non-goals, added "no multi-agent orchestration/routing"; §2.1 added the `Tenant` term |
| 2026-10-10 | Review §2: fixed residual `/agent` command references (§2.6/§2.8 → operations via `POST …/agent`); unified "multi-tenant/SaaS" to "multi-source/strong isolation" (§2.9, decision tree, §3.2 `tenant` comment); configuration key prefixes (`group.cross_user_delivery` / `sessions.idle_reset_s`); §2.2 architecture diagram redrawn for alignment; §2.1/§2.3/§2.5/§2.7 details |
| 2026-10-10 | Review §3: added the **inbound interaction/event channel** — added `IncomingItem`/`IncomingInteraction`/`ConnectorEvent`, changed `IMConnector.start(emit)` to accept a union (previously HITL card clicks/welcome messages had no path); `RichDoc` adds `reasoning`/`usage` (+`Usage` type); `AgentClient.prompt` parameter `msg_id`→`id`; §3.2 added a §19 glossary pointer and a note on `Attachment.kind`; §3.7 `ProjectSpec`/`IsolationSpec` noted as §17.3 types |
| 2026-10-10 | Review §4: §4.1 added `GET /api/tool?agent=` (read-only determination) and per-session `GET …/permission\|question`; §4.3 clarified reconnection (only per-session `?after=` offers replay, this design uses global + reconciliation); §4.6 unified button `value` encoding as `{kind,sid,rid,…}`, `"Stop"`→`/stop` |
| 2026-10-10 | Review §5: each platform added **inbound event → §3.2 mapping** (WeCom `template_card_event→IncomingInteraction`, `enter_chat/feedback→ConnectorEvent`; Feishu `card.action.trigger→IncomingInteraction`; QQ keyboard; WeChat personal has no cards→text fallback); §5.1 added `body.voice.aeskey`; §5 opening added an overview of "facts → Capabilities/identity" |
| 2026-10-10 | Review §6: corrected the `contextLimit` source (`/api/model` doesn't include this field → changed to configuration, and noted the SDK alignment item); §6.3 added `RichDoc`'s `reasoning`/`usage`; §6.2/§6.5 pointed out the relationship between `max_live_chars` (snapshot) and `max_text_chars` (message); §6.7 wording, §6.1 line labels |
| 2026-10-10 | Review §7: §7.1 capability intersection added `Connector.media_in` (bidirectional inbound); §7.2 added `url` source; §7.5 clarified that the TTL starts at creation and is readable within the current session, and added optional content-hash upload dedup |
| 2026-10-10 | Review §8: dedup key changed to `Conversation.key + message_id` (§8.2); reconciliation added a "finish half-done messages" step (§8.3); backpressure linked to §6.2 (§8.4); "persist Route" → "flush unwritten state" (§8.5) |
| 2026-10-10 | Review §9–§12: D10 idempotency key changed to `Conversation.key:message_id`; §10.1 "group chat triggers only on @" changed to the platform-delivery framing; §9.1 completed enums / §2.8 fail-fast / `agent.writable` validation; D2 added `RichDoc`'s reasoning/usage; D17 wording |
| 2026-10-10 | Review §13: expanded the test checklist (inbound interaction, identity injection/anti-spoofing, in-group authorization, reconciliation finish-up, idempotency key, streaming backoff, reasoning/usage, configuration validation, timing/concurrency); §13.1 inbound media per actual platform types |
| 2026-10-10 | Review §14: M0 added inbound items and the `/stop`/identity-preamble skeleton; M2 added the `url` source and §6.7 display; each platform's M added a "§13.1 integration-testing backfill" exit; M6 mentions that isolation instances can be wrapped in a sandbox |
| 2026-10-10 | Added **§20 appendix "SDK dependencies and prerequisites"** (ready / to be added / non-blocking proposals + M0 prerequisite actions); §19 glossary added `IncomingItem`/`IncomingInteraction`/`ConnectorEvent`/`Usage` |
| 2026-10-10 | Review §15: merged the duplicate D20 into D5 (mapping invariant, including "no `per_user`/`shared_by_thread`"); the former D21–D23 shifted to D20–D22; the former D23 noted the `Sandbox` hook as a **recommendation, pending upstream confirmation** |
| 2026-10-10 | Review §16: added `reasoning.started` / `compaction.delta` / `session.status.retry.next`; added a catch-all row for "other `session.next.*`" |
| 2026-10-10 | Merged appendices: §17 (responsibility boundary) and §18 (the two designs) combined into **§17 "Sandbox/isolation responsibility boundary and the two designs"** (17.1 stance / 17.2 `Sandbox` hook / 17.3 Project runner / 17.4 comparison); former §19 glossary → §18, former §20 SDK dependencies → §19; synced and updated references throughout |
| 2026-10-10 | §17 removed the title "(discussion draft)": clarified that 17.1 is a **finalized stance** and the 17.2/17.3 interfaces are **finalized**, with the only pending item being "whether upstream adopts them"; the two proposal subsections relabeled "Proposal · pending upstream adoption" |
| 2026-10-10 | §17 added a comparison table "17.2 and 17.3 **are not either-or**" (different layers, orthogonal, stackable), using "which room / how tight the limbs" to clarify what each proposal governs (in-process vs process·project level) |
| 2026-10-10 | §17.2/§17.3 rewritten into the three-part form "**problem to solve / how to do it / what not to do**": added concrete scenarios (injection-induced `bash` lacking an OS-enforced seam; multiple groups sharing one working directory polluting each other) and implementation mechanisms (`bash` goes through `Sandbox.Run`; the transport-agnostic `Runner` in `cmd/serveconfig`) |
| 2026-10-10 | §17.2 corrected based on facts: the SDK **already has** a `core.AppProcess` seam (shared by `bash`/`ripgrep`/`git`), but `pkg/agent` hardcodes it and `ClientOptions` cannot override it; the proposal changed to "promote `AppProcess` to `ClientOptions` (a `Process` field)" rather than inventing a new interface; the `Sandbox` hook is retained as an alias |
| 2026-10-10 | §17.2 added "what a sandbox is": added 4 restriction dimensions (filesystem view/network/permissions/resources) + notes on `bwrap`/`seatbelt`/`cgroup` and a `bwrap` example command, avoiding a mere list of nouns |
| 2026-10-10 | §17.2 added the **Windows** sandbox (AppContainer + restricted token/low IL + Job Object + WFP; VM-level uses Windows Sandbox/Hyper-V containers), changed the dimension table to list three platforms side by side; and noted that Windows is the most fragmented and that putting the whole process in a container is often easier |
| 2026-10-10 | §17.2/§17.3 removed "Proposal · pending upstream adoption" and instead labeled by **implementation layer**: 17.2 = go-agent-sdk **SDK layer** (`pkg/`), 17.3 = **command layer** (`cmd/`, not the SDK); synced §17 title/intro, 17.1 "impact on the bridge", D22, and the §19 dependency table, changing "upstream" wording to "SDK/command layer" |
| 2026-10-10 | Full review revision: #1 `Route.pending_interaction` (single value) → **ordered map** `pending_interactions` (permissions can be concurrent and can coexist with question; added `PendingInteraction`, §3.6/§4.6/§18); #2 added configuration `model.context_limit` (§9, §6.7, §19); #3 §3.6 `routes` added a unique index on `session_id`; #4 `/stop` within a group defaults uniformly to `command_scope: initiator` (configurable `admins`) (§2.5/§6.6/§6.8/D18); #5 §17.1 removed the "needs prior discussion and confirmation" wording; #6 §3.4 discovery/interaction DTOs named; #7 §4.1 labeled operations/not-yet-used endpoints; #8 §2.7 labeled "quick reference" and added to the TOC; #9 `permissions.auto` added `apply_patch`; #10–#12 naming/comment nits (`connector.update`, `prompt` parameter, `max_cards`) |
| 2026-10-10 | Second full review: #1 added `PendingInteraction.scope` (initiator/participants/admins) and synced §4.6 authorization rules; disambiguated `model.context_limit` (bridge, display only) vs agentserve compaction `ContextLimit` (host) (§2.5(4)); §6.7 punctuation fixes; §19 M0 prerequisite "`contextLimit` source" marked as settled |
| 2026-10-10 | Wrap-up minor items: `model.context_limit` noted to take the conservative value for a single value (§9); `ProjectLease.transport` noted that Tether is always http (§3.7); added configuration `dedup.ttl_s` (§9) and referenced it in §8.2 |
| 2026-10-10 | §1.2 added "why use HTTP/SSE instead of A2A": abstraction-layer comparison + six trade-offs (live-only events / queue·steer / global multiplexing / host control plane / trust model / idempotency·reconciliation) + counterexamples where A2A is right + the two are not mutually exclusive |
| 2026-10-10 | §17.5 added "Command-layer convergence (refactoring goal, prioritized after finalization)": merging `cmd/agentserve`+`cmd/a2aserve`, one `Client` per transport, `buildClient` drift as the rationale |
| 2026-10-11 | Added `docs/DESIGN-AGENTD.md` (English): the complete design for merging `cmd/agentserve`+`cmd/a2aserve` into the multi-transport command **`agentd`** (one process/one config/N listeners, one `Client` per transport); §17.5 converged to a **pointer** |
| 2026-10-11 | Title/terminology consistency pass: title line → sentence case; `Status:` unified to `draft (design only, not implemented)` (incl. `DESIGN-AGENTD.md`); `Project runner` → `project runner` (prose); `isolation view` → `isolated view`; `to be integration-tested` → `pending integration testing`; `## Change Log` → `## Change log` |
| 2026-10-11 | §17.5 clarified: the `buildClient` drift is only the `ClientOptions` **config plumbing** (MCP/references/auto-title/`SubagentDepth` limit) — agents/subagents/skills still load from `configDirs` in both commands; not an A2A limitation. |
| 2026-10-11 | §17.5 pointer updated to name the agentd config list **`servers[]`** (each entry = one `Client` + adapter; may share a `listen`). |
| 2026-10-12 | §8.3 session recovery: the IM↔session mapping is persisted by the bridge keyed by `Conversation.key` (agentd knows only session ids); added `sessions.validate_session` (verify a loaded route's session on first use, recreate if gone) plus reactive recovery on `prompt not_found`; config §9 updated |
| 2026-10-12 | §8.5 shutdown: default is now to **leave in-progress turns/parked interactions on agentd** (`sessions.interrupt_on_shutdown: false`) so a restart resumes them; `true` restores interrupt+reject. Stale card clicks (already answered/expired) are ignored; answering an interaction after a restart attaches a resumed turn engine. §9 updated |
| 2026-10-13 | §2.6/§5.1/§9 identity: the bot name/description come from the platform **only where the API exposes them** (Feishu `GET /open-apis/bot/v3/info` → `app_name` + application `description`; QQ `botpy` `robot.name`; personal WeChat nickname). **WeCom provides neither** — its callback carries only `aibotid` (confirmed against the official callback schema and captured frames) — so `identity.display_name`/`description` are **required** for WeCom and **optional overrides** elsewhere (configured wins, else the platform's). Inferring the name from an inline `@name` in message text was rejected as fragile. |
| 2026-10-13 | Added **§8.6 Message Recall** and decision **D23**: recall is best-effort and platform-dependent — where a platform emits a recall event (Feishu `im.message.recalled_v1`) the Connector maps it to `ConnectorEvent(kind="recall")` and the core drops a queued turn / interrupts an in-flight one (never unsends an already-sent reply); a platform without the event (WeCom long connection) is a no-op. §3.2 `ConnectorEvent.kind` gained `recall`; §14 M7 lists it. |
| 2026-10-13 | §8.3 added the **stale-turn watchdog** (`sessions.turn_watchdog_s`, default 30s): a Turn ends only on the live `session.status idle` (no SSE replay), so a missed idle would block the conversation's queue forever; the bridge now cross-checks active Turns against `GET /api/session/active` and finishes those whose session is gone. §9 config updated. |
| 2026-10-13 | §7.4 marked **per-type platform media size limits as deferred — not to be implemented without an explicit instruction** (not device-verified, and the link fallback already handles rejection). |
| 2026-10-13 | **Simplified project isolation to one axis** (§2.8, D20, §9, §14 M6): `projects.mode: shared | isolated` replaces the capability-driven `auto`/`on_conflict`/switch guards and the `provider` enum. `shared` reuses the configured base; `isolated` leases a per-conversation view via agentd's control API (`source_directory` + `control_url`, impl `none/copy/worktree/overlay`); an isolated lease is re-acquired (fresh view + session) on first use after a restart. |
| 2026-10-13 | §4.3/§2.8/§9: isolated instances run on their own base, so the bridge now **subscribes to each lease's `/api/event`** (started before the first prompt, stopped on release; HITL poll covers them), and passes a tool policy via the new `projects.inbound_permissions` (agentd `ProjectRequest.inboundPermissions`) since agentd's default is read-only. Verified all four implementations (`none`/`copy`/`worktree`/`overlay`) and an end-to-end WeCom turn (view edited, source untouched). |
| 2026-10-13 | §2.8/§9: added `projects.sandbox` (agentd `ProjectRequest.sandbox`), so a leased isolated instance can also be wrapped in the OS command sandbox (`seatbelt`/`bwrap`) — isolation (view) and sandbox (command restrictions) are orthogonal, and both are now configurable per isolated instance. |
| 2026-10-13 | §11 implemented: process-wide counters/gauges, an optional HTTP endpoint (`metrics.listen` → `GET /healthz`, `GET /metrics`) and a periodic structured `metrics` log (`metrics.log_interval_s`). §9 config updated. |
| 2026-10-13 | §8.3/§8.4/§14: marked the remaining M6 hardening items **deferred — do not implement without an explicit instruction** (adaptive rate limiting; per-session `?after=` replay / explicit overflow handling; migration/replay). Project isolation, SSRF protection, observability and the watchdog/re-acquire are done. |
| 2026-10-13 | §11: added the **prolonged SSE disconnection** alert (`sse_disconnected_prolonged` at alert level + `sse_prolonged_disconnects` counter + `sse_disconnected` gauge after N consecutive failed reconnects). |
| 2026-10-13 | §5.2 expanded into a **Feishu implementation plan** (M3): long-connection transport, event→§3.2 mapping (`im.message.receive_v1`/`card.action.trigger`/`im.message.recalled_v1`), capabilities (`edit_message=True` → edit streaming; buttons; media), identity via `bot/v3/info`, outbound/edit/media APIs, delivery caveats and §13.1 backfill items. |
| 2026-10-13 | §5.2 Feishu connector implemented on **`lark-oapi`**: blocking WS run in a thread with handlers hopping back to the bridge loop + REST via `to_thread`; inbound `im.message.receive_v1` (text/post/image/file/audio/sticker), `card.action.trigger`, `im.message.recalled_v1`; text send + **edit-based streaming** (`patch`); interactive-card HITL; media upload/download; identity via `bot/v3/info`. `ConnectorEvent` gained `recall` + `message_id` (§3.2). Capabilities set to `markdown=BASIC`. Device backfill (§13.1) pending. |
| 2026-10-13 | §5.2 Feishu **device-verified** (p2p text round-trip). Fixed two defects found on device: (1) the SDK delivers **model objects**, not dicts — the field accessor now accepts both; (2) text streaming must use `update` (`PUT /im/v1/messages/{id}`, `msg_type=text`), not `PATCH` (cards only → 400 on text). Inbound `@_user_N` mention placeholders are resolved to `@name`. **Markdown is not yet actually rendered** (`text` messages stay plain; card `lark_md` is not wired) and **Feishu voice is not transcribed** — its `audio` event carries only `file_key`+`duration` (no transcript, unlike WeCom) so it is delivered as an attachment only (D24). |
| 2026-10-13 | §5.2 Feishu **Markdown rendering + card streaming**: replies now go out as an **interactive card** using the card **`markdown` component** (renders lists, code blocks, `---` and inline styles — a `div`+`lark_md` renders only inline markup), so `capabilities.markdown` → `STANDARD` / `code_block=true` and `max_text_chars` → 8000; streaming edits the card in place with `PATCH` (`PUT` remains only for plain `text`). `acknowledge` rewrites the clicked HITL card to a text notice (like WeCom). Device-verified. |
| 2026-10-13 | §5.2 **voice clarified on device (D24)**: a Feishu **voice bubble** arrives as `message_type: audio` with content `{file_key, duration}` only (no transcript), while **voice input** ("speech to text") is transcribed by the client and delivered as a `post`/text message — so voice input already works with the normal `post` parser and needs no ASR. Voice-bubble ASR stays deferred. |
| 2026-10-13 | §5.2 **optional Feishu voice transcription** (`channels.feishu.voice_transcription`, off by default): download the voice bubble → decode Ogg-Opus to 16 kHz mono PCM via `ffmpeg` (~30 ms) → `speech_to_text/v1` `file_recognize` → use `recognition_text` as the message. The API only accepts `format=pcm`/`engine_type=16k_auto`, needs the `speech_to_text:speech` scope, is limited to 20 QPS/tenant and **is not available on the free plan** (that returns `99991400`, which is what prompted this). The bridge throttles locally, backs off `cooldown_s` on any error, falls back to the attachment (never fails the turn), and disables itself with one warning if `ffmpeg` is absent (D24). |
| 2026-10-13 | §6.1/§4.6 **HITL message ordering**: when the bridge presents an interaction to the user (permission/question card or numbered fallback), it now **seals the streamed message and opens a new one** for the agent's continuation, so the answer appears **below** the user's reply instead of above it. Gated by the new `Capabilities.card_in_stream` (WeCom `true` = the card shares the streamed reply, so it continues in place; Feishu `false` = the card is a separate message). Only user-facing asks trigger this — bridge auto-answered permissions do not. |
| 2026-10-13 | §2.6/§9 **identity is now two-level** (channel → global → platform). The global `identity` holds the behaviour knobs and optional defaults; each channel gained an optional `channels.<name>.identity.{display_name,description}`. This decouples channels that expose a name (Feishu uses `bot/v3/info`) from WeCom (which exposes neither and therefore needs a configured one): WeCom's required name can live under `channels.wecom.identity` without forcing it on Feishu. `validate_startup` accepts the name/description from either level; `refresh_identity` resolves channel override → global → platform. |
| 2026-10-13 | §5.2 **multi-question** HITL + **tool-produced files**: the `question` tool may ask several questions in one call, so a card now renders one widget per question (single-choice dropdowns, multi-choice checkboxes) with a single submit, and `reply_question` gets one answer list per question. Outbound media now also reads files named by tools: `outputPaths` **and** `structured.resource`/`target` (the `write`/`edit` tools report the produced file there; `outputPaths` is often empty). |
| 2026-10-13 | §5.1 **WeCom multi-question/multi-choice HITL** brought to parity: with `Capabilities.question_form=true`, a single multi-choice question renders as a `vote_interaction` card (`checkbox.mode: 1`) and several single-choice questions as a `multiple_interaction` card (one dropdown each); the submit callback's `selected_items` are decoded into the same `q{i}`/`q{i}_{j}` form the app already consumes. A mix WeCom cannot express (several questions with a multi-choice one) raises `Unsupported` and falls back to the numbered prompt. Also mapped `button.style` → WeCom button style (primary/danger). |
| 2026-10-13 | §2.5/§6.6 **re-introduced `/new`** (start a fresh agent session for the conversation): it interrupts the running turn, drops queued turns, deletes the old agentd session and recreates one; the **project/view is untouched**. Restricted to the configured `group.admins` (no platform role API), so with an empty list the command has **no effect**. `/stop` stays `command_scope: initiator`; this supersedes the earlier "remove `/new`" (2026-10-10). |
| 2026-10-13 | §2.5/§6.6/§9: added `/whoami` (reply with the sender's platform id, so an operator can discover the id to add as admin), made `group.admins` a **superset for commands** (an admin may always run `/stop`/`/new`, even when not the initiator), and added **config hot-reload** (`reload: true`) that watches `config.yaml` and re-applies a safe subset (`group`/`access`/`permissions`/`commands`/`identity`/`sessions`/`media`) without a restart (channels/credentials/server still need one). |
| 2026-10-14 | §5.1 WeCom **quoted messages** are now parsed: a reply/quote is delivered as a normal message plus a `quote` field, so a quoted **media** becomes an attachment and a quoted **text** is prefixed (`[quoting] …`). Per the official receive-message scenarios, a group only delivers text/mixed/quote (image/file/voice/video are **direct-chat-only**), so a file in a group is only reachable by *quoting* it — which this fixes. |
| 2026-10-14 | §7/§9 **`media.inline_limit_bytes` default 10 MB → 256 KB**: inlining a multi-MB image as a base64 data URL in the prompt ballooned the context and made agentd auto-compact in a loop. Only genuinely small media is inlined now; larger media uses a provider file upload (when configured) or is spooled. |
| 2026-10-14 | §2.5/§6.6 added **`/status`** (read-only snapshot: session/agent/model, context usage, project mode + working dir, agentd base, turn state, queued turns, pending interactions, uptime). No command scope — the reply is visible to the whole conversation, so it is **redacted by conversation type**: a group hides the agentd base and working directory and shortens the session id. Removed the never-implemented `group.queue_backup_hint` config field. |
| 2026-10-14 | §7.3 tool-produced files: `edit`/`apply_patch` report produced files as ``structured.files[].file`` (the ``write`` tool uses ``structured.resource``/``target``); the collector only understood the latter, so an edited document was **never** forwarded (only its initial ``write`` was). `structured_file_paths` now reads both shapes. Path-based files are also **read at drain time** now, so a file edited several times in one turn is delivered once, with its **final** content. (Outbound egress still has no directory allow-list — tracked as a gap.) |
| 2026-10-14 | §2.5(3)/§6.6 command layer synced with the implementation: added **`/help`** (lists each command's name, usage and description); interception is now an **exact match** of `<prefix><name>` (after an optional leading `@` mention), so `/stop now` / `/status of the build` are **forwarded to the model** instead of being hijacked; to send a literal command as text, **double the prefix** (`//help` → `/help`, while `// TODO` / `//server/share` stay untouched); and every command now replies readably on unauthorized/idle/no-op/failure (nothing silently swallowed). This supersedes the earlier §6.6 "the only command is `/stop`" text and its "no `/new` / `/status` / `/help`" bullet (the change log had already recorded the re-introductions). |
| 2026-10-14 | §6.6/§7.3/§9 implemented **outbound file delivery** per the companion `docs/DESIGN-OUTBOUND-FILES.md`: path-based files the tools name (`write`/`edit`/`apply_patch`/`outputPaths`) are **no longer auto-forwarded** (`media.outbound.auto_files`, default `false`) and are gated by a **default-deny glob allow-list** (`media.outbound.patterns`, matched against the file's resolved absolute path; `{working_dir}` expands per conversation). A new **`/send <path>`** command (§6.6) pulls one file on demand through the same policy; a blocked candidate is skipped, logged (`media_outbound_blocked` + counter) and reported to the user by **file name only**. Command matching became **format-aware** — the parser now reads arguments (`CommandSpec.usage`), so `/send <path>` accepts an argument while argument-less commands stay exact. |
| 2026-10-14 | §7.3/§9: the outbound block notice is now **`/send`-only**. An auto-forwarded file (`auto_files: true`) that `patterns` disallows is skipped **silently** (log + `media_outbound_blocked` counter only), since auto-forwarding is the bridge's own action, not a user request — only an explicit `/send` reports "Not sent". |
| 2026-10-14 | §6.6/§2.5(3): added **`/config [--all]`** — an **admin-only, direct-chat-only** command. By default it shows only the **agentd server the conversation is using** (`GET /api/info` → `GET /api/config?section=servers&server=<name>`); `--all` adds the bridge's own config plus the full agentd config. The bridge's `Config` holds env-resolved secrets, so it is recursively **redacted** (`util/redact.py`, key-name blacklist); agentd's config is already redacted. Falls back to `server.base_url` when the conversation has no route yet. Output is a **` ```json ` code block** (split into self-contained blocks so a char-level chunk never breaks the fence), rendered per the channel's markdown level. |
| 2026-10-15 | §6.6: `/status` now shows agentd **version/pid** in a direct chat, from agentd's `GET /api/info`; the line degrades to `(unreachable)` when agentd cannot be reached, and a group still hides it (unchanged redaction). |
| 2026-10-15 | §13.1: added **`docs/VERIFY-CAPABILITIES.md`** — a runnable, per-platform checklist for the remaining `pending integration testing` cells (trigger / expected / observation / which table to backfill), covering WeCom and Feishu delivery, media in/out, rendering, streaming/editing, HITL, rate limits, proactive push and authorization data. |
| 2026-10-15 | §7.2/§9 added **inbound downsampling**: over-limit media the model can consume is now **shrunk to fit `inline_limit_bytes`** and inlined, instead of spooling (which left images effectively invisible — the agent only got a path). Order: inline → agentd `file` (when the host configures a `MediaUploader`, probed once per agentd via `GET /api/config` and cached per base) → downsample (images via Pillow → JPEG; audio → MP3 / video → MP4 via `ffmpeg`; new **`media.downsample`**, default `true`) → spool. Downsampling only applies to modalities the model consumes. Motivation: a multi-MB image inlined under the old 10 MB limit had ballooned a group session to 2.4M tokens and broke every subsequent turn with a provider HTTP 400. |
| 2026-10-15 | §7.2/§9: **inbound media delivery moved to agentd**. Tether deleted its own inline/upload/downsample/spool/modality/size policy (`inline_limit_bytes` / `downsample` / `spool_dir` / the inbound `max_bytes` use) and now hands **every** attachment to agentd as a byte-backed **inline** file part (`{ uri: "data:…", mime, name }`, no `source`); agentd's `servers[].media` policy (go-agent-sdk `DESIGN-MEDIA` §4.12) owns inline/file/url/downsample/spool and the size ceiling — one owner, no double policy. Tether keeps `Connector.download`, file-name resolution, a pre-download guard (`media.max_attachment_bytes`), and the omission notice (now surfacing `reason` + `detail`). `POST /api/session/{id}/file` is no longer used. |
| 2026-10-16 | §5.1: WeCom long-connection **resilience** — the aibot client is created with `max_reconnect_attempts=-1` (retry forever; backoff 1s → 2s → … → ceiling, reset after a good connect) so a transient DNS/network blip cannot leave the bot permanently offline; the backoff ceiling is configurable via `channels.wecom.reconnect_max_ms` (default 30000 ms; the SDK hard-codes 30 s). Root cause seen in practice: the SDK's default gives up after 10 attempts, and a DNS failure for `openws.work.weixin.qq.com` took the bot down (no inbound messages) until a manual restart. |
| 2026-10-16 | §5.2: Feishu long-connection **supervision** — `lark-oapi` already reconnects indefinitely (`_reconnect_count=-1`), so the WeCom "gives up after N" failure does not apply; but its blocking `start()` runs in a dedicated thread that would die (and go silently offline) if `start()` ever ended, so `LarkSDK._run` now supervises it — on `start()` returning/raising it logs and, after a backoff, rebuilds the `lark.ws.Client` and restarts; a `_stopped` flag ends the loop cleanly on `stop()`. |
| 2026-10-16 | §11/§6.6: **connector transport health** — each connector now exposes `connected` (WeCom via the SDK's `is_connected`, Feishu via the live socket); the bridge samples it every 30 s, exports a `connector_connected_<channel>` gauge, logs `connector_down` (error level) once a channel has been down ≥ 2 min, reflects the state in `GET /healthz`'s `connectors` map (and its overall `status`), and shows a `connectors:` line in `/status` (direct chat). This makes a silently-dead long connection visible/alertable instead of only internal to the connector. |
| 2026-10-16 | §14 M7: dropped the planned **image OCR**. Screenshots already work end-to-end because the agentd model is **multimodal** (`inputModalities: [text, image]`) and the image is passed through as an image part — the model reads it natively (better than OCR: layout, charts, not just characters). The only case OCR would help (a text-only model) is handled upstream by configuring the model's modalities at agentd, not by the bridge. |
| 2026-10-16 | §5.1/§5.3/§5.4/§14 M7: clarified that **voice→text is per-platform and lives in the connectors** — WeCom uses the callback's inline recognised text (`voice.content`, §5.1); QQ/WeChat prefer the same, otherwise the raw attachment. §14 M7 dropped the "voice transcription subagent" item and marked **long-term file archiving** and the **Web admin console** as *not planned* (message recall already shipped for Feishu, §8.6). |
| 2026-10-16 | §8.3/§8.4/§14: re-scoped the remaining "hardening" items from **deferred** to **not planned**. All three — adaptive rate limiting (§8.4), per-session `?after=` replay / explicit `subscriber_overflow` handling (§8.3), and migration/replay (§14) — only matter at high volume, multi-user fan-out, or when migrating existing data, none of which applies to this single-instance, single-operator bridge. The implemented mechanisms already cover the realistic failure modes: a static per-Conversation token bucket + streaming backoff (§8.4); the global stream + reconciliation, the stale-turn watchdog, and session re-acquire (§8.3). |
| 2026-10-16 | §11: marked the **remaining observability metrics** (outbound message counts, turn duration, media bytes received, render-downgrade counts, the per-route debug view, project-switch count) as **not planned** — low value at this single-instance scale, where the existing counters/gauges/alerts plus structured logs and `/status` already suffice. |
| 2026-10-16 | §3.1/§5.2/§9/§14/§15: **removed Feishu voice-bubble transcription (D24)**. `IMConnector.transcribe_voice` (§3.1), `channels.feishu.voice_transcription` (§9), the connector's ASR path (`ffmpeg` decode → `speech_to_text/v1` → `recognition_text`) and its tests are gone; a Feishu **voice bubble** is now just a raw attachment. Rationale: the platform ASR API needs a **paid tenant** + `ffmpeg` and helps only voice *bubbles* — **voice input** ("speech to text") already arrives as a `post`/text message, so the common path never needed it. **D24** is re-recorded as "not transcribed" (dropped). The historical 2026-10-13 entries that introduced the feature are kept for the record. |
| 2026-10-16 | Added **`docs/REF-QQ-BOT-API-V2.md`** — a curated **local mirror** of the QQ bot api-v2 docs (51 pages: Getting Started / Gateway & Authentication / Messaging / Rich Media / Message Types / Events / Changelog), for offline reference while building and maintaining the QQ connector (§5.3). The legacy "channel/guild" management cluster is intentionally excluded. |
| 2026-10-16 | Added **`docs/IM-CONNECTOR-SPEC.md`** — a normative **IM Connector Feature Specification**: a feature checklist (~45 axes: transport/conversations/inbound/outbound/streaming/interaction/media/identity/proactive push/rate limiting/UX/authentication/verification) with **MUST/SHOULD/MAY** levels, each mapped to its `Capabilities` field / connector primitive, plus a **cross-platform capability matrix** (WeCom · Feishu · QQ · Personal WeChat). It doubles as the acceptance standard for a new connector (§5.5) and the capability-evaluation rubric (§3.3). |
| 2026-10-16 | §5.3 implemented: **QQ connector built as an api-v2 thin client** — `connectors/qq/sdk.py` (`QQSDK` protocol + `QQClient`: `getAppAccessToken` with refresh, WS gateway Hello/Identify/Heartbeat/Resume with the documented reconnect policy, REST send/upload/download/interaction) and a real `connectors/qq/connector.py` (`QQConnector`: C2C/group events → `InboundMessage` incl. the native voice transcript `asr_refer_text`, `INTERACTION_CREATE` → `IncomingInteraction` with acknowledgement, passive `msg_id`+`msg_seq` replies that fall back to proactive, markdown→plain fallback, rich media, identity from `READY`), plus `websockets>=12` and 18 tests. Review fixes: implemented `_send_card` (inline **keyboard**) so HITL buttons are real; declared `typing=False` and `member_roles=False` (QQ exposes both but the bridge does not use them yet — see §3.3 / `IM-CONNECTOR-SPEC` §2). `msg_type=2` markdown permission and the multipart upload flow stay **pending device verification** (§13.1). |
| 2026-10-16 | QQ residual items: (1) clarified the **rate-limit split** — `Capabilities.rate_limit_per_min` (a per-conversation token bucket) applies to **discrete-send** channels (QQ = 30/min); **streaming** channels (WeCom/Feishu) are bounded by the streaming controller instead and leave it unset (`IM-CONNECTOR-SPEC` §1 J1 / §2, §8.4). (2) added a **QQ section** to `docs/VERIFY-CAPABILITIES.md` (§13.1): gateway/Identify/Resume, delivery, inbound (incl. voice `asr_refer_text`), markdown permission, keyboard callback + `msg_type=0`/row limits, rich-media upload + multipart, passive windows/quotas, and recall/`member_role`. |
| 2026-10-16 | §3.3/§5.3/`VERIFY-CAPABILITIES`: QQ **device-verified (C2C)** — gateway connect (Hello/Identify/Ready + heartbeat), `direct_delivery: always`, text round-trip (placeholder → answer + `📊` usage line), **`msg_type=2` markdown permitted and renders**, and inbound **image** + **voice** (platform transcript). Still ⬜: group @, quoted/file/video, keyboard HITL, outbound media, recall, quotas. |
| 2026-10-16 | §5.3/§6.1/`VERIFY`: QQ **group** fixes from device testing — (a) a group bot **cannot send proactive messages** (`40034105`), so QQ sends now default to a **passive reply** (reply to the conversation's latest inbound `msg_id`); (b) the non-streaming placeholder is now **best-effort**, so a send failure no longer aborts the turn (the empty-answer `✅` was that failure surfacing); (c) markdown permission is tracked **per conversation** (groups reject `msg_type=2`, which had wrongly disabled markdown for C2C). Verified: group @ delivery + passive replies; markdown is C2C-only; groups use plain text. |
| 2026-10-16 | §5.3/§6.1/§3.3: QQ **C2C streaming** implemented — direct chat sends via `POST /v2/users/{openid}/stream_messages` (`input_mode=replace`, rising `index`, `input_state` 1→10), so a direct chat is one growing message with **no `🤔 Thinking…` placeholder** (the stream content must extend monotonically, so the opening frame is empty). `supports_streaming` is now **per conversation** (C2C only); groups have no stream endpoint and keep placeholder + final, and one-shot notices stay plain messages. Pending device confirmation of the chunk semantics. |
| 2026-10-16 | §5.3/§6.1/§6.7/§3.3: QQ **streaming corrected + placeholder dropped** — the api-v2 stream is **append-only** (`replace` on submitted content → `40113003`), so direct chat streams via `input_mode=append` with the new suffix per chunk (skipping non-monotonic interim frames; a non-monotonic final falls back to a plain message). Added **`Capabilities.progress_placeholder`** (default true; **QQ false**), so the bridge no longer opens a turn with a `🤔 Thinking…` frame for QQ — the first real content opens the stream (direct chat) or the turn sends a single final message (group, which has no stream endpoint). |
| 2026-10-16 | §5.3/§6.1/§3.3: QQ **C2C streaming disabled and removed** — device testing showed the api-v2 `stream_messages` message is **append-only** and the QQ client renders it as *"This message type is not supported for viewing yet"*, so a streamed turn is worse than a single message. `Capabilities.progress_placeholder` stays (QQ `false`), so a QQ turn is a **single final message** (direct chat and group). |
| 2026-10-16 | §5.4/§3.3/§9/§14 M5: **WeChat personal re-based on the `iLink Bot` protocol** published by **`Tencent/openclaw-weixin`** (the official Weixin channel plugin for OpenClaw: QR-code login, long-poll, AES-128-ECB, text/image/voice/file/video), as a **thin client** — no third-party SDK. `wechatbot.dev` / `wechatbot-sdk` is a **third-party reimplementation** of that protocol, referenced only as secondary notes (not the authority, not official). The compliance/stability caveat is kept: the protocol is Tencent's, but it drives a personal account over a non-official backend. |
| 2026-10-16 | §5.4/§7.7/§14 M5/`REF`: corrected the WeChat-personal **compliance** wording — the earlier "compliance/ban risk" was **our own uncited assertion** (the `openclaw-weixin` repo says nothing about it). Restated as **unverified, no official policy basis either way** (the plugin is under Tencent's org; the backend is a Tencent domain), and dropped the "assess compliance before group use" note since groups are **unsupported (direct-only)**. |
| 2026-10-16 | §5.4 + `docs/REF-WECHAT-ILINK-BOT.md` (new **Credentials and Login** section): documented the WeChat **login UX** — **no app key to request**; the credential is a **`bot_token` from a QR login** on the personal account that will act as the bot (**use a spare account**). Entry points: **CLI** `tether login wechat` (terminal QR + ~8 min poll) and an **admin `/login wechat` in a direct chat** (the bridge replies with the QR **image**; never a group — the QR is a login credential). Token can go stale (`errcode -14` → the reference plugin pauses the account for 1 h), so re-login on demand through the same entry. |
| 2026-10-16 | §5.3 (QQ / api-v2): **gateway reconnect hardening** — a transient drop now **resumes** (`op 6`) whenever a session exists, so the gateway replays missed events (previously only close code `4009` resumed; a normal `1006` / generic transport error dropped the session and identified fresh). Non-retryable close codes (`4001`/`4002`/`4010–4014`/`4914`/`4915`) are **fatal** instead of retried forever; `op 9 Invalid Session` now reconnects with a fresh identify; a gateway that stops answering heartbeats is detected and reconnected; and the backoff only resets after a connection has been stable for 30 s. |
| 2026-10-16 | §3.3/§5.3/§7.7/§2.6/§12/§14 M4: **QQ re-planned on the api-v2 spec as a thin client — the `qq-botpy` dependency is dropped**. The official SDKs (`botpy`/`botgo`/`bot-node-sdk`) are stale (last code activity 2023‑11…2024‑12) and the platform calls them *"integration reference"*; the spec is authoritative. §5.3 now documents the concrete protocol (Access Token `getAppAccessToken`; WS gateway opcodes 0/1/2/6/9/10/11, Identify/Heartbeat/Resume, intents `GROUP_AND_C2C_EVENT (1<<25)` / `INTERACTION (1<<26)`, sharding, error-code reconnect policy; REST send with passive `msg_id`+`msg_seq` windows and proactive quotas; `msg_type` 0/2/6/7; rich-media upload → `file_info`; recall ≤2 min) and corrected the capability/identity/media rows — QQ carries native voice **`asr_refer_text`**, supports markdown (`msg_type=2`) and a C2C `stream_messages` endpoint. `pyproject`'s `qq` extra is removed (httpx is core). |
| 2026-10-17 | §5.4/§14 M5 status corrected: **QR login, inbound text/image and outbound text were verified on a real personal WeChat account**. Remaining §13.1 items: outbound video/file, voice handling, typing, `-14` recovery, two-bot concurrency, and the bare `login_via` command. |
| 2026-10-17 | §2.6 identity table corrected: personal WeChat exposes **neither the bot nickname nor remark names** (both are client-local); the iLink API returns only `ilink_bot_id`/`ilink_user_id`/`bot_token`. A human-readable bot name must be configured (`name`/identity); it does not change WeChat profile data. |
| 2026-10-17 | §2.5/§4.6/§6.6/§9/§15: added **per-channel/account admin lists** under `access.admins` (`wecom`/`feishu`/`qq` + `wechat.<slot>`); resolution is account/channel override → `group.admins` fallback, with `[]` meaning explicitly no admins. HITL, `/stop`, `/new`, `/config` and `/login` now resolve admins per conversation; `access` is hot-reloadable. |
| 2026-10-17 | **WeChat runtime state moved to SQLite**: `wechat_accounts` now holds `token`/`base_url`/`user_id` in addition to the binding; added `wechat_state` (cursor) and `wechat_context_tokens`; removed credential/state JSON files (one-time import + delete from `~/.tether/wechat/*.json`). The default DB is `~/.tether/tether.sqlite3` and is now a **secret** (0600, private dir). Removed the login/unbind CLI; `/login wechat` is the only login entry point. |
| 2026-10-17 | **WeChat config simplified to B**: replaced `accounts[]` + all login switches (`login.enabled/allow/allow_admin_new`, `bots[].login`) with `bots[]` (`id`, required `identity.display_name`, `enabled`, `cred_path`, `login_via[]`). Bare `/login wechat` resolves `(channel,sender)` → bot via `login_via`; the same mapping may not point at two bots. First bind is allowed; same `ilink_bot_id` re-login; a different bound id is rejected until local `tether wechat unbind <id>`; duplicate ids across bots rejected. CLI is `tether login wechat --bot <id>`; no `--allow-new`/`--force`. `login_via`/identity are hot-reloadable. |
| 2026-10-17 | §5.4/§9/§15: added `channels.wechat.login.allow_admin_new` (default `false`) — an explicit opt-in that lets an **admin's in-chat `/login`** perform a first bind, equivalent to CLI `--allow-new`; the default remains deny-new-in-chat. |
| 2026-10-17 | **Implemented** the WeChat personal connector: iLink thin client (QR login, long-poll, AES-128-ECB CDN media, typing), direct-only text/image/video/file, multi-account slots, default-deny login admission, binding records in SQLite, CLI `tether login wechat`, and in-chat `/login wechat`. Unit/contract tests cover config, protocol, media, admission and app routing. |
| 2026-10-17 | **Tool asks are auto-answered by default**: Tether's default `permissions.auto` is now `once` for every action (including `default`), so agentd's asks do not create avoidable HITL cards; the security boundary is agentd's sandbox + `inboundPermissions`. `ask`/`reject` remain opt-in. **webfetch** runs in-process and is not covered by `network: no-egress`, so agentd must deny it when not needed. |
| 2026-10-17 | **State DB is per-config and locked**: the default is now `<config dir>/.tether/<config name>/state.sqlite3` (e.g. `.tether/config/state.sqlite3`) instead of the shared `~/.tether/tether.sqlite3`; `--db` still overrides. An exclusive `<db>.lock` makes a second bridge process fail at startup instead of sharing routes/WeChat state. Existing deployments must move their DB or pass `--db` to the old path. |
| 2026-10-17 | §2.5/§2.6/§2.7/§2.8/§3.1/§3.2/§3.6/§5.4/§6.6/§8/§9/§10/§11/§13/§14/§15: **WeChat multi-account** — one WeChat channel may now run several logged-in accounts. Each account is a **connector instance** with an `account` dimension in `Conversation.key`, its own `cred_path`, token-independent binding record, long-poll cursor, `context_token` cache, identity and failure state. Login is per account (`tether login wechat --account <id>` / `/login wechat <id>`, admin + direct chat only). Login admission is **default-deny** for new bindings: a scan completes only if the returned `ilink_bot_id` is already bound to the target slot (re-login) or listed in `login.allow`; the first bind needs CLI `--allow-new` or a pre-added id. Login controls: `channels.wechat.accounts[].login`, global `login.enabled`, and the `login.allow` allowlist; `accounts[].enabled` only decides whether the account runs. An expired token (`errcode -14`) takes down only that account (`login_required`); duplicate `ilink_bot_id`s are rejected at startup; login policy is hot-reloadable while the account list/credentials still need a restart. The legacy single-account `cred_path` remains a shorthand for one implicit account whose `Conversation.key` is unchanged. |
| 2026-12-04 | §6.7/§16: compaction is shown as a **transient phase line** ("📝 Summarizing earlier messages…", replacing "Thinking…") refreshed on the turn's streamed message, not a standalone "Organizing context…" notice; `compaction.started/ended` are now logged |

---

## 1. Motivation and Goals

### 1.1 Motivation

The starting point of `docs/DESIGN-HTTP.md` is precisely this document: Go cannot be directly imported by Python/Node, and the bot SDKs of the major IM platforms
only provide Python/Node implementations, with no Go version. Therefore the correct seam is **HTTP/SSE**:

```
WeCom / Feishu / QQ / WeChat platforms
        │  (platform -> connector)
        ▼
   Tether (Python)   ──HTTP/SSE──►  cmd/agentd (go-agent-sdk agent loop)
        ▲                                   │
        └──────────── outbound message / media ◄──────┘
```

The bridge service itself **does not implement the agent loop**, nor does it copy the SDK's session/tool/permission logic; it does only four things:

1. **Protocol translation**: IM platform messages ⇄ go-agent-sdk's prompt/event/attachment.
2. **Conversation mapping**: map an IM conversation to an Agent Session (**one IM conversation = one session**), and close the loop on permissions/questions
   (HITL).
3. **Experience polishing**: render the model's streaming Markdown output into a form each IM platform can display gracefully.
4. **Media transport**: transport images, audio, video, files, etc. in both directions, and degrade gracefully for unsupported forms.

> Session lifecycle/context (compaction) is managed by the SDK; cross-session **project isolation and orchestration** belong to the host side (§2.8/§2.9).

### 1.2 Relationship with A2A and the HTTP server

- This document **is not A2A**: A2A (`docs/DESIGN-A2A.md`) is "agent calling agent"; this document is "IM user ↔ a
  hosted agent".
- This document is the **trusted host** of `cmd/agentd`: the bridge service calls it with a Bearer token,
  while the IM end users are **untrusted**. Therefore agentd must run with **restricted** `inboundPermissions`
  (dangerous tools `ask` or `deny`, see §9.2), and dangerous permission requests are exposed to IM users through HITL (human-in-the-loop confirmation)
  (see §4.6, §10).
- The bridge service **only integrates IM Python SDKs** (a user requirement); the Agent loop is always on the Go side.

**Why use HTTP/SSE instead of A2A**

The two are different abstraction layers: the HTTP API is the control plane for "**a trusted host driving its own SDK instance**"; A2A is the interoperability protocol for "peer, mutually opaque
agents calling each other" (`DESIGN-A2A.md` §0.1, whose design goal is to **hide internal state/tools**). Tether
is the former — it wants to render the agent's **real-time behavior** into IM, which requires exactly the SDK's internal events.

| What would be lost if A2A were used | Notes |
|---|---|
| **live-only events** | `text.delta`/`session.status`/`permission\|question.v2.asked` are only in the live stream, and are the core of streaming (§6.2) and HITL (§4.6); A2A gives Task status/Artifact increments, `input-required` is coarse-grained, and the mapping is lossy |
| **queue / steer** | `prompt {id, delivery}` + `202 queued` (per-session worker) has no A2A equivalent |
| **global multiplexing** | Tether is one process with many sessions, using **a single** `/api/event` routed by `sessionID` (§4.3); A2A is per-task, with no cross-session global stream |
| **host control plane** | `/api/agent`, `/api/model`, `/api/tool?agent=` (§2.8 read/write determination), `interrupt/compact/wait/active`; A2A's `AgentCard.skills` are **descriptive labels** handwritten by operations, not a tool inventory |
| **trust model** | HTTP: "caller+transport trusted, end user untrusted" (`DESIGN-HTTP.md` §1.2); A2A targets cross-vendor scenarios, with AgentCard/task store/push/securitySchemes, which is overhead for a single trusted host, and its "opaque" goal runs counter to Tether |
| **idempotency / reconciliation** | `id` idempotent admission, `/history`, `/message`, `/active` (§8.3); A2A's `GetTask/ListTasks` key is **task**, not this SDK's session/turn/event |

- **Counterexample (where A2A is right)**: if Tether wanted to **be called by other agents**, to drive any A2A agent **implementation-agnostically**, or to expose
  an agent as a **standard public service** — that would be another product (Tether is **a host for this SDK**, already defined in §8).
- **Not mutually exclusive**: the SDK's same core provides `cmd/agentd` (HTTP and A2A); the runner of §17.3 parameterizes
  `Transport`. The choice is just "**which face this consumer needs**".

### 1.3 Two design priorities (explicitly required by the user)

1. **Connect IM and the Agent (including bidirectional media)**: both **direct chat (1 user ↔ bot) and group chat (N users ↔ bot)** can be reliably
   mapped to an Agent session; text, images, audio, video, and files can all flow in both directions; permissions/questions (HITL) can be closed loop within IM.
   For the multi-user semantics of conversation forms, see §2.5.
2. **The best possible user experience**: streaming output, Markdown rendering with graceful degradation, tool progress visualization,
   long-text chunking, interactive cards, typing status, a cancel command (`/stop`), **runtime status/usage/reasoning display**, and human-readable error messages.

These two goals are elaborated in §6 (UX) and §7 (media), and it is not allowed to sacrifice "experience" for the sake of "connectivity", or vice versa.
There are also several requirement-driven **supporting designs**: bot identity sync (§2.6), project isolation (§2.8/§2.9).

### 1.4 Non-goals

- Does not implement the agent loop, tools, the permission engine, or model invocation (all on the Go side).
- Does not implement connection/authentication/encryption for each IM platform (left to each IM SDK).
- Does not do multi-agent orchestration/routing strategy: one bot corresponds to one agent; switching is an **operational** concern (deployment configuration), not switched in chat.
- Does not do schema-first / code generation (consistent with `DESIGN-HTTP.md` §11).
- The MVP does not include a Web admin console (marked *not planned*, §14 M7).
- **No multi-tenant SaaS** (no per-organization renting/billing); but a single instance serves multiple IMs and multiple groups — **isolation is needed between conversations and groups**
  (§2.8/§2.9).

---

## 2. Terminology and Overall Architecture

### 2.1 Terminology

| Term | Meaning |
|---|---|
| **Connector** | An adapter that integrates with one IM platform, encapsulating that platform SDK's connection, send/receive, media, and card capabilities. |
| **Conversation** | A message context in an IM, `kind ∈ {direct, group, channel}` (`channel` is treated the same as `group`) + `id` (direct/group/channel ID). |
| **Account** | A platform bot identity inside a multi-account channel (currently WeChat personal, §5.4). It is an independent connector instance with its own credentials, long-poll and identity; it appears as `Conversation.account` and is part of `Conversation.key`, so accounts never share a Route/session. |
| **Tenant** | A dimension marker for a deployment/source (`Conversation.tenant`, nullable). Tether **does not do SaaS tenancy**, but uses it to distinguish different sources under the same instance; for **isolation between conversations/groups**, see §2.8/§2.9 (§1.4). |
| **Agent Session** | go-agent-sdk's `session`, created by `POST /api/session`, with an `id` (`ses_…`). |
| **Turn** | The complete process of one prompt → model/tool execution → idle. |
| **Route** | The mapping of Conversation ↔ Agent Session, maintained and persisted by the `Router`. |
| **Project (project instance)** | One agentd instance = one `agent.Client` = one working directory; the unit of isolation (§2.8/§2.9). |
| **ProjectProvider / Lease** | The abstraction and lease for acquiring/returning a project instance (isolation) (§3.7). |
| **Capabilities** | The platform capabilities declared by a connector (degree of Markdown support, whether messages are editable, buttons, emoji, media types, message length limit, ...), which drive rendering and degradation. |
| **Renderer** | Renders the canonical payload (Markdown + media + interactions) into a given Connector's native outbound message. |
| **Inbound / Outbound** | Messages entering the Agent direction / leaving the Agent direction. |

### 2.2 Overall Architecture

```
  WeCom / Feishu / QQ / WeChat platform
        │  Platform SDK events
        ▼
  [Connector] ─► [Router] ─► [TurnEngine] ─► [AgentClient] ─HTTP/SSE─► cmd/agentd
    §3.1          §3.6          §4             §4.1                     (go-agent-sdk)
      ▲                                                                  │
      └── [Renderer] ◄── [StreamingController] ◄── event stream (global SSE) ◄────┘
           §3.5              §6.2
```

### 2.3 Data Flow

**Inbound (IM → Agent)**

```
Platform callback/SDK event
  → Connector normalization → InboundMessage{text, attachments, mentions, conversation, sender}
  → Router: does the conversation have an Agent Session? No → create /api/session
  → Command parsing (exact `<prefix><name>`; see §6.6) → if matched, handle locally; otherwise:
  → MediaIngest: attachment download → choose transport (inline/file/url/spool) → files[]
  → AgentClient.prompt(sessionID, {prompt, id, delivery, files})
  → 202 {queued:true} (turn executes asynchronously)
```

**Outbound (Agent → IM)**

```
AgentClient's global SSE (/api/event)
  → Route by sessionID to TurnEngine (one aggregator per route)
  → Event classification: text.delta / reasoning / tool.* / status / permission / question / attachment.omitted
  → StreamingController throttles and aggregates → Renderer renders to OutboundPlan
  → Connector.send / update / send_media / send_card
  → turn ends (session.status=idle) → flush the final text, and send any media not yet sent
```

### 2.4 Deployment Form

- Process: a single bridge process can enable multiple Connectors at the same time; each Connector corresponds to one upstream platform connection.
- Relationship with agentd: the bridge service calls one (or more)
  agentd instances via `server.base_url` + `server.token`. **One agentd instance = one `agent.Client` = one project/working directory**.
- When the bridge needs "different IM/different groups use different agent projects", use `server.pool` (multiple base_urls),
  selected by the Router (§3.6).
- **Three media source options + spool fallback**: small media uses `inline` (data URL); media with a publicly reachable URL uses `url`; **large media
  (video/audio/large images) uses `file`**. The `file` source requires Go-side configuration of `MediaUploader` (`cmd/agentd`)
  to enable its upload endpoint `POST /api/session/{id}/file` (see `pkg/server/media.go`); if none of the three is suitable, then
  spool into the working directory and note the path in the prompt (§4.4).

### 2.5 Conversation Forms: Direct Chat and Multi-user Group Chat

Both forms are driven by **platform delivery**: which messages the platform pushes to the bot is decided by the platform (the `direct_delivery` /
`group_delivery` fact in §3.3), and **the bridge forwards a message to the agent as soon as it receives it, without a second trigger filter**; commands (§6.6) are intercepted locally by the bridge
(not forwarded). The mapping is uniformly **one IM conversation = one agent session** (the key includes topic/thread).

**Direct chat (direct) — 1 user ↔ bot**

```
User A ──direct chat──► bot
```
- No @ needed; the platform pushes A's messages to the bot, and the bridge forwards them.
- The context is just the conversation between A and the bot; there is no third-party speech, so there is no identity confusion.
- Direct chat can naturally `steer` (the user adds a sentence, injected into the current turn).

**Group chat (group) — N users + bot in the same conversation**

```
User A ┐
User B ┼─group─► bot (one group = one conversation context)
User C ┘
```

**One IM conversation (group) = one agent session**: the mapping key = `Conversation.key`
(channel[@account]+kind+tenant+id+thread). Multiple users share the same context, so group chat needs to handle four semantics:

**(1) Speaker identity injection**

In group chat, **the bridge can obtain the speaker from the platform event** (`sender`, including id/name); but **the agent only receives a piece of text**,
and by default does not know who said it. The bridge therefore injects a speaker label before the prompt text (`group.inject_speaker: true`):

```
[{name}]: {text}          # speaker_format, e.g. "[Alice]: help me look at this error"
```

- The label is generated by the bridge based on the platform `sender`, and **does not trust** forged prefixes in user input — before injection, sanitize lines in the body that look like
  a line-leading pattern `[xxx]:` to prevent "Bob impersonating Alice".
- Optional `mention_others: true`: keep other @-mentioned members as the text `@{name}`, so the agent can understand the reference.

**(2) Concurrency, ordering, and message attribution**

- The SDK is **serial per session**; messages from different users in a group are queued **FIFO by arrival order** (`delivery: queue`).
- **By default, no cross-user steer** (`group.cross_user_delivery: queue`): user B's new message will not steer into user A's
  in-progress turn — otherwise it would derail A's intent and create the impression that "the bot is answering off-topic".
  Optional `steer_same_user`: allow steer only when the new message is from the same person as the initiator of the current turn.
- Each turn records `active_turn_sender`; when replying (if capabilities allow), **@ the initiator** in the group, so that "who the bot is answering
  is clear at a glance". When a message is referenced, reply to that message (quote/reply).

**(3) HITL and command authorization (boundaries must be set in groups)**

- **Depends on platform data** (§3.3): authorization decisions need "**who clicked / who said it**" (`callback_actor_identity`, which mainstream platforms
  all provide) ⇒ `initiator` / `participants` can be implemented; "**is a group admin**" is **not provided** by most platforms
  (`member_roles`) ⇒ the `admins` tier falls back to the configured admins (`access.admins` per channel/account, else `group.admins`; or it degrades to `initiator`).
- **HITL `group.hitl_scope`**: `initiator` (default, only that turn's initiator) / `participants` (any group member) /
  `admins` (**configured admins**, not a platform role). A click by an unauthorized person is **ignored with a reply hint**, and produces no side effect
  (to prevent others from approving dangerous operations on the initiator's behalf).
- **Commands** (handled locally by the bridge, never forwarded; a message is a command only when it is *exactly* `<prefix><name>` after an optional leading `@` mention — see §6.6): `/stop` cancels the current turn; `/new` starts a fresh agent session for the conversation (interrupt, drop queued turns, delete + recreate the agentd session; the project/view is untouched); `/whoami` replies with the sender's platform id (to discover an id to add as admin); `/status` replies with a read-only snapshot (session/agent/model, context usage, project mode + working dir, agentd base + version/pid via `GET /api/info`, turn state, queued turns, pending interactions, uptime) — redacted in a group (no agentd base / working dir, short session id); `/send <path>` delivers one file on demand (joined to the project dir when relative, then gated by `media.outbound.patterns`, §7.3); `/config` shows the configuration (**admin-only, direct chat only**): by default the current **agentd server** (`/api/info` + `/api/config?section=servers`), with `--all` adding the redacted bridge config and the full agentd config; `/login wechat` starts a QR login for the bot mapped to the sender by `login_via` (**direct chat only**, §5.4); `/help` lists the commands. Because matching is exact, `/stop now` and `/status of the build` are **forwarded to the model**, not redirected; to send a literal command as text, **double the prefix** (`//help` → `/help`). `/stop` in a group defaults to **only that turn's initiator** (`command_scope: initiator`, configurable to `admins`); `/new` is **admin-only** (configured admins: `access.admins` per channel/account, else `group.admins`). **Admins are a superset**: a configured admin may always run a command. Every outcome replies with a short readable notice (nothing is silently swallowed).

**(4) Context and cost**

- Group conversations grow fast: it is recommended to enable auto-compaction on the agentd side (its `ContextLimit` config, which belongs to the **host**) and configure the bridge's
  `sessions.idle_reset_s`; note that this is different from the bridge's `model.context_limit` in §6.7 (**used only for usage display**).
- When multiple people in a group ask at the same time, they queue serially, and response latency grows with the queue; when the queue backs up, the bridge gives a "N messages ahead" hint.

**Comparison of the two forms**

| Dimension | Direct chat direct | Group chat group |
|---|---|---|
| Participants | 1 user + bot | N users + bot |
| Trigger | Forward on platform delivery (no second filter) | Same as left |
| Conversation mapping | One conversation (including thread) = one session | Same as left |
| Speaker injection | Not needed | Needed |
| Concurrency | Single person, steerable | FIFO by arrival; no cross-user steer by default |
| Reply attribution | Direct reply | @ the initiator / quote their message |
| HITL authorization | The user themselves | `initiator` (default) |
| `/stop` authorization | Themselves | `initiator` (default) / `admins` (configurable) |

**Platform specifics**

- WeCom: direct chat by `userid`; group chat by `chatid` (in a group, usually only messages that @ the bot arrive).
- Feishu: p2p / group; a topic group's thread is part of the conversation key.
- QQ: three entry points c2c (friend) / group (group) / channel (channel), mapping to `direct` / `group` respectively.
- Personal WeChat: **direct-only** — the reference plugin hardcodes `ChatType: "direct"` and group routing is
  unimplemented (`Capabilities.groups=false`); there is no group deployment to degrade from.

### 2.6 Bot Identity Synchronization (name + description → agent)

**Problem**: when the agent is @-mentioned in a group, the bridge strips `@bot` from the text; the agent only sees "help me take a look",
and **does not know who it is** nor **that this sentence is calling it**. In a shared group conversation, this causes errors when the agent refers to itself,
references context, or judges "whether it is being spoken to".

**Requirement**: synchronize the bot's **display name** and **description/persona** (and the aliases that can be @-mentioned) in each conversation into the agent
context, so that **the bot's external identity and the agent's self-perception are consistent**; re-synchronize when the name or description changes.

**Identity source (implemented per Connector by `Connector.identity(conv)`)**:

| Platform | Name | Description | Config |
|---|---|---|---|
| WeCom | not provided (the callback carries only `aibotid`) | not provided | **required** |
| Feishu | `GET /open-apis/bot/v3/info` → `app_name` | application info `description` | optional |
| QQ (api-v2) | `d.user.username` (from the WebSocket `READY` event) | not provided | optional |
| Personal WeChat | **not exposed** — the remark name/nickname are client-local, and the iLink API returns no profile | **not exposed** | per-bot `identity.display_name` (required) |

**Rule**: name/description resolve in this order — **per-bot `channels.wechat.bots[].identity`** (WeChat; no channel-level WeChat identity, §5.4) → **per-channel `channels.<name>.identity`** → **global `identity`** default → **the platform's own values**. The identity is per-channel (and per-account where several bots share a channel) because one bridge process serves several bots with different platform names and different exposure (Feishu exposes `app_name`, WeCom exposes nothing). **WeCom exposes neither the name nor the description, so both are mandatory when WeCom is enabled** — supplied at either level (`channels.wecom.identity` or the global `identity`), and startup validation fails if neither provides them. The name is **never** inferred from message text (e.g. an inline `@name`) — that is fragile and was explicitly rejected.

**Alignment with the agent's own identity**: `GET /api/agent` returns each agent's `description` (from the agent's
markdown's `description` frontmatter). The bridge puts both the "IM bot identity" and the "current agent identity" into the context,
and decides which one takes precedence based on `identity.source`:

- `im` (default): the IM bot's name/description takes precedence; the agent's `description` is supplementary, and when the two are inconsistent, log a
  warning (an operational signal: the bot profile in the IM backend should be set to match the target agent).
- `agent`: the current agent's `description` takes precedence; the IM name is still used for "how it is addressed".
- `config`: `identity.display_name` / `identity.description` take precedence (overriding the platform values); for WeCom, where the platform provides neither, these configured values are **required**.

> Operational advice: **set the bot name/intro in the IM backend to match the target agent**, and the bridge is then naturally aligned;
> the alignment/injection on the bridge side is a fallback and a runtime synchronization mechanism.

**Synchronization method**: the agent's only entry point is the prompt text (`POST /api/session/{id}/prompt`, there is no "set
system prompt" endpoint), so identity is injected into the prompt text as a **structured context preamble**:

```
<bridge-context>
channel: wecom
bot_name: Assistant
bot_aliases: [Assistant]
bot_description: Enterprise R&D assistant: read code, run commands, answer questions.
agent: build
conversation: group:dev-team
participants: Alice, Bob            # optional, only when sync_participants
</bridge-context>
[Alice]: help me look at this bug
```

- Together with the speaker label in §2.5(1), it belongs to the "bridge-managed context", is generated by the bridge, and **has a unique wrapper marker**
  (`<bridge-context>…</bridge-context>`), by which the agent can distinguish "system context" from "user content".
- **Anti-forgery**: before injection, sanitize the `bridge-context` marker and the line-leading `[xxx]:` prefix that appear in the user's body text, to prevent users from
  forging system context or impersonating others (§2.5(1)).
- **Default description**: when the IM does not provide a description, fall back to the current agent's `description`, ensuring the agent still knows its own identity.
- Injection timing (`identity.inject`): `once` / `always` / `on_change` (default). **After compaction**
  (`session.next.compaction.ended`) or **after an operator switches the agent** (`POST …/agent`), it is recommended to inject at least once more,
  because the summary may discard the preamble and the identity may have changed.
- Name/description changes: when the Connector detects a change in the bot profile within a group, it updates `Route.bot_name` /
  `Route.bot_description` and sets `Route.context_dirty = true`, re-injecting on the next message; it does not rebuild the conversation
  (keeping the context continuous).

### 2.7 Mapping Quick Reference (§2.5 Summary)

(Quick-reference table; for fine-grained semantics, refer to §2.5.)

| IM scenario | Maps to agent | Identity injection |
|---|---|---|
| Direct message (1 user ↔ bot) | One DM = one session (on a multi-account channel: one DM **per account**) | bot name + description (optional) |
| Group chat (N users ↔ bot) | **One conversation** (key = conversation identifier, including account/thread) = one session | bot name + description + per-speaker label |

> The account is part of the conversation identifier (`Conversation.key`), so the **same peer on two accounts is two
> sessions**; it is not a per-user split (§2.5, §5.4).

### 2.8 Project sharing vs isolation

**Background**: for go-agent-sdk, **one `Client` (one agentd instance = one server unit) = one project /
working directory** (`ClientOptions.WorkingDirectory` / `Root`). The HTTP API has **no per-session directory
routing** (`DESIGN-HTTP.md` §5.5), so a session's `directory` is fixed to its instance's `workingDirectory`.
One bot can join multiple IM groups, each group being one agent session (§2.5). Whether those sessions share
the same **filesystem** is a single, explicit deployment choice — **`projects.mode`**:

| `projects.mode` | behavior |
|---|---|
| `shared` (default) | every conversation uses the **same** project instance(s): they read/write the same working directory. Safe for a single owner / trusted set; writable changes land directly in the source project. |
| `isolated` | every conversation leases its **own view** (worktree / overlay / copy) of the source project, created and destroyed on demand through agentd's control API. Cross-conversation file effects are impossible; a view is **ephemeral** (torn down on release) and a change does **not** flow back to the source. |

> Multi-account channels (§5.4) are still just conversations: `shared` spans **all accounts**, while `isolated`
> separates them because the lease is keyed by `Conversation` (whose key includes the account).

> An earlier revision derived the policy from the agent's read/write tool set (read-only ⇒ share, writable ⇒
> isolate, plus `on_conflict` / switch guards). That double axis (`shared|isolated` × `read-only|writable`) is
> **dropped as over-complex**: the operator already knows the deployment. It is now simply **shared or
> isolated**, and when isolated you pick the implementation (`projects.isolation`).

Isolation = leasing an independent project instance:

```
shared:    group A ─┐
           group B ─┼─► one agentd project (same files / working dir; each group still its own session)
           group C ─┘
isolated:  group A ──► view A (worktree / overlay / copy)
           group B ──► view B
           group C ──► view C
```

- `shared` uses the configured base(s) directly — `server.pool` if present, otherwise the single `server.base_url`.
- `isolated` uses agentd's control API (`POST/GET/DELETE /admin/projects`, §2.9) and needs `control_url` + `source_directory`.
- **Isolation implementation** (`projects.isolation`): `copy` (full copy), `worktree` (`git worktree`; source must be a git repo), `overlay` (CoW: `clonefile` on macOS / `reflink` on Linux; needs `cow.base_readonly`), and `none` — **`none` is not isolation**: the instance serves the source directory itself (no `baseDir`), so view edits hit the source. Use it only to give a conversation its own *server* without a separate filesystem.
- **Tool policy**: agentd's default inbound policy is **read-only**; a writable isolated agent needs `projects.inbound_permissions` (passed to the control API as `inboundPermissions`) — e.g. `bash`/`write`/`edit` at `ask` (HITL) or `allow`.
- **OS sandbox** (`projects.sandbox`): the leased instance can also wrap every spawned command in an OS sandbox (`seatbelt` on macOS / `bwrap` on Linux), passed to the control API as `sandbox`. This is **orthogonal** to project isolation (which is about the filesystem view): without it, an isolated view's commands are not network/filesystem restricted (§17).
- **Startup validation**: `shared` requires a base; `isolated` requires `control_url` + `source_directory`.
- **Snapshots**: not needed for `shared`; optional per view for `isolated`.

### 2.9 Implementation approaches to isolation (shared / worktree / container / others)

**Premise**: an agentd instance is permanently bound to one directory (no per-session location routing; `session.next.moved`
is defined but has no producer/public API), so "isolated project" = **multiple instances**. `projects.mode` (§2.8) chooses
`shared` vs `isolated`; when isolated, `projects.isolation` picks one of the implementations below — the local ones
(`none`/`copy`/`worktree`/`overlay`) are served by agentd's control API (§2.8, `POST /admin/projects`), while
container/remote are provisioned by the host. Isolation has multiple dimensions:

| Dimension | Description |
|---|---|
| Filesystem | project files, artifacts, temporary files are mutually invisible |
| SDK state | `Root` (session DB, snapshots/revert) do not interfere with each other |
| Process/runtime | the host process in which `bash`/tools execute |
| Network/egress | outbound connections such as `webfetch` (SSRF, data exfiltration) |
| Resources | CPU/memory/disk/PID/concurrency |
| Session context | already one session per group (§2.5), not an isolation dimension |

Four (and more) implementations, in increasing order of isolation strength and cost:

**(1) Shared (none / shared)**
- one agentd instance, one directory, reused by multiple groups.
- **Safe only for read-only agents** (§2.8 determination). Lowest cost, zero orchestration.

**(2) git worktree (suitable for git repositories)**
- Each writable group `git worktree add <dir> [<commit>|im/<group>]`, each working tree independent, **sharing the `.git` object store**.
- Each worktree needs one agentd instance (working directory = worktree).
- Advantages: saves disk (shared object store), fast (checkout-level), naturally allows independent commit/rollback per group.
- Usage: `detached` (start from a baseline commit, no branch, simplest) or `im/<group>` branch (traceable).
- Limitations/risks:
  - git repositories only; submodules/LFS/`.git` locks need handling.
  - **A `bash` agent can access the shared object store** (`git checkout` another branch/object)—strong isolation requires switching to containers or per-group clones.
  - The worktree directory should be placed outside the project or added to exclusions, to avoid being scanned by the agent's `glob/grep` (`reference` also needs exclusion).
- Cleanup: `git worktree remove` when a group is idle/offline.

**(3) Container isolation (containers)**

> Containers provide **both** a **sandbox** (agent → host: FS/process/network/resources) and **isolation** (session ↔ session: separate mounts/
> state)—see §2.9.2 for the difference between the two and their "convergence".

- One container per group, running agentd inside the container + mounting that group's worktree/directory; the container provides filesystem, process, user,
  network, and resource (cgroup) isolation.
- The bridge requests/destroys via a container orchestration interface (Docker/Podman/K8s); the in-container agentd exposes HTTP and registers as a project instance.
- Advantages: strongest isolation (including egress allowlists, resource quotas), suitable for mixing multiple sources / executing untrusted code.
- Cost: heavy (images, startup latency, orchestration complexity). Hardening: non-root, read-only root + writable mounts, minimal capabilities,
  `tmpfs`, no network or allowlisted egress, CPU/mem/pids quotas; image pre-provisioned with the agentd binary, credentials injected via secrets.
- Variant: one container, one agentd + one project (recommended); sandboxing only `bash` in containers requires the SDK to support out-of-process tools (currently tools and
  the agent loop are in the same process, so the entire agentd must be wrapped).

**(4) Others**
- **Directory copy (copy/rsync)**: a general approach for non-git; simple but consumes space linearly with repository size.
- **CoW / overlay (recommended low-cost isolation)**: the core is "**shared read-only base + copy-on-write materialization**", avoiding a full repository copy:

  | Platform / filesystem | Mechanism |
  |---|---|
  | Linux (generic, recommended) | **overlayfs**: `lowerdir`=base (read-only), `upperdir`=per-group writable layer, merged view; the kernel **correctly forwards in-place writes**; discarding the upper layer rolls back |
  | Linux (btrfs/XFS) | **reflink**: `cp -a --reflink=auto` (near-zero-copy within the same filesystem) |
  | macOS (APFS) | **clonefile / `cp -c`**: native APFS CoW |
  | Windows (ReFS/Dev Drive) | **block cloning** (`FSCTL_DUPLICATE_EXTENTS`) or VHD differencing disks |
  | Snapshot-type FS | ZFS / Btrfs subvolume snapshots |

- **Symlink / hardlink "farm" (`ln -s` / `cp -al`)—use with caution**: the idea is to place only links for each file, copying only on write,
  seemingly saving space, but there are two pitfalls:
  1. **Write-through (most dangerous)**: a tool's `open(O_WRONLY|O_TRUNC)` on a link path will **write directly to the base** → cross-group contamination;
     hardlinks are worse (shared inode, in-place writes directly modify the base). Must be paired with "**read-only base + write interception/redirection**"
     (overlayfs, or a CodeBuddy-like fs broker/shim that break-links before writing), otherwise it is **unsafe**.
  2. **Tool semantics breakage**: links change `realpath`, inode identity, `nlink`, mtime; `git`, package managers, build systems
     (make/ninja stat by inode/mtime), `find -L`, etc. are error-prone; directory links need an overlay to be partially overridden.
  - Conclusion: **prefer kernel-level CoW (overlayfs / reflink / clonefile)**; the link farm is only a fallback for "no CoW filesystem +
    write interception", and it must guarantee "materialize before write".
- **Relationship to git worktree**: worktree is git's "**object-store reference sharing**" version of CoW—the least hassle, but requires a git repository.
- **Namespace sandbox (bubblewrap/nsjail/chroot)**: lighter than containers, isolates filesystem/process/network; still requires one instance per group.
- **Separate machine/VM/remote instance**: one remote agentd per group (cross-host), physical-level isolation, suitable for the strongest isolation needs.
- **Orchestrator-managed (systemd-run/Nomad/K8s Job)**: hand the "per-group instance" lifecycle to an orchestrator.

> Combination recommendation (echoing §2.9.2): **per group = one isolated view (overlay/reflink/clonefile) + one layer of namespace/container sandbox**,
> i.e., a CoW view of "shared read-only base + per-group writable layer" running inside bwrap/a container, saving disk while obtaining both isolation and sandbox.

**Selection decision tree**

```
agent read-only? ──yes──► (1) shared
   │no
git repository? ──yes──► (2) worktree; need strong isolation/untrusted code? ──yes──► (2)+(3) worktree in container
   │no
support CoW/snapshots? ──yes──► (4) overlay / reflink / clonefile / subvolume snapshots
   │no
need strong isolation? ──yes──► (3) container + directory
   └──────────────► (4) directory copy
```

**Boundary with the bridge**: the bridge **does not fork Go processes itself**; local isolated instances (copy/worktree/overlay) are created
in-process by **agentd's control API** (`POST /admin/projects`, §2.8/§3.7), and container/remote instances would be provisioned by a host
orchestrator. The bridge acquires/returns "project instances" via `ProjectProvider`. A static `server.pool` (shared mode) can coexist.

**Lifecycle and quotas**: leases are reclaimed with the group's idle TTL (release = `git worktree remove`/destroy container);
`projects.max_leases` limits concurrent leases (disk/memory protection); instance/working-directory naming and spool directory are isolated.

### 2.9.1 Comparison of sandbox implementations in mature coding agents (reference, skippable)

The "sandbox mode" of mainstream coding agents is all **two orthogonal layers of control**: **permission/approval (application layer, allow/ask/deny)** +
**sandbox (kernel layer, enforced boundary)**. The sandbox grants "autonomy within the boundary"; approval grants an "exit for crossing the boundary". The underlying primitives are consistent:

- macOS: **Seatbelt / `sandbox-exec`** (SBPL profile)
- Linux/WSL2: **bubblewrap** (unprivileged user+mount ns), **Landlock**, **seccomp**, namespaces, cgroup
- Windows: AppContainer / filter driver (native sandbox)
- Heavyweight: container (OCI)/devcontainer/VM (whole-process isolation)

| Product | Kernel mechanism | Network | Application/language layer | Features |
|---|---|---|---|---|
| **Claude Code** | `@anthropic-ai/sandbox-runtime`; macOS Seatbelt, Linux/WSL2 `bubblewrap`+`socat`(+seccomp) | no direct connection by default, allowed through a **local proxy** by domain allowlist (Linux netns, macOS Seatbelt) | wraps only **shell commands**; built-in Read/Edit/WebFetch, MCP, hooks go through permissions outside the sandbox | strong **credential protection**: env scrub, file mask, proxy TLS termination injection, AWS SigV4 re-signing; can run in devcontainer/VM |
| **Codex CLI** | macOS Seatbelt; Linux/WSL2 bubblewrap (falls back to a built-in helper when bwrap is missing, requires userns; includes Landlock/seccomp); Windows native sandbox | `workspace-write` **network off by default** | the boundary applies to spawned commands and their child processes | modes `read-only`/`workspace-write`/`danger-full-access`, `writable_roots`; approval policy is orthogonal; provides a git worktree environment; Cloud runs containers |
| **opencode** | **no OS sandbox** | none (relies on tool permissions) | pure **permission engine**: `allow/ask/deny` + wildcard/object rules (last match wins), `external_directory` guards outside the working directory, `.env` denied by default | lightest; hard isolation requires wrapping in a container yourself |
| **CodeBuddy** (tsbx, measured locally with `@tencent-ai/codebuddy-code`) | **central daemon `sandbox-center`** + `sandbox-cli`; macOS `sandbox-exec` + **generated Seatbelt profile**, PTY execution, `sandbox_extension_*` dynamic authorization; Windows native file/registry/process rules + browser allowlist | **dual engine**: DNS hook domain interception + **Rust LocalProxy** (injects `HTTP(S)_PROXY`, decides by rules) | **user-space broker** (IPC program blacklist, `BASH_ENV`/PATH prepended with command shims such as toybox) + **Node `--require` fs hook** + **Python `sitecustomize`** + native addon; `rm` redirected to the **trash** | most in-depth and heaviest; rules in `tsbx_rules.json` (file/registry/process/network rules); this build is darwin/win only |

**Common implementation patterns**:

1. Filesystem **deny-by-default + allowlist**: only writing to the working directory/temp directory is allowed; reads are permissive by default but sensitive directories can be denied
   (`~/.ssh`, `~/.aws`, `.env`).
2. Network **off by default + proxy allowlist**; non-HTTP protocols (ssh/DB/UDP) are simply unreachable.
3. The boundary applies to **executed commands and their child processes** (inherited along the process tree).
4. **Protected paths**: modification of the agent's own configuration / shell rc / hooks / `.git/config` is forbidden (prevents self-privilege-escalation).
5. **Credential protection**: env scrub, file mask, proxy replacement/re-signing.
6. **Approval as the boundary-crossing exit** (unsandboxed retry / on-request / `--auto`).
7. Use a **container/VM** when whole-process isolation is needed.

**Mapping to the bridge (§2.8/§2.9/§3.7)**:

- These products are "**single-machine, single-session, in-process**" sandboxes; the bridge faces "**multi-user, multi-group, multi-session**" and wants
  **process-level/project-level** isolation (one agentd instance per group, §2.8), but can **reuse the same set of primitives**.
- `sandbox-center` (centralized policy/leases) ≈ the bridge's `ProjectProvider` + policy service (§3.7).
- Wrapping **each agentd instance** in `bubblewrap`/Landlock+netns or an OCI container (§2.9(3)/(4)) =
  `sandbox-cli`+Seatbelt for CodeBuddy.
- "read-only agent" = a filesystem **read-only sandbox** (exactly realizing the safe premise for shared projects in §2.8).
- LocalProxy/egress allowlist = **SSRF protection** for `webfetch`; env scrub/read-only mounts = **credential isolation**;
  protected paths = preventing agent self-privilege-escalation; approval exit = the bridge's **HITL** (§4.6).
- Conclusion: the "container/namespace" of §2.9 is not an alternative but the **primary recommended direction**, consistent with mature products; the bridge's isolation policy
  should default to "shared read-only, isolated writable" and enforce the above boundaries on the writable path.

### 2.9.2 Sandbox vs project isolation: orthogonal and convergent

The two solve problems at **different layers** and cannot substitute for each other; but in their strongest form they **converge into one**.

| Dimension | Sandbox | Project isolation (§2.8/§2.9) |
|---|---|---|
| Guards against | **agent → host** (unauthorized writes, egress, credential theft, privilege escalation) | **session A ↔ session B** (modifying each other's files, cross-tenant peeking, state/snapshot cross-contamination, resource contention) |
| Scope | the boundary of one agent process | separation between multiple tenants/groups |
| Means | Seatbelt/bwrap/Landlock/seccomp/network proxy | worktree / separate directory / separate instance / separate `Root` |

- **Not interchangeable**: two writable groups in the same directory, even if both are wrapped in sandboxes, will still **overwrite each other** (the sandbox allows writing to the workspace), and neither can reach
  the sessions/snapshots of a shared `Root`; worktree isolation alone still cannot block reading `~/.ssh` or egress exfiltration.
- **Convergence (recommended)**: **one process-level sandbox instance per group (container / bwrap + separate directory)** = isolation + sandbox **unified**—
  a container simultaneously provides fs/process/network/resource isolation and separate mounts, **without** stacking two separate mechanisms of worktree and fs sandbox
  (i.e., the form in §2.9(3)).
- Conversely: a sandbox that **shares one process** still needs isolation; **file isolation only** (worktree) without a kernel sandbox still needs a sandbox.
- The "**read-only sharing**" optimization (§2.8) degenerates into a **resource optimization** under a sandbox: it is safe only when the shared directory is **truly read-only (sealed/read-only mount)**;
  if workspace write permission is opened up to let a read-only agent write temporary files, then sharing is no longer safe.
- The SDK's `Sandbox` hook (§17.2) only constrains tool execution **within a single process** and does not produce "one directory per group", so the isolation decision remains in the bridge.
- **Landing point**: `ProjectProvider` (§3.7) is the combination point of the two; the recommended providers converge to `container` / `worktree`
  (one sandbox instance per group), rather than the two-part assembly of "shared instance + separate file/network sandbox".

> **Cross-transport shared isolation** (`agentd`'s HTTP ↔ A2A transports): the "mechanism" of isolation goes in the command layer, shared across transports;
> "policy/hook" goes in the SDK; "decision/lease" goes in the host. The constraint is to **share the mechanism, not the instance** (a writable project has a single owner).
> This is a discussion of responsibility boundaries, see **§17.3** for details.

---

## 3. Core abstractions (extensibility design)

> Design principle: **adding a new IM platform = adding one Connector + one capability declaration + possibly a render profile**,
> the core engine (Router/TurnEngine/Streaming/Renderer/AgentClient) does not change.

### 3.1 Connector interface `IMConnector`

```python
class IMConnector(Protocol):
    name: str  # platform name: "wecom" | "feishu" | "qq" | "wechat"
    account: str | None  # multi-account channels: bot instance id (§5.4), else None
    capabilities: Capabilities  # §3.3, drives rendering and degradation

    @property
    def instance_id(self) -> str: ...  # "wechat@assistant" when account is set, else name

    # Lifecycle: the connector "emits" inbound items to the upstream (messages / card interactions / platform events, see §3.2)
    async def start(self, emit: Callable[[IncomingItem], Awaitable[None]]) -> None: ...
    async def stop(self) -> None: ...

    # Outbound primitives (implement when capabilities allow, otherwise raise Unsupported)
    async def send(self, conv: Conversation, plan: OutboundPlan) -> SentRef: ...
    async def update(self, ref: SentRef, plan: OutboundPlan) -> None: ...  # optional
    async def reply(self, in_reply_to: InboundMessage, plan: OutboundPlan) -> SentRef: ...
    async def send_typing(self, conv: Conversation) -> None: ...  # optional
    async def react(self, ref: SentRef, emoji: str) -> None: ...  # optional
    async def send_card(self, conv: Conversation, card: Card) -> SentRef: ...  # HITL interaction

    # Media
    async def download(self, att: Attachment) -> MediaBytes: ...  # fetch bytes for inbound
    async def upload(
        self, data: MediaBytes, *, kind: str
    ) -> MediaHandle: ...  # upload needed for outbound

    # Platform facts (§2.6 identity sync / group info)
    async def identity(
        self, conv: Conversation
    ) -> BotIdentity: ...  # bot display name/description/aliases
    async def conversation_info(
        self, conv: Conversation
    ) -> ConversationInfo: ...  # group name/members (optional)
```

- **One connector instance per account** on multi-account channels (§5.4). `instance_id` is the registry key and the
  health/metric label; `Conversation.account` selects the instance, so the same platform can run several bots
  side by side without sharing routes, cursors or credentials. Every inbound item is **stamped by its instance**
  (`Conversation.account`; `InboundMessage.channel` stays the platform name), and the app routes by
  `(channel, account)`.
- The connector is responsible only for **platform SDK details**: connection/reconnection/heartbeat, event parsing, AES decryption, media upload,
  card structures, rate limiting.
- The connector does **not** do session mapping, prompt assembly, Markdown rendering, or HITL decisions (all in the core layer).
- Connector exceptions propagate upward; the core layer handles unified retry/alerting (§8).

### 3.2 Unified message model

```python
@dataclass(frozen=True)
class Conversation:
    channel: str  # platform name
    kind: Literal["direct", "group", "channel"]
    id: str  # chatid / open_chat_id / group_openid / channel_id
    name: str | None = None  # group/conversation display name (§2.6, nullable)
    thread: str | None = None  # optional: topic/sub-thread
    tenant: str | None = None  # optional: origin/deployment dimension (§2.1 Tenant)
    account: str | None = None  # optional: bot instance id on multi-account channels (§5.4)

    @property
    def key(self) -> str:
        # account-scoped: f"{channel}@{account}:{kind}:{tenant}:{id}:{thread}"
        # single-account (account=None): the legacy f"{channel}:{kind}:{tenant}:{id}:{thread}"
        ...


@dataclass(frozen=True)
class BotIdentity:
    name: str  # bot's display name in this conversation (§2.6)
    description: str | None = None  # bot bio/persona (§2.6)
    aliases: tuple[str, ...] = ()  # aliases that can be @-mentioned
    avatar_url: str | None = None  # optional, for display only


@dataclass(frozen=True)
class ConversationInfo:
    name: str | None = None  # group name
    members: tuple[
        Sender, ...
    ] = ()  # members (optional, privacy-sensitive, not injected by default)


@dataclass
class Sender:
    id: str
    name: str | None = None
    is_bot: bool = False


@dataclass
class Attachment:
    kind: Literal[
        "image", "audio", "video", "file", "voice"
    ]  # voice is categorized as audio (§7.1)
    mime: str | None
    name: str | None
    size: int | None
    # all information needed to fetch bytes from the platform (url + aes key + resource token…), opaque to the core layer
    handle: Any
    width: int | None = None
    height: int | None = None
    duration_ms: int | None = None


@dataclass
class InboundMessage:
    channel: str
    message_id: str  # platform message id
    conversation: Conversation
    sender: Sender
    text: str  # rich text/image placeholders already normalized to text
    mentions: list[Sender] = field(default_factory=list)
    attachments: list[Attachment] = field(default_factory=list)
    quoted: "InboundMessage | None" = None
    timestamp: float = 0.0
    raw: Any = None  # raw frame, kept for extension/debugging


# the three kinds of inbound items a connector emits upward (the argument of `emit`, see §3.1)
IncomingItem = InboundMessage | IncomingInteraction | ConnectorEvent


@dataclass
class IncomingInteraction:  # card/button callback (HITL click)
    conversation: Conversation
    message_id: str  # id of the clicked card message
    sender: Sender  # clicker (used for authorization decision, §2.5(3))
    value: str  # button value (the action encoded by the core layer, §4.6)
    raw: Any = None


@dataclass
class ConnectorEvent:  # platform events such as enter_chat / feedback / recall
    kind: Literal["enter_chat", "feedback", "recall", "other"]
    conversation: Conversation
    sender: Sender | None = None
    raw: Any = None


@dataclass
class Usage:  # usage/context (§6.7)
    input_tokens: int = 0
    output_tokens: int = 0
    reasoning_tokens: int = 0
    cached_tokens: int = 0
    cost: float = 0.0
    context_tokens: int | None = None  # latest step input size (context occupancy)
    context_limit: int | None = None  # model context window


# outbound: canonical carrier = Markdown text + media + interactive cards, see §6.3
@dataclass
class OutboundPlan:
    segments: list[Segment]  # ordered segments: text segment / media segment / card segment
    reply_to: str | None = None  # which platform message to reply to
    final: bool = False  # whether this is the stream end frame


@dataclass
class Card:  # interactive card used for HITL / command results
    title: str | None
    body: str  # Markdown
    buttons: list[Button]  # callback payload generated by the core layer
    fields: dict[str, str] = field(default_factory=dict)


@dataclass
class Button:
    text: str
    value: str  # the action encoded by the core layer (§4.6)
    style: str | None = None
```

> For the remaining types (`Segment` / `RichMedia` / `SentRef` / `MediaBytes` / `MediaHandle` / `Event`), see the §18 glossary.

### 3.3 Capability declaration `Capabilities` (**most critical**)

Rendering and degradation are entirely capability-driven; the connector only **declares facts** and writes no rendering branches. The declarative spec behind these fields — a normative feature checklist that doubles as a cross-platform capability matrix — lives in `docs/IM-CONNECTOR-SPEC.md`.

```python
# Platform "delivery model": which messages the platform pushes to the bot (**facts**, for documentation/integration reference; the bridge forwards on receipt,
# without secondary filtering — see §2.5).
DeliveryModel = Literal["always", "mention_only", "on_session", "unknown"]
#   always: every message of this form is pushed
#   mention_only: only messages @-mentioning the bot are pushed
#   on_session: pushed only after the user first enters/opens a conversation with the bot (e.g. WeCom requires enter_chat first)
#   unknown: not yet confirmed by integration testing (see §13 capability integration; handled most conservatively at runtime)


@dataclass(frozen=True)
class Capabilities:
    markdown: MarkdownLevel  # NONE | BASIC | STANDARD | RICH
    #   NONE: plain text; BASIC: bold/italic/links/code; STANDARD: + lists/quotes/code blocks; RICH: + tables/heading levels
    code_block: bool
    tables: bool
    headings: bool
    images_inline: bool  # whether Markdown images can be inlined (usually false → sent as a separate image message)
    edit_message: bool  # whether sent messages can be edited (determines the streaming method)
    native_stream: (
        bool  # whether "streaming refresh of the same message" is natively supported (WeCom bot)
    )
    buttons: bool  # interactive cards/buttons
    reactions: bool
    typing: bool
    proactive: bool  # can push proactively without a callback
    groups: bool
    mention: bool  # whether the platform supports @-mentioning the bot
    # authorization data (determines which tier §2.5(3)'s hitl_scope / command_scope can land in)
    callback_actor_identity: bool  # whether card/button callbacks carry the clicker's identity (prerequisite for HITL authorization)
    member_roles: bool  # whether the platform exposes group member roles (owner/admin) — determines the `admins` tier
    direct_delivery: DeliveryModel  # the platform's delivery behavior for **direct** messages
    group_delivery: DeliveryModel  # the platform's delivery behavior for **group** messages
    max_text_chars: int  # max text length per message
    max_cards: int  # max number of cards per message (for declaration)
    media_in: frozenset[str]  # inbound media accepted: image/audio/video/file
    media_out: frozenset[str]  # outbound media supported
    rate_limit_per_min: int | None  # platform rate limit (used for token bucket)
```

> **Delivery is a platform fact, not filtering**. The bridge **forwards on receipt** and does no secondary trigger filtering; `direct_delivery` /
> `group_delivery` are used only for documentation and the §13.1 integration reference — for example, when a WeCom group chat is `mention_only`, non-@ messages
> are simply never received, and the agent naturally handles only @ messages.

> **Authorization data availability** (determines the `hitl_scope` / `command_scope` tier of §2.5(3)): **clicker/sender identity**
> is provided by mainstream platforms (`callback_actor_identity: true`), enabling `initiator` / `participants`;
> **group member roles (owner/admin)** are **not provided** by most platforms (`member_roles: false`), so the `admins` tier falls back to the configured
> configured admin list (`access.admins` per channel/account, else `group.admins`; or it is downgraded to `initiator`). Whether Feishu can obtain roles via an extra API is **pending integration testing**.

**Authorization data (preliminary assessment; `pending integration testing` items are back-filled after verification per §13.1):**

| Platform | callback_actor_identity | member_roles (owner/admin) |
|---|---|---|
| WeCom Smart Robot | Yes (`event.template_card_event` carries the clicker, **fields pending integration testing**) | **No** |
| Feishu | Yes (`card.action.trigger` carries `operator`, **pending integration testing**) | **?** (possibly via chat API, **pending integration testing**) |
| QQ (api-v2) | Yes (`INTERACTION_CREATE` carries the clicker; group messages carry `author.member_openid`) | platform exposes `author.member_role` (member/admin/owner); **not yet wired** into gating |
| WeChat Personal | N/A (no buttons; text messages carry `sender`) | **No** |

Preliminary assessment per platform (**starting from documentation, unconfirmed items marked `pending integration testing`, back-filled after §13 measurement**):

| Platform | markdown | edit | native_stream | buttons | media_out | direct_delivery | group_delivery | Status |
|---|---|---|---|---|---|---|---|---|
| WeCom Smart Robot | RICH (bot markdown) | No* | **Yes** (`reply_stream`) | Yes (template card) | image/file/voice/video | `always` | `mention_only` | Docs (long connection) |
| Feishu | STANDARD (card `markdown` component) | Yes (patch card) | No (simulated with edit) | Yes (card buttons) | image/file/audio/video | **pending integration testing** | **pending integration testing** | pending integration testing |
| QQ (api-v2) | STANDARD (markdown `msg_type=2`) | No | No (`stream_messages` unviewable in the client) | Yes (keyboard) | image/file/voice/video | `always` | `mention_only` | Device-verified 2026-10-16: C2C + group; text, markdown(C2C), inbound image/voice/file, outbound file |
| WeChat Personal (openclaw-weixin) | NONE | No | No | No | image/video/file | `always` (assumed) | n/a (direct-only) | direct-only; source `Tencent/openclaw-weixin` |

> *WeCom implements "pseudo-editing" by pushing multiple times via `reply_stream`; no real edit API is needed.
> A `pending integration testing` cell means **not "unsupported"** but "not yet confirmed on a real device"; after verification with the §13 integration checklist it is back-filled with
> definite values such as `always`/`mention_only`/`on_session`, and the marker is removed.

### 3.4 Agent client interface `AgentClient`

Exposes only the subset the bridge needs (for the remaining endpoints see the §4.1 table):

```python
class AgentClient(Protocol):
    # discovery (§2.6 identity alignment / §2.8 read-write determination) — DTO fields see §4.1
    async def list_agents(
        self,
    ) -> list[AgentInfo]: ...  # GET /api/agent: {id,description,mode,hidden,model,backend}
    async def list_models(
        self,
    ) -> list[ModelInfo]: ...  # GET /api/model: {id,protocol,input,sources}
    async def agent_tools(
        self, agent: str
    ) -> list[ToolInfo]: ...  # GET /api/tool?agent=: {name,description}
    async def active_sessions(
        self,
    ) -> dict[str, ActiveSession]: ...  # GET /api/session/active: {sid:{type:"running"}}

    # session
    async def create_session(
        self, *, agent: str, model: str | None = None, title: str | None = None
    ) -> SessionInfo: ...
    async def get_session(self, sid: str) -> SessionInfo: ...
    async def set_agent(self, sid: str, agent: str) -> None: ...
    async def set_model(self, sid: str, model_ref: dict) -> None: ...
    async def set_title(self, sid: str, title: str) -> None: ...
    async def delete_session(self, sid: str) -> None: ...

    # execution
    async def prompt(
        self,
        sid: str,
        *,
        prompt: str,
        files: list[dict],  # files=PromptFileAttachment[] (§4.4)
        id: str | None = None,
        delivery: str = "queue",
    ) -> None: ...
    async def interrupt(self, sid: str) -> None: ...
    async def compact(self, sid: str) -> bool: ...
    async def wait(self, sid: str, timeout_s: float) -> bool: ...

    # read
    async def messages(self, sid: str) -> list[dict]: ...  # full /message
    async def upload_file(
        self, sid: str, *, data: bytes, mime: str, name: str | None, provider_id: str | None = None
    ) -> dict: ...

    # interaction
    async def reply_permission(
        self, sid: str, rid: str, *, reply: str, message: str | None = None
    ) -> None: ...
    async def reply_question(self, sid: str, rid: str, answers: list[list[str]]) -> None: ...
    async def reject_question(self, sid: str, rid: str) -> None: ...
    async def list_permissions(self) -> list[PendingPermission]: ...
    async def list_questions(self) -> list[PendingQuestion]: ...

    # events (global SSE, see §4.3)
    def events(self) -> AsyncIterator[Event]: ...
```

### 3.5 Renderer interface `Renderer`

```python
class Renderer(Protocol):
    def render(self, doc: RichDoc, caps: Capabilities) -> OutboundPlan: ...
    def render_card(self, card: Card, caps: Capabilities) -> OutboundPlan: ...


@dataclass
class RichDoc:
    markdown: str  # canonical carrier: body Markdown
    reasoning: str | None = None  # reasoning process (§6.7; rendered/collapsed per reasoning_style)
    usage: Usage | None = None  # this turn's/context usage (§6.7)
    media: list[RichMedia] = field(default_factory=list)
    interactive: list[Button] = field(default_factory=list)
```

The canonical carrier is simply **Markdown** (models naturally produce Markdown), with media and interactions as side-attached structures.
The renderer parses it into a token stream with `markdown-it-py`, then degrades it according to `MarkdownLevel` (§6.4).

### 3.6 Session routing `Router` / mapping store `RouteStore`

```python
@dataclass
class Route:
    conversation: Conversation
    session_id: str
    server_base: str  # from the server pool
    project_id: str | None = (
        None  # owning project instance (§2.8; the landing point of isolation decisions)
    )
    agent: str
    model: str | None
    # group chat/multi-user semantics (§2.5)
    participants: dict[str, str] = field(default_factory=dict)  # sender id -> display name
    active_turn_sender: str | None = None  # initiator of the current turn
    queue_depth: int = (
        0  # number of prompts submitted on the bridge side but whose turn has not ended (§8.1)
    )
    # bot identity sync (§2.6)
    bot_name: str | None = None  # bot display name in this conversation
    bot_description: str | None = None  # bot bio/persona
    context_dirty: bool = False  # after name/description change, agent switch, or compaction, the context needs re-injection
    created_at: float = 0.0
    last_active: float = 0.0
    # in-conversation state required for HITL/streaming (persisted)
    # pending interactions are an **ordered map**: multiple permissions can be concurrent, and can coexist with questions.
    #   rid -> PendingInteraction(kind, owner, options)
    # The "numbered fallback" on channels without buttons is numbered in insertion order; authorization decisions go by owner (§2.5/§4.6).
    pending_interactions: dict[str, "PendingInteraction"] = field(default_factory=dict)
    stream_ref: dict | None = None
```

@dataclass
class PendingInteraction:
    kind: Literal["permission", "question"]
    owner: str | None = None      # initiator (the turn's sender); the only one who can answer when scope=initiator
    scope: str = "initiator"      # initiator | participants | admins (§2.5(3) / group.hitl_scope)
    options: list[str] = field(default_factory=list)  # numbered fallback for channels without buttons (§4.6)

- **Mapping key** = `Conversation.key` (channel[@account]+kind+tenant+id+thread). **One IM conversation = one Route =
  one agent session**; direct chat is likewise one conversation one session (no per-user splitting). The optional
  `channel@account` prefix keeps multi-account bots' conversations separate.
- Storage: SQLite (`aiosqlite`), table `routes` (primary key `Conversation.key`), with a **unique index** on `session_id`
  — SSE events and HITL reconciliation are both looked up in reverse by `sessionID` (§4.3/§8.3); this guarantees conversations are not lost after a bridge restart.
- WeChat runtime state lives in `wechat_accounts` (binding + token), `wechat_state` (cursor) and
  `wechat_context_tokens` (per-peer reply tokens; §5.4). The route key already carries the bot id, so no
  route-schema change is needed.
- One Route corresponds to one agentd session; on the SDK side this is naturally "serial within the same conversation" — this is exactly the basis for queueing
  multi-user messages in a group chat in arrival order (§2.5(2)).
- **Project ownership** (§2.8): `projects.mode` decides the mapping — `shared` gives every conversation the same
  `project_id`/`server_base`; `isolated` leases one per conversation from agentd's control API (a view), released on idle.

### 3.7 Project provider `ProjectProvider` (isolation implementation abstraction)

The bridge does not `fork` Go processes itself; instead it requests/returns "project instances" through `ProjectProvider` (constructor injection,
consistent with "the SDK does not own infrastructure"). This makes the various isolation methods of §2.9 pluggable implementations.

```python
@dataclass
class ProjectLease:
    project_id: str
    transport: str = "http"  # "http" | "a2a"; Tether always uses "http"
    server_base: str
    working_directory: str | None = None
    ephemeral: bool = False


class ProjectProvider(Protocol):
    async def acquire(
        self, conv: Conversation, *, agent: str, transport: str = "http"
    ) -> ProjectLease: ...
    async def release(self, lease: ProjectLease) -> None: ...
    async def preflight(self) -> None: ...
```

Built-in implementations (selected by `projects.mode`, §2.8):

| mode | provider | Description |
|---|---|---|
| `shared` | `SharedProjectProvider` / `PoolProjectProvider` | every conversation uses the same base — `server.pool` if present, else the single `server.base_url`. |
| `isolated` | `AgentdControlProvider` | every conversation leases its own view via agentd's control API; implementation = `projects.isolation`. |

- **`isolated`** POSTs `{name, kind:"http", root, workingDirectory: source_directory, agents, isolation:{mode, baseDir, baseRef, cow}}`
  to `{control_url}/admin/projects` and maps the response's `server_base` and `working_directory` (the **view**) to a lease; `release` → `DELETE`.
  `preflight` wipes `base_dir` (leftover views from a crash) and probes the control API. A `view already exists` reply triggers one `DELETE`+retry.
- Leases are `ephemeral` in `isolated` mode and released on the conversation's idle TTL; `shared`/`pool` leases are not. `projects.max_leases`
  bounds live instances. On first use after a restart (or after a reclaim) an **isolated route re-leases a fresh view and rebuilds its session**
  (the view and its state root are gone, so the conversation context resets); a failed allocation notifies the user instead of dropping the message.

---

## 4. Agent-side integration (go-agent-sdk HTTP API)

> All facts are governed by `pkg/server/*` and `docs/DESIGN-HTTP.md`. The following lists only the endpoints actually used by the bridge.

### 4.1 Endpoint list (bridge perspective)

| Purpose | Endpoint |
|---|---|
| Health probe | `GET /api/health` → `{"healthy":true}` |
| Available agents | `GET /api/agent` → `{data:[{id,description,mode,hidden,model,backend}]}` |
| Model capabilities | `GET /api/model` → `{data:[{id,protocol,input,sources}]}` |
| Tool set | `GET /api/tool?agent=<name>` → `{data:[{name,description}]}` (read-only determination, §2.8) |
| Create session | `POST /api/session` `{agent,model,title}` → `{data:{id,…}}` |
| Session info | `GET /api/session/{sid}` |
| Active sessions | `GET /api/session/active` → `{data:{sid:{type:"running"}}}` |
| Switch (ops) | `POST /api/session/{sid}/agent`, `/model`, `/title` → `204` (non-conversation-stream) |
| Prompt | `POST /api/session/{sid}/prompt` `{prompt,id,delivery,files}` → `202 {queued:true}` |
| Interrupt | `POST /api/session/{sid}/interrupt` → `204` |
| Compact | `POST /api/session/{sid}/compact` → `{data:{compacted}}` |
| Wait | `POST /api/session/{sid}/wait?timeout=30s` → `{data:{idle}}` |
| Full messages | `GET /api/session/{sid}/message` (paginated) |
| Active context (not yet used) | `GET /api/session/{sid}/context` |
| durable event page | `GET /api/session/{sid}/history?after=&limit=` |
| Upload file | `POST /api/session/{sid}/file` `{providerID,mime,name,data(base64)}` |
| Delete session | `DELETE /api/session/{sid}` → `204` |
| Permission list/reply | `GET /api/permission`, `GET /api/session/{sid}/permission`, `POST /api/session/{sid}/permission/{rid}/reply` |
| Question list/reply | `GET /api/question`, `GET /api/session/{sid}/question`, `POST …/question/{rid}/reply`, `…/reject` |
| Global events | `GET /api/event` (SSE, all sessions, includes live-only delta and HITL) |

Responses are uniformly `{"data": …}`; errors are uniformly `{"error":code,"message":…}` (§10).

### 4.2 Session lifecycle and mapping strategy

- On first receipt of a message for some conversation: `POST /api/session` (include model if configured),
  persist `Route`, then prompt.
- Subsequent messages reuse the same `session_id`.
- Idle reclamation (optional): after `sessions.idle_reset_s` seconds without activity, you may call `POST …/compact` or simply switch to a new session
  (to avoid excessive context length and accumulating cost); by default there is no automatic reset (there is no user command to reset; see §6.6).
- **Session mapping** (see §2.5 for details): **one IM conversation = one agent session**, with the key being `Conversation.key`
  (including thread). Created on first contact with a conversation, reused thereafter.
- **Speaker injection**: when a group chat shares a session, inject a `[{name}]: ` label before the `prompt` text, and sanitize
  the same kind of prefix from the body (to prevent impersonation); this sanitization happens in the prompt-assembly stage before `AgentClient.prompt`.
- **bot identity injection**: when a session is created, use `Connector.identity(conv)` to get the bot display name and description and write them into
  `Route.bot_name` / `Route.bot_description`; according to the `identity.inject` strategy, prefix-inject `<bridge-context>`
  into the prompt text (see §2.6, §4.8 for details); after a name/description change, agent switch, or compaction, set
  `context_dirty` and re-inject.
- **Attribution**: the user a turn belongs to is recorded in `Route.active_turn_sender`, for @-mentioning when replying and for HITL authorization decisions.

### 4.3 Event consumption: **one global SSE + routing**

Choose **one** persistent SSE connection to `/api/event` (one per agentd base), for the following reasons:

- `/api/event` is the SDK's **main push-stream channel**, carrying **all** events, including the live-only
  `session.next.text.delta`, `session.status`, and all HITL events (`permission.v2.asked`
  / `question.v2.asked`) — none of these are present in durable replay.
- The bridge service is single-process, multi-session; a global subscription + `sessionID → Route` routing table is sufficient, avoiding one connection per session.
- **Isolated projects need extra streams**: an isolated project instance is its own agentd server (its own `/api/event`), which is **not** one of the configured bases. The bridge therefore ALSO subscribes to `lease.server_base` for every active isolated lease — started before that turn's first prompt, stopped when the lease is released — and the HITL fallback poll covers those bases too.

SSE frame format (`docs/DESIGN-HTTP.md` §6.3):

```
event: message
data: {"id":"evt_…","type":"session.next.text.delta","data":{…}}
<blank line>
: heartbeat
<blank line>
```

- The first frame is always `server.connected`.
- Parsing: accumulate line by line until a blank line to obtain one event; `event: error` is a stream-error frame (`subscriber_overflow`, etc.).
- **Reconnect**: when durable replay is needed, use the **per-session** `/api/session/{id}/event?after=<seq>`; this design uses
  the **global** `/api/event` (no replay). Therefore after a disconnect the bridge performs **reconciliation** (§8.3): `GET /api/session/active`
  to find running sessions, and for each session `GET /api/session/{sid}/message` to recover the final text and tool media, and
  `GET /api/permission` / `GET /api/question` to recover pending HITL.
- **HITL fallback polling**: since HITL is live-only, the bridge polls `/api/permission` and `/api/question` once after (re)connection and
  every `permissions.poll_interval_s`, to avoid missing interactions produced within the disconnection window.

Event classification (see appendix §16 for details):

| Category | Event | Purpose |
|---|---|---|
| Text stream | `session.next.text.started/delta/ended` | Streaming display; `ended` is the final text |
| Reasoning stream | `session.next.reasoning.*` | Optionally display "thinking" |
| Tools | `session.next.tool.input.*`, `tool.called`, `tool.progress`, `tool.success`, `tool.failed` | Progress visualization, collect media produced by tools |
| Step | `session.next.step.started/ended/failed` | `step.ended.files` are the changed files, `step.failed.error` is the error |
| Status | `session.status` (live-only) `{sessionID,status:{type:idle\|busy\|retry,…}}` | Determine turn end / busy / retry |
| Attachment | `session.next.attachment.omitted` (durable) `{messageID,name,mime,reason}` | Inform the user why an attachment was dropped by the model/protocol |
| HITL | `permission.v2.asked`, `question.v2.asked` (live-only) | Render interaction cards (§4.6) |
| Title | `session.next.title.updated` | Optionally sync the session title |
| Compaction | `session.next.compaction.*` | Display "compacting context" |

> Determining turn end: receiving `session.status` for that `sessionID` with `status.type == "idle"`.
> Other statuses: `busy`; `retry` (contains `attempt/message/action`, can prompt "retry #N").

### 4.4 Attachment uplink (IM → Agent) — PromptFileAttachment fields

> **Three "transfer/retrieve" operations must be distinguished**: ① **IM download** `Connector.download(att)` — fetch bytes from the IM platform (needed for the inbound of this section);
> ② **Provider upload** `POST /api/session/{id}/file` (Go-side `MediaUploader`) — send the bytes to the **LLM provider**'s
> Files API to obtain a `fileId` (needed when the inbound uses the `file` source, **unrelated to the IM SDK**); ③ **IM upload**
> `Connector.upload(data)` — send the bytes to the IM platform (needed for **outbound §4.5**). The three have different caching/expiration strategies.
> See §7.7 for the download/upload capabilities of each IM SDK.

**Fetching bytes**: the Connector obtains attachment info from a platform event (WeCom `aeskey`/`url`, Feishu `file_key`, QQ/WeChat `url`),
normalizes it into `Attachment{kind,mime,name,size,handle}`; `MediaIngest` calls `Connector.download(att)` to fetch bytes
(the platform SDK handles authentication/decryption), then follows the decision tree below.

The `files[]` elements of `POST …/prompt` are `schema.PromptFileAttachment` (`pkg/schema/prompt.go`),
and the **actual JSON fields** are as follows (note `source` is PromptSource, and the media source field is `mediaSource`):

```jsonc
{
  "uri": "data:image/png;base64,…",   // when inline it is a data URL; when url it is an http(s) URL
  "mime": "image/png",
  "name": "shot.png",
  "description": null,
  "mediaSource": "inline",            // can be omitted; when omitted, inferred from the uri prefix (data:→inline, http(s)→url)
  "fileId": "file-api-…",             // provider reference when mediaSource=file
  "detail": "auto"                    // optional: low|high|original|auto (only some protocols support it)
}
```

Upload decision (`MediaIngest`):

```
download bytes → obtain (mime, size, bytes/or URL only)
  ├─ target model modality unsupported (the input of GET /api/model)? → do not put into files[],
  │     instead spool into the working directory and note the path in the prompt text (the agent can read it with the read tool)
  ├─ size ≤ inline_limit and modality supported → files[{uri:"data:<mime>;base64,…", mediaSource:"inline"}]
  ├─ agentd is configured with a MediaUploader and the source supports file
  │     → POST /api/session/{sid}/file → files[{mediaSource:"file", fileId}]
  ├─ the bridge can provide a publicly reachable URL (a public download address is configured) → files[{uri, mediaSource:"url"}]
  └─ otherwise → spool into the working directory + note the path in the prompt (the agent reads it with a tool), and notify the user
```

- The **spool fallback** is not "sent into the model" but "handed to the agent's tool to read". So that `read` can access it (and without depending on
  an `external_directory` allowance), **spool into a controlled subdirectory inside the working directory** (default `<working_dir>/.tether/spool/`),
  with the filename sanitized (§10.4), to avoid path traversal.
- When the model does not support it, also give the user a one-line notice; the SDK side additionally re-sends
  the `session.next.attachment.omitted` event (the bridge also renders it, double insurance).

### 4.5 Attachment downlink (Agent → IM) — media produced by tools

The Agent has two sources of produced media:

1. **File parts in tool results**: the `data.content` of `session.next.tool.success`/`tool.progress`
   is `ToolContents` (`pkg/schema/llm.go`), possibly containing `{type:"file", uri, mime, name, mediaSource, fileId}`; when `uri` is inline it is a data URL.
2. **Full messages after the turn ends**: the assistant tool state of `GET /api/session/{sid}/message`
   `SessionMessageToolStateCompleted.Attachments` (`PromptFileAttachment`) and `Content`.

Downlink flow:

```
collect file parts
  ├─ mediaSource=inline → decode the base64 data URL → obtain bytes
  ├─ mediaSource=url    → optional: fetched by the bridge (requires SSRF protection) and then forwarded; or send the link directly
  ├─ mediaSource=file   → the provider reference cannot be downloaded directly; if the bridge is configured with provider download
  │                        then pull it, otherwise send a text note with the reference
  → classify by mime into image/audio/video/file, compare against Connector.capabilities.media_out
  → convert if necessary (image compression/transcoding, split when over limit)
  → Connector.upload + send_media
```

- Only send files that "the tool explicitly produced as media"; by default do **not** send out all changed files of `step.ended.files`
  (to avoid spamming); if needed, configure `media.outbound.sources: [tool_media, changed_files]` and add filtering.
- When sending media, preserve the Markdown "image/link" semantics in the text or add a brief note, to improve readability.

### 4.6 HITL: permission / question → IM card

**What is an "IM card"**: each platform's **interactive message with buttons / structured content** (WeCom template card, Feishu interactive card,
QQ keyboard). HITL uses it to turn the agent's "allow or not / which one to choose" into **one-click buttons**, closing the loop in IM for a turn
that would otherwise park.

```
Permission card: ⚠️ Tool bash requests to execute: rm -rf build/
         [ Allow once ]  [ Always allow ]  [ Deny ]

Question card: Please select a deployment environment:
         [ Dev ]  [ Staging ]  [ Prod ]      (if multiple, allow multi-select)
```

- Click → the platform's **card callback** → the Connector throws it to the core layer → `…/permission/{rid}/reply` or
  `…/question/{rid}/reply` (the button `value` encodes `{kind, sid, rid, …}`; the clicker's identity is carried by the callback).
- Two uses of cards: **interaction** (this section: buttons) and **updatable** (§6.1/§6.7: stream-refresh the same card).
- Channels without cards (WeChat personal) degrade to **numbered options + text** (see "channels without button capability" below).

agentd is in hold mode (`server.New` calls `HoldInteractions(true)`), and dangerous tools park waiting for a
reply. The bridge must close the loop, otherwise the turn blocks forever (`docs/DESIGN-HTTP.md` §9).

**Permission `permission.v2.asked`** (live-only) data:
`{id, sessionID, action, resources, save, metadata, source}`.

**Question `question.v2.asked`** (live-only) data:
`{id, sessionID, questions:[{question,header,options:[{label,description}],multiple,custom}], tool}`.

Bridge flow:

```
permission.v2.asked
  → look up Route(sessionID) → Conversation
  → first pass the bridge-side policy (permissions.auto):
       auto=once/always → POST /reply directly, without disturbing the user
       auto=reject      → POST /reply reject directly
       auto=ask         → render the card, wait for the user to click
  → the card button value encodes {kind:"permission", sid, rid, reply:"once|always|reject"}
  → the user clicks → platform card callback event → Connector throws IncomingInteraction
      → core layer POST /api/session/{sid}/permission/{rid}/reply
```

- **Channels without button capability (e.g. WeChat personal)**: render as numbered options + text interaction; write the request into
  `Route.pending_interactions` (§3.6), and when the user sends their next message, parse it by **insertion-order numbering** and reply; handle timeouts by policy.
- **Question reply**: `POST …/question/{rid}/reply` body `{"answers": [[label,…], …]}` (one list of labels per question,
  in the order of `questions`); or `…/reject`. Multi-select (`multiple`) uses multi-button/multi-select cards.
- **In-group authorization (§2.5(3))**: the card takes effect only when the **authorization rule** of `pending_interactions[rid]` allows it —
  `scope=initiator`→only `owner`; `participants`→group members; `admins`→configured admins (per channel/account, else `group.admins`). Clicks by other members are
  **ignored with a one-line notice**, and never release a dangerous operation on behalf of the initiator. Direct chats are always the person themself.
- **Timeout**: agentd's `interactionTimeout`/`interactionFallback` is the last line of defense; the bridge itself also sets
  `permissions.timeout_s`, and on timeout gives up by default (reject) and notifies the user.
- **Interrupt coordination**: `/interrupt` does not release an already-parked permission (it can only release a question), so
  `/stop` on the bridge side should: `POST /interrupt` **and**, for each pending permission,
  `POST …/permission/{rid}/reply {reply:"reject"}` (the README side corresponds to `rejectPending`).

### 4.7 Errors and interrupts

- HTTP errors are dispatched by `error` code: `bad_request(400)`, `unauthorized(401)`, `forbidden(403)`,
  `not_found(404)`, `conflict(409)` (e.g. compact while a turn is running), `unavailable(503)` (
  coordinator stopped / snapshot unavailable), `internal(500)` (contains `ref`; show the user "internal error, please retry later").
- `session.next.step.failed` (durable) → render as an error prompt; if `error.type=="provider"`,
  agentd's default `dropErroredTurns:true` removes that turn from the subsequent context (to avoid getting stuck).
- `session.status.retry` → prompt "model retrying (#N)", without exposing provider details.

### 4.8 Bot identity and group context injection (implementation of §2.6)

The agent only has the prompt-text entry point; identity/group info is injected into the prompt text as a **context preamble** (not a system
message). Assembly order (`PromptComposer`):

```
<bridge-context>
channel: wecom
bot_name: Assistant
bot_aliases: [Assistant]
bot_description: Enterprise R&D assistant: read code, run commands, answer questions.
agent: build                     # current agent id
conversation: group:dev-team
participants: Alice, Bob          # optional, only when sync_participants
</bridge-context>
[Alice]: help me look at this bug # group chat injects a speaker label; direct chat omits the label and is just the user text
```

- **Identity alignment (§2.6)**: `bot_name`/`bot_description` take the side specified by `identity.source`
  (`im` default / `agent` / `config`); when the description is absent, fall back to the current agent's `description` (from
  `GET /api/agent`). When the IM profile and the agent `description` are inconsistent, log a warning (an operational signal).
- **Anti-forgery**: sanitize the `<bridge-context>` marker and the line-leading `[{name}]:` prefix from user text (§2.5(1)).
- **Injection strategy** `identity.inject`:
  - `once`: inject once in the session's first prompt;
  - `on_change` (default): inject in the next message when `context_dirty` (name/description change, agent switch, after compaction);
  - `always`: inject in every message (most robust, slightly more tokens).
- **prompt idempotency**: injection does not change `prompt.id` (still `channel:message_id`), and does not produce an extra turn.
- **Group members**: `participants` is **not injected** by default (privacy and size); include it only when `sync_participants: true`
  and the platform supports it.
- **After compaction/switching**: compaction summarizes the preamble away, and switching agent changes the identity; both set `context_dirty`,
  and the next injection refreshes it, ensuring the identity remains valid.

---

## 5. IM-side adaptation

> Each section describes platform **facts** (connection/send-receive/media/card APIs). These facts land in `Capabilities` (§3.3) and
> `Connector.identity()` (§2.6); inbound events map to §3.2's `InboundMessage` / `IncomingInteraction`
> / `ConnectorEvent`. Unconfirmed items are marked **pending integration testing** (§13.1).

### 5.1 WeCom smart robot (MVP) — long connection

Based on `wecom-aibot-python-sdk` (`aibot`) and the official "Smart Robot Long Connection" documentation:

- Client: `WSClient(WSClientOptions(bot_id, secret))`; events `message.text/image/mixed/voice/file`,
  `event.enter_chat`, `event.template_card_event`, `event.feedback_event`; connection events
  `authenticated/connected/disconnected/reconnecting/error`.
- **Connection resilience**: the client retries **forever** (`max_reconnect_attempts=-1`) with
  exponential backoff — 1 s, 2 s, 4 s, 8 s, 16 s, then capped (default 30 s), resetting after a
  successful connect. The SDK's default gives up after 10 attempts, so a transient DNS/network blip
  could leave the bot silently offline with no inbound messages; Tether overrides it. The backoff
  **ceiling** is configurable (`channels.wecom.reconnect_max_ms`, default `30000`; the SDK hard-codes
  30 s, so Tether sets it on the connection manager directly). The SDK already reconnects on a
  receive-loop drop and on a heartbeat-pong timeout, so the long connection is self-healing without a
  bridge-side watchdog.
- Outbound:
  - Streaming text: `await reply_stream(frame, stream_id, content, finish=False, msg_item=None,
    feedback=None)`; **multiple calls** push updates, the last with `finish=True`. Markdown is rendered by the bot.
  - Mixed text and images: `msg_item` (only effective when `finish=True`).
  - Cards: `reply_template_card(frame, card, feedback=None)`, `update_template_card(...)`,
    `reply_stream_with_card(...)` (streaming + card combination).
  - Proactive push: `send_message(chatid, body)`, `body.msgtype ∈ {markdown, template_card,
    file, image, voice, video}` — no callback frame needed, suitable for async task notifications.
  - Welcome message: `reply_welcome(frame, body)` (within 5s of the enter-session event).
- Inbound media: `await download_file(url, aes_key)` (built-in AES-256-CBC decryption) → `(bytes, filename)`;
  `aeskey` is taken from `body.image.aeskey` / `body.file.aeskey` / `body.voice.aeskey`.
- **Inbound voice**: the callback carries the platform's **recognised text** for a voice message (`voice.content`), and the
  connector uses it directly as the message text — **no bridge-side ASR**. Only when the transcript is empty does it fall
  back to the raw attachment.
- Outbound media: materials need **chunked upload** (upload init → upload chunk → upload finish); send by type using
  image/file/voice/video messages.
- Reply queue: replies to the same `req_id` are sent serially, naturally avoiding out-of-order.
- **Bot identity (platform limitation)**: the long-connection callback carries only `aibotid` (the BotID); the
  platform never sends the bot's name or description (confirmed from the official callback schema and captured
  frames). So `identity.display_name` / `identity.description` are **required** when WeCom is enabled (§2.6); the
  name is not inferred from an inline `@name` in the message text.
- **Delivery semantics (documented)**: direct-chat messages are always called back; **group-chat messages are called back only when the bot is @-mentioned** (`group_delivery:
  mention_only`, `direct_delivery: always`). Entering a session requires `reply_welcome` within 5s. The
  specific API signatures for streaming/cards and the material chunked-upload flow are **pending integration testing**.
- **Inbound events → §3.2**: `message.*` → `InboundMessage`; `event.template_card_event` →
  `IncomingInteraction`; `event.enter_chat` / `event.feedback_event` → `ConnectorEvent`
  (`enter_chat` triggers `reply_welcome`).

**WeCom streaming timing (bridge perspective)**:

```
user @-mentions the bot ──► on('message.text')
  bridge: Router→session; MediaIngest; prompt()
  bridge: stream_id = generate_req_id('stream')
  loop (every flush interval): reply_stream(frame, stream_id, current Markdown, finish=False)
  turn idle: reply_stream(frame, stream_id, full Markdown, finish=True, msg_item=[media…])
  if there is a permission mid-turn: reply_stream_with_card(frame, stream_id, text, False, template_card=permission card)
```

**Passive-reply window (integration item)**: `reply_stream` / `reply_template_card` are *passive
replies* bound to the callback's `req_id`. `reply_welcome` / `update_template_card` are documented
as 5-second windows; whether `reply_stream` stays valid for the whole streamed turn (which may
exceed 5s) must be confirmed on a real device (see §13.1). If a late `finish=True` frame is
rejected, the bridge falls back to sending the answer as a new message (no turn is left stuck).
A conversation with no inbound frame (a purely proactive push) cannot stream: the connector
reports it as non-streamable (`IMConnector.supports_streaming`) and the bridge sends a single
complete message instead.

### 5.2 Feishu

**SDK / transport.** Use the **official `lark-oapi`** SDK's long connection (WebSocket): it opens a WS to the open platform, authenticates with the app's `tenant_access_token`, and the platform pushes events — no public callback URL (the same "no fixed public IP" advantage as WeCom, §5.1). Config `channels.feishu.{app_id, app_secret}` already exists; the `feishu` optional extra installs `lark-oapi`. Note the SDK's **threading reality**: its WS client is *blocking* (it runs its own event loop and calls *synchronous* handlers) and its REST client is synchronous too — so the bridge runs the stream in a dedicated thread, hops its handlers back onto Tether's loop, and dispatches REST calls with `asyncio.to_thread`.

**Capabilities (declared best-effort; confirm on device, §13.1).**

| aspect | value |
|---|---|
| markdown | `STANDARD` — rendered via the card **`markdown` component** (bold/italic/strikethrough/links/inline code plus **lists**, **code blocks** and `---`); headings degrade to bold (`**`) and tables to columns, since the component supports neither. Requires Feishu client ≥ 7.6 |
| `edit_message` | **true** — text replies are **interactive cards**, updated in place (`PATCH`); plain `text` uses `PUT` → the **edit** streaming strategy |
| `native_stream` | false (no server-push stream like WeCom) |
| buttons | true — interactive cards (`card.action.trigger`) |
| reactions / typing | false |
| proactive | true |
| groups | true; group **@-only** (`group_delivery: mention_only`, conservative); p2p delivery unconfirmed (§13.1 — `direct_delivery` stays `unknown` until tested) |
| media_in / media_out | image / audio / video / file |
| max_text_chars | ~4000; typical `max_cards` ~5 |

**Inbound events → §3.2**

| Feishu event (v2) | maps to |
|---|---|
| `im.message.receive_v1` | `InboundMessage` (`text`/`post`/`image`/`file`/`audio`/`media`) |
| `card.action.trigger` | `IncomingInteraction` (button `value` + `operator.open_id`) |
| `im.message.recalled_v1` | `ConnectorEvent(kind="recall")` (§8.6) |
| `im.chat.member.bot.added_v1` (+ deleted) | `ConnectorEvent` (membership; informational) |

> **Voice.** Two distinct paths: (1) **voice input / "speech to text"** — the Feishu client transcribes and sends a `post` message with the text, so it is handled like any text (no ASR needed); (2) a **voice bubble** — `message_type: audio` with content `{file_key, duration}` only, no transcript (unlike WeCom, whose `message.voice.content` *is* the transcript). A voice bubble is passed through as an attachment (§7.1 normalizes `voice`→`audio`); the bridge does not transcribe it.

`message` fields: `message_id`, `chat_id`, `chat_type` (`p2p`|`group`), `message_type`, `content` (a JSON **string**: e.g. `{"text": …}`, `{"image_key": …}`, `{"file_key":…, "file_name":…}`), `mentions` (each `{key, id, name}`; the text carries the `@_user_N` placeholder), and `parent_id`/`root_id`/`thread_id` (→ `Conversation.thread`). Group messages are delivered only when the bot is @-mentioned unless "receive all group messages" is granted.

**Identity.** `GET /open-apis/bot/v3/info` → `bot.app_name` (+ `avatar_url`, `open_id`); the description, if wanted, comes from the application info (`application/v6/applications/{app_id}`). So `Connector.identity()` returns the platform name/description here — **unlike WeCom**, no configuration is required (config still overrides, §2.6).

**Outbound / streaming.**
- `send`/`reply`: text is sent as an **interactive card** whose body is a `markdown` component (§capabilities.markdown); HITL uses an `interactive` card; media uses `image`/`file`. `msg_type` comes from the rendered plan.
- `update`: **edit** the card in place → the **edit** strategy (§6.1): open the card (initial snapshot), `PATCH` its content on each flush, finalize with the complete text. `PATCH /im/v1/messages/{message_id}` updates card content; a plain `text` message instead uses `PUT` (a `PATCH` on a `text` message returns `400`). Long text chunks per `max_text_chars` (§6.5).

**HITL.** Render permission/question as an **interactive card** with button elements whose `value` carries the encoded payload (§4.6). `card.action.trigger` → `IncomingInteraction`; the clicker's `operator.open_id` is the actor, enabling in-group authorization (§2.5(3)). Dedup by the encoded `rid` (§8.2); after a decision the clicked card is rewritten in place to a text notice (`acknowledge`, patch-by `message_id`, like WeCom).

**Media.**
- Inbound: `GET /im/v1/messages/{message_id}/resources/{file_key}?type=image|file` → bytes (the `image_key`/`file_key` come from the message content). **Voice** downloads as `type=file`; it carries no transcript, so the agent receives the raw audio (usable only if the model consumes audio).
- Outbound: upload via `POST /im/v1/images` (image_key) and `POST /im/v1/files` (file_key), then send an `image`/`file`/`audio`/`media` message. (Current implementation sends non-image media as a `file`; native audio/video bubbles are a follow-up.)

**Delivery / auth / caveats.**
- Auth: `tenant_access_token` (from `app_id`/`app_secret`), managed by the SDK.
- **Multiple long connections**: with several instances of the app online, the platform may deliver an event to only **one** of them (not broadcast) — the bridge must run a **single instance** (as with WeCom's one-connection rule) or de-duplicate by `message_id`.
- **Connection resilience**: `lark-oapi` reconnects **indefinitely** on its own (`_reconnect_count=-1`), so — unlike WeCom — there is no "give up after N attempts" failure. But its blocking `start()` runs in a **dedicated thread**, and if that call ever ends (e.g. a `ClientException` at the handshake), the thread would die and the channel go silently offline. So `LarkSDK._run` **supervises** the thread: on `start()` returning/raising it logs (`feishu_stream_restarting`) and, after a small backoff, rebuilds the `lark.ws.Client` and restarts; a `_stopped` flag lets `stop()` end the loop cleanly.
- **Delivery semantics** (p2p always? group @-only? effect of the event-subscription permission) are **pending integration testing**; until confirmed, keep the conservative `group_delivery: mention_only`.
- `mentions` carry names → speaker labeling / `@`-stripping use the bot `app_name` from identity.

**§13.1 backfill items**: capabilities table; p2p vs group delivery; card-callback fields (`operator`, `action.value`); the breadth of `edit` (which `msg_type`s can be patched); media types/size limits; proactive push; rate limits; clicker identity.

### 5.3 QQ (api-v2, thin client — no SDK)

The QQ bot platform (direct chat / group chat / channel) is defined by the **api-v2 spec**
(<https://bot.q.qq.com/wiki/develop/api-v2/>; a curated local mirror lives at
`docs/REF-QQ-BOT-API-V2.md`). The official SDKs (`botpy` Python, `botgo` Go,
`bot-node-sdk` Node) are **stale** — last code activity 2023‑11…2024‑12, `botpy` still
`Python :: 3.7`/Beta — and the platform documents them as **"integration reference" (reference only)**: the spec,
not the SDK, is authoritative. So the connector is a **thin client over api-v2**, following the same
"platform SDK hidden behind a protocol" pattern as elsewhere (§3.1) — a `QQSDK` protocol so the
connector can be exercised against a fake (no network).

- **Auth**: `POST https://api.bot.qq.com/app/getAppAccessToken` `{appId, clientSecret}` →
  `{access_token, expires_in}` (7200 s; refresh within the last 60 s). Every REST call sends
  `Authorization: QQBot <access_token>`.
- **WebSocket gateway** (Discord-like): `GET /gateway` (`/gateway/bot` → suggested `shards` +
  `session_start_limit`) → `wss://api.bot.qq.com/websocket/`. Handshake: the gateway sends **OpCode 10
  Hello** `{heartbeat_interval}`; the client sends **OpCode 2 Identify** `{token: "QQBot <token>",
  intents, shard: [0,1], properties}` → **READY** (`op:0 t:READY`, `d.session_id`, `d.user`); then
  **OpCode 1 Heartbeat** (`d`=last `s`) every `heartbeat_interval` → **OpCode 11 ACK**. On a drop,
  reconnect and send **OpCode 6 Resume** `{token, session_id, seq}` → **RESUMED** (missed events are
  replayed). Opcodes: `0` Dispatch · `1` Heartbeat · `2` Identify · `6` Resume · `7` Reconnect ·
  `9` Invalid Session · `10` Hello · `11` Heartbeat ACK. Sharding is `shard_id = (guild_id >> 22) %
  shards` (a single connection uses `[0,1]`). Reconnect per the documented codes: `4009` → resume;
  `4006`/`4007`/`4900‑4913` → identify; `4914` (sandbox) / `4915` (banned) → stop.
- **Intents** (bitmask; only `GUILDS`/`PUBLIC_GUILD_MESSAGES`/`GUILD_MEMBERS` are default — the rest need
  platform approval, and an unauthorized bit makes the gateway reject Identify): **`GROUP_AND_C2C_EVENT
  (1<<25)`** → `C2C_MESSAGE_CREATE` (direct chat) / `GROUP_AT_MESSAGE_CREATE` (group @-mention) / `FRIEND_ADD` /
  `GROUP_ADD_ROBOT`…; **`INTERACTION (1<<26)`** → `INTERACTION_CREATE` (keyboard callbacks);
  `PUBLIC_GUILD_MESSAGES (1<<30)` / `DIRECT_MESSAGE (1<<12)` for channels.
- **Inbound → §3.2**: `C2C_MESSAGE_CREATE` / `GROUP_AT_MESSAGE_CREATE` / channel `AT_MESSAGE_CREATE`
  → `InboundMessage` (`id`, `author.{user_openid, union_openid, member_openid, member_role}`,
  `content`, `message_type` 0 text / 3 ark / 101 / 102 / 103 quote, `timestamp` RFC3339,
  `message_scene.ext` `msg_idx`/`ref_msg_idx`, `attachments[]`); `INTERACTION_CREATE` →
  `IncomingInteraction`.
- **Voice**: an inbound voice attachment (`content_type: voice`) carries **`voice_wav_url`** (WAV) and
  **`asr_refer_text`** — the platform's own ASR reference text — so, like WeCom (§5.1), QQ provides the
  transcript natively (no bridge-side ASR).
- **Outbound** (`msg_type` 0 text / 2 markdown / 6 typing / 7 rich media): `POST
  /v2/users/{user_openid}/messages` (direct chat) and `POST /v2/groups/{group_openid}/messages` (group). A
  **passive reply** carries the event `msg_id` (direct-chat window 60 min / ≤4 replies; group 5 min / ≤5) plus a
  **`msg_seq`** (the same `msg_id + msg_seq` is rejected → increment per reply); `event_id` replies to an
  event; **proactive** messages omit both (subject to per-Bot / per-relation QPS and daily caps, and the
  user can turn them off). **Markdown** goes in `markdown.content` (`msg_type=2`, then `content` must be
  empty); **buttons** in `keyboard` (rows→buttons, clicked via `INTERACTION_CREATE`); **quote** via
  `message_reference`. Rate: 100 QPS per endpoint.
- **Rich media** (`msg_type=7`): upload → `file_info`, then send `media.file_info`. Upload is **URL
  upload** (`POST /v2/users/{user_openid}/files` `{file_type, url}`) or the **multi-part** flow
  (`upload_prepare` → per-part `PUT` + `part_finish` → merge). `file_type`: 1 image (png/jpg), 2 video
  (mp4), 3 voice (silk), 4 file — soft limits 20/30/20/200 MB (over soft degrades to file), hard 200 MB.
  **Direct-chat and group upload endpoints are separate** (files do not cross scenes); `file_info` has a `ttl`.
- **Recall**: `DELETE /v2/users/{user_openid}/messages/{message_id}` (direct chat) or the group equivalent, within
  **2 minutes** → `ConnectorEvent(kind="recall")` (§8.6).
- **Identity**: the WS **READY** event carries `d.user.username` (the bot name) → `Connector.identity()`
  (§2.6), no config required (config still overrides).
- **Delivery**: direct chat always; group only when @-mentioned (`GROUP_AT_MESSAGE_CREATE` ⇒ `mention_only`);
  channel @-only. `direct_delivery: always`.
- **Streaming**: direct chat has `POST /v2/users/{user_openid}/stream_messages`, but it is **not used** — the stream is **append-only**, and the QQ client renders the streamed message as *"This message type is not supported for viewing yet"*, so a streamed turn is worse than a single message. QQ sets `progress_placeholder: false` (§6.1), so the bridge sends **no** `🤔 Thinking…` frame: a turn is a **single final message** (direct chat and group alike).

**§13.1 backfill items**: approved intents; group/channel streaming; received `msg_type` values; media size
limits; `asr_refer_text` reliability; `INTERACTION_CREATE` payload; active-message quotas; channel delivery.

### 5.4 WeChat personal (openclaw-weixin / iLink Bot)

Based on the **`iLink Bot` protocol** published by **`Tencent/openclaw-weixin`**
(`@tencent-weixin/openclaw-weixin` — the official Weixin channel plugin for the OpenClaw runtime;
a curated local mirror of its protocol lives at `docs/REF-WECHAT-ILINK-BOT.md`).
`wechatbot.dev` (`corespeed-io/wechatbot`) is a **third-party reimplementation** of the same protocol,
referenced only for its multi-language SDK notes — **not** the authority and **not** an official WeChat SDK.

> **Status: implemented; basic real-device verification done.** QR login, inbound text/image and outbound text were
> exercised against a real personal WeChat account. The remaining §13.1 items (outbound video/file, voice handling,
> typing, `-14` recovery, two-bot concurrency and the bare `login_via` command) are still pending device verification.

- **Login & transport**: **QR-code login per account** (credentials persisted per account), then one **long-poll**
  loop per account (`getUpdates` with its own `get_updates_buf` cursor — resumable), typing indicator (`sendTyping`),
  **multi-bot** (below); every media path is **AES-128-ECB**. **Single chat only** — the plugin hardcodes `ChatType: "direct"`
  (group routing is unimplemented). `item_list` carries text / image / voice / file / video (item types
  1–5, plus `tool_call_*` 11–12) and a **quote** (`ref_msg`, with a local quote cache and a selected
  substring). `message_state` is `0` new / `1` generating / `2` done.
- **Login UX (there is no app key to request)**: the credential is a **`bot_token` from a QR login** on the
  **personal account that will act as the bot** (use a spare account), stored per bot in SQLite. A sender listed
  in `login_via` sends the bare `/login wechat` in a **direct chat**, and the bridge replies with the QR **image**
  and polls (the QR is a login credential, so **never a group**). No name/id/key is typed. The token can go
  **stale** (server `errcode -14`; the reference plugin pauses the account for an hour), so re-login must be
  possible on demand through the same entry — **per bot**, without touching the others. There is no login CLI.
- No Markdown, no buttons, no editing → `Capabilities` fully degraded: text purification, cards become numbered options,
  streaming degrades to "one-shot send".
- **Compliance/stability (unverified — no official basis either way)**: `openclaw-weixin` is under Tencent's GitHub
  org and its backend is a Tencent domain (`ilinkai.weixin.qq.com`), so this is **not** an obvious "third-party hack";
  but there is also **no published policy** on automating a **personal** WeChat account this way. Treat permission and
  stability as **unknown** (not an established risk, nor an established allowance) and **use a spare account**.
- **Inbound voice**: the platform carries a **native transcript** (`voice_item.text`) — use it (like WeCom, §5.1);
  otherwise the raw attachment (no bridge-side ASR).
- **Capabilities (from the plugin source)**: `markdown=NONE` (a filter degrades it to text),
  `edit_message=False`, `native_stream=False` (block streaming is disabled — each reply is a new message),
  `buttons=False`, **`typing=True`**, **`groups=False`** (direct-only), media **in** = image/voice/file/video,
  media **out** = image/video/file (**no outbound voice**), **quote ✔** (`ref_msg` + a local quote cache, incl. a
  selected substring), **voice transcript ✔** (`voice_item.text`), and **tool-progress messages**
  (`tool_call_start`/`result`). Sends are gated by an **`allowFrom` allow-list** (default: the account owner only).
- **Inbound interaction**: no buttons → **no `IncomingInteraction`**; HITL uses "numbered options + text fallback" (§4.6).
- **Delivery semantics**: messages are visible to the logged-in account; **single chat only** (group routing is
  unimplemented — confirmed in the source); rate limits remain **pending**.
- **Integration shape**: like QQ (§5.3), a **thin client over the documented protocol** (no third-party SDK
  dependency): QR login, long-poll, AES-128-ECB, send/media. The reference is `Tencent/openclaw-weixin`'s backend
  protocol document.

**Multi-bot design**

> Scope: this only multiplies **direct-chat** bots on one bridge. Personal WeChat remains **direct-only**
> (`Capabilities.groups=false`; the reference plugin hardcodes `ChatType: "direct"`), so multi-bot does **not**
> add group routing. Login selects a bot from `login_via`; it is not a general admin check.

- **One bot = one connector instance.** `channels.wechat.bots[]` declares `id` (hidden, immutable route-key segment),
  `identity.display_name` (**required** — WeChat exposes no nickname or remark name), optional
  `identity.description`, `enabled` (run switch) and `login_via[] = {channel, user}`. Runtime state lives in
  SQLite (§3.6/§9): `wechat_accounts(slot, ilink_bot_id, token, base_url, user_id, bound_at, token_saved_at)`,
  `wechat_state(slot, cursor)`, `wechat_context_tokens(slot, peer_id, token)`; there is no credential JSON file.
  `id` becomes `Conversation.account`; `Conversation.key` is
  `wechat@<id>:…`, so routes, dedup, queues and sessions are isolated per bot. Each instance owns its `bot_token`,
  persisted `get_updates_buf` cursor, per-peer `context_token` cache and `ilink_bot_id`; one bot's expiry/reconnect
  never blocks another. A replayed poll after restart is safe because dedup is keyed by
  `Conversation.key + message_id` (§8.2).
- **Identity.** WeChat (iLink) exposes neither the bot nickname nor remark names (both are client-local), so every
  bot must configure `identity.display_name`; there is **no channel-level `channels.wechat.identity`** (it would
  duplicate the per-bot value). `description` is optional. The configured name is injected into the agent's
  `<bridge-context>` and does **not** change WeChat profile data.
- **Login selection.** `/login wechat` takes **no argument**: the bridge resolves the target bot from
  `(initiating channel, sender id)` in `login_via`. A bot may list multiple entries (e.g. WeCom + Feishu + QQ) so an
  operator can use their preferred connected channel; the QR is sent back to that direct chat. The same
  `(channel, user)` must map to at most one bot (otherwise the bare command is ambiguous and startup validation
  fails). At least one mapped channel must be enabled and (when `access.allow_users` is non-empty) at least one mapped
  user must be allowed inbound, since there is no CLI fallback. `login_via` is the login authorization; it does not
  require membership in `access.admins`.
- **Admission (no allowlist, no force).** On `confirmed`:
  - the bot has no binding → **bind** (first login is allowed for a mapped operator);
  - the `ilink_bot_id` equals the bot's binding → **re-login**;
  - a different id is already bound to this bot → **reject**; the operator must clear the bot's DB rows
    (`wechat_accounts`/`wechat_state`/`wechat_context_tokens`) with the bridge stopped before logging in a different
    account;
  - the id is bound to **another** bot → **reject** (two `getUpdates` loops on one account would split events).
  There is no `login.allow`, `allow_admin_new`, `--allow-new` or `--force`.
- **Runtime state.** `wechat_accounts` stores the binding **and** the token in one row; `wechat_state` stores the
  long-poll cursor; `wechat_context_tokens` stores per-peer reply tokens. `save_wechat_login` runs in one
  `BEGIN IMMEDIATE` transaction: it checks that the `ilink_bot_id` is not bound to another bot, rejects a different
  id on this bot, then writes the row. The DB file is 0600 (and must live in a private directory, not `/tmp`).
  Renaming `id` re-keys the bot (old routes/binding stay under the old key); `identity.display_name` can be changed
  without touching routes. Disabling/removing a bot does not delete its rows; re-enabling the same `id` resumes
  them. A one-time startup migration imports the old `~/.tether/wechat/<id>.json` + `.state.json` and deletes them.
- **Concurrency.** At most one pending QR login **per bot**: a second `/login wechat` for the same bot (from any
  channel/user) is refused while the first is polling. Different bots may log in in parallel.
  Two people scanning the **same** QR is a server-side race: the first `confirmed` wins; the bridge processes only
  that one and the QR is consumed.
- **Activation.** An in-chat `/login` is the **only** login entry point and applies the new token immediately: for
  an `enabled: true` bot it restarts only that bot's long-poll; for a disabled bot it stores the token but does not
  start it (pre-provisioning). There is no CLI login/unbind; changing a bound account requires stopping the bridge,
  clearing the bot's rows, then starting and using `/login`.
- **Config reload.** `bots[].identity` and `login_via` are hot-applicable; adding/removing bots or changing
  `enabled` builds a different connector set and still needs a restart.
- **Startup / failure isolation.** A bot that was never bound starts in `unbound`; one whose token is missing/stale
  despite a binding record starts in `login_required` (the channel and other bots keep running). `/healthz`, `/status`
  and connector metrics are per instance (`wechat@<id>`). A runtime `errcode -14` stops **only that bot's** long-poll,
  marks it `login_required` and raises an alert. Already-running Turns are not interrupted: outbound sends for that
  bot are skipped (logged) while it is down, and the conversation is reconciled after re-login (§8.3). Transient
  transport/`ret` errors back off exponentially **per bot** (with jitter, reset after a successful poll); only `-14`
  is terminal until re-login.
- **Sending.** The instance is selected by `conv.account`, so a reply always uses the token of the bot that received
  the message; `context_token`s are cached **per bot and peer** (persisted next to that bot's credentials), never
  shared across bots.
- **Project isolation.** `projects.mode: shared` also means the bots share one working directory. If they must not
  read each other's files, use `projects.mode: isolated`: leases are per `Conversation`, so the key's bot segment
  also separates the views (§2.8).
- **Observability.** `/status` lists each bot's state: `unbound`, `up`, `login_required`, or `disabled`; a group reply
  still redacts agentd/session details (unchanged, §6.6). `/healthz` aggregates: `ok` only when **every** enabled
  connector instance is `up` (WeChat: every enabled bot), `degraded` when at least one is `up`, `down` when none is.

### 5.5 New platform checklist (extensibility acceptance)

Adding a new platform only requires:

1. `connectors/<name>/connector.py` implementing `IMConnector` (connection/send-receive/media/card).
2. `connectors/<name>/capabilities.py` declaring capabilities.
3. If a special Markdown form is needed, add a `render/profiles/<name>.py` (otherwise reuse the default profile).
4. `pyproject.toml` adds an optional extra depending on that platform SDK.
5. Register into the `connector registry` (entry point or explicit table).

Acceptance is governed by the feature spec `docs/IM-CONNECTOR-SPEC.md`: a new connector must cover every **MUST** axis, every platform-supported **SHOULD** axis, and fill the capability matrix after §13.1 device verification.

Core engine zero changes.

---

## 6. User Experience Design (Focus I)

### 6.1 Streaming Strategy (automatically selected by capability)

When `streaming.mode: auto`, the decision is made based on `Capabilities`:

| Capability | Strategy |
|---|---|
| `native_stream` (WeCom) | Use the platform streaming API to update the same message until `finish` |
| `edit_message` (Feishu card) | Create a message/card and patch it on the throttling cycle |
| Only `typing` + not editable | Send a typing status, and send **all at once** after the turn ends |
| Cannot native_stream/edit (WeChat personal) | Send → end; use only typing (if supported) |

### 6.2 Throttling and Aggregation `StreamingController`

**Premise**: IM's "streaming" is not sending deltas, but **repeatedly updating the same message (sending a full snapshot)** — WeCom `reply_stream`
passes the full content each time, and Feishu card patch replaces the content. So throttling = controlling **the frequency and merging of snapshot updates**.

**Algorithm** (one controller per route: trailing-edge + drop-if-busy + boundary/final flush):

- `buf` accumulates all received deltas; each frame sends only the **current full snapshot** (not an increment).
- **Minimum interval** `streaming.min_interval_ms` (default 700ms): two updates are at least this far apart; multiple
  deltas within the interval are merged into one.
- **drop-if-busy**: when the previous update is still in flight, do not queue and do not run concurrently; just set `dirty`, and send one more frame after it returns ⇒ the send
  rate is naturally ≤ `1/interval`, so nothing piles up on slow networks.
- **Early boundary flush** (`streaming.boundary_flush`): paragraph/sentence/code-block boundaries (`\n\n`, period, ``` closing)
  can be sent immediately, giving a more natural feel.
- **Final flush**: on `text.ended` / `session.status=idle` / error / interruption, cancel the timer and send the final snapshot
  (`finish=true`).
- **Adaptive backoff**: on a 429 / rate limit hit → interval ×`streaming.rate_limit_backoff` (cap e.g. 5s); revert after consecutive successes.
- **Single snapshot**: the text stream and the reasoning stream **share the same snapshot** (reasoning block + body), updating together in one frame, avoiding two
  sends in the same tick.
- **Non-editable channels** (QQ/WeChat personal) do not stream: they send only an initial placeholder frame + the final frame.

```python
class StreamingController:
    def push(self, delta: str):
        self.buf += delta
        self.dirty = True
        if self.timer is None:  # trailing-edge
            self.timer = schedule(max(0, self.interval - (now - self.last)), self._flush)

    async def _flush(self):
        self.timer = None
        if self.inflight or not self.dirty:
            return  # drop-if-busy
        self.dirty = False
        self.inflight = True
        try:
            await self.connector.update(self.ref, self.render(self.buf))  # full snapshot
            self.last = now
        finally:
            self.inflight = False
        if self.dirty:
            self.timer = schedule(self.interval, self._flush)  # make-up send
```

- Silent window of a long turn: when there is no new delta for `streaming.idle_progress_ms` (e.g. 2s) and the turn has not ended → send a progress hint
  (e.g. "running `read`…"), so the user does not think it is stuck.
- The per-**snapshot** limit is `streaming.max_live_chars`; once reached, chunking begins (§6.5), and each final message is still bound by
  `Capabilities.max_text_chars`.

### 6.3 Canonical Carrier and Outbound Plan

- Canonical carrier = `RichDoc`: **Markdown** (`markdown`) + reasoning (`reasoning`) + usage (`usage`) + media
  (`media`) + interaction (`interactive`) (§3.5).
- `Renderer` produces `OutboundPlan.segments`: text segments / media segments / card segments sent in order.
- The output of one turn may be split into multiple messages (see §6.5), but the order and the reply relationship must be preserved.

### 6.4 Markdown Normalization and Degradation

Parse into a token stream with `markdown-it-py`, then degrade level by level according to `MarkdownLevel`:

| Element | RICH | STANDARD | BASIC | NONE |
|---|---|---|---|---|
| Heading | `#` heading | `**bold**` on its own line | bold | uppercase/prefix |
| Table | as-is | convert to monospace text (aligned columns) | convert to a "column: value" list | plain text |
| Code block | ``` code block | ``` code block | ``` or `inline` | indented plain text |
| List | as-is | as-is | `-`/`1.` as-is or plain text | `-`/number |
| Quote | `>` | `>` | wrapped in "..." | none |
| Link | `[text](url)` | as-is | as-is | `text (url)` |
| Image | standalone image message | standalone image message | standalone image message | send image after download/give a link |
| Inline formatting | as-is | as-is | as-is | removed |

Key points:

- **Images are generally not inlined in Markdown** (most IMs cannot render remote images); they are uniformly extracted into **standalone media segments**.
- **Tables** are the most common degradation point: on non-RICH channels they are converted to aligned plain text to avoid garbling.
- Code blocks must be closed and must not cross the IM's message length limit.
- All degradation performs only "information-preserving" transformations and deletes no content.

### 6.5 Long Text / Long Card Chunking

- The per-message limit is `Capabilities.max_text_chars` (e.g. 4000/4096). When exceeded, split at **semantic boundaries**:
  paragraphs first → code-block boundaries → sentences → hard split, and add a `(1/3)` sequence number.
- WeCom `reply_stream`'s final frame carries `msg_item` media; if the total length exceeds the limit, stream the body first, then send the media message afterward.
- Chunks preserve the reply relationship to avoid cross-thread confusion.

### 6.6 Interactive Controls and Commands

- **HITL card**: see §4.6.
- **Commands** (prefix configurable via `commands.prefix`, default `/`) are parsed and handled **locally** by the bridge, never forwarded to the model:
  - `/stop` — cancel the currently executing Turn (`POST …/interrupt` + reject pending permissions).
  - `/new` — start a fresh agent session for the conversation (interrupt the running turn, drop queued turns, delete and recreate the
    agentd session; the project/view is untouched). **Admin-only** (configured admins).
  - `/whoami` — reply with the sender's platform id (so an operator can discover the id to add as admin).
  - `/status` — reply with a read-only snapshot (session/agent/model, context usage, project mode + working dir, agentd base + **version/pid**
    via `GET /api/info`, each connector instance's transport state — `connectors: wecom=up feishu=up wechat@assistant=up`, turn state,
    queued turns, pending interactions, uptime); **redacted by conversation type** (a group hides the agentd details, working directory and
    connector states and shortens the session id). If agentd is unreachable the agentd line says `(unreachable)`.
  - `/send <path>` — deliver one file to this conversation on demand. The path is joined to the project directory when relative, then
    `resolve()`d and checked against `media.outbound.patterns` (§7.3); a missing, too-large or **disallowed** path is reported, never
    sent. Open to any participant — the `patterns` policy is the gate.
  - `/config [--all]` — show configuration for an operator. By default, just the **agentd server this conversation is using**
    (`GET /api/config?section=servers&server=<name>` + `GET /api/info`); `--all` adds the bridge's own (redacted) config and the full
    agentd config. **Admins only**, and **direct chat only**. The bridge's `Config` carries resolved secrets, so it is **redacted**;
    agentd's config is already redacted.
  - `/login wechat` — start a QR login for the WeChat bot mapped to this sender by `login_via` (§5.4). It takes **no
    argument**: the bridge resolves `(initiating channel, sender id)` → bot and sends the QR **image** back to this direct
    chat. **Direct chat only** (the QR is a credential — never in a group). `login_via` is the login authorization, not
    `access.admins`. A second request for the same bot while one is polling is refused. If the bot is offline, use another
    mapped channel or the CLI.
  - `/help` — list the commands (name, usage, description).
- **Matching**: a message is a command only when, after dropping any leading `@` mention and surrounding whitespace, it is exactly
  `<prefix><name>` (case-insensitively). A command that declares an argument (`/send <path>`) additionally accepts trailing text, while
  an argument-less one does not: `/stop` is a command but `/stop now` and `/status of the build` are **not** — they are forwarded to
  the model as ordinary messages, so natural language that merely starts with a command word is never hijacked.
- **Escaping**: to send a literal command as text, **double the prefix** — `//help` is delivered to the model as `/help`. Only a doubled
  prefix followed by a real command is collapsed; `// TODO`, `//server/share`, `//help me` are forwarded untouched.
- **Authorization**: `/stop` in a group defaults to **only that Turn's initiator** (`command_scope: initiator`, configurable to
  `admins`); `/new` is admin-only (configured admins); `/config` and `/login` are admin-only **and** refused outside a direct chat;
  `/whoami` / `/status` / `/help` / `/send` are open to anyone (for `/send` the `patterns` policy is the real gate). **Admins are a superset** — a
  configured admin may always run a command. Every terminal outcome (unauthorized, idle, no-op, failure) replies with a short readable
  notice; a command never fails silently.
- In a group chat where the platform only delivers @ messages, a command naturally also requires an @ trigger (see §2.5).
- **No Conversation lifecycle commands**: there is no `/reset` / `/compact` / `/agent` / `/model` — in IM, "one Conversation is one agent
  session"; context growth is left to agentd's automatic compaction; switching agent/model is **operations** work handled through
  deployment configuration, not switched in the chat.

### 6.7 Runtime Status and Usage Display

**Goal**: give a real-time feel of "reasoning / progress / usage" like chat, but restrained for group chats (rate limits, screen flooding, CoT leakage).

**Within a Turn**:
- On receiving a message, immediately reply with a placeholder "🤔 Thinking…" (or typing/👀, depending on capability) — to avoid a feeling of waiting.
- Tool execution: when `show_tools: true`, merge consecutive calls into a lightweight line "🔧 Using `<tool>`", without flooding the screen.
- Retry: `session.status.retry` → "Model busy, retrying (N)".
- Compaction: `compaction.started/ended` → a transient status line in the streamed message (replaces "Thinking…"),
  e.g. "📝 Summarizing earlier messages…", not a standalone notice.
- Long silence: no output for more than `idle_progress_ms` → progress hint (see §6.2).

**Reasoning process (`streaming.show_reasoning`, default `false`)**:
- Source: `session.next.reasoning.started/delta/ended` (delta is **live-only** and cannot be replayed after a disconnect).
- Form `streaming.reasoning_style`: `collapsible` (default; Feishu card collapsible panel; WeCom first sends a refreshable
  "thinking" message, then freezes/collapses it after it ends) / `separate` (a standalone "thinking" message, collapsed after it ends) / `inline`.
- **Throttling is the same as §6.2**; **off by default for group chats** (rate limits + discourage exposing the raw chain of thought); one-on-one chats may be relaxed to direct display.

**Usage/context (`streaming.show_usage`, default `true`)**:
- Source: `session.next.step.ended`'s `tokens{input,output,reasoning,cache}` and `cost`; context ≈
  the latest step's `tokens.input` compared against the context window reported by `GET /api/model`
  (`contextLimit`; the `model.context_limit` setting in §9 is an optional override, see §19).
- At the end of a Turn, append **one line** at the end: `📊 context 12.3k/128k (10%) · this turn in 1.2k/out 456 · $0.003`.
- In a group Conversation, usage is the **cumulative total of the whole Conversation** (not of an individual).

**Channel feasibility**:

| Capability | WeCom | Feishu | QQ | WeChat personal |
|---|---|---|---|---|
| Usage line (append one line at the end) | ✔ | ✔ | ✔ | ✔ |
| Live refresh of the same message | ✔ `reply_stream` | ✔ card patch | ✖ | ✖ |
| Live reasoning process | ✔ (throttled) | ✔ | only a "Thinking…" placeholder | placeholder only |

**Channel degradation** (QQ/WeChat personal, which do not support refresh):
```
you  @bot …
bot  🤔 Thinking…                       ← placeholder only, cannot update
bot  <final answer + 📊 usage line>           ← sent all at once after it ends; does not show the reasoning process
```
- End: clear typing, and send a `✅` emoji when necessary.

### 6.8 Group Chat Etiquette (Multi-user)

(For the semantic definition see §2.5; here are the experience-oriented details.)

- Parse and **strip** the @ mention of the bot from `mentions`, to avoid treating "@bot" as part of the prompt; **other members**
  who are @-mentioned are preserved as `@{name}` according to configuration, to help the agent understand the reference.
- **Make clear "who is being answered"**: when replying, @ the initiator (if capability allows) or quote their message; this matters especially when multiple users ask in succession.
- **No cross-user steer** (§2.5(2)): B's messages are not injected into A's Turn; when the queue backs up, hint "there are N more ahead".
- **Permission/command boundaries**: by default only the initiator can click the HITL card (`group.hitl_scope: initiator`); the `/stop`
  command is by default limited to that Turn's **initiator** (`group.command_scope: initiator`; configurable to `admins`), see §6.6.
- **Speaker-tag anti-forgery**: the `[{name}]:` tag injected into a group shared Conversation is generated by the bridge, which also cleans up forged
  prefixes of the same kind in the body, to prevent users from impersonating others' instructions.

---

## 7. Files and Media (Focus II)

### 7.1 Unified Media Pipeline

```
inbound:  Connector.download(att) ──► MediaBytes ──► MediaIngest(§4.4) ──► prompt.files[]
outbound: the file part of event/message ──► MediaCollector(§4.5) ──► convert ──► Connector.upload + send
```

- Media type normalization: `image / audio / video / file` (voice is normalized to audio).
- **Capability intersection**: inbound = `Connector.media_in` (what the platform can provide) ∩ the target model's `input` (what the model can receive);
  outbound = `Connector.media_out` (what the platform can send) ∩ the media types produced by the agent.
- **When a capability is missing on either side**: degrade gracefully (convert to a link/filename/spool path), never silently drop; inbound loss is also notified by
  the `session.next.attachment.omitted` event.

### 7.2 Inbound (IM → Agent)

**Tether owns only the connector side**: `Connector.download(att)`, file-name resolution, a **pre-download size guard**
(`media.max_attachment_bytes` — skip an attachment the platform declares oversized *before* fetching it), and a download-failure
notice.

The **delivery decision — inline / provider `file` / url / downsample / spool, and the size ceiling — is owned by agentd**
(`servers[].media`; go-agent-sdk `DESIGN-MEDIA` §4.12). So Tether hands **every** attachment over as a **byte-backed inline file
part** (`{ uri: "data:<mime>;base64,…", mime, name }`) with **no `source`**, and agentd applies its policy uniformly. Tether no
longer decides inline-vs-upload, no longer uploads to the provider (`POST /api/session/{id}/file` is unused), and no longer
downsamples or spools. This also removes the "double policy" (two downsample/upload stacks) and the earlier trap where a spooled
image was effectively invisible to the agent (a binary can't be shown through `read`).

- Make `mime` as precise as possible (as given by the platform or sniffed by extension/magic); keep `name`.
- When agentd omits an attachment it emits `session.next.attachment.omitted` (`reason` + `detail`); the bridge **presents it** (e.g.
  ``⚠️ `img.png` was not sent to the model: it exceeds the size limit — limit N bytes``).
- Consequence: with agentd's `media:` unset, behavior degrades to inline-first (agentd unwraps the data URL and inlines); the model
  still sees small media.

### 7.3 Outbound (Agent → IM)

See §4.5. Core points:

- Send only media **explicitly produced by the agent** (tool file parts); by default do not send all changed files.
- **Outbound file policy** (`media.outbound.auto_files` / `patterns`; see the companion **`docs/DESIGN-OUTBOUND-FILES.md`**): path-based files the tools name
  (`write`/`edit`/`apply_patch` / `outputPaths`) are **not** auto-forwarded by default (`auto_files: false`) and, when they are, must match an ordered,
  default-deny glob allow-list (`patterns`) matched against the file's **resolved absolute path**. A disallowed candidate is skipped and logged
  (`media_outbound_blocked`); only an explicit **`/send <path>`** (§6.6) reports a refusal to the user (by file name only) — an auto-forwarded file is silent. `/send` reuses the
  same policy; inline file parts (a tool result that already carries bytes) are explicit media and remain unaffected.
- `file` (a provider reference) cannot be downloaded directly → by default send an explanation; a provider downloader can optionally be configured.
- Image exceeds the IM limit: compress/scale with Pillow; video/audio over the limit: reject and give a link (optional ffmpeg transcoding).
- Attach a human-readable description to each piece of media when possible.

### 7.4 Format / Size / Transcoding Strategy

| Item | Strategy |
|---|---|
| Image | Keep the original; compress when over the limit (JPEG/WebP); transparent PNG depends on channel support |
| Audio | Prefer the platform-native format (e.g. amr/silk/mp3); give a link if unsupported |
| Video | Upload directly; no transcoding when over the limit (unless ffmpeg is configured) |
| Text file | Send as a file; if the content is short and the channel supports it, an inline code block is allowed |
| MIME sniffing | Prefer platform metadata, then `filetype`/extension |

> **Deferred — do NOT implement without an explicit instruction.** Per-type platform size limits (e.g. WeCom image 10MB / file 20MB / voice 2MB / video 10MB) are **not** enforced proactively. They are not device-verified (§13.1), and the existing send-failure **link fallback** (§7.3) already degrades a platform rejection gracefully. Add a per-kind `max_bytes` guard (compress images to the bound first, otherwise fall back to a text link) only when explicitly requested **and** after the limits are confirmed on a real device.

### 7.5 Storage and Lifecycle

- The spool directory is by default **inside the working directory** (`<working_dir>/.tether/spool`), and filenames are `<sha256 first 8>_<safe_name>`.
- Inbound temporary files are cleaned up according to a **TTL (counted from creation, fairly long by default and configurable)**, and are guaranteed to be **readable within the current Conversation** (the spool path
  is written into the prompt for the agent to `read`, and cleaning up too early would make the read fail); a longer retention period also helps replay/debugging.
- The IM asset handle for outbound uploads (`MediaHandle`) is discarded after use and is not cached long-term.
- **Dedup cache (optional)**: provider uploads / IM assets can be reused via a short-term cache keyed by **content hash** (the same file sent multiple times is uploaded
  only once); it has an expiry and expires together with the media TTL.
- Local disk is not used as a cryptographic boundary; sensitive media follows §10.

### 7.6 Media Security

- **Path traversal**: spool filenames are strictly sanitized; `..`/absolute paths/separator injection are forbidden.
- **SSRF**: when the bridge fetches an outbound `url` source, restrict the protocol to http(s), guard against private-network/DNS rebinding, and
  limit size and timeout (optional switch; "bridge-proxied fetch" is off by default).
- **Size limit**: both inbound download and outbound fetch have `max_bytes` (default e.g. 50MB); over the limit they are rejected with a notice.
- **Content type**: do not trust the MIME declared by the platform; sniff when necessary; do not send executable files outbound (configurable extension blacklist).

### 7.7 Download/Upload Capabilities of Each IM (preliminary; `pending integration testing` items backfilled per §13.1)

| Platform | Download (IM→bridge) | Upload (bridge→IM) | Notes |
|---|---|---|---|
| WeCom intelligent bot | ✔ `download_file(url, aes_key)` (built-in AES-256-CBC decryption) | ✔ asset **chunked upload** (init/chunk/finish) + image/file/voice/video messages | aeskey is independent per media; the chunked flow is **pending integration testing** |
| Feishu | ✔ message resource download API (requires auth, `image_key`/`file_key`) | ✔ `MediaService.upload_image` / file upload | goes through `im/v1/...`, requires a permission scope; fields **pending integration testing** |
| QQ (api-v2) | ✔ the event's `attachments[].url` (+ `voice_wav_url`, `asr_refer_text`) | ✔ `.../files` upload (URL or multi-part) → `file_info` → send `msg_type=7`; direct-chat/group endpoints separate | `file_type`/size limits documented (soft 20/30/20/200 MB; hard 200 MB) |
| WeChat personal | △ the event gives a media URL; the bridge fetches it | ✔ `send` / media send | personal-account automation; stability/compliance **unverified** |

- All four platforms provide both "download + upload", in different forms: WeCom/Feishu have official methods (including decryption/auth), while QQ/WeChat personal
  are mostly "given a URL to fetch yourself + a rich media upload interface".
- The differences are **encapsulated** by `IMConnector.download` / `IMConnector.upload` (§3.1), and the core layer is unaware of them.
- **Do not confuse**: the `fileId` of a `file` source belongs to the **model provider** (§4.4's ②), while sending media outbound uses an **IM asset handle** (③).
- **Download security**: prefer the SDK's built-in methods; when fetching yourself, apply SSRF/size/timeout protection (§7.6).

---

## 8. Reliability and Concurrency

### 8.1 Serial per Conversation, Concurrent Across Conversations

- One Route → one Agent Session; the SDK is naturally serial for the same session, so the bridge needs no extra lock.
- **Accounts are separate Routes** (`Conversation.key` includes `account`), so their turns run concurrently and never
  share a session; an account-level outage or re-login does not interrupt another account's turns.
- Turns of different Routes are processed concurrently (asyncio tasks).
- Two consecutive messages on the same Route: `queue` by default (the second is queued and executed in order on the SDK side).
- **One-on-one chat**: `sessions.busy_delivery: steer` can be configured (inject supplementary info from the same user into the current Turn).
- **Group chat multi-user** (§2.5(2)): `group.cross_user_delivery: queue` by default — **no cross-user steer**,
  otherwise B's messages would pollute A's Turn. Within a group Route, all users' messages are queued FIFO;
  steer only happens when it is `steer_same_user` and the sender equals `active_turn_sender`.
- `Route.queue_depth` is a **bridge-side measure** (the number of prompts submitted to the server whose Turn has not ended; the server's internal
  queue is not visible), used to give the "there are N more ahead" hint.

### 8.2 Idempotency and Deduplication

- **Inbound dedup**: deduplicate by `(Conversation.key, message_id)` in the `dedup.ttl_s` (§9) cache (platform redelivery) — use the Conversation key rather than
  only `channel`, to avoid message-id collisions across Conversations.
- **Prompt idempotency**: set `id` to `f"{Conversation.key}:{message_id}"`; agentd silently
  deduplicates repeated `id`s, avoiding a retry causing a second Turn.
- **Card callback dedup**: the button value carries `rid`, making repeated clicks idempotent (after one successful reply, subsequent ones are ignored).

### 8.3 Reconnection, SSE Resumption, State Recovery

- The Connector layer handles reconnection to the IM platform (most SDKs have built-in exponential backoff).
- AgentClient's SSE: reconnect with exponential backoff after a disconnect; on reconnect perform **reconciliation**:
  1. `GET /api/session/active` → find the Conversations still running;
  2. For each active Route: fetch the final text and tool media via `GET /api/session/{sid}/message`, and resend when necessary;
  3. **Finish half-done work**: if that route's streaming message stopped midway, send it a `finish` snapshot with the final text from step 2;
  4. `GET /api/permission` / `GET /api/question` → restore pending HITL.
- SSE overflow (`event: error` + `subscriber_overflow`) → log it and run the reconciliation flow.
- **Session recovery (lost agentd state)**: the IM↔session mapping is persisted by the bridge (`routes`), keyed by `Conversation.key`; agentd holds only session ids. If agentd is restarted with a **fresh state directory**, a persisted `session_id` no longer exists. On the **first use of a loaded route** (`sessions.validate_session`), the bridge verifies it with `GET /api/session/{id}` and, on `not_found`, creates a new session for the same `Conversation.key` and updates the route (re-injecting identity). A `not_found` on `prompt` is also recovered reactively, covering a session lost mid-run. This keeps a conversation working instead of failing permanently.
- **Stale-turn watchdog (`sessions.turn_watchdog_s`)**: a Turn ends **only** on the live `session.status idle` event, and the global SSE has **no replay** — so a single missed idle (a reconnect gap, an agentd restart, or a second bridge instance taking the connection) would leave the Turn "active" and **block that conversation's queue forever**. Every N seconds the bridge cross-checks each active Turn against `GET /api/session/active` and, for any whose session is **no longer running** (after a short grace period, so a just-started Turn is not raced), finishes it — flushing the partial snapshot and draining the queue. `0` disables it.
- **Not planned**: per-session `?after=` event replay and explicit `subscriber_overflow` protocol handling beyond "log + reconnect + reconcile". The design uses the global stream + reconciliation (§4.3 / D14), which already recovers the final state and pending interactions; per-session replay would only smooth streaming across a reconnect gap (a UX nicety, not correctness), and overflow needs a slow/overloaded subscriber — neither occurs at this single-instance scale.

### 8.4 Backpressure and Rate Limiting

- One token bucket per Conversation, driven by `Capabilities.rate_limit_per_min` (unset = no token bucket). Streaming channels are instead bounded by the streaming controller (§6.2); discrete-send channels (e.g. QQ) use the bucket.
- The send queue is bounded; send throttling and backpressure are implemented by §6.2's drop-if-busy (keep only the latest snapshot, keep the final frame), never
  blocking event consumption.
- In the event loop shared by multiple Connectors, any blocking call (the SDK's internal HTTP) should be executed in a thread pool or native async
  to avoid dragging down event consumption.
- **Not planned**: adaptive (auto-tuning) rate limiting. The per-Conversation token bucket (static `Capabilities.rate_limit_per_min` / the local cap) plus the streaming backoff already prevent exceeding platform caps; auto-tuning only pays off under high-volume or multi-user fan-out, and would need the real per-platform caps (§13.1) first.

### 8.5 Graceful Shutdown

- On receiving SIGINT/SIGTERM: stop accepting new messages → for in-progress Turns, **by default leave them running on agentd** (stop streaming only) so a restart can resume them; with `sessions.interrupt_on_shutdown: true` instead interrupt and reject their pending permissions
  → flush unsent final messages (only in interrupt mode) → close the SSE and Connector connections → flush `Route` state not yet persisted to disk. A parked interaction is **not** consumed by default, so clicking its card after a restart still works (the resumed turn is re-attached).
- Decoupled from agentd's lifecycle: the bridge **does not fork/manage** agentd processes; isolated instances are created and reclaimed by
  agentd's control API (the bridge calls through `ProjectProvider`, §3.7); agentd shuts down gracefully on its own
  (`docs/DESIGN-HTTP.md` §12.5).

### 8.6 Message Recall (best-effort, platform-dependent)

Recalling/withdrawing a message is **not** a normal inbound item, and whether the bridge learns about it is entirely up to the platform:

- **Where the platform emits a recall event** (e.g. Feishu `im.message.recalled_v1`), the Connector maps it to
  `ConnectorEvent(kind="recall")` carrying the recalled `message_id`. The core then resolves the prompt id
  `f"{Conversation.key}:{message_id}"` (§8.2) and:
  - Turn still **queued** (not started) → drop it from the queue;
  - Turn **in flight** → best-effort `POST /api/session/{sid}/interrupt` (policy-configurable; default interrupt);
  - Turn **already answered** → no-op (a reply already sent cannot be retracted on most platforms — no "unsend" is attempted).
- **Where the platform emits no recall event** — notably the WeCom smart-robot long connection (its callback only delivers
  `message.text/image/mixed/voice/file` plus `enter_chat`/`template_card_event`/`feedback_event`) — recalling a message is a
  **no-op**: the bridge never sees it, so an in-flight turn keeps running and any reply already produced stands.

Rationale: recall is inherently best-effort; the bridge cannot delete its own outbound messages, so it only cancels work that has not yet been committed.

---

## 9. Configuration

Use `pydantic-settings` + YAML (`config.yaml`; `config.example.yaml` is provided with the repository).
Secrets are injected only from environment variables / `.env`, and **are not written in plaintext into YAML** (unlike `DESIGN-HTTP.md`'s "no env, secrets only in files":
here it is a Python host, adopting 12-factor env injection, and YAML holds only non-secret configuration).

```yaml
reload: false                         # hot-apply group/access/permissions/commands/identity/sessions/media + WeChat login policy, per-account login/identity (§5.4)

server:
  base_url: http://127.0.0.1:8787
  token: ${AGENTSERVE_TOKEN:-}       # ${VAR} / ${VAR:-default} expanded from the environment
  request_timeout_s: 30
  sse_reconnect_ms: 1000
  working_directory: null             # the base's working dir (for the media spool path); pool entries carry their own
  # Multiple backends (optional): used when projects.mode=shared (round-robin); one entry = one base
  pool: []                            # [{name, base_url, token, working_directory, default_agent}]

agent:
  default_agent: null                 # optional override; unset = first agent exposed by GET /api/agent (agentd's default)
  default_model: null                 # optional override; unset = agentd defaultModel (discovered, not restated)

model:
  context_limit: null                 # optional override; by default the window comes from GET /api/model (`contextLimit`)

# Project isolation (§2.8 / §2.9)
projects:
  mode: shared                        # shared | isolated (§2.8)
  isolation: worktree                 # mode=isolated only: none | copy | worktree | overlay
  base_dir: /var/lib/tether/workspaces # mode=isolated: parent for views + per-instance roots
  ttl_s: 3600                         # idle lease reclamation (mode=isolated)
  max_leases: 32                      # concurrent lease limit (disk/memory protection)
  git_base_ref: HEAD                  # worktree starting point (detached)
  cow:
    mode: auto                        # auto | reflink | clonefile (overlay)
    base_readonly: true
  # mode=isolated via agentd's control API (§2.8 / §2.9)
  control_url: null                   # e.g. http://127.0.0.1:9090
  control_token: null                 # bearer for the control API (optional on loopback)
  source_directory: null              # the project to derive views from (absolute)
  inbound_permissions: []             # mode=isolated: tool policy for the instance ([] = agentd read-only default)
  sandbox: null                       # mode=isolated: OS command sandbox, e.g. {process: seatbelt|bwrap, failurePolicy: fail-closed}

sessions:
  idle_reset_s: 0                     # when >0, automatically reset the Conversation when idle
  busy_delivery: queue                # queue | steer — when supplementary messages arrive while the same user's Turn is running (§8.1)
  max_active_routes: 1000
  validate_session: true              # on the first message after a restart, verify a loaded route's session still exists; recreate it if gone (§8.3)
  interrupt_on_shutdown: false        # false = leave in-progress turns/parked interactions to agentd (restart-resumable, §8.5)
  turn_watchdog_s: 30                 # cross-check active turns vs agentd and finish stale ones (§8.3); 0 disables

dedup:
  ttl_s: 600                          # TTL of the inbound message / card callback dedup cache (§8.2)

group:                                # group chat multi-user semantics (§2.5)
  inject_speaker: true                # inject the "[name]: " speaker tag in a group shared Conversation
  speaker_format: "[{name}]: {text}"
  mention_others: true                # keep other @-mentioned members as @{name}
  reply_with_mention: true            # @ the initiator when replying
  cross_user_delivery: queue          # queue | steer_same_user
  admins: []                          # allowlist of group admin user ids (platforms mostly do not provide roles, §2.5(3))
  hitl_scope: initiator               # initiator | participants | admins (admins = the list above)
  command_scope: initiator            # initiator | admins — who may execute /stop (§6.6)

# Bot identity synchronization (§2.6 / §4.8)
identity:
  inject: on_change                   # once | always | on_change
  source: im                          # im (IM profile takes priority) | agent | config
  display_name: null                  # global default; a channel's own identity overrides it
  description: null                   # global default; a channel's own identity overrides it
  warn_on_mismatch: true              # warn when the IM profile and the agent description disagree
  sync_participants: false            # whether to also inject group members (privacy/size)
  preamble_tag: bridge-context        # context wrapping tag (for anti-forgery cleaning)

streaming:
  mode: auto                          # auto|native|edit|chunk|final
  min_interval_ms: 700                # minimum interval between two snapshot updates (§6.2)
  idle_progress_ms: 2000              # how long to stay silent before sending a progress hint
  boundary_flush: true                # flush early at paragraph/code-block boundaries
  max_live_chars: 4000                # per-snapshot limit (chunk when exceeded, §6.5)
  rate_limit_backoff: 2.0             # interval multiplier under rate limiting (§6.2)
  show_tools: true
  show_reasoning: false               # off by default for group chats (rate limits + discourage exposing the chain of thought)
  reasoning_style: collapsible        # collapsible | separate | inline
  show_usage: true                    # append one line of "context / this turn's tokens / cost" at the end
  max_chars_override: null            # override max_text_chars from Capabilities

media:
  max_bytes: 52428800                 # outbound size cap (path files / /send / url fetch, §7.6)
  max_attachment_bytes: 26214400      # connector guard: skip an oversized declared attachment before download (§7.2)
  fetch_url_outbound: false           # whether to allow the bridge to proxy-fetch url sources (includes SSRF protection)
  outbound:                           # outbound file/media policy (see docs/DESIGN-OUTBOUND-FILES.md)
    sources: [tool_media]             # tool_media | changed_files
    image_max_bytes: 10485760
    auto_files: false                 # auto-forward files the agent writes/edits (off)
    patterns: []                      # default-deny glob allow-list; e.g. ["{working_dir}/**", "!**/.env"]

permissions:
  # How *Tether* handles the agent's "allow tool? once|always|reject" ask, per
  # action (this is the bridge's answer on the user's behalf, not the user's):
  #   ask=forward to the user; once/always/reject=auto-answer on their behalf.
  # The agent asks on every call, so `once` auto-answers "allow once" each time.
  auto:                               # action -> once|always|reject|ask
    read: once
    glob: once
    grep: once
    webfetch: once
    bash: once
    write: once
    edit: once
    apply_patch: once
  default: once
  timeout_s: 300
  fallback: reject                    # reject|allow
  poll_interval_s: 30                 # HITL fallback polling (§4.3)

commands:
  prefix: "/"                         # command prefix (§6.6)

access:                               # inbound allowlist (§10.1)
  allow_users: []                     # allowed user ids (empty = unrestricted)
  allow_groups: []                    # allowed group ids (empty = unrestricted)
  admins:                             # per-channel/bot admin lists
    wecom: null                       # null = fall back to group.admins; [] = no admins
    feishu: null
    qq: null
    wechat: {}                        # bot id -> user ids

channels:
  wecom:
    enabled: true
    bot_id: ${WECOM_BOT_ID}
    secret: ${WECOM_BOT_SECRET}
    identity:                         # REQUIRED for WeCom (it exposes no name/description)
      display_name: "..."
      description: "..."
    reconnect_max_ms: 30000           # long-connection reconnect backoff ceiling (ms)
  feishu:
    enabled: false
    app_id: ${FEISHU_APP_ID:-}
    app_secret: ${FEISHU_APP_SECRET:-}
    identity:                         # optional; unset = use the platform's bot name
      display_name: null
      description: null
  qq:
    enabled: false
    appid: ${QQ_BOT_APPID:-}
    secret: ${QQ_BOT_SECRET:-}
  wechat:
    enabled: false
    qr_timeout_s: 480                 # QR polling window (8 min)
    bots:                             # one connector instance per bot
      - id: assistant                 # hidden stable route-key segment; do not rename casually
        enabled: true                 # false = pre-provision only (no long-poll)
        identity:
          display_name: "WeChat Assistant"  # required: WeChat exposes no nickname/remark
          description: "WeChat helper"      # optional
        login_via:                    # bare `/login wechat` resolves (channel,user) -> this bot
          - {channel: wecom, user: "<wecom-user-id>"}
          - {channel: feishu, user: "<feishu-open-id>"}


# Health/metrics (§11)
metrics:
  listen: null                        # optional HTTP endpoint (e.g. 127.0.0.1:9091): GET /healthz, GET /metrics
  log_interval_s: 60                  # periodic structured "metrics" log; 0 disables

logging:
  level: INFO
  json: true
```

### 9.1 Validation

Fail at startup (fail-fast):

- A connector is enabled but lacks a secret/manifest; `server.base_url` is unreachable (optional: retry with delay instead of failing);
- Invalid enum: `streaming.mode`/`reasoning_style`, `identity.inject`/`source`, `group.hitl_scope`/
  `command_scope`/`cross_user_delivery`, `permissions.fallback`, `projects.mode`/`isolation`/`cow.mode`;
- `min_interval_ms ≤ 0`;
- `projects.mode=isolated` requires `control_url` + `source_directory` (§2.8);
- If `model.context_limit` is set, it must be > 0;
- `channels.wechat`: enabled with **no** bot; bot `id`s are duplicated or do not match
  `[a-z0-9][a-z0-9_-]{0,31}` (the id is a route-key segment — `@`/`:` are reserved); a bot has no
  `identity.display_name`; two bots resolve to the same `ilink_bot_id`; the same `(channel,user)` appears in
  `login_via` for two bots; `login_via` has no **enabled** channel; `login_via` has no user permitted by a
  non-empty `access.allow_users`; `qr_timeout_s ≤ 0` (§5.4).

### 9.2 Recommendations to Accompany the agentd Configuration

**Key rule**: a `deny` rule **rejects immediately and does not produce `permission.asked`**; only `ask` (including "the default ask
when no rule matches") will park and cause the bridge's HITL card to appear. Therefore **"dangerous actions confirmed by a human via HITL" and "dangerous tools
deny-by-default" are mutually exclusive**, and you must choose one:

- **Posture A — With HITL (recommended, attended groups)**: do not deny dangerous tools; keep them as `ask`, and let the bridge's
  `permissions.auto` (§4.6) decide automatic allow/reject/escalate-to-human. Deny only items that must **never be opened up** (e.g.
  `external_directory`).
- **Posture B — Unattended/stricter (deny)**: deny dangerous tools directly; in that case HITL **only takes effect on the remaining `ask` tools**;
  dangerous operations are unavailable to the model (not "awaiting approval" but "nonexistent").

```yaml
# Posture A (recommended, together with the bridge HITL):
#   do not write deny; keep the default ask, and dangerous actions are confirmed by the bridge card
inboundPermissions: []               # or deny only those that must never be opened:
#  - { action: external_directory, resource: "*", effect: deny }
interactionTimeout: 5m               # fallback, avoids a Turn parking forever (when the bridge is down)
interactionFallback: reject
inputModalities: [text, image]       # the endpoint model's actual capabilities
# MediaUploader (if a file source is needed) is configured by the host; for the HTTP upload endpoint see /api/session/{id}/file

# Posture B (unattended):
# inboundPermissions:
#   - { action: bash, resource: "*", effect: deny }
#   - { action: write, resource: "*", effect: deny }
#   - { action: edit, resource: "*", effect: deny }
#   - { action: apply_patch, resource: "*", effect: deny }
#   - { action: external_directory, resource: "*", effect: deny }
```

> Note: `inboundPermissions` **replaces** rather than stacks (`DESIGN-HTTP.md` §12.1); **an empty rule set does not mean allow** —
> when no rule matches, the default is still `ask`; to silently allow read-only tools you must explicitly allow. This is exactly the basis of Posture A.

---

## 10. Security

### 10.1 Inbound (IM user) authentication / allowlist

- Platform side: verify callback signatures / use long-connection credentials (each Connector is responsible).
- Business-side allowlist: a configurable list of allowed user/group IDs (`access.allow_users`/`allow_groups`); unauthorized ones are simply ignored.
- Group chats are usually delivered by the **platform side** only when the bot is @-mentioned (`group_delivery`, §3.3), which naturally reduces false triggers; the bridge **performs no
  secondary filtering** (§2.5).

### 10.2 Agent execution permissions

- **Tether is not the security boundary.** By default it auto-answers the agent's asks with `once` for every action, so a normal turn does not
  park on HITL; agentd's `sandbox` + `inboundPermissions` enforce what may run and what may be read/written.
- Operators can opt into HITL per action with `ask` (or deny outright with `reject`).
- **webfetch is the exception**: it runs in-process, outside the command sandbox, so it is not covered by `network: no-egress`. Deny it in
  agentd (`inboundPermissions`) if the deployment does not need network fetches; otherwise it is an SSRF/exfiltration path.

### 10.3 Secrets

- Bearer tokens and every IM secret are all injected from env via `${VAR}` references; redacted in logs (token, aes_key, bot secret).
- **WeChat QR credentials** (`bot_token`) are not env secrets: they are written by the login flow into the route
  SQLite store together with the binding (`wechat_accounts`), so the DB must stay **0600** and live in a private
  directory (the per-config default `<config dir>/.tether/<config name>/state.sqlite3`, never `/tmp`). An
  exclusive `<db>.lock` prevents two processes from sharing it. The DB also contains routes; backups/copies are
  sensitive. Tokens,
  `context_token`s and QR contents never appear in `/status`, `/config`, logs or rejection replies (§5.4).
- Login admission is **default-deny** for new bindings (§5.4): only an already-bound id or an allowlisted id can
  complete a scan; the in-chat entry has no bypass.
- `.env` is not committed (`.gitignore`); `.env.example` lists only key names.

### 10.4 File security

- See §7.6: path traversal, SSRF, size limits, type sniffing, outbound denylist.
- spool defaults to a controlled subdirectory **inside the working directory** (ensuring the agent's `read` can reach it); if configured outside the working directory, it must be explicitly
  allowed via `external_directory`. Writing is permitted only within the controlled root.

### 10.5 Output security

- Do not echo provider error details, internal `ref`s, or the verbatim system prompt back to users.
- Markdown rendering injects no executable content (renders only against a token allowlist).

---

## 11. Observability

- Structured logs (`structlog`, JSON): `trace_id` (per inbound message), `channel`, `conversation.key`,
  `session_id`, `message_id`, `turn_id`, event type, duration, result.
- Metrics (Prometheus text or in-memory counters): inbound/outbound message counts, turn duration, SSE reconnect count,
  HITL count/timeout count, media bytes sent/received, send failures and rate-limit hits, render-downgrade count (by element type).
- Per-route debug view: recent event sequence, last flushed text, pending interactions—for troubleshooting.
- Isolation-related: active project lease count, isolated-view (worktree/overlay/container) create/fail count, project switch count.
- Key alerts: agentd unreachable, prolonged SSE disconnection, Connector authentication failure, rising HITL timeout rate.

**Implemented**: a process-wide counter/gauge registry (`tether.metrics`) incremented by the app, the engine and the connectors; an **optional HTTP endpoint** (`metrics.listen`) serving `GET /healthz` (JSON: `status`, `uptime_s`, `connectors` — a per-**connector-instance** transport-state map (`wecom`, `wechat@assistant`, …) with `true`/`false`, per-base `agentd` reachability, `active_turns`, `leases`) and `GET /metrics` (Prometheus text); and a **periodic `metrics` structured log** (`metrics.log_interval_s`). Counters: `inbound_messages`, `prompts`, `turns`, `sse_reconnects`, `sse_prolonged_disconnects`, `hitl_asks`, `hitl_timeouts`, `isolated_leases_created`/`isolated_lease_failures`, `rate_limit_hits`, `media_bytes_out`, `media_send_failures`; gauges: `uptime_s`, `active_turns`, `leases`, `queue_depth`, `sse_disconnected`, `connector_connected_<channel>[_<account>]` (multi-account channels are per instance, e.g. `connector_connected_wechat_assistant`), `wechat_login_required_<bot>`, `wechat_login_pending_<bot>`. Alerts are structured log events: `sse_disconnected` (per disconnect), `sse_disconnected_prolonged` (alert level after `_SSE_PROLONGED_AFTER` consecutive failed reconnects), `connector_down` (error level once a channel's transport has been down for `_CONNECTOR_DOWN_ALERT_S`; its state is sampled every `_CONNECTOR_HEALTH_INTERVAL_S` and also shown in `/status`, §6.6), `wechat_login_required` (error level per account; `errcode -14`, needs a re-scan), `wechat_login_rejected` (counter; a duplicate/different binding was refused), `route_unavailable`, `stale_turn_recovered`. **Not planned** (low value at this single-instance, single-operator scale — the counters/gauges/alerts above, plus structured logs and `/status`, already cover day-to-day visibility): outbound message counts, turn duration, media bytes received, render-downgrade counts, the per-route debug view, and project-switch count.

---

## 12. Project structure and uv project

This project is named **Tether** and is recommended as an **independent repository** (decoupled from the Go repository, conforming to `DESIGN-HTTP.md` §11
"clients belong to the consumer's repository"); if developed within this repository, place it under `tether/` (with its own `pyproject.toml`, independent of the Go build).

```
tether/                             # independent uv project (Tether)
├── pyproject.toml                  # name = "tether"; requires-python = ">=3.12"; dependencies + optional extras
├── uv.lock
├── README.md
├── .env.example
├── config.example.yaml
├── src/tether/
│   ├── __init__.py
│   ├── __main__.py                 # python -m tether / tether entry point
│   ├── app.py                      # assembly: config → connectors → agentclient → engine
│   ├── config.py                   # pydantic-settings models + validation
│   ├── models.py                   # Conversation/InboundMessage/OutboundPlan/Card…
│   ├── capabilities.py             # Capabilities / MarkdownLevel
│   ├── connector.py                # IMConnector Protocol + registry
│   ├── render/
│   │   ├── ast.py                  # RichDoc / Segment / Card
│   │   ├── markdown.py             # markdown-it-py parsing + downgrade
│   │   ├── renderer.py             # Renderer implementation
│   │   └── profiles/               # per-channel profiles (wecom/feishu/qq/wechat)
│   ├── agent/
│   │   ├── client.py               # httpx + sse: AgentClient implementation
│   │   ├── events.py               # event DTOs / classification
│   │   └── errors.py               # error code mapping
│   ├── engine/
│   │   ├── router.py               # Router + session mapping
│   │   ├── route_store.py          # SQLite persistence
│   │   ├── turn.py                 # TurnEngine: SSE consumption + aggregation + completion detection
│   │   ├── streaming.py            # StreamingController (throttle/aggregate/chunk)
│   │   ├── hitl.py                 # permission/question → card / text fallback
│   │   ├── media_ingest.py         # inbound media decision (§4.4)
│   │   ├── media_egress.py         # outbound media collection and sending (§4.5)
│   │   └── commands.py             # /stop /new /whoami /status /help (§6.6)
│   ├── connectors/
│   │   ├── wecom/connector.py      # MVP
│   │   ├── feishu/connector.py
│   │   ├── qq/connector.py
│   │   └── wechat/connector.py
│   ├── store/sqlite.py
│   └── util/
│       ├── throttle.py
│       ├── dedup.py
│       ├── media.py                # mime sniffing / image compression
│       └── logging.py
└── tests/
```

Dependency layering (`pyproject.toml`):

```toml
[project]
name = "tether"
requires-python = ">=3.12"
dependencies = [
  "httpx>=0.27",
  "httpx-sse>=0.4",
  "pydantic>=2.7",
  "pydantic-settings>=2.3",
  "PyYAML>=6",
  "markdown-it-py>=3",
  "aiosqlite>=0.20",
  "tenacity>=8",
  "structlog>=24",
  "filetype>=1.2",
]

[project.optional-dependencies]
wecom  = ["wecom-aibot-python-sdk>=1.0.2"]
feishu = ["lark-oapi>=1.4"]
# wechat: no SDK — thin client over the openclaw-weixin (iLink Bot) protocol (§5.4)
# QQ needs no SDK — it is a thin client over api-v2 (§5.3); httpx is already a core dependency.
media  = ["Pillow>=10"]           # image compression; optional
dev    = ["pytest>=8", "pytest-asyncio>=0.23", "respx>=0.21", "ruff>=0.5", "mypy>=1.10"]

[project.scripts]
tether = "tether.__main__:main"
```

Common commands: `uv sync --extra wecom`, `uv run tether --config config.yaml`,
`uv run pytest`, `uv run ruff check .`, `uv run mypy src`.

---

## 13. Testing strategy

- **Unit**:
  - Rendering: Markdown downgrade (each profile × each element), reasoning/usage rendering (§6.7).
  - Streaming: `StreamingController`'s trailing-edge / drop-if-busy / boundary and final flush / rate-limit backoff /
    `max_live_chars` chunking (§6.2/§6.5, using a frozen clock).
  - Mapping and idempotency: session mapping, dedup key `Conversation.key:message_id` (§8.2).
  - Multi-bot: `Conversation.key` isolation (`wechat@a` vs `wechat@b`); duplicate-bot and duplicate-`ilink_bot_id`
    rejection; `login_via` resolution (bare `/login wechat`, one mapping per `(channel,user)`); same-id re-login vs
    different-id rejection with the unbind hint; per-bot `errcode -14` marks only that bot `login_required` while the
    other keeps polling (§5.4).
  - Media: decision tree (modality/size/source, §4.4).
  - Identity: `<bridge-context>` assembly + anti-forgery sanitization (`bridge-context` markers / `[xxx]:` prefixes),
    `identity.source`/`inject` (§2.6/§4.8).
  - Interaction/command: `/stop` parsing, HITL payload encoding, in-group authorization (`hitl_scope`/`command_scope`+`admins`,
    §2.5(3)).
  - Config: §9.1 invalid values for each enum, `projects.mode=isolated` requires `control_url`+`source_directory`.
- **Contract (fake backend)**: use `respx`/a self-built stub HTTP+SSE service to simulate agentd, verifying: session creation, prompt,
  event aggregation, turn completion detection, HITL round-trip, `attachment.omitted` rendering, error code mapping, SSE disconnect **reconciliation +
  half-finished finalization** (§8.3).
- **Connector (fake SDK)**: wrap the IM SDK behind an injectable protocol, and use a fake implementation to drive assertions on the Connector's **outbound calls**
  (message structure / cards / media upload), as well as **inbound injection** (`InboundMessage` / `IncomingInteraction` /
  `ConnectorEvent` → core layer).
- **Integration (optional, requires real credentials)**: real agentd + real platform sandbox, running one **complete turn** (direct-chat text → streaming →
  @group → permission card click → stop → media send/receive).
- **Timing/concurrency**: use `pytest-asyncio` + a frozen clock to verify the stability of throttling / backoff / reconciliation.
- CI is offline by default (does not depend on real platforms/models).

### 13.1 Capability integration checklist (real-device verification after development, backfill §3.3)

Platform capabilities **cannot rely on documentation alone**; for each platform integrated, verify item by item with a real device + sandbox, and backfill the results into the capability table in §3.3
(replace `pending integration testing`/`unknown` with determined values). Unified scripts/fixtures go in `tests/live/<platform>/`, not run in CI by default.

> **Runnable per-item checklist:** `docs/VERIFY-CAPABILITIES.md` (trigger / expected / where to observe / which table to backfill, per platform).

Confirm item by item for each platform:

1. **Delivery**: In direct chat, is it pushed without @-mention? In group chat, is it pushed only on @, and **is it pushed on non-@**? (determines `direct_delivery` /
   `group_delivery`) Is it necessary to first "enter the session / send a welcome message" (`on_session`)?
2. **Inbound media**: verify against the **inbound types the platform actually supports** (e.g. WeCom inbound has no video, only
   text/image/mixed/voice/file): can it be received and successfully downloaded/decrypted (`aeskey`)? Size limit?
3. **Outbound rendering**: the actual rendering of Markdown (headings/lists/tables/code blocks), @, quotes, links.
4. **Outbound media**: can each type (image/voice/video/file) be sent? Size/format limits?
5. **Streaming/editing**: does `native_stream` really refresh the same message? Is `edit_message` (card patch) available? For a passive-reply stream (WeCom), how long does the callback's `req_id` stay valid — does the `finish=True` frame still land after a multi-second turn? (see §5.1)
6. **Interaction**: can button/card callbacks be received and relayed back? (HITL)
7. **Rate limiting**: actual rate cap (backfill `rate_limit_per_min`).
8. **Proactive push**: is `proactive` available when there is no callback (e.g. WeCom `send_message`)?
9. **Authorization data**: do card/button callbacks carry the **clicker's identity** (`callback_actor_identity`)? Does the platform expose
   **group member roles** (`member_roles`, which determines the `admins` tier)? Most platforms are expected to have "roles unavailable"; Feishu is TBD.

> Before integration testing is complete, the Connector declares the **most conservative** settings (group `mention_only`, `unknown` treated as assuming no delivery),
> to avoid missed responses caused by "assuming non-@ messages can be received".

---

## 14. MVP scope and roadmap

| Phase | Content |
|---|---|
| **M0 skeleton** | uv project, config/validation, unified message model (including inbound items `InboundMessage`/`IncomingInteraction`/`ConnectorEvent`), Connector protocol+registry, AgentClient (HTTP/SSE), Router+SQLite, StreamingController, Renderer (plain-text profile), `/stop`, identity-lead skeleton, structured logging |
| **M1 (MVP) WeCom direct chat + group chat text** | WeCom long-connection Connector; **direct chat and group chat (one session per conversation; bot name/description and speaker identity injected)**; `reply_stream` streaming Markdown; no cross-user steer within a group, reply @-mentions the initiator; turn completion/error notices; `/stop`. **Exit: §13.1 integration testing and backfill §3.3** |
| **M2 WeCom full experience** | Markdown RICH profile (table/code-block downgrade); **run status/usage/thinking display (§6.7)**; template-card HITL (permission/question); inbound media (`download_file` decryption → inline/file/url/spool); outbound media (tool media → chunked upload → image/file/voice/video); `attachment.omitted` notice. **Exit: §13.1 backfill** |
| **M3 Feishu** | Long-connection Connector; text/p2p round-trip (**done**); card streaming + card-Markdown rendering (**done**); card interaction callbacks → HITL + `acknowledge`; media. **Exit: §13.1 backfill** |
| **M4 QQ** | **api-v2 thin client (no SDK)**: Access Token + WS gateway (Identify/Heartbeat/Resume) + REST; direct chat/group/channel; text/markdown/keyboard/rich-media; recall. **Exit: §13.1 backfill** |
| **M5 WeChat personal** | **Implemented; basic real-device verification done** (QR login, inbound text/image, outbound text). The connector is the openclaw-weixin (iLink Bot) **thin client**, **multi-bot** (per-bot QR login via `login_via`, long-poll, credentials, failure isolation; §5.4), direct-only; extreme downgrade. **Remaining device checks:** outbound video/file, voice handling, typing, `-14` recovery, two-bot concurrency, and bare `login_via`. **Exit:** §13.1 backfill plus those checks. |
| **M6 hardening** | **Done:** project sharing vs isolation (`projects.mode: shared | isolated`; per-conversation views via agentd's control API `POST/GET/DELETE /admin/projects`, impl `none`/`copy`/`worktree`/`overlay`, with `inboundPermissions` + `sandbox` passthrough, §2.8/§2.9); SSRF protection; observability `GET /healthz` + `/metrics` (§11 core; the remaining listed metrics are **not planned**, §11); stale-turn watchdog + isolated re-acquire (§8.3). **Not planned:** adaptive rate limiting (§8.4), per-session `?after=` replay / explicit overflow handling (§8.3), migration/replay — each only matters at scale or for migrating existing data, not for this single-instance, single-operator bridge. |
| **M7 enhancements** | **None outstanding.** Per-platform **voice→text** is handled inside each connector (§5.1 WeCom reads the platform's inline transcript; §5.3/§5.4 prefer the same, otherwise the raw attachment), not by a bridge-side ASR subagent. **Not planned:** long-term file archiving, Web admin console. **Done:** message recall (§8.6, Feishu). |

> Each phase should include corresponding unit/contract tests; starting from M1, "conversing with the agent within a group" can be demonstrated end-to-end.

---

## 15. Decision list

| # | Decision | Rationale |
|---|---|---|
| D1 | The bridge is an **independent Python project**, consuming only agentd's HTTP/SSE | Go is not importable; IM SDKs exist only in Python; `DESIGN-HTTP.md` §11 |
| D2 | **Canonical carrier = `RichDoc`** (Markdown + thinking + usage + media + interaction); rendering downgrades per `Capabilities` | Models naturally produce Markdown; capability-driven and extensible |
| D3 | Adding a platform = Connector + capability declaration (+ optional profile); the core engine is unchanged | Extensibility requirement |
| D4 | Agent events use **one global `/api/event` SSE** + routing by sessionID | The global stream contains all live-only deltas and HITL; a single connection is easy to scale |
| D5 | **One IM conversation = one Agent Session** (key = `Conversation.key`, including thread); **no `per_user`/`shared_by_thread` splitting** (§2.5, §3.6) | The SDK is serial within a session; the mapping is unique and consistent with platform delivery |
| D6 | Inbound media goes by modality support→inline/file/url → otherwise **spool + text path** | Covers large files and unsupported modalities; no silent drops |
| D7 | Outbound media sends only **media explicitly produced by tools**; by default does not send all changed files | Avoids spamming; UX first |
| D8 | HITL renders as **card buttons**; channels without buttons degrade to **numbered-text interaction** | Closes the loop on permission/question, avoiding a turn parked forever |
| D9 | Streaming automatically selects native_stream / edit / typing+final / none per capability | Platforms differ greatly; unified throttling and aggregation |
| D10 | `prompt.id = Conversation.key:message_id` achieves idempotency; inbound dedups on the same key | Platform re-delivery/bridge retries do not produce a second turn |
| D11 | Dangerous tools are **restricted** (`ask` via HITL or `deny`, the two postures of §9.2) + bridge-side auto policy | IM users are untrusted; HITL as a fallback |
| D12 | Secrets injected via env, logs redacted; spool controlled directory + SSRF/size protection | Security |
| D13 | Managed with uv, connector dependencies via optional extras | Install on demand, lightweight core |
| D14 | **Reconciliation** after disconnection (active + message + permission/question) | The global SSE has no replay; recovers the final state and pending interactions |
| D15 | MVP does only WeCom (M1 text, M2 full experience) | User-specified; WeCom has the most complete long-connection/streaming/card capabilities |
| D16 | **No trigger filtering**: forward whatever the platform delivers (remove `respond_on`); commands are intercepted locally by the bridge and not forwarded (§2.5) | Tether does not duplicate IM bot policy; the platform is the authority on delivery |
| D17 | Group conversations **inject speaker labels** and sanitize forged prefixes; within a group, **no cross-user steer by default**, replies @-mention the initiator (§2.5(1)(2), §8.1) | Preserves "who is speaking" when multiple people share context, avoiding crosstalk and irrelevant answers |
| D18 | Within a group, **HITL by default allows only the initiator to answer**; `/stop` is by default limited to the turn's **initiator** (`command_scope: initiator`, configurable `admins`), and `/new` (fresh session) is **admin-only** (configured admins: `access.admins` per channel/account, else `group.admins`; empty = disabled) (§2.5(3), §4.6, §6.6) | Prevents others from approving dangerous operations on the initiator's behalf or interrupting/resetting their conversation |
| D19 | **The bot name + description are synced into the agent context** (`<bridge-context>` lead + anti-forgery sanitization; aligned with the agent `description` per `identity.source`; re-injected after name/description changes, agent switches, compaction) (§2.6, §4.8) | Keeps the bot's external identity consistent with the agent's self-perception |
| D20 | **A project is either `shared` or `isolated`** (`projects.mode`, §2.8): `shared` = one project for all conversations (single owner / trusted set, writes land in the source); `isolated` = each conversation leases its own view (worktree/overlay/copy) through agentd's control API. The earlier capability-driven `auto` (read-only share / writable isolate, plus `on_conflict`/switch guards) was **dropped as over-complex** | One explicit axis the operator already knows; simpler to reason about and implement |
| D21 | **Isolation is `shared` or `isolated`** (`projects.mode`, D20): `isolated` leases per-conversation views from **agentd's control API** (`none`/`copy`/`worktree`/`overlay`); the bridge never forks Go processes (container/remote would be host-orchestrated). Abstracted via `ProjectProvider` (§2.8/§2.9/§3.7) | One clear boundary; reuses agentd's built-in isolation runner |
| D22 | **Isolation is shared across `agentd`'s transports via a transport-agnostic project runner in `cmd/`** (`Transport` is a parameter); **a writable project has a single owner `(project, transport)`**, read-only can be shared; the SDK provides only policy (**+ the `Sandbox` hook (SDK layer), §17.2**) (§17.3, §3.7) | Isomorphic to the sandbox: share the mechanism, not the instance; avoids writing one per transport |
| D23 | **Message recall is best-effort and platform-dependent** (§8.6): handled only where the platform emits a recall event (Feishu `im.message.recalled_v1`); cancels queued/in-flight turns, never "unsends" an already-sent reply; a platform without the event (WeCom long connection) is a no-op | The bridge cannot delete its own outbound messages; recall can only cancel uncommitted work |
| D24 | **Feishu voice bubbles are not transcribed** (§5.2): a **voice bubble** (`audio`) event carries only `{file_key, duration}` — no transcript (unlike WeCom, whose `message.voice.content` *is* the transcript); a **voice input** ("speech to text") already arrives as a `post`/text message and needs no ASR. | The platform's ASR API needs a paid tenant + `ffmpeg` and only benefits voice *bubbles* — **dropped 2026-10-16** (low value). A voice bubble is delivered as a raw attachment. |
| D25 | **WeChat runs multiple bots as separate connector instances** (§5.4): `channels.wechat.bots[]` has a hidden stable `id` (route key), required `identity.display_name`, `enabled` and `login_via[] = {channel,user}`; runtime token/binding/cursor/context tokens live in SQLite. Bare `/login wechat` resolves the bot from `(channel,sender)`; `login_via` is the login authorization (no admin requirement); the same `(channel,user)` maps to one bot. First bind is allowed; same `ilink_bot_id` re-logs in; a different bound id is rejected (the operator must clear the binding row); duplicate ids across bots are rejected; `-14` affects only one bot. There is no login CLI, no `login.allow`/`allow_admin_new`/`--allow-new`/`--force`, and no channel-level WeChat identity. | Multiple WeChat identities can run side by side; per-bot isolation prevents one token/long-poll from taking down the others; resolving login from the sender's own channel keeps `/login wechat` argument-free and avoids exposing bot names/ids in chat. |

---

## 16. Appendix: SSE event → rendering mapping

| Event (type) | durable | Key data fields | Rendering action |
|---|---|---|---|
| `server.connected` | No | — | Ignore (connection established) |
| `session.next.text.started` | Yes | assistantMessageID, textID | Start a text segment |
| `session.next.text.delta` | **No** | delta, textID | Aggregate + throttled streaming display |
| `session.next.text.ended` | Yes | text, textID | Final text (rendering baseline) |
| `session.next.reasoning.started/delta/ended` | started/ended yes, delta no | delta/text | Collapsed display when `show_reasoning` |
| `session.next.tool.input.started/delta/ended` | started/ended yes | name, callID, text | May show "preparing to call tool" |
| `session.next.tool.called` | Yes | tool, input, callID | "🔧 Using `<tool>`" |
| `session.next.tool.progress` | Yes | structured, content | Progress; **collect the file parts of content** |
| `session.next.tool.success` | Yes | content, outputPaths, result | **Collect file parts** (outbound media) |
| `session.next.tool.failed` | Yes | error | Error notice |
| `session.next.step.started` | Yes | agent, model | Ignorable/debug |
| `session.next.step.ended` | Yes | finish, cost, tokens, files | Record changed files (optional outbound) |
| `session.next.step.failed` | Yes | error{type,message} | Error notice; provider error explanation |
| `session.next.attachment.omitted` | Yes | name, mime, reason | "Attachment `<name>` not sent to the model due to `<reason>`" |
| `session.next.prompt.admitted` | Yes | messageID, prompt | Ignorable (admission confirmation) |
| `session.next.title.updated` | Yes | title | Optionally sync the session title |
| `session.next.compaction.started/ended` (+ `delta` live-only) | Yes | reason/text | Transient status line "📝 Summarizing earlier messages…" in the streamed message |
| `session.status` | **No** | status{type: idle/busy/retry, attempt, message, action, next} | idle→turn ends, flush; retry→retry notice |
| `permission.v2.asked` | **No** | id, sessionID, action, resources, save, metadata, source | Card/numbered options → reply to `…/permission/{id}/reply` |
| `permission.v2.replied` | No | requestID, reply | Close the interaction state |
| `question.v2.asked` | **No** | id, sessionID, questions[], tool | Card/numbered options → reply to `…/question/{id}/reply` |
| `question.v2.replied/rejected` | No | requestID | Close the interaction state |
| Other `session.next.*` (`agent/model.switched`, `moved`, `prompted`, `context.updated`, `synthetic`, `shell.*`, `retried`) | Mostly yes | — | Ignorable / internal state (e.g. `model.switched` can refresh the Route) |
| `mcp.*` | Depends on definition | — | Ignorable or debug display |

> Note: durable events can be recovered via `GET /api/session/{sid}/history?after=` or (on reconnect)
> `GET /api/session/{sid}/message`; live-only events (delta, status, HITL), once lost, are recovered per §8.3
> reconciliation (final text + pending interactions). Replay frames contain only `{id,type,data,durable}` (no location/metadata).

---

## 17. Appendix: go-agent-sdk's sandbox/isolation responsibility boundary and two designs

> **One-sentence distinction**: **the `Sandbox` hook lives in the SDK and governs "how a command executes within a process"; the project runner lives in `cmd/` and
> governs "project and process isolation across sessions / across transports". Do not make isolation into an SDK hook.**
> Structure: 17.1 responsibility boundary and stance → 17.2 `Sandbox` hook → 17.3 project runner → 17.4 comparison → 17.5 command-layer convergence (`agentd`).
> **Ownership**: 17.1 is this document's **decided** stance (decisions D20–D22); 17.2 is implemented by **go-agent-sdk's SDK layer (`pkg/`)**
> ; 17.3 is implemented by **go-agent-sdk's command layer (`cmd/`)** (**not the SDK**). Both live inside the go-agent-sdk repository and
> are not part of Tether—Tether only consumes them: use them directly if present, otherwise fall back on its own (§2.9).

**17.2 and 17.3 are not an either/or**—the two are at **different layers and orthogonal**, and you can use only one or stack them:

| Design | What it governs | In one sentence |
|---|---|---|
| 17.2 `Sandbox` hook | **In-process**: how a command executes and how much it is restricted (SDK) | "How tightly your hands and feet are bound in the room" |
| 17.3 project runner | **Process/project level**: which project each session uses, which service process to start (command layer `cmd/`) | "Which room you work in" |

- **Project isolation only (17.3)**: different groups use different `worktree`/container directories; in-process commands run as usual.
- **Sandbox only (17.2)**: confine `bash` to seatbelt/bwrap within the same process.
- **Stacking is the most robust**: one isolated project per group (17.3) **and** that project's `bash` further sandboxed (17.2)—recommended for this bridge.

### 17.1 Responsibility boundary and stance

> Conclusion (settled in this document): **put policy/abstraction in the SDK, OS enforcement in the host/deployment layer, and the heaviest isolation outside the process.**
> Based on `AGENTS.md` (the SDK does not own infrastructure; it aligns with opencode v2 core) and the comparison in §2.9.1.

**Layer ownership**

| Layer | Owner | Content |
|---|---|---|
| Policy (existing) | SDK | Permission rules allow/ask/deny, `external_directory`, HITL (§4.6) |
| Execution seam (SDK layer, optional) | SDK | `Sandbox` / `CommandRunner` hook (constructor injection, same as `MediaUploader` / `Credentials`), pass-through by default |
| Isolated view / lifecycle | Command layer `cmd/` (extend `serveconfig`) | **transport-agnostic project runner** (§17.3): worktree/overlay/container preparation + building the `Client` + starting the service; shared across `agentd`'s transports |
| OS enforcement | Host / deployment | seatbelt / bwrap / Landlock / seccomp / containers; wrapped outside **each** `agentd` process |
| Orchestration / leasing | Host / bridge | One instance per group for project isolation (§2.8 / §2.9) and lifecycle (§3.7) |

**Suggested minimal increment to the SDK** (without breaking the alignment principle)

- One `Sandbox` (or `CommandRunner`) hook: `bash` executes through it, file changes optional; **no-op by default** (preserves the status quo and embeddability).
- Reference implementations (Linux `bwrap`, macOS `seatbelt`) are **optional, build-tag-isolated, best-effort**; core makes no promise.
- **Not doing**: maintaining three-platform profiles, container orchestration, or network proxying inside core—these belong to specialized tools/deployment.

**Why not put it in core**

- The strongest isolation (containers/VMs) **cannot be done inside the library**; it belongs to the process boundary; process-level isolation is naturally reused by all transports.
- The cross-platform security surface (three-platform profiles) is long-term CVE/compatibility debt and is better left to specialized sandbox tools.
- The threat model is "protect the host from being harmed by the agent"; scenarios needing hard isolation require the **process/project level**, and an in-library best-effort gives a false sense of security.
- The embedding experience (in-process reuse for tests/CLI/service) should not be complicated by sandbox-availability probing.
- Precedent: opencode v2 has no OS sandbox (permissions only); Codex/Claude sandboxes are all at the product/CLI layer.

**Sharing point of isolation (isomorphic to the sandbox)**

The unit of isolation is **`(process, project, transport)`**, not the transport itself—one `Client` binds one project, one
process serves one project; `agentd`'s HTTP / A2A transports are just two adapters of the same runner.
See the "Layer ownership" table above for the three-way division of labor, and §17.3 for the interface draft.

- **Share the runner, not the instance**: `agentd`'s transports are adapters of the same **transport-agnostic project runner**
  (located in `cmd/`, extending the already-shared `cmd/serveconfig`); `Transport ∈ {http, a2a}` is just a parameter.
- **A writable project has a single owner**: the same `Client` cannot be given to both HTTP and A2A (`HoldInteractions` is global,
  `DESIGN-HTTP.md` §9); serving the same writable project concurrently would interfere; therefore it is leased to only one `(project, transport)` at a time,
  and read-only can be shared.
- **Conclusion**: isolation and the sandbox follow the same division of labor—**the SDK manages policy and hooks, the command layer manages lifecycle and isolated views, and the host manages decisions and leases**.

**Impact on the bridge**

- **Do not wait for the SDK/command layer**: implement process/project-level isolation now via `ProjectProvider` per §2.9.
- If go-agent-sdk provides the `Sandbox` hook (17.2) and the `cmd/` project runner (17.3), the bridge's `container` /
  `worktree` / `overlay` providers can be changed to call them, reducing custom code; `ProjectLease` gains `transport`.
- 17.2/17.3 are **go-agent-sdk-side designs** (not in the Tether repository); this document records them **for alignment** and **does not modify
  `docs/DESIGN.md`** (the latter is the SDK's authoritative design).

---

### 17.2 SDK layer (go-agent-sdk `pkg/`): `Sandbox` hook (command execution seam)

**The problem to solve**

- The `bash` tool executes arbitrary shell **inside the host process**, with the caller's identity (its tool description explicitly says "with the host user's
  filesystem, process, and network authority"). The SDK's existing `permission` (allow/ask/deny, `external_directory`)
  is only a policy judgment of "**whether to allow**", **not** OS enforcement at execution time; once allowed, the command runs with the host's full privileges.
- The SDK **actually already has an execution seam internally**: `core.AppProcess` (an interface with `Run`/`RunStream`), through which `bash`, `ripgrep`, and `git`
  all execute (`pkg/agent/builtins.go`). But `pkg/agent` **hard-codes** `core.NewAppProcess()`, and **`ClientOptions`
  has no field that can override it**—so an embedder using `agent.Client` **cannot** swap commands for a seatbelt/bwrap/AppContainer-wrapped executor
  unless it forks.
- Scenario: a `bash` induced by prompt injection or model misjudgment might read `~/.ssh`, corrupt the project, or reach out to the network; the host wants to add an OS-level
  guardrail but has nowhere to hook in.

**How to do it**

- **Promote the existing** `core.AppProcess` seam **to `ClientOptions`**: add an optional field (e.g.
  `Process core.AppProcess`, or a narrower `CommandRunner`); when `nil`, fall back to the current `core.NewAppProcess()` (= pass-through,
  preserving the status quo and embeddability).
- The host's sandbox = an `AppProcess` wrapper: in `Run`, wrap the command with bwrap/seatbelt/AppContainer/cgroup/Job Object
  etc. before exec. Because `bash`/`ripgrep`/`git` **share the same seam**, **one injection applies everywhere** (consistent across embedding / `agentd`'s transports).
- The SDK **only defines/exposes this seam** and does not bundle three-platform profiles; reference implementations are optional, build-tag-isolated, best-effort, with no promise from core.
  The failure policy is configurable as fail-open (fall back to pass-through) or fail-closed; `agentd` defaults to **fail-closed** (a named sandbox that cannot be built refuses to start).
- **Optional, secondary**: a guard for file-write tools (write/edit/apply_patch)—`AppProcess` does not cover file writes, so a separate
  `Allow(ctx, path, op)` hook is needed.

**(The "sandbox" here = adding execution-time OS restrictions to this one command)** Typical dimensions and representative three-platform implementations:

| Dimension | What it blocks | Linux | macOS | Windows |
|---|---|---|---|---|
| Filesystem view | The command sees only the project directory (+ necessary read-only), not `~/.ssh`, `/etc`, etc. | `bwrap` | `seatbelt` | AppContainer (+ low IL) |
| Network | Block network / allowlist only | `bwrap --unshare-net` | `seatbelt` profile | WFP / AppContainer has no network by default |
| Privileges | Drop privileges, drop capabilities | user namespaces | drop uid | restricted token / low integrity (low IL) |
| Resources | CPU / memory / process-count limits | `cgroup` | `ulimit` / `launchd` | Job Object |

- **Linux**:
  - **bwrap (bubblewrap)**: a userspace tool that uses user namespaces to give the command a restricted mount/namespace view (used by Flatpak).
    Example: `bwrap --ro-bind /usr /usr --bind ./proj /work --tmpfs /home --unshare-net -- sh -c '<command>'`—the command
    thinks it is in `/work`, cannot modify anything outside, and cannot reach the network.
  - **cgroup**: a kernel resource controller (limits CPU/memory/PID), often paired with namespace / bwrap.
- **macOS**: **seatbelt** (`sandbox-exec -f profile.sb cmd`) restricts the command's file / network / syscall access per an SBPL profile;
  resource limits use `ulimit` / `launchd`.
- **Windows**: **there is no single CLI like `bwrap`; you must assemble one**—
  **AppContainer** (`CreateAppContainerProfile` + `STARTUPINFOEX`'s `PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES`)
  gives the process a restricted identity, with no network and no access to most files/registry by default; then use a **restricted token / low integrity level (low IL)** to drop privileges;
  a **Job Object** limits CPU/memory/process count (≈ `cgroup`); network egress is allowed via **WFP**. For VM-level isolation, use **Windows Sandbox**
  (Hyper-V, a disposable environment) or **Hyper-V container isolation**.

> All of the above are **execution-time** enforcement, complementing `permission` (the allow **decision**, §4.6). **The SDK does not implement them**; it only provides an injection seam;
> implementations are provided by the host/third parties. Among the three platforms, Windows is the most fragmented (you must assemble AppContainer + Job Object + WFP yourself), so in practice
> **"putting the entire service process into a container / Windows Sandbox" is often less trouble than wrapping command by command**—this design supports both approaches
> (for the runner side, see 17.3).

**Interface** (Go, illustrative):

```go
// Reuse the existing core.AppProcess seam; just let ClientOptions inject it:
type ClientOptions struct {
    // …existing fields…
    Process core.AppProcess // nil → core.NewAppProcess() (pass-through, preserves the status quo)
}

// Optional: file-write guard (AppProcess does not cover file writes, hence listed separately).
type FileWriteGuard interface { Allow(ctx context.Context, path string, op FileOp) error }
```

**What it does not do** (= 17.3's domain): create projects/directories, start processes/containers, proxy the network, isolate across sessions. This section only covers **how a single command
is restricted within the current process**.

### 17.3 Command layer (go-agent-sdk `cmd/`, not the SDK): project runner (isolation / process·project boundary)

**The problem to solve**

- The SDK's mental model is **one `Client` bound to one project / one `WorkingDirectory`** (`ClientOptions.Root` /
  `WorkingDirectory`). But a single `agentd` process serves **multiple sessions/multiple groups**—if they all land in the same working directory,
  they **pollute one another**: group A sees/modifies group B's files, concurrent writes overwrite each other, one group's `rm` affects another group.
- The correct approach is **one isolated view + one service process per project** (worktree / overlay / container / independent instance). But the code that "prepares the isolated view
  and starts the corresponding service" is currently **written once on each** of the HTTP and A2A paths (or simply missing), and is also disconnected from the
  sharing logic already in `serveconfig`.

**How to do it**

- In `cmd/`, extending the already-shared `cmd/serveconfig`, add a **transport-agnostic** `Runner` (the two methods in the table below).
  - `Prepare`: per `IsolationSpec.Mode` (none/worktree/overlay/container/bwrap), produce an isolated view (copy/mount/clone
    to `BaseDir`) and return an `IsolatedProject`.
  - `Serve`: build a `Client` for that view (setting the view path as `Root`/`WorkingDirectory`), and per `Transport ∈ {http,a2a}`
    start the corresponding service.
- `cmd/agentd` thus degrades to: parse config + choose `Transport` + call `Runner`; isolation code has **zero duplication**.
- Lifecycle is orchestrated by the **host side** (Tether itself does not fork Go processes, §3.7): `ProjectProvider.acquire(...)` → agentd's
  control API calls `Runner` → returns `ProjectLease{project_id, transport, server_base}`.
- **Owner rule**: a writable project is leased to only one `(project, transport)` at a time; read-only can be shared (§17.1).

**Interface** (Go, illustrative):

```go
type Transport string // "http" | "a2a"

type ProjectSpec struct { ProjectID, Root, WorkingDirectory string; ConfigDirs []string; /* … */ }
type IsolationSpec struct { Mode string; BaseDir string; BaseReadOnly bool; Container ContainerSpec }
type IsolatedProject struct { Spec ProjectSpec; View string; Teardown func(context.Context) error }

type Runner interface {
    Prepare(ctx context.Context, p ProjectSpec, iso IsolationSpec) (IsolatedProject, error) // none/worktree/overlay/container/bwrap
    Serve(ctx context.Context, p IsolatedProject, t Transport, opts ServerOpts) error        // build Client + start transport
}
```

**The SDK only contributes**: `ClientOptions.Root` / `WorkingDirectory` (one Client per project) and the permission policy—**not** the `Runner` itself.

**What it does not do** (= 17.2's domain): confine a single command in a sandbox; that is the in-process execution boundary.

### 17.4 Comparison (to avoid confusion)

| | `Sandbox` hook | project runner |
|---|---|---|
| Layer | **SDK** (`pkg/agent`) | **Command layer** (`cmd/`) |
| Problem solved | The **command execution** boundary within a single process | **Project/process isolation** across sessions/transports |
| Injection | `ClientOptions.Process` (reuse the existing `AppProcess` seam) | runner parameters / supervisor |
| Unit | One command | One `(process, project, transport)` |
| Sharers | All `agent.Client` consumers | `agentd` |
| Ownership decision | Host chooses/implements | Host decides + leases |
| Typical implementation | seatbelt / bwrap / AppContainer (single command) | worktree / overlay / container / independent instance |

> **Red line**: do **not** make isolation into an SDK hook—it belongs to the command layer and the host; the SDK only provides the "one `Client`, one project"
> primitive and policy for isolation.

### 17.5 Command-layer convergence: `agentd` (single-process multi-transport) — implemented

> Status: **implemented** (go-agent-sdk `cmd/agentd`). Belongs to go-agent-sdk's **command layer** (not SDK core).
> **See `docs/DESIGN-AGENTD.md` for the full design.**

`cmd/agentd` is the single multi-transport process that **replaced** the former `cmd/agentserve` (HTTP) and
`cmd/a2aserve` (A2A) — one process, one config (a list named **`servers[]`**; each entry is one `Client` + one
adapter, and several entries may share a `listen` via host/path routing), N listeners. The former
`buildClient` duplication/drift (the A2A command's config wired fewer `ClientOptions` — MCP / references /
auto-title / `SubagentDepth`) is resolved by one shared builder feeding both transports; it was a
**config-plumbing gap, not an A2A limitation**.

Three hard constraints (details in `DESIGN-AGENTD.md` §7):

1. **Each `servers[]` entry has its own `Root`/session store**: sessions/snapshots/context are **not shared across entries**.
2. **The same project across entries = one isolated view per `(project, transport)`** (`worktree`/`overlay`/`copy`,
   §2.9(4)/§3.7); **read-only** can be shared, **writable sharing without a copy is forbidden**.
3. **Forbidden**: attaching one `Client` to two listeners (`HoldInteractions` is global + ambiguous interaction ownership).

**Retain the distinction**: the two sets of **adapters** `pkg/server` and `pkg/a2a/server` (different wire protocols)—only the **command/assembly layer** was merged.

---

## 18. Appendix: core type glossary

| Type | Definition | Where it appears |
|---|---|---|
| `Conversation` | IM conversation context (channel/account/kind/id/name/thread/tenant), with `key` as a stable unique key | §3.2 |
| `Account` | One bot identity within a multi-account channel (own credentials/long-poll/identity); selected by `Conversation.account` | §2.1, §5.4 |
| `Sender` | Sender (id/name/is_bot) | §3.2 |
| `Attachment` | Inbound attachment (kind/mime/name/size/handle…) | §3.2 |
| `InboundMessage` | Normalized inbound message (text/mentions/attachments/conversation/sender/quoted) | §3.2 |
| `IncomingItem` / `IncomingInteraction` / `ConnectorEvent` | The connector's three kinds of inbound items (message / card callback / platform event) | §3.1, §3.2 |
| `BotIdentity` / `ConversationInfo` | Bot identity (name/description/alias) / group info (name/members) | §3.2 |
| `Capabilities` / `MarkdownLevel` | Platform capability declaration (markdown level / edit / streaming / buttons / media / limits…) | §3.3 |
| `Segment` | An ordered segment in `OutboundPlan`: text segment / media segment / card segment | §3.2, §6.3 |
| `OutboundPlan` | Outbound plan (`segments` + `reply_to` + `final`) | §3.2 |
| `Card` / `Button` | HITL interaction cards and buttons (`value` encodes the action) | §3.2, §4.6 |
| `SentRef` | A reference to a sent message (for `update` editing) | §3.1 |
| `MediaBytes` / `MediaHandle` | Media bytes / handle to an uploaded asset | §3.1, §7 |
| `RichDoc` / `RichMedia` / `Usage` | Canonical carrier (Markdown + thinking + usage + media + interaction) | §3.5 |
| `Route` | Conversation ↔ Agent Session mapping + in-session state | §3.6 |
| `PendingInteraction` | A pending HITL interaction (kind/owner/options), an element of `Route.pending_interactions` | §3.6, §4.6 |
| `ProjectLease` / `ProjectProvider` | Project instance lease and provider (isolation) | §3.7 |
| `Command` / `Result` / `FileOp` | The SDK `Sandbox` hook's command / result / file operation | §17.2 |
| `Transport` / `ProjectSpec` / `IsolationSpec` / `IsolatedProject` / `Runner` | Command-layer project runner | §17.3 |
| `Event` | AgentClient SSE event DTO (discriminated by `type`) | §3.4, §16 |
| `AgentInfo` / `ModelInfo` / `ToolInfo` / `ActiveSession` | DTO mirrors of discovery endpoints (§4.1 lists the fields) | §3.4 |
| `PendingPermission` / `PendingQuestion` | DTO mirrors of the interaction list | §3.4, §4.6 |

> All types in this document are **design illustrations** (a Python/Go mix); the final implementation in the independent repository prevails.

---

## 19. Appendix: SDK dependencies and prerequisites (check before starting M0)

> Conclusion: Tether depends on the HTTP/SSE contract that `cmd/agentd` has **already implemented** (`DESIGN-HTTP.md` Phases 0–5
> are complete); **there is no hard blocker for M0**. The table below is categorized as "ready / to be added / non-SDK dependency".

**Ready** (no SDK changes needed; actually called by Tether and already verified, §4):

| Category | Content |
|---|---|
| Session | `POST/GET/DELETE /api/session`, `/active`, `/agent`/`/model`/`/title`, `/prompt`, `/interrupt`, `/compact`, `/wait` |
| Read | `/message` (full pagination), `/context`, `/history?after=&limit=` |
| Media | `POST /api/session/{id}/file` (provider upload), prompt `files[]` (inline/url/file/detail) |
| Interaction | `GET /api/permission|question` (including per-session), `…/reply` / `…/reject` |
| Discovery | `/api/agent` (including `description`), `/api/model` (including `contextLimit` / `outputLimit` / `default`), `/api/tool?agent=` |
| Events | `/api/event` (SSE, including live-only deltas and HITL), `session.next.*`, `session.status`, `permission/question.v2.asked`, `attachment.omitted` (including `reason`) |

**To be added** (cheap items, **not M0 blockers**):

_None._ The single item previously listed here — `GET /api/model` lacking `contextLimit` — is now
**satisfied**: the SDK returns `contextLimit` (plus `outputLimit` / `default`) from `/api/model`
(`ModelInfo.Limit.Context`), and Tether consumes it (`agent/client.py` → `resolve_context_limit` →
`Usage`) for the §6.7 usage line.

**Non-SDK dependencies** (implemented on the go-agent-sdk side; Tether does **not wait**):

| Item | Implemented in | Does Tether depend on it |
|---|---|---|
| `Sandbox` hook (command execution seam, §17.2) | go-agent-sdk · SDK layer (`pkg/`) | **No**—the sandbox is done by the host/container (§2.9/§17) |
| `cmd/` transport-agnostic project runner (§17.3) | go-agent-sdk · command layer (`cmd/`) | **No**—Tether manages isolation itself via `ProjectProvider` + `server.pool` |

**M0 prerequisite actions** (small checks, not major development):

1. **Freeze the SDK contract**: take the endpoints/events/fields of §4 as v1; changes go through §13.1 / discussion on the go-agent-sdk side.
2. **Source of `contextLimit`**: satisfied—`GET /api/model` now returns `contextLimit`; `model.context_limit` (§9) is an optional override.
3. **Deployment check**: M0 uses one `cmd/agentd` instance; per §9.2, configure `inboundPermissions` /
   `interactionTimeout|Fallback` / `MediaUploader` (if a `file` source is needed).
