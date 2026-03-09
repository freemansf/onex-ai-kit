# Grafana Sales AI Kit

A GitHub Pages site listing AI coding skills, commands, and plugins for the Grafana Sales team — built for use with Claude Code, Cursor, and other AI coding tools.

Live site: https://freemansf.github.io/grafana-sales-ai-kit/

## Adding a new skill

Edit `skills.json` and add an entry to the array:

```json
{
  "name": "your-skill-name",
  "description": "A 2–3 sentence description of what this skill does and when to use it.",
  "category": "grafana-sales",
  "types": ["USER-INVOCABLE"],
  "installUrl": "https://github.com/your-org/your-repo",
  "sourceUrl": "https://github.com/your-org/your-repo/blob/master/.claude/commands/your-skill.md"
}
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | yes | Short identifier shown on the card in monospace font |
| `description` | yes | Plain-text description shown in the card body |
| `category` | yes | Used for the category filter pills (e.g. `grafana-sales`) |
| `types` | yes | Array of type tags. Valid values: `USER-INVOCABLE`, `COMMAND`, `AUTO-LOAD`, `SCRIPTS`, `REFERENCES` |
| `installUrl` | yes | URL for the "install" button — typically the repo root |
| `sourceUrl` | yes | URL for the "source" link — typically the raw skill file |

### Stats

The stats bar is computed automatically from `skills.json`:
- **Skills** — count of entries with `USER-INVOCABLE` in `types`
- **Commands** — count of entries with `COMMAND` in `types`
- **Plugins** and **Agents** are hardcoded to `0` for now

### Category filter pills

Category pills are derived automatically from the unique `category` values in `skills.json`. No manual update needed.

## Deployment

The site deploys automatically to GitHub Pages on every push to `master` via `.github/workflows/pages.yml`.

To enable GitHub Pages for a new repo:
1. Go to **Settings → Pages**
2. Set **Source** to **GitHub Actions**
3. Push to `master` — the workflow handles the rest

## Structure

```
grafana-sales-ai-kit/
├── index.html               # Single-page app — loads and renders skills.json
├── skills.json              # All skill definitions
├── README.md                # This file
└── .github/
    └── workflows/
        └── pages.yml        # GitHub Pages deploy workflow
```

No build step, no dependencies. Pure HTML/CSS/JS.
