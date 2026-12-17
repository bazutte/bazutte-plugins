# Changelog

## 0.9.23 — 2026-12-18

- The skill no longer lists every tool; Claude reads the tool list and arguments from the Bazutte MCP server.

## 0.9.22 — 2026-12-18

- Match the skill's tool list to the Bazutte MCP server: update the arguments or titles of `get_channel_detail`.

## 0.9.21 — 2026-12-17

- Match the skill's tool list to the Bazutte MCP server: update the arguments or titles of `get_channel_history`, `get_channel_keywords`.

## 0.9.20 — 2026-12-17

- The research skill now guides you through comparing competitors, deciding whether to enter a genre, and checking estimated ban risk alongside recorded bans and restorations.

## 0.9.19 — 2026-12-17

- Research answers now account for missing observations and abrupt changes, with text summaries alongside optional MCP Apps views.

## 0.9.18 — 2026-12-17

- Match the skill's tool list to the Bazutte MCP server: update the arguments or titles of `get_channel_audience`, `get_channel_ban_risk`, `get_channel_posting_insights`, `get_saved_filters`.

## 0.9.17 — 2026-12-16

- Match the skill's tool list to the Bazutte MCP server: update the arguments or titles of `get_channels`, `get_video_ranking`.

## 0.9.16 — 2026-12-16

- Match the skill's tool list to the Bazutte MCP server: update the arguments or titles of `get_similar_channels`.

## 0.9.15 — 2026-12-16

- Match the skill's tool list to the Bazutte MCP server: update the arguments or titles of `get_channels`.

## 0.9.14 — 2026-12-16

- Match the skill's tool list to the Bazutte MCP server: update the arguments or titles of `get_banned_channels`, `get_channel_audience`, `get_channel_ban_risk`, `get_channel_posting_insights`, `get_channel_ranking`, `get_keyword_period_summary`, `get_saved_filters`.

## 0.9.13 — 2026-12-16

- Leave setup steps to the online guide, and ask users to reconnect from their client's connector screen after a sign-in error.

## 0.9.12 — 2026-12-16

- List every Bazutte MCP tool with its arguments in the skill and README, generated from the server's tool definitions so the list stays in step with the server.

## 0.9.11 — 2026-12-16

- Compare the channels you starred on Bazutte and their videos this week with `get_favorite_channels`.
- Answer questions about what is new in Bazutte with `get_changelogs`.
- Filter `get_channels` and `get_video_ranking` by estimated audience gender and age, estimated genre, personal share, and on-camera performers, and filter `get_channels` by `country`.
- Continue a search by passing `next_request` as returned, and link the matching Bazutte page from `screen.url` while noting the conditions listed in `screen.unapplied`.
- Rank yesterday's subscriber gains with `metric: daily` in `get_channel_ranking`.
- Read audience country and language, channel attributes, links, and growth by video length in `get_channel_detail`.
- Run saved filters through `search_request` from `get_saved_filters`.
- Report credits with `remaining_credits` and `plan_credits` from `get_mcp_usage`.
- Retry once with `suggested_request` after a fixable argument error, and once after a retryable timeout.
- Drop notes that limited some tools to paid plans.

## 0.9.10 — 2026-12-16

- Simplify bundled files for the Claude plugin directory review.

## 0.9.9 — 2026-12-04

- Find other channels a channel's audience also watches with `get_channel_audience` or `audience_channels` in `get_channel_detail`.
- Read one aspect of a channel with `get_channel_keywords`, `get_channel_history`, `get_channel_posting_insights`, or `get_channel_ban_risk` instead of the full `get_channel_detail`.
- Pass an exact channel name as `channel_id` when the tool accepts it, and ask the user to choose when the server returns `CHANNEL_AMBIGUOUS` instead of guessing.

## 0.9.8 — 2026-12-04

- Read video descriptions with `get_video_description`, early growth after publication with `fields: early_growth`, keyword period summaries with `get_keyword_period_summary`, and saved filters with `get_saved_filters`, instead of refusing requests for video descriptions or early growth.
- Combine keywords, channels, videos, and periods into one call with the tools' array arguments instead of calling a tool in parallel, which can fail with `QUERY_TOO_EXPENSIVE` or `CAPACITY_EXCEEDED`.
- Take per-minute call limits from the server instructions instead of listing them in the skill.
- Read rolling 7/28/90/365-day ban reports from `get_channel_change_report`.
- Remove fallbacks for older servers without channel history, long-running uploads, or `filters.keywords`.

## 0.9.7 — 2026-11-23

- Use `get_channel_ranking` for last week's subscriber growth ranking and `get_subscriber_growth_report` for the published monthly subscriber growth report, and link the public pages they return.

## 0.9.6 — 2026-11-14

- Read a channel's posts from every period with `get_channel_videos`, and fetch specific posts by `filters.video_ids`.
- Take the response size limit from each tool's description instead of assuming about 140,000 characters.
- Explain the BAN risk factors and its `unavailable` and `not_published` states.
- Filter videos by topic with `filters.keywords`, filter channels by country with `filters.country_equals`, and stop sending `keyword`, `filters.keyword`, `filters.search`, or `filters.country`, which the server rejects.

## 0.9.5 — 2026-11-13

- Request related channels from `get_channel_detail` only by naming `related_channels` in `sections`, and use `get_similar_channels` to find similar channels.

## 0.9.4 — 2026-11-12

- Rank and compare videos by plain metrics (views, views in the last 7 days, likes, comments). Use Bazutte-only scores (hit score, spreading rate, buzz score) only when the user names them, and state their definition.
- Explain that bans and channel renames arrive once a day in the Japan afternoon, that undated lists stop at the latest complete day, and that weekly and monthly counts come from `get_channel_change_report`.

## 0.9.3 — 2026-11-12

- Correct the research skill: `three_days_view_count` holds views from the last 7 days, and channel history returns 24 months plus daily rows (30 days by default, up to 365).
- Use the charts and "Save image" in each tool's screen when the client shows MCP Apps, instead of redrawing them.
- Continue from `pagination.next_page` when the server returns fewer rows to keep a response under about 140,000 characters.
- Remove noisy ranking rows: unrelated partial keyword matches, company channels under `creator`, and `hit_score` outliers.

## 0.9.2 — 2026-11-10

- Write the plugin README in English only and link to the Japanese guide.

## 0.9.1 — 2026-11-10

- Rewrite the plugin description and README around what you can ask, and link the homepage and documentation to the English pages.

## 0.9.0 — 2026-11-07

- Include an Apache License 2.0 `LICENSE` and add `license` and search `keywords` to both plugin manifests.
- Add a plugin README and directory listing fields (documentation, support, privacy policy, and terms URLs) to the Claude plugin manifest.
- Make English the default: `README.md` is English and the Japanese guide is `README.ja.md`.

## 0.8.6 — 2026-10-31

- Search videos by keyword or genre across titles, tags, and channel names, and filter by duration, when the server supports it.

## 0.8.5 — 2026-10-31

- Read long-running uploads (published over 30 days ago and still gaining views) from channel details when the server returns them.

## 0.8.4 — 2026-10-31

- Follow the server's channel-history contract, which takes only `history.days`.

## 0.8.3 — 2026-10-31

- Read subscriber, total-view, and upload-count trends from channel details when the server returns them.

## 0.8.2 — 2026-10-31

- Update call limits to the server's current values (60 per minute for every tool).

## 0.8.1 — 2026-10-31

- Convert dates such as "last month" to absolute dates in Japan time before sending them.

## 0.8.0 — 2026-10-17

- Remove steps that relied on video history, performance trends, and daily channel statistics, which the server no longer returns.
- Reflect that the upload list now returns only recent uploads (roughly the latest 100 per type).

## 0.7.0 — 2026-10-17

- Pass `@handle`s and channel URLs directly when the server accepts them, without looking up IDs first.
- Add steps for daily video growth, retrying period errors, and reading engagement rate and views per day.

## 0.6.0 — 2026-10-16

- Identify channels from `@handle`s, URLs, and IDs in one request, and look up video history from a video URL.
- Add steps to find competitors from similar channels, compare upload performance after publication, and find a channel's outlier uploads.
- Fetch truncated channel-detail sections and use the fixes suggested in error responses.

## 0.5.0 — 2026-10-15

- Go from a channel URL, ID, or former name to its details, uploads, and video history.
- Compare up to 100 channels at once and find channels and videos from keywords.
- Add ban and rename reports and channel ban risk.
- Use the last 30 days for uploads when no period is given.

## 0.4.2 — 2026-10-13

- Remove guidance for the `ping` tool, which the server no longer provides.

## 0.4.1 — 2026-10-13

- Retry once with fewer fields after a response-too-large error.
- Save full-field reports in pages of 50 or fewer, by default under `bazutte-reports/`.

## 0.4.0 — 2026-10-05

- Rename the research skill to `bazutte-research`; update invocations that use the old name.
- Clarify the provider, data sources, custom metrics, terms, and data sharing with AI clients.

## 0.3.0 — 2026-10-05

- Save reports that keep every returned field, with thumbnails, spreading rate, and hit score.
- Cover keyword rankings, name changes, and ban and reinstatement history.

## 0.2.0 — 2026-10-04

- Bundle the research skill for video discovery, competitor comparisons, and channel analysis.
- Unify app and CLI setup instructions and add example questions.

## 0.1.1 — 2026-10-03

- Align client versions and add setup, authentication, and update guides.

## 0.1.0 — 2026-10-03

- Add the `bazutte` plugin and `bazutte-plugins` marketplace for Codex and Claude Code, connecting to `https://bazutte.com/mcp` with per-user OAuth.
