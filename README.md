# hvc-pledge

one-page cloudflare workers template that serves a `/hvc` pledge page with the `human value contribution.` embed from `https://hvc.aquariuslab.org/embed.js`.

```text
deploy flow
──────────────────────────────────────────────────────────────
01  click deploy to cloudflare on hvc.aquariuslab.org
02  cloudflare clones this repo and deploys ./public as static assets
03  visit /hvc (or /) on your workers.dev or custom domain
04  embed.js renders the monochrome badge and records your host once
```

## layout

```text
hvc-pledge/
├─ wrangler.toml          workers static assets config
└─ public/
   ├─ index.html          root pledge page
   └─ hvc/
      └─ index.html       /hvc pledge page
```

## local preview

```sh
npx wrangler dev
```

## license

unlicense / public domain. maintained by colony.technology.
