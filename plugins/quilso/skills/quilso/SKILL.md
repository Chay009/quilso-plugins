---
name: quilso
description: Make on-brand images, carousels, documents and animated graphics with Quilso. Use whenever the user wants a social post, ad, thumbnail, banner, OG image, certificate, PDF or other marketing visual, wants many variants from one design, an image link that changes per viewer, or wants to work with their brand kit, templates or credits in Quilso.
---

# Quilso

Quilso turns a design into finished files: PNG, WebP, JPEG, SVG, PDF, and animated GIF, APNG or WebP. You write the
design; Quilso checks, renders and stores it. Every tool is on the Quilso connector.

## The design loop

1. **Read the format once per conversation:** `get_design_spec`. It explains Quilso JSON (one node tree per page) and
   HTML. Don't read it again for each design.
2. **Plan:** `plan_design` with the user's brief, in their own words. It returns the canvas sizes for the format and
   the layouts that work for it, with how much copy each part holds. Pass `brand` to also get the brand's colours and
   type, contrast-checked. Follow it unless the user asked for something else.
3. **Write the whole design in one go:** finished copy, real images, every page. Not a draft to fill in later.
4. **Check:** `verify_design`. Fix what it reports, then check again. Never render a design that failed the check.
5. **Render:**
   - a one-off: `render_design`;
   - something the user will reuse with new text or images: `create_template`, then `render_template`.
6. **Show the result:** give the user the file links. They last 7 days, so offer to re-render older work rather than
   resending a dead link.

To revise a saved template, change only what changed: `patch_template_elements` for a few elements, `update_template`
for larger edits. Then render again.

## Brand

- **A company's website:** `scan_brand_website` once per company. It takes 25 s to a minute and the kit is cached.
  Then pass `brand: "<domain>"` (e.g. `"stripe.com"`) to any render.
- **The user's own logos, fonts, photos, video and audio** go in the Brand Library:
  - with a public URL: `upload_brand_image`, `upload_brand_font`, `upload_brand_video`, `upload_brand_audio`;
  - a file on the user's device: `create_upload_url` gives a page or link where they pick the file, then
    `confirm_upload`.
- **A subject without its background:** `remove_background` on a Brand Library image or a public image. The same
  picture again returns the saved cut-out at no cost.

## Many variants

- **A few renders:** `render_template` with `modifications`.
- **Many at once** (a post per product, a certificate per attendee): `batch_render`. Give each item an
  `idempotency_key`, so a retry returns the earlier file instead of rendering and billing again. Follow a batch with
  `get_render_job` (25 items per page; `failed_items` lists every failure).
- **An image that changes per viewer** (an email greeting with the name, an OG image per page): `create_dynamic_url`.
  Anyone with the link can change its fields, so put nothing private in them. Text fields on a link take at most 300
  characters.

## Motion

Animated output is `response.format` `gif` or `apng`, or `webp` with `response.animation`. A node's
`style.animation` names a keyframes rule in its page's `motion.keyframes`:

```json
{
	"keyframes": "rise",
	"steps": [
		{
			"offset": "from",
			"style": { "opacity": 0, "transform": "translateY(40px)" }
		},
		{ "offset": "to", "style": { "opacity": 1, "transform": "translateY(0)" } }
	]
}
```

used as `"animation": "rise 800ms ease-out 0ms 1 normal both"`. An `@keyframes` block in the page's `css` works too.

## Credits

- Renders spend render credits: 1 per image file, 1 per PDF page, 1 per second of video. Cut-outs spend AI credits:
  1 per new cut-out. Everything else is free: plans, checks, templates, the Brand Library, scans, listings.
- `get_account` shows what is left. A call that needs more than is left is refused before any work, so check before a
  large batch and tell the user what it will cost.
- Out of credits: say so and offer `manage_billing` (the billing page). Start a purchase (`start_checkout`) only when
  the user asks to buy a plan, and give them the link to open. Prices are before tax.

## Long work

Large or slow renders can run in the background: pass `async: true`, then follow `job_id` with `get_render_status`,
or `cancel_render` it. Clients that support MCP Tasks get a task instead.

## Saving calls

- Don't call `get_design_spec` or `plan_design` again for small changes to the same design.
- Use the brand kit from the scan, not a new scan, unless the user says the site changed.
- Prefer one `batch_render` over many single renders.
