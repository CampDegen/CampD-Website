# AGENTS.md

Instructions for AI agents (Claude, Codex, Copilot) working on this repo. Human-facing docs: [README.md](README.md).

## What this is

**CampDegen/CampD-Website**: the GitHub Pages host for [campdegen.com](https://campdegen.com/). Static site: no build step, no npm, no `dist/`. Whatever is on `main` is what Pages serves, so a push to `main` is a deploy.

| URL | Source |
|---|---|
| `https://campdegen.com/` | `index.html`, `css/styles.css`, `assets/` |
| `https://campdegen.com/spt-pack/` | `spt-pack/`: a **mirror**, never edited here (see below) |

- Custom domain: `CNAME` → `campdegen.com`. Only this repo may use that domain.
- Local preview (needed so the `/spt-pack/` JSON `fetch` calls work): `python -m http.server 8080`, then open `http://localhost:8080/` and `http://localhost:8080/spt-pack/`.
- Pages also serves the Markdown files in this repo (README, AGENTS.md, `agent/`). The repo is public, so don't put anything private in them.

## Local paths

| | Path |
|---|---|
| Website clone (this repo) | `E:\02_Projects\CampD\CampD-Website` |
| SPT pack clone (source) | `E:\02_Projects\CampD\CampD-Website-SPT` (folder name differs from the repo name; read its `AGENTS.md`) |

## SPT pack pipeline (two repos, on purpose)

Pack **source**: [CampDegen/CampD-SPT-Pack](https://github.com/CampDegen/CampD-SPT-Pack) (public, has its own staging Pages at `https://campdegen.github.io/CampD-SPT-Pack/`). Production is always campdegen.com.

```
CampD-SPT-Pack  06:00 UTC  Forge Action → data/forge-status.json
CampD-Website   06:30 UTC  Sync SPT Pack → replaces spt-pack/, commits as github-actions[bot]
Pages                       campdegen.com/spt-pack/
```

- Workflow: `.github/workflows/sync-spt-pack.yml`. Manual run: GitHub → Actions → **Sync SPT Pack** → Run workflow.
- Copied into `spt-pack/`: `index.html`, `settings.html`, `looking.html`, `css/`, `js/`, `data/`, `assets/`.
- Not copied (pack repo only): `.github/`, `scripts/`, `reference_data/`, pack README.
- The sync **deletes and recreates** `spt-pack/` every run. Never hand-edit `spt-pack/` here; edit the pack repo and sync.
- Expect the local clone to fall behind `origin/main` by one bot commit per day. Pull before working.

## Where to edit

| Change | Edit here | Not here |
|---|---|---|
| Homepage, site chrome | `index.html`, `css/styles.css` | — |
| SPT catalog, pack UI, mod JSON, pack CSS/HTML | CampD-SPT-Pack repo | `spt-pack/` (sync overwrites) |
| Forge version data | CampD-SPT-Pack (script + Action) | — |
| Agent context / history | new file in `agent/notes/` | old notes |

After pack UI/CSS pushes: run **Sync SPT Pack** (or wait for the 06:30 UTC cron) before checking campdegen.com/spt-pack/.

## Design

- Rules for the homepage vs `/spt-pack/` chrome, tokens, the clipboard index, aging overlays and the rem pitfall: [agent/design-chrome.md](agent/design-chrome.md). Read it before UI work.
- Colors: [colors.md](colors.md) has the semantic token names and intent; `css/styles.css` has the live (slightly warmed) hex values and is the source of truth.
- `E:\02_Projects\CampD\CampD_Info\CampD_Theme.md` is the shared CampD style guide for other CampD apps. It was taken from this site's `css/styles.css`; if the site's palette or fonts change, update that guide too.
- When the homepage palette changes, copy the aged `:root` and body atmosphere into the pack's `css/themes/facility.css` (in the pack repo).
- Fonts: Bebas Neue (headings), Rajdhani (body), Share Tech Mono (labels/nav/meta).
- Branding (name, logos, artwork, mascots) is covered by [NOTICE](NOTICE), not the MIT [LICENSE](LICENSE).

## Git and GitHub

- Repo currently lives on the **CampDegen** user account; **Loneranger419** is a collaborator and is the account to use. Don't switch `gh` to CampDegen.
- Commit as the owner's normal identity (`therider@unmarkedrider.com`, from git config). Don't run `git config` to change identity; a global hook enforces it.
- Don't force-push `main`. For multi-file changes, use a branch and a PR; `main` deploys the live site.

## Pending: move into the Camp-Degen org (on hold)

The owner plans to transfer this repo and CampD-SPT-Pack from the CampDegen user account into the **Camp-Degen** org. The owner does the transfer; agents don't transfer repos or change remotes. When it happens:

- Keep both repos **public**: a free org only gets GitHub Pages on public repos.
- Re-check the `campdegen.com` custom domain and HTTPS in this repo's Pages settings.
- Update the clone URL in `.github/workflows/sync-spt-pack.yml` (`github.com/CampDegen/CampD-SPT-Pack.git`) to the org. GitHub redirects the old URL in the meantime.
- Update `CampDegen/...` references in README.md, AGENTS.md and the pack repo's docs.

## Do not

- Merge CampD-SPT-Pack into this repo (decision: two repos + sync).
- Add a second Pages custom domain for campdegen.com.
- Hand-edit `spt-pack/` while the sync workflow exists.
- Copy Forge listing text into mod descriptions (pack repo rule).

## Agent notes and handoffs

- `agent/notes/`: append-only decision log. For a new session or decision, add **one new file** `YYYY-MM-DD-short-topic.md` using the template in [agent/notes/README.md](agent/notes/README.md). Don't edit other agents' notes.
- `agent/handoffs/`: archive of briefings sent to agents on other repos (mostly CampD-SPT-Pack). See [agent/handoffs/README.md](agent/handoffs/README.md).
- Update this file only when a stable fact changes (URL, workflow, path, rule). Put reasoning and history in a note.
- Skip old notes and handoffs for narrow tasks; read them when you need prior decisions.
