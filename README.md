# johannes-schlueter.de — Hugo site

Bilingual (English `/`, German `/de/`) one-page site with a split hero, two parallel timelines (engineering / public service), a shared "throughline" section and an at-a-glance grid. Built with the bundled `duality` theme. Needs Hugo **extended ≥ 0.158**.

```
hugo server        # live preview at http://localhost:1313 (German: /de/)
hugo --gc --minify # production build into ./public
```

## Where to edit what

| What | File |
|---|---|
| Hero eyebrows, tagline, intro paragraph | `content/_index.md` |
| Engineering timeline (one file per entry) | `content/engineering/*.md` — `period`, `title`, `weight`, body |
| Colleague quotes | front matter of `content/engineering/_index.md` (`quotes:`) |
| Public-service timeline | `content/public-service/*.md` |
| Throughline text and diagram labels | `content/philosophy/_index.md` |
| "At a glance" cards | `content/glance/*.md` (`track: dev` or `civic`) |
| Footer columns, links, legal links | `content/footer/_index.md` |
| Impressum / legal notice | `content/impressum.md` |
| Navigation, page titles, descriptions | `hugo.toml` → `[languages.*]` |
| Contact e-mail (shown in footer when set) | `hugo.toml` → `params.contact.email` |
| Domain | `hugo.toml` → `baseURL` |

Entries are ordered by `weight`. In body text, `**bold**` and `` `code` `` work; `{{< accent teal >}}…{{< /accent >}}` (or `brick`) colours a phrase in the intro.

## Translations

Every content file has a German twin with the same name plus `.de`: `10-consulting.md` ↔ `10-consulting.de.md`. Edit both when you change an entry; the language switcher in the navigation links each page to its twin. A new entry only appears in a language once its file exists for it, so add both files.

Colleague quotes stay in their original English in the German version (`lang: en` in front matter) rather than being translated.

To make German the default language, set `defaultContentLanguage = "de"` in `hugo.toml` and swap the two `weight` values; English then moves to `/en/`.

## Deployment (Cloudflare Pages via GitHub Actions)

`.github/workflows/deploy.yml` builds the site with a pinned Hugo on every push and pull request, then uploads `public/` to Cloudflare Pages with Wrangler. A push to `hugo` (the Pages project's production branch) goes live. A pull request from a branch of this repository gets a preview at `https://<branch>.<project>.pages.dev`. Until the two secrets below exist (and always for forks and Dependabot), the workflow only builds and leaves a warning.

The build runs with `--panicOnWarning`, so a deprecation warning after a Hugo upgrade fails the build instead of slipping through.

One-time setup:

1. In the Cloudflare dashboard, create an API token: Manage Account → Account API Tokens → Create Token → Custom token, with the permission *Account → Cloudflare Pages → Edit*. The account ID is the 32-character hex string in the dashboard URL after you log in (`dash.cloudflare.com/<account-id>/…`).
2. Create the Pages project as a direct-upload project (no Node needed). The name must match `PAGES_PROJECT` in the workflow, and `production_branch` must be the branch the workflow deploys live:
   ```
   curl -sS -X POST "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/pages/projects" \
     -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" -H "Content-Type: application/json" \
     --data '{"name":"johannes-schlueter","production_branch":"hugo"}'
   ```
   Do **not** also connect the repository to Pages in the dashboard: that makes a second, Git-built project. A direct-upload project cannot be switched to Git integration later, and its production branch can only be changed through the API (`PATCH` the same URL plus `/johannes-schlueter` with `{"production_branch":"…"}`).
3. In the GitHub repository, under Settings → Secrets and variables → Actions, add the secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
4. Push to `hugo`. (The Actions tab only offers *Run workflow* once the workflow is also on the repository's default branch.)
5. Add the domain under the Pages project's Custom domains, and set `baseURL` in `hugo.toml` to it. An apex domain (`example.de`) needs its DNS (nameservers) on Cloudflare; a subdomain only needs a CNAME to `johannes-schlueter.pages.dev`, added after the dashboard step.

Hugo and Wrangler versions are pinned in the workflow's `env:` block; bump them by hand. Dependabot (`.github/dependabot.yml`) keeps the GitHub Actions themselves up to date.

`static/_headers` sets security headers and cache lifetimes; Cloudflare Pages reads it from the upload.

## Before going live

- Set `baseURL`, fill in `content/impressum.md` and `content/impressum.de.md`, and add the contact e-mail.
- A privacy policy (Datenschutzerklärung) is also required in Germany; add a page and a link under `legal:` in both footer files.
- Fonts (Fraunces, IBM Plex) are self-hosted from `themes/duality/static/fonts`, so visitors' browsers make no requests to Google.
