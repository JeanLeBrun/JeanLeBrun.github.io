# SCOM blog — draft scaffold (prepared 2026-12-09)

Free GitHub Pages blog for Jean, modelled on RamblingCookieMonster's site.

## The plan (one decision from Jean)

1. Jean says yes to creating the repo directly from Muse (skipping the
   browser repo-picker step that asked for a Muse/Meta login).
2. Create public repo **`JeanLeBrun.github.io`** on GitHub account
   **JeanLeBrun** (already connected 2026-12-09).
3. Push the files in this folder. GitHub Pages builds the Jekyll site
   automatically — no hosting cost, no custom domain needed.
4. Site goes live at **https://JeanLeBrun.github.io**

## Why this setup

- RamblingCookieMonster's blog runs on GitHub Pages + Jekyll and uses the
  **Minimal Mistakes** theme (`mmistakes/minimal-mistakes`), loaded here
  as a `remote_theme` — so Jean gets the same look/feel with no theme
  files to maintain.
- Posts are Markdown files in `_posts/` with PowerShell code highlighting
  via rouge, which GitHub Pages provides out of the box.
- Kevin Holman's site is the other reference Jean liked; it is a classic
  chronological blog, which this layout also gives (home page = post list).

## Files

- `_config.yml` — site title, theme, plugins. Skin is `air`; change
  `minimal_mistakes_skin` to try another look.
- `index.md` — home page.
- `_posts/2026-12-09-welcome.md` — draft starter post; Jean should rewrite
  it with a real first story before publishing.

## Open questions for Jean (not blockers)

- Blog title: "SCOM Field Notes" is a placeholder — rename freely.
- First real post: which field story should lead? (e.g. a noisy management
  pack, an alert storm, an upgrade.)
- Custom domain later? Optional, ~$10–15/year for the name only; hosting
  stays free.
