# Sample Trades Site (Summit Ridge Concrete)

A single-file, mobile-first demo website for a fictional Calgary concrete
contractor. It exists to show prospective small-business clients what a fast
"get a quote" site looks like.

- `index.html` is self-contained (no build step, no dependencies).
- The quote form is a demo and sends nothing. For a real client, wire it to
  Formspree, Netlify Forms or a Cloudflare Pages Function.
- Before sending to prospects: replace "Your Name" and the email in the
  footer, then host it (Cloudflare Pages, Netlify or Vercel are all free).
- Swap the gradient tiles for real project photos on client builds.
