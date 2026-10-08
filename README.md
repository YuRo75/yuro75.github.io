# yuro75.github.io

Personal GitHub Pages site for Yuri Roos.

## Structure

- `index.html` — landing page (`https://yuro75.github.io/`)
- `pdm-prompt-book/` — public HTML prompt library (`https://yuro75.github.io/pdm-prompt-book/`), opened from the landing-page card
- `sitemap.xml`, `robots.txt`, `site.webmanifest`, icons — site metadata

The homepage also links to the existing Hardloop Dashboard at
`https://hardloop-dashboard.pages.dev/`. That site retains its Cloudflare Access
login; no dashboard code or personal activity data is hosted in this repository.
The two compact cards sit side by side on desktop and stack on narrow screens.

The prompt library contains reusable templates, not the underlying business data.
Copilot and individual agents still require each visitor's own account and permissions.
The hosted mail bridge is disabled; feedback downloads an unsent email draft
without a contact address. Visitors must choose their own recipient before sending.
The separate source repository remains private. Only runtime files are published here,
without its Git history or development configuration.

## Local run

Serve the repository root locally:

```powershell
python -m http.server 8080 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8080/`.
