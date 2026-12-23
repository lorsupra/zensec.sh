# zensec.sh

Source for https://zensec.sh, the ZenSec website.

Plain HTML and CSS served by GitHub Pages from the `main` branch. No build step.

- `index.html`: home page and Kunado overview
- `security/`, `privacy/`: policy pages
- `.well-known/security.txt`: security contact (RFC 9116). Update `Expires` before 2027-12-18.
- `.nojekyll`: tells GitHub Pages to serve files as-is, so `.well-known/` gets published
- `CNAME`: the custom domain
- `assets/fonts/`: Atkinson Hyperlegible, served from this repo under the SIL Open Font License (`OFL.txt`)
- `assets/og.png`: the preview image shown when someone shares a link to the site
- The deadline table on the home page comes from FedRAMP's rules file, release CR26.v33. Regenerate it when the app moves to a new release.
