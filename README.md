# Viibeo MCP server

[Viibeo](https://www.viibeo.com) makes short videos from a sentence, a product
link or your own footage, then posts them to TikTok, Instagram Reels and
YouTube Shorts. This repository describes its remote MCP server, for MCP
clients and directories. The server is hosted by Viibeo: there is nothing to
install or run, and its source code is not here.

- Endpoint: `https://www.viibeo.com/api/mcp` (streamable HTTP)
- Sign-in: OAuth, or an API key sent as `Authorization: Bearer vii_...`
- Docs: https://www.viibeo.com/agents
- Plan: Lite or above. Autopilot series need Starter or above. There is no
  free plan; see [prices and the trial](https://www.viibeo.com/pricing)

## Setup

**Claude**: open Connectors, choose Add custom connector and paste
`https://www.viibeo.com/api/mcp`. Sign in to Viibeo and choose Allow.

**ChatGPT**: where your plan accepts custom MCP servers, add one with the same
address and sign in.

**Claude Code**

```bash
claude mcp add --transport http viibeo https://www.viibeo.com/api/mcp
```

Then open `/mcp` to sign in.

**Cursor** (`mcp.json`), with a key from Settings → Developers in Viibeo

```json
{
  "mcpServers": {
    "viibeo": {
      "url": "https://www.viibeo.com/api/mcp",
      "headers": { "Authorization": "Bearer vii_YOUR_API_KEY" }
    }
  }
}
```

Never commit your key. To post videos, first connect your TikTok, Instagram or
YouTube account in Viibeo, under Settings.

## What to ask

> Make a 30-second faceless short about ships that vanished. Tell me the
> credit cost and wait for my OK, then give me the link when it is ready.

> Find what is going viral on TikTok in scary facts and show me the top 5.
> Don't make anything yet.

> Prepare that video for posting. Show me the caption and the TikTok account it
> will go to, ask me who can see it, and post it only after I say yes.

> Set up a daily series of scary facts for my TikTok account at 6 pm Paris
> time. Keep each video for me to review, and show me the settings before you
> create it.

## Tools

**Make a video.** Creating a video spends credits. The upload link is free.

| Tool                    | What it does                                                             |
| ----------------------- | ------------------------------------------------------------------------ |
| `create_short`          | A faceless short from one idea: script, voice, pictures, captions, music |
| `create_animated_ads`   | 3D animated ads from a product page link                                 |
| `create_ugc_ad`         | An AI creator talks about your product to camera                         |
| `create_clips`          | Vertical clips from a long talking video                                 |
| `edit_my_video`         | Cuts, captions, b-roll and music on a video you filmed                   |
| `get_video_upload_link` | A link to upload a video file for `edit_my_video`                        |
| `remix_video`           | An original short built on the structure of a viral one                  |
| `create_living_things`  | A silent 3D film where everyday objects come alive                       |
| `create_drawing_alive`  | A short animation of your drawing                                        |
| `remake_example`        | A new take of one of Viibeo's example videos                             |

**Follow and fetch**

| Tool                    | What it does                         |
| ----------------------- | ------------------------------------ |
| `get_generation_status` | Where a video job is                 |
| `get_video`             | Details and scene summary of a video |
| `list_my_videos`        | Your videos                          |
| `get_my_credits`        | Credit balance and plan              |
| `get_usage`             | Plan, credits and API calls left     |

**Download and publish**

| Tool                   | What it does                             |
| ---------------------- | ---------------------------------------- |
| `start_export`         | Prepares the MP4                         |
| `get_render_status`    | Gives the download link when it is ready |
| `list_social_accounts` | Your connected accounts                  |
| `publish_video`        | Posts a finished video at once           |

**Run Autopilot**

| Tool                       | What it does                                        |
| -------------------------- | --------------------------------------------------- |
| `create_autopilot_series`  | A series that makes and posts videos on a schedule  |
| `list_autopilot_series`    | Your series                                         |
| `list_autopilot_episodes`  | The episodes of a series and where they were posted |
| `update_autopilot_series`  | Changes a series                                    |
| `pause_autopilot_series`   | Switches a series off                               |
| `resume_autopilot_series`  | Switches it back on                                 |
| `run_autopilot_series_now` | Makes the next episode now                          |
| `delete_autopilot_series`  | Deletes a series; its videos stay                   |

**Find what to make**

| Tool                | What it does                                    |
| ------------------- | ----------------------------------------------- |
| `suggest_ideas`     | Ideas written for a niche                       |
| `find_viral_videos` | Shorts that beat the usual views of their niche |
| `list_examples`     | Example videos with the prompt behind each one  |
| `list_looks`        | Editing looks                                   |
| `list_music`        | Background music                                |
| `list_ugc_creators` | AI creators for ads                             |

## Before it spends or posts

- `publish_video` refuses a TikTok post unless the assistant sends who can see
  it and says that you agreed. The assistant reports your answer, so keep your
  app's own approval on for this tool.
- An Autopilot series posts by itself once it is set up, TikTok included. Ask
  for `deliveryMode: "review"` to see each video first, or `"hold"` to have 24
  hours to stop it.
- Videos posted to TikTok through this server carry its AI-generated label.
- A key can be limited to reading. Create and revoke keys in Settings →
  Developers.

## Files

| File                                      | Read by                   |
| ----------------------------------------- | ------------------------- |
| `server.json`                             | The official MCP Registry |
| `glama.json`                              | Glama                     |
| `.mcp.json`, `.claude-plugin/plugin.json` | Claude Code               |
| `gemini-extension.json`                   | Gemini CLI                |
| `SKILL.md`                                | Agents that load skills   |

## Help

Write to contact@viibeo.com. Viibeo is not affiliated with TikTok, Instagram
or YouTube.

## License

MIT for the files in this repository. Use of the Viibeo service is covered by
its [terms](https://www.viibeo.com/terms) and
[privacy policy](https://www.viibeo.com/privacy).
