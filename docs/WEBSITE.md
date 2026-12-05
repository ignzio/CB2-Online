# The website and the public home of the project

The public repository's GitHub Pages source is **`main` / `/docs`**. GitHub Pages only offers the repository root (`/`) or `/docs`, so the website files must be in the public repository's root `docs/` directory:

| File | What |
|---|---|
| `docs/index.html` | the text of the page |
| `docs/style.css` | the look |
| `docs/app.js` | reads the latest release from the GitHub API and draws the milestone bars and donation buttons |
| `docs/config.js` | the repository, donation links, amount raised and the milestones |
| `docs/img/` | screenshots (shared with the README) |
| `docs/sitemap.xml` | the canonical page URL for search engines |
| `docs/.nojekyll` | tells Pages not to run Jekyll, so the Markdown documents next to the page are served as they are |

This checkout stores the website under `cb2-viewer/docs/`, not the repository-root `docs/` configured for Pages. Publishing changes from this checkout requires transferring the website files to the public repository's `docs/` directory and deploying them on its configured branch; simply pushing the nested directory will not update the site. Preserve the public repository's other documentation when transferring files.

## Search visibility

The canonical address is `https://ignaziogandolfo.dev/CB2-Online/` (the GitHub Pages address redirects there). If the domain changes, update the canonical URL, Open Graph URLs and structured data in `index.html`, and the URL in `sitemap.xml`. Confirm that both the page and `https://ignaziogandolfo.dev/CB2-Online/sitemap.xml` return HTTP 200; both did when checked on 5 December 2026. The domain's `robots.txt` allows crawling, but its advertised domain sitemap does not include CB2-Online. Submit the project sitemap directly in Search Console, or add the project URL to the domain sitemap in the portfolio repository. A `robots.txt` inside `/CB2-Online/` will not control the domain.

### Google Search Console setup

1. Add a **URL-prefix property** for `https://ignaziogandolfo.dev/CB2-Online/` in [Search Console](https://search.google.com/search-console/welcome).
2. For the HTML-file verification supplied for this site, publish `google4017867bba3736ce.html` alongside `index.html`. Verify that `https://ignaziogandolfo.dev/CB2-Online/google4017867bba3736ce.html` returns HTTP 200 with `google-site-verification: google4017867bba3736ce.html`, then click **Verify**. Keep this file published after verification.
3. Under **Sitemaps**, submit `https://ignaziogandolfo.dev/CB2-Online/sitemap.xml`.
4. Under **URL Inspection**, inspect `https://ignaziogandolfo.dev/CB2-Online/`, run **Test live URL**, and choose **Request indexing** if offered. If Google reports an exclusion, use its exact reason to diagnose it.

Search results from other search engines do not confirm Google indexing. Search Console distinguishes an unindexed page from an indexed page that ranks poorly. Indexing requests are not guarantees of inclusion or ranking; repeated requests do not speed up crawling. The website's Search Console property also does not control indexing of the GitHub repository.

Where everything lives:

| What | Where |
|---|---|
| Downloads (the zip, `Crash2.exe`, `Crash2-Server.exe`) | GitHub **Releases** of `ignzio/CB2-Online` |
| The page people read | `docs/` -> GitHub **Pages** (`https://ignzio.github.io/CB2-Online/`, or the account's custom domain if one is set) |
| Bug reports | **Issues** (Esc > Report a bug opens a prefilled one) |
| The in-game updater | reads the latest release (no login is needed while the repository is public) |

**The repository has to stay public** for all of this: a release of a private repository cannot be downloaded without a login, the updater cannot read it, and GitHub Pages for a private repository needs a
paid plan (and then serves the page publicly anyway, but the downloads would still need a login). If the source code must be private, keep a separate public repository for releases and the website
(`site/config.js` -> `repo`, `cmake -DCB2_RELEASE_REPO=owner/name`, `tools\make_release.ps1 -Repo owner/name`) and copy `docs/index.html`, `style.css`, `app.js`, `config.js`, `.nojekyll` and `img/` there.

## Editing the page

`docs/index.html` (text, including the "Where this is going" section), `docs/style.css`, `docs/config.js` (repository, donation links, amounts and the milestones). Screenshots are in `docs/img/`; replace them or add
footage (a `<video>` in the hero works well). Open `docs/index.html` in a browser to preview it (or `python -m http.server` in `docs/`); the download section reads the latest release live from the GitHub API.

The temple background and transparent logo and object artwork are also in `docs/img/`. The fixed background provides the scrolling parallax effect, and the objects float and respond to pointer movement or activation. These effects are disabled for visitors who prefer reduced motion.
The first quick card loads the YouTube launch trailer only when activated; its thumbnail and the multiplayer-level image are frames from that trailer. A direct YouTube link remains available if embedding is blocked.
The illustrated Features and Install guide cards use the existing page descriptions; keep planned features in the roadmap rather than presenting them as available.

Milestones (`config.js`): `status` is `done`, `active` or `planned`; `goal` is the cumulative amount that has to be raised for it; the bars follow `raised`, which you update by hand.
The current list: online multiplayer (done), native world renderer (in progress), speedrun multiplayer, dedicated servers, native water/ice, co-op mode, skins, level editor, custom levels, freeroam. Goals are in US dollars (what GitHub Sponsors pays in).

## GitHub Sponsors: the button and the automatic totals

The donation section shows GitHub's own *Sponsor* button (`config.js` -> `donate` -> `iframe`), and `.github/FUNDING.yml` puts a Sponsor button on the repository page.

The milestone bars and "Raised so far" follow the money automatically:

1. `tools/update_sponsors.py` asks the GitHub GraphQL API (`viewer.sponsorshipsAsMaintainer`, private sponsors included, only the totals are kept) and writes `docs/sponsors.json`:
   `raised` = every one-time sponsorship ever made + the monthly pledges that are active now (GitHub gives no history of cancelled monthly payments), in US dollars.
2. `.github/workflows/sponsors.yml` runs it every 3 hours (and on demand: Actions > *Update sponsors total* > *Run workflow*), commits the file when the numbers changed, and asks Pages to rebuild.
3. `docs/app.js` reads `sponsors.json`, adds it to the hand-typed `raised` of `config.js` (use that for Ko-fi, PayPal ...), fills the bars, and marks a *planned* milestone **Funded** when its goal is reached.
   *Done* and *In progress* stay manual: money does not finish a feature. Without a `sponsors.json` the page simply shows the typed-in amount.

**One-time setup (needs you):** the default Actions token cannot read Sponsors, so create a **classic** personal access token with the `read:user` scope on the sponsored account (GitHub > Settings > Developer settings >
Personal access tokens > Tokens (classic)) and add it to this repository as the secret `SPONSORS_TOKEN` (Settings > Secrets and variables > Actions). Until then the workflow only prints a notice. Test it by hand with
`SPONSORS_TOKEN=<token> python tools/update_sponsors.py`.

There is no way to read Sponsors from the page's own JavaScript without a token (the data is private to the maintainer), which is why a scheduled job writes a static file. Amounts from other platforms are not read.

## Donations

The page only links to services you set up (Ko-fi, GitHub Sponsors, PayPal ...; an empty `url` hides the button). It says that donations support the development of the open-source tools and unlock nothing. Keep it that way:
the game belongs to its rights holders, so do not sell access, perks inside the game or anything that contains game data, and do not use the game's name for products.
