# Architecture diagrams

The diagrams on fupi's project page (folio.brianlusina.com, through `.portfolio.md`) come from two tools:

- **Structure:** `fupi.c4` is a [LikeC4](https://likec4.dev) model, exported to PNG.
- **Flows:** each `*.sequence.json` is an [Archify](https://archify.si) sequence diagram whose participants and steps cite the code at a pinned commit. Each is exported to SVG.

| Diagram | Source | File | Shows |
| --- | --- | --- | --- |
| `index` | `fupi.c4` | `docs/diagrams/index.png` | The three processes and the stores and broker they use. It is also the page's cover. |
| `redirect` | `redirect.sequence.json` | `docs/diagrams/redirect.svg` | Following a short link: the cache, the datastore, and the best-effort visit record |

`docs/Architecture.md` remains the reference for the processes, layers and package graph. These diagrams are the page's summary of it.

## Tools

- **LikeC4** runs through `npx`, pinned in `.make/diagrams.mk`. Exporting PNGs needs Chromium; if Playwright can't find it, run `npx playwright install chromium`.
- **Archify** is a project-scoped agent skill, pinned in `skills-lock.json`. Its files are gitignored. Run `make diagrams.tools` once to restore it into `.claude/skills/archify`. Validating and exporting SVGs need no browser.

## Changing a diagram

1. Edit the source:
   - **Structure:** edit `fupi.c4`. `npx likec4@1.62.0 start docs/architecture` previews it.
   - **A flow:** edit `<name>.sequence.json`.
     - Follow the skill's `SKILL.md`.
     - Keep `meta.repository.revision` on the commit you read.
     - Cite the file and line behind each participant and step.
     - `node .claude/skills/archify/bin/archify.mjs finalize sequence docs/architecture/<name>.sequence.json <scratch>/<name>.html --repo-root . --quality showcase` checks the layout in a browser and builds an interactive viewer. Don't commit the HTML.
2. Run `make diagrams` to validate both kinds of source and re-export.
3. Look at the output. Anything much wider than about 3,000 px is unreadable on the project page, which is 1,200 px wide.
4. Commit the source and the files it changed in `docs/diagrams/`.

The Diagrams workflow runs `make diagrams.check` on pull requests. It fails when:

- a source is invalid;
- a sequence cites code that no longer exists;
- the `.c4` model changed without a re-export;
- a sequence's SVG differs from a fresh export.

## Updating the project page

`.portfolio.md` at the repository root is fupi's page on folio.brianlusina.com. Update it in the same pull request as any change that makes it untrue. For example:

- a new process or dependency;
- a change to the redirect path or the short-code scheme;
- a new ADR worth listing;
- CI going green;
- a deployment going live.

When you have checked the whole page, set `lastReviewed` to that day. The Portfolio workflow fails once `lastReviewed` is more than 6 months old. The site reads the file from `develop`, and a push to `develop` that changes it refreshes the page.
