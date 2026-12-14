---
name: brand-kit
description: Set up or review a brand in Quilso, from a company's website and the user's own files. Use when the user wants their brand colours, fonts and logo in Quilso, or asks what Quilso knows about their brand.
---

# A brand kit

1. **Scan the website:** `scan_brand_website` with the company's site. It reads the colours, fonts and logo (25 s to
   a minute; cached for later calls).
2. **Show** what it found (`get_brand_kit`) and ask what is wrong or missing.
3. **Save the user's own files** to the Brand Library, which wins over what the scan found:
   - a logo or photo with a public URL: `upload_brand_image`; a font file: `upload_brand_font`;
   - files on their device: `create_upload_url`, then `confirm_upload`;
   - exact colours: `add_brand_color`.
4. **Use it:** pass `brand: "<domain>"` to every render. The user's uploaded fonts come before the site's fonts.
