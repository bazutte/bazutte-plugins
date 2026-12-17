# Bazutte

YouTube research, done with a single question to Claude. Claude answers with real view and subscriber counts from Bazutte's Japanese YouTube data, updated every day.

## Ask Claude to

- Find ideas that worked for channels your size
- See whether a video beat its channel's usual views, and by how much
- Ride trends early with keywords that are starting to rise
- Compare subscriber and view growth across competitors and sponsorship candidates
- Decide whether to enter a genre using first-week views and the top channels' share of views
- See which other channels a channel's audience also watches
- Narrow channels and videos by estimated audience age and gender, genre, and on-camera presence
- Track the channels you starred on Bazutte and their videos this week
- Check a channel's estimated ban risk, recorded bans, restorations, and name changes
- Ask what is new in Bazutte

For example: "Use Bazutte to find videos that beat their channel's usual views this week among channels like mine."

## Set up

Select Bazutte in your client and sign in with your Bazutte account. Review the permissions before connecting. You can find the setup guide in the directory listing.

## What it runs and sends

The plugin adds a research skill and queries Bazutte's stored data. It cannot edit YouTube content or account settings. Research calls can consume Bazutte credits shared across clients. Audience estimates describe channels, not individual viewers.

Clients supporting MCP Apps can show video lists, channel cards and trend charts. The same calls also return text for clients without these views.

<!-- BEGIN GENERATED MCP TOOLS -->
It provides 22 tools: `get_mcp_usage`, `get_video_ranking`, `get_channels`, `get_channel_detail`, `get_channel_title_changes`, `get_banned_channels`, `get_keyword_ranking`, `get_channel_videos`, `get_channel_change_report`, `get_similar_channels`, `get_channel_ranking`, `get_subscriber_growth_report`, `get_keyword_period_summary`, `get_video_description`, `get_saved_filters`, `get_favorite_channels`, `get_channel_keywords`, `get_channel_history`, `get_channel_posting_insights`, `get_channel_ban_risk`, `get_channel_audience`, `get_changelogs`.
<!-- END GENERATED MCP TOOLS -->

When you ask a question, your AI client sends tool arguments such as a keyword, channel URL or date range to the Bazutte MCP server. Bazutte uses OAuth to sign you in and records each call to count usage. The plugin does not read your files or send your full conversation to Bazutte.

This is not an official YouTube plugin. YouTube is a trademark of Google LLC.

## Help

The directory listing links to the setup guide, support form, privacy policy and terms of service.
