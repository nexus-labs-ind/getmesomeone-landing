# GetMeSomeone Landing Page (`getmesomeone.work.gd`)

Lightweight, zero-dependency static landing page hosted on **GitHub Pages** for [https://getmesomeone.work.gd](https://getmesomeone.work.gd) while the full web and mobile applications are prepared for launch.

## Files

* [`index.html`](./index.html) — Semantic, accessible coming-soon landing page (light/dark OS theme adaptive)
* [`styles.css`](./styles.css) — Modern layered CSS (`@layer`, `@container`, `clamp()`, `light-dark()` with `prefers-color-scheme` fallback)
* [`404.html`](./404.html) — Branded GitHub Pages 404 fallback
* [`favicon.svg`](./favicon.svg) — Inline-ready SVG brand mark
* [`CNAME`](./CNAME) — Custom domain binding (`getmesomeone.work.gd`)
* [`.nojekyll`](./.nojekyll) — Disables Jekyll processing for direct static serving

## Local Preview

```bash
python3 -m http.server 8080
# Open http://localhost:8080
```

## DNS Configuration (`freedomain.one` / DNSExit)

Point bare `getmesomeone.work.gd` to GitHub Pages using these four `A` records (remove any old conflicting `A` record first):

| Type | Host / Name | Value |
| :--- | :--- | :--- |
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |

*(Optional for `www.getmesomeone.work.gd`: add a `CNAME` record with Host `www` pointing to `nexus-labs-ind.github.io`.)*

Once DNS propagates, enable **Enforce HTTPS** in **Settings → Pages**.
