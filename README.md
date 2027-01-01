# speakerlinkdoctor.app

The website for Link Doctor for Sonos: home, support and privacy policy.

- `site/` is the whole website. Publish it with `npx wrangler deploy`, which
  puts it live at once. Merging does not publish it.
- `index.html`, `privacy.html` and `style.css` at the top are the old GitHub
  Pages address, which only forwards here. Apps up to build 34 link to it, so
  keep them. Merging to `main` does publish those.
- Mail to support@speakerlinkdoctor.app is forwarded by Cloudflare Email
  Routing.
- A change to what the app sends or stores needs the privacy policy changed
  first, with a new effective date.
