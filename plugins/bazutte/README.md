# Bazutte

YouTube research, done with a single question to Claude. Claude answers with real view and subscriber counts from Bazutte's Japanese YouTube data, updated every day.

## Ask Claude to

- Find ideas that worked for channels your size
- See whether a video beat its channel's usual views, and by how much
- Ride trends early with keywords that are starting to rise
- Discover fast-growing competitors and sponsorship candidates
- See which other channels a channel's audience also watches
- Narrow channels and videos by estimated audience age and gender, genre, and on-camera presence
- Track the channels you starred on Bazutte and their videos this week
- Check a channel's name changes and ban history before you reach out
- Ask what is new in Bazutte

For example: "Use Bazutte to find videos that beat their channel's usual views this week among channels like mine."

## Install

Just sign in with your Bazutte account to connect. In Claude Code, run:

```text
/plugin install bazutte --marketplace bazutte/bazutte-plugins
```

Then sign in to Bazutte when prompted. For Claude on the web, Codex, and ChatGPT, follow the setup guide at https://info.bazutte.com/en/mcp.

## What it runs and sends

The plugin connects to the Bazutte MCP server and adds a research skill. All tools are read-only. They query only Bazutte's own database and never change anything in Bazutte or on YouTube.

<!-- BEGIN GENERATED MCP TOOLS -->
It provides 22 tools: `get_mcp_usage`, `get_video_ranking`, `get_channels`, `get_channel_detail`, `get_channel_title_changes`, `get_banned_channels`, `get_keyword_ranking`, `get_channel_videos`, `get_channel_change_report`, `get_similar_channels`, `get_channel_ranking`, `get_subscriber_growth_report`, `get_keyword_period_summary`, `get_video_description`, `get_saved_filters`, `get_favorite_channels`, `get_channel_keywords`, `get_channel_history`, `get_channel_posting_insights`, `get_channel_ban_risk`, `get_channel_audience`, `get_changelogs`.
<!-- END GENERATED MCP TOOLS -->

When you ask a question, your AI client sends the tool arguments it chooses (for example a keyword, a channel URL, or a date range) to `https://bazutte.com/mcp`. Bazutte uses OAuth to sign you in and records each call to count usage. The plugin does not read your files and does not send your conversation to Bazutte.

This is not an official YouTube plugin. YouTube is a trademark of Google LLC.

## Links

- Setup guide: https://info.bazutte.com/en/mcp
- Support: https://forms.gle/L9ZQ757jkqdDA4dJ8
- Privacy policy: https://info.bazutte.com/en/privacy
- Terms of service: https://info.bazutte.com/en/terms
- 日本語の案内 (Japanese guide): https://info.bazutte.com/mcp
