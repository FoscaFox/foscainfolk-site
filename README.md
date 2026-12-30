# foscainfolk-site

page

Static bilingual signup page for Fosca in Folk, intended for GitHub Pages at `https://foscainfolk.eu/`.

## Files

- `index.html`: Italian and English content, privacy notices, styles and language selection.
- `CNAME`: custom domain for GitHub Pages.
- `.nojekyll`: static deployment without Jekyll processing.
- `favicon.svg` and `favicon-32.png`: cream “F” browser icon with PNG fallback.

## Editing

Open `index.html` to change copy, styles or the two Brevo iframe URLs. The CSS variable `--form-height` controls the iframe height; adjust it if a form is clipped on desktop or mobile.

## Deployment

Push the site branch and open a pull request. After merging, configure **Settings → Pages → Deploy from a branch → main / (root)** and set the custom domain to `foscainfolk.eu`.

Set the privacy links inside the two Brevo forms to:

- IT: `https://foscainfolk.eu/?lang=it#privacy-it`
- EN: `https://foscainfolk.eu/?lang=en#privacy-en`

Review the privacy text against your actual processing and legal requirements before production.
