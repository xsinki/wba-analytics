# WBA Analytics — product presentation site

A bilingual static website for WBA Analytics, built with plain HTML, CSS and JavaScript. No build step, Node.js, PHP or database is required to host the presentation.

## Site structure

- `index.html` — Russian edition.
- `en/index.html` — English edition.
- `styles.css` — shared responsive design, animations and visual states.
- `script.js` — mobile navigation, scroll progress and reveal animations.
- `assets/ai-insights-preview.png` — WBA Analytics interface screenshot.
- `assets/favicon.svg` — site icon.
- `.nojekyll` — disables Jekyll processing on GitHub Pages.

The language switch in the header links the two editions. Both pages use the same visual system and shared assets.

## 1. Create a GitHub repository

1. Sign in to GitHub and select **New repository**.
2. Give it a name, for example `wba-analytics-site`.
3. Choose **Public** if you are using GitHub Free for Pages hosting.
4. Select **Create repository**.

## 2. Upload the site

1. Unzip `wba-analytics-presentation.zip` on your computer.
2. Open the repository on GitHub.
3. Select **Add file → Upload files**.
4. Upload the contents of the `wba-analytics-presentation` folder, including `index.html`, `styles.css`, `script.js`, `README.md`, `.nojekyll`, `assets/` and `en/`.
5. Commit the changes.

The repository root must contain `index.html` and the `en` folder. Do not upload an extra wrapper folder around the site files.

## 3. Enable GitHub Pages

1. Open **Settings → Pages** in the repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`.
4. Save the settings.
5. GitHub will publish the site at an address similar to `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

The Russian page opens at the root URL. The English page is available at `/en/`. New commits are published automatically.

## 4. Connect a custom domain

Choose whether the main address will be the apex domain (`example.com`) or the `www` subdomain (`www.example.com`). Replace `example.com` with your own domain.

### Apex domain: `example.com`

1. In GitHub, open **Profile → Settings → Pages → Add a domain** and add the domain verification TXT record shown by GitHub at your DNS provider.
2. In the repository, open **Settings → Pages**.
3. Enter `example.com` in **Custom domain** and save.
4. At your DNS provider, create these four `A` records:

| Type | Host | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

Optional IPv6 `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.

### `www` subdomain: `www.example.com`

1. Enter `www.example.com` under **Settings → Pages → Custom domain** and save.
2. Create this DNS record:

| Type | Host | Value |
|---|---|---|
| CNAME | `www` | `YOUR-USERNAME.github.io` |

Use the GitHub Pages host only — no `https://` and no repository name.

### HTTPS

After DNS has propagated and GitHub has issued the certificate, enable **Enforce HTTPS** under **Settings → Pages**. DNS changes can take up to 24 hours to propagate.

## 5. Check DNS in Windows PowerShell

Replace `example.com` with your domain:

```powershell
Resolve-DnsName example.com -Type A
Resolve-DnsName www.example.com -Type CNAME
```

## 6. Edit the site

- Russian content: `index.html`.
- English content: `en/index.html`.
- Shared layout, colors, responsive rules and animations: `styles.css`.
- Menu and scroll behaviour: `script.js`.
- Interface screenshot: replace `assets/ai-insights-preview.png` while keeping the same filename, or update the image path in both HTML pages.

## Important

GitHub Pages hosts this product presentation only. The WBA Analytics plugin itself must be installed separately in a WordPress site with WooCommerce. The presentation site does not execute WordPress or PHP plugin code.

## GitHub documentation

- [Configure a publishing source for GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Managing a custom domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [Verifying your custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-github-pages/verifying-your-custom-domain-for-github-pages)
