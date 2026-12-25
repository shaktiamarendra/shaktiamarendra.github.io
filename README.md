# Shakti Amarendra — Personal Website

A responsive, single-page professional website built with HTML, CSS and vanilla JavaScript for GitHub Pages.

## Files
- `index.html` — page content and SEO metadata
- `style.css` — responsive visual design
- `script.js` — mobile navigation and dynamic copyright year
- `assets/favicon.svg` — site icon

## Publish on GitHub Pages
1. Review the content and links in `index.html`.
2. Copy the files and `assets/` folder into the root of `shaktiamarendra/shaktiamarendra.github.io` on the `main` branch.
3. In the repository, open **Settings → Pages** and confirm the publishing source is `main` / root.
4. GitHub Pages should publish the site at `https://shaktiamarendra.github.io`.

## Custom domain (when you own shaktiamarendra.in)
1. In GitHub profile settings → Pages, add and verify `shaktiamarendra.in` using the TXT record GitHub provides.
2. In the repository, open **Settings → Pages → Custom domain** and enter `shaktiamarendra.in`.
3. At your domain registrar, configure the apex A records:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
4. Add `www` as a CNAME pointing to `shaktiamarendra.github.io`.
5. Once GitHub verifies the DNS and provisions the certificate, enable **Enforce HTTPS**.

Do not add a `CNAME` file for `shaktiamarendra.in` until you own/control the domain and have configured it in GitHub Pages. Preserve any existing email DNS records at the registrar.

## Content review before launch
Please confirm current role wording, book publication status, professional links and any public contact details. The site intentionally does not publish a phone number or email address.
