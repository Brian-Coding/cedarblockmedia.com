# cedarblockmedia.com

Static website for **Cedar Block Media LLC** (label: **Cedar Block**), hosted free on GitHub Pages.

- Live (once DNS points here): https://cedarblockmedia.com/
- GitHub Pages URL: https://brian-coding.github.io/cedarblockmedia.com/

## Pages

| Page | URL | File |
|---|---|---|
| Home | `/` | `index.html` |
| Support | `/support` (also `/support/`) | `support/index.html` |
| Privacy Policy | `/privacy` (also `/privacy/`) | `privacy/index.html` |
| Not found | any missing path | `404.html` |

The Support and Privacy URLs are the ones Relative Logic uses: `release.config.ts` on
`Brian-Coding/App-Family-Tree-Builder` `develop` sets
`supportUrl: "https://cedarblockmedia.com/support"` and
`privacyUrl: "https://cedarblockmedia.com/privacy"` (the Credits screen's
"Public support page" and "Published privacy page" buttons). **Do not rename those folders.**

## Editing

Plain HTML and CSS, no build step. Shared styles are in `assets/style.css`.
`CNAME` holds the custom domain `cedarblockmedia.com`; `.nojekyll` turns off Jekyll processing.
Push to `main` and GitHub Pages republishes automatically.

If the privacy policy text changes, update the effective date. Don't add analytics or
advertising scripts without updating the "This website" section of the privacy policy.
