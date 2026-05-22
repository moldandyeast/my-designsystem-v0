# MY System · Design System v1.5

Interactive design system reference — typography, color tokens, components, and exportable JSON tokens. Self-contained static site with no build step.

## Local preview

Open `index.html` in a browser, or run:

```bash
npx wrangler pages dev .
```

## Deploy to Cloudflare Pages

### Option A — Connect GitHub (recommended)

1. Push this repo to GitHub (see below).
2. In [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select this repository.
4. Configure build settings:
   - **Framework preset:** None
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/` (root)
5. Deploy. Your site will be live at `https://<project-name>.pages.dev`.

Cloudflare reads `wrangler.toml` and `_headers` from the repo automatically.

### Option B — Deploy from CLI

```bash
npx wrangler pages project create my-designsystem --production-branch main
npx wrangler pages deploy . --project-name my-designsystem
```

## GitHub setup

```bash
git init
git add .
git commit -m "Initial commit: MY System design system v1.5"
gh repo create my-designsystem-v0 --public --source=. --remote=origin --push
```

Replace `my-designsystem-v0` with your preferred repo name. Use `--private` instead of `--public` if needed.

## Project structure

```
.
├── index.html      # Design system (single-page app)
├── _headers        # Cloudflare Pages security headers
├── wrangler.toml   # Cloudflare Pages config
└── README.md
```

## License

All rights reserved unless otherwise specified.
