---
name: post
description: Make one social media post with Quilso (Instagram, LinkedIn, X, Facebook, a story or a thumbnail), on the user's brand. Use when the user asks for a single post or graphic.
---

# A social post

Follow the design loop in the `quilso` skill, with these choices:

1. **Brand first:** if the user named a company or site, `scan_brand_website` it (once), then pass
   `brand: "<domain>"`.
2. **Plan:** `plan_design` with the brief and the platform. It picks the size (for example 1080×1350 for an Instagram
   post, 1080×1920 for a story).
3. **Write and check:** write the design with the final copy, then `verify_design` until it passes.
4. **Render:** `render_design`, with the other platforms as `response.extraSizes` when the user wants several at once.
5. **Show** the file links, and offer to save the design as a template for the next post.
