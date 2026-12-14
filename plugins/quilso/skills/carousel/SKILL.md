---
name: carousel
description: Make a multi-slide carousel (LinkedIn, Instagram) or a multi-page PDF with Quilso. Use when the user asks for a carousel, slides, a swipe post or a short document.
---

# A carousel

Follow the design loop in the `quilso` skill. A carousel is one design with one page per slide:

1. **Plan** with `plan_design`, saying how many slides and the platform.
2. **Write every slide:** keep the type scale and the margins the same on each page, and the story going from slide to
   slide (hook, points, call to action).
3. **Check** with `verify_design`. It checks every page.
4. **Render:**
   - images (one file per slide): `render_design` with `response.format` `png` or `jpeg`;
   - a LinkedIn document: `response.format` `pdf`. A PDF costs 1 credit per page.
5. **Show** the links in slide order.
