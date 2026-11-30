# TROA Discord Master / Bifrost Bot Dashboard

TROA Discord Master is the Discord community operations panel for The Realms of Asgard. It provides permission-aware administration and bot workflows through a responsive web workspace. It is independent of Space Engineers, Torch and the game-server Overseer panel.

## Current implementation

The private implementation includes moderation and case history, configurable automod and event logging, temporary voice-room management, welcome/verification and role panels, forms and tags, polls, suggestions, giveaways, reminders, calendar feeds and progression/leaderboards. Availability depends on the enabled features, bot permissions and the operator's current access.

Recent additions documented through November 30, 2026:

- **Community membership:** configurable join/leave messages and image cards, custom logos/backgrounds, selected channels, explicit previews/tests and saved settings used by actual events.
- **Departure feedback:** optional DM invitations, visible delivery outcomes, staff-channel threads and role-controlled private replies. Discord may refuse post-departure DMs, including when no mutual server remains; the panel reports failures rather than claiming delivery.
- **GitHub notifications:** public/private repository discovery, individual or all-repository selection, channel ID or webhook routing, detailed commit/comment/release embeds, signed intake and operator-role controls. Choose individual notification types and save selected repositories directly; the main Save includes pending choices too. Tab changes retain selections, and history refreshes preserve drafts and their save revision. GitHub approval grants selected read/event access; this is not repository administration from Discord.
- **Auto Poster:** custom or preset announcements with time zones, intervals, recurring schedules, start/end controls and delivery history. Approved destinations use a permitted bot or channel webhook, never an automated personal account.
- **Posting names:** dedicated-bot usernames before invitation, per-server nicknames and a separate Discord application-name setting. **TROA Herald** is the suggested public posting name; Discord's app identification and admission rules remain intact.

The Discord workspace excludes retired Programs and First Contact surfaces. Separate support services are not configured or exposed through those retired routes.

## Validation and release status

Runtime maintenance dated November 30 patches the tested Node 22 container baseline, handles database-pool interruptions and adds bounded recovery for a stale managed bot. An intentional Stop remains stopped; a database outage does not create replacement workers. See the [runtime maintenance entry](CHANGELOG.md) for scope and evidence limits.

The GitHub selection/save correction passes 184 source tests, with its native-only case explicitly skipped in that stage, and all 60 isolated PostgreSQL-stage tests. Five React interaction regressions cover individual choices, both Save actions, tab changes and late/concurrent refreshes; API coverage checks persisted custom filters against signed events. Production-container readiness/assets, non-root configuration writes and persistence after recreation pass. The database checks include real idle-backend termination/reconnection and SQL cancellation; external providers remain mocked. Those results do not prove every real membership event, receiving-server permission, private-repository event, mobile interaction or Discord delivery.

This public repository contains product documentation only; it does not provide a public installation package or the proprietary runtime source. Features should be tested with the operator's approved setup before being treated as accepted for that deployment. No new public binary is announced by this documentation update.

## Documentation boundaries

Bot/dashboard source and deployment inputs remain private. Do not submit tokens, webhook URLs, signing secrets, live guild/role/channel configuration, member records, private feedback or database exports to this repository.


## Changelog and public history

See the [changelog](CHANGELOG.md) for version/status notes and the [public commit index](CHANGELOG-COMMITS.md) for the exact history reviewed on November 30, 2026. Documentation updates do not by themselves publish or install a release.
