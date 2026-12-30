# ultradevx.github.io

The home page of Mohammed Khalid, at https://ultradevx.dev/. It links to two projects:

- [Portfolio](https://portfolio.ultradevx.dev/), from [ultradevx/portfolio](https://github.com/ultradevx/portfolio)
- [Oopsdex](https://oopsdex.ultradevx.dev/), from [ultradevx/oopsdex](https://github.com/ultradevx/oopsdex)

It is plain HTML and CSS, without a framework or a build step.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The home page |
| `404.html` | The page for a wrong address |
| `style.css` | The style of both pages. The black is the one from the logo |
| `ultradevx-logo.svg` | The Ultradevx logo on the page |
| `ultradevx-logo.png`, `ultradevx-logo-with-name.png` | The logo for Google Images. The page tells Google about them in `sitemap.xml` and at the top of `index.html` |
| `icon.svg`, `ultradevx-share.png` | The browser tab icon, and the picture shown when someone shares the link |
| `favicon-48.png`, `favicon-96.png`, `icon-192.png`, `apple-touch-icon.png` | The same icon as PNG, for search results and phones |
| `favicon.ico` | The same icon, for programs that only look for this file |
| `fonts/` | The font Archivo and its license |
| `.github/workflows/check.yml` | Checks the HTML and the links on every pull request |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are |
| `CNAME` | The domain of the site, `ultradevx.dev` |
| `robots.txt`, `sitemap.xml` | Tell search engines that they may read the site, and which pages it has |

## Run it

```sh
python3 -m http.server
```

Then open `localhost:8000` in a browser.

## Publish

GitHub Pages publishes the `master` branch after every merge.

The file `CNAME` gives the site its own domain, `ultradevx.dev`. The domain is at Cloudflare, and its DNS points to GitHub Pages. The projects have their own subdomains: `portfolio.ultradevx.dev` and `oopsdex.ultradevx.dev`.
