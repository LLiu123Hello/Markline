# Markline handoff

Shared working notes for the owner and any AI assistant (Muse, ChatGPT, or others) helping with Markline. Read this before making changes, and update it when you finish a piece of work so the next assistant doesn't redo it.

## What Markline is

- Final-exam and weighted grade calculator, live at https://lliu123hello.github.io/Markline/
- Static site on GitHub Pages from this repo: `index.html`, `weighted-grade-guide/index.html`, `sitemap.xml`
- Instagram: @getmarkline (first post live 2026-12-31 via Upload-Post)
- Google Search Console verified for the GitHub Pages site on 2027-01-01

## Ground rules

- Grades and course names stay in the visitor's browser. Never send them to analytics or any server.
- Analytics is opt-in only: GoatCounter (site code `getmarkline`) counts a visit, broad link source, and feature clicks only after the visitor clicks "Allow counts for this visit". Respect Do Not Track / Global Privacy Control. Do not switch to always-on tracking without the owner's explicit say-so.
- Keep privacy text accurate whenever tracking behaviour changes.
- Small, focused commits with clear messages. Note what you changed here when you're done.

## Done

- 2027-01-02 (Muse): Wired up opt-in GoatCounter counts and updated privacy text (commit abf3727). Corrected the main page's static privacy line, which still said tracking was off, and added the same opt-in visit count to the weighted grade guide. Existing opt-in counting code on the main page was left unchanged.

## In progress / blocked

- Cloudflare migration: a ChatGPT task update on 2026-12-31 said Markline's migration is waiting on a Cloudflare sign-in, with the existing site unchanged and setup steps ready. Owner needs to sign in to Cloudflare to unblock. Whoever picks this up: confirm the current hosting/DNS plan with the owner before changing anything, and keep the GitHub Pages site live until the migration is verified.

## Next ideas

- Submit the sitemap in Google Search Console if not done yet.
- Plan the next few @getmarkline posts so launch turns into momentum.
- After a few days, check GoatCounter to see whether anyone opts in; if opt-in is near zero, revisit whether the prompt placement is too hidden before considering any tracking change.

## Log

Add a dated line here each time you finish something, newest first.

- 2027-01-02 — Muse created this handoff file at the owner's request so Muse and ChatGPT can coordinate through the repo.
