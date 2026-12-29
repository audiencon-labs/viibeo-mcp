---
name: viibeo
description: >
  Make faceless TikTok, Reels and Shorts videos, UGC creator ads and animated
  ads with the Viibeo MCP server, then download or post them. Use when the user
  wants a short video without filming, an ad from a product link, clips from a
  long video, or a series that posts on a schedule.
---

# Viibeo

Use the tools of the `viibeo` MCP server (`https://www.viibeo.com/api/mcp`).

## Make one video

1. Call `get_my_credits`. Tell the user what the video will cost and wait for a yes.
2. Call one create tool: `create_short` for an idea, `create_animated_ads` for a
   product link, `create_ugc_ad` for a creator talking to camera, `create_clips`
   for a long video, `edit_my_video` for footage the user filmed.
3. Poll `get_generation_status` with the `jobId`. Never repeat a create call to
   check on it: each one spends credits. On a retry, send the same
   `idempotency_key`.
4. Call `start_export`, then `get_render_status` for the MP4 link.

## Post it

1. Call `list_social_accounts` and show the account and the caption.
2. For TikTok, ask who can see the post. Do not choose for the user.
3. Call `publish_video` only after a clear yes.

## Run a series

`create_autopilot_series` posts on its own, visible to everyone. Show the
accounts, the schedule and `deliveryMode` first: `review` waits for the user,
`hold` posts after 24 hours unless stopped, `queue` posts at once.

## Rules

- There is no free plan. Never promise a free video.
- Never write fake reviews, testimonials or health claims.
- Use only pictures and footage the user has the right to use.
- Never print the user's API key.
