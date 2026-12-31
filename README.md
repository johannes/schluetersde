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

`.github/workflows/deploy.yml` builds the site with a pinned Hugo on every push and pull request, then uploads `public/` to Cloudflare Pages with Wrangler. A push to `main` goes live. A pull request from a branch of this repository gets a preview at `https://<branch>.<project>.pages.dev`. Until the two secrets below exist (and always for forks and Dependabot), the workflow only builds and leaves a warning.

The build runs with `--panicOnWarning`, so a deprecation warning after a Hugo upgrade fails the build instead of slipping through.

One-time setup:

1. Create the Pages project as a direct-upload project. Do **not** connect it to Git in the Cloudflare dashboard, or Cloudflare would build every push a second time:
   `npx wrangler pages project create johannes-schlueter --production-branch=main`
   The name must match `PAGES_PROJECT` in the workflow.
2. In the Cloudflare dashboard, create an API token (My Profile → API Tokens → Custom token) with the permission *Account → Cloudflare Pages → Edit*.
3. In the GitHub repository, under Settings → Secrets and variables → Actions, add the secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. The account ID is shown in the dashboard under Workers & Pages.
4. Add the domain under the Pages project's Custom domains, and set `baseURL` in `hugo.toml` to it.

Hugo and Wrangler versions are pinned in the workflow's `env:` block; bump them by hand. Dependabot (`.github/dependabot.yml`) keeps the GitHub Actions themselves up to date.

`static/_headers` sets security headers and cache lifetimes; Cloudflare Pages reads it from the upload.

## Before going live

- Set `baseURL`, fill in `content/impressum.md` and `content/impressum.de.md`, and add the contact e-mail.
- A privacy policy (Datenschutzerklärung) is also required in Germany; add a page and a link under `legal:` in both footer files.
- Fonts (Fraunces, IBM Plex) are self-hosted from `themes/duality/static/fonts`, so visitors' browsers make no requests to Google.
