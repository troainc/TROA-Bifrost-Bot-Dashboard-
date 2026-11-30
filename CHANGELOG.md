# Changelog

## 2026-11-30 - GitHub notification choices and save reliability

- Choose individual notification types in both repository selection and route editing. All supported updates is optional; unchecking a type on an All-events route creates an explicit selection. Empty selections cannot silently enable all notifications.
- Save selected repositories directly without a separate Apply step. The main Save includes pending picker choices, and switching tabs retains them. Unselected routes and configured operator roles remain unchanged.
- Acknowledge saves from committed settings and their revision. Delivery-history refreshes cannot overwrite drafts or replace the revision used to detect another operator's edits. Conflicting saves preserve the unsaved draft.
- Add local React interaction and API regressions for individual choices, both Save actions, tab changes, save/readback, filtered signed events and late/concurrent refreshes. These use synthetic providers and do not establish a real Discord receipt.
- Preserve authorization, private-summary opt-in, destination validation, encrypted credentials and existing delivery safeguards. No database migration or automatic notification replay is introduced. Saving settings or repeating an up-to-date push does not resend earlier commits.
- Verification passes 184 source tests with one native-only skip, all 60 isolated PostgreSQL-stage checks, and production-container readiness/assets, non-root configuration writes and persistence after recreation. This includes five React interaction regressions and a signed-event API regression. Live Discord delivery remains a separate check.

## 2026-11-30 - Runtime security and worker recovery

- Patch the tested container runtime to Node 22.23.5 and update compatible Discord, API, mail, image-processing and frontend dependencies. Keep PostgreSQL on major 16 and refresh the optional tunnel component. No public runtime/source package is published by this documentation update.
- Handle background database connection errors and add bounded connection/query deadlines. The approved npm audit moves from six moderate affected dependency entries to zero known vulnerabilities; this is not an operating-system scan or proof of absence of defects.
- Recover sustained stale managed-worker heartbeats only after a startup grace period, durable enabled-state checks and confirmed retirement of the previous process. Database outages are unknown health; intentional stops and newer worker generations win over late callbacks. Existing backoff and circuit breaking remain in force.
- Exit partial one-time Gateway initialization for a clean supervised start, bound graceful shutdown and keep uncertain provider sends out of automatic replay. Preserve existing authorization, encrypted configuration and stored history.
- Add regression coverage for outages, stale/late callbacks, disabled intent, forced retirement, partial initialization and actual isolated PostgreSQL connection loss. Real guild behavior and prolonged availability remain separate acceptance checks.
- Verification passes 178 source tests with the native-only case skipped there, and all 60 isolated PostgreSQL tests, including reconnection after idle-backend termination and server-enforced SQL cancellation. These checks use synthetic providers, not live guild mutations. The production image also passes readiness/assets, non-root configuration writes and persisted configuration/account access after recreation.

## 2026-11-30 - Public changelog reconciliation

- Replace the October-only public status with a public-safe summary of the implemented Discord Master community, membership, feedback, GitHub notification and Auto Poster workflows described below.

- Align README, changelog and repository context with the verified implementation record. Automated provider fixtures and a deployed panel do not prove every receiving-server delivery, role configuration, mobile gesture or real membership event.

- Keep bot/dashboard source, deployment files, live guild/role/channel identifiers, member data and credentials private. This repository remains documentation-only with no new public installation package.

Public history cutoff: [`58bdc3b4a1f3`](https://github.com/troainc/TROA-Bifrost-Bot-Dashboard-/commit/58bdc3b4a1f32c94629275a3861c2776ce3b24ec). See the [complete public commit index](CHANGELOG-COMMITS.md) for dates, subjects and links.

Documentation-only reconciliation. Existing version numbers, release assets and installation state are unchanged.

## 2026-11-30 - Auto Poster names and scheduled announcements

- Added a flat Auto Poster workspace with approved destinations, a planner, delivery history and a Content/Audience/Timing/Review editor. Posts can use saved presets or custom content, embeds, HTTPS media and link buttons.
- Support one-time posts, custom intervals, daily/weekly/monthly recurrence, time zones, start/end periods, run limits, previews, pause, duplicate and archive.
- Support a permitted primary bot, an explicitly configured dedicated bot or a channel webhook. Administrator destination approval and posting permissions remain enforced; personal Discord accounts are not automated.
- Added dedicated-bot global usernames before invitation and saved-server nicknames, with **TROA Herald** as a suggested name. Protect the shared primary bot identity, check current credentials and expected bot IDs, and support clearing a nickname. The separate application/invite name links to Discord's own setting; the app badge remains visible.
- Use durable occurrence claims, current permission checks, cooldowns and classified delivery receipts. An uncertain Discord send is not blindly repeated. Saving or deploying the feature creates no external destination or active schedule.
- Final implementation verification passed 18 focused Auto Poster cases, 165 source tests and 46 PostgreSQL-stage tests, plus production-image/readiness/non-root configuration checks. These are automated checks with mocked external providers; actual external-channel delivery remains an explicit operator test.

## 2026-11-28 to 2026-11-30 - GitHub repository notifications

- Added repository selection, event/branch filters, Discord channel IDs or incoming webhooks, delivery history and Discord operator-role controls.
- Support public and explicitly approved private repositories. Connect GitHub prepares the private-app approval flow; repository discovery uses short-lived, read-only installation credentials. Existing signed-webhook configurations remain supported.
- Added paged discovery and all-repository selection, bounded to 2,000 accessible repositories, with shared channel assignment and preservation of unrelated routes and roles.
- Detailed embeds include commit messages, compare/SHA links, commit-comment excerpts/authors, pull-request changes, releases, issues and supported workflow/check/deployment events, within Discord limits. Private events retain an explicit private label and require an approved route.
- Verify signed intake, deduplicate deliveries, suppress mentions and enforce current operator permissions. Status/test/pause/resume do not grant repository write or deployment access. Push/comment/release test previews are explicitly marked examples.
- Final GitHub feature checks passed 19 focused cases, 158 source tests and 39 PostgreSQL-stage tests. These totals belong to that feature revision and are not additional tests run by this documentation review. A real signed event and confirmed Discord receipt remain distinct from a test preview.

## 2026-11-25 to 2026-11-26 - Community membership and departure feedback

- Added configurable join/leave destinations, message templates and image-card designs with colors, logos, backgrounds and member placeholders. Explicit test sends use the same card renderer; actual membership events read saved settings automatically.
- Repaired Community save isolation, image-upload readiness, JSON/error response handling and notification text encoding. Public preview/test members are labeled examples rather than fabricated real events.
- Added optional departure feedback prompts by DM, a selected staff-only channel and assigned feedback roles. New replies can open organized staff threads; authorized staff use an explicit private-reply action rather than forwarding internal discussion automatically.
- Validate channel access, required bot/thread permissions and current reply roles. Show invitation/delivery outcomes and safe provider error codes instead of silently discarding failures; no historical feedback is automatically forwarded or resent.
- Discord can refuse a departure DM because no mutual server remains, or because of privacy/safety restrictions. The bot cannot bypass that restriction. A send acknowledgment is not a read receipt; tests do not establish that every real join/leave can receive a DM.

## Current product scope and availability

- Implemented private-source capabilities also include moderation/case history, configurable automod/logging, temporary voice-room management, role panels, welcome/verification, forms/tags, polls/suggestions/giveaways, reminders, calendar feeds and progression/leaderboards, subject to enabled features and current permissions.
- Discord Master is the Discord community workspace. Retired Programs and First Contact surfaces are not reintroduced here; separate support workflows remain separate products. Nothing in this changelog connects Discord Master to a Space Engineers or Torch runtime.
- This public repository does not distribute application source or a public install package. Acceptance remains feature-specific; no blanket production-readiness or universal mobile/receiving-server claim is made.

## Earlier public documentation

## Unreleased — 2026-10-13
- Established public-safe product and repository documentation.
- Documented the private foundation and core moderation source status: member search, case history, moderation actions, and opt-in basic automod.
- Documented the private temporary voice-room source status, including join-to-create rooms and owner controls.
- Documented the private mobile dashboard manager for tracked temporary voice rooms.
- No public release assets are available. Build, live Discord, deployment, and mobile acceptance remain pending.
