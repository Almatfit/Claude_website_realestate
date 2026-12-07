# Claude_website_realestate

## Project status

This repo is pre-code: the only commit so far adds Claude Code skills
(`.claude/skills/`). No application code, framework, or package manifest
exists yet. Treat anything below about stack/structure as placeholder
until real code lands — update this file in the same commit that
establishes it.

## Intent

A real estate website (per repo name). No further spec exists in-repo yet.
When scope is defined (listings site? agent portfolio? brokerage CMS?),
record it here: target users, core pages/flows, and any must-have
integrations (MLS feed, maps, lead forms, etc.).

## Available skills (`.claude/skills/`)

Design-focused skills are already installed and usable without further
setup:

- `banner-design`, `brand`, `design`, `design-system` — visual identity,
  tokens, marketing assets
- `frontend-design`, `impeccable`, `ui-styling`, `ui-ux-pro-max` — UI
  implementation, critique, and polish
- `slides` — HTML presentations (likely unused for this project)

These activate automatically when relevant (e.g. building/styling pages,
choosing a palette or type system). No action needed to enable them.

## To fill in once code exists

- **Stack**: framework, language, package manager, build tool
- **Structure**: where pages/components/content live
- **Commands**: install, dev server, build, lint, test, typecheck
- **Conventions**: styling approach (the `ui-styling`/`design-system`
  skills suggest Tailwind + shadcn/ui and token-based theming, but
  confirm once the stack is chosen rather than assuming)
- **Content/data source**: static content, CMS, or MLS/listings API
- **Deployment target**

## Working agreements

- Keep this file in sync with reality — if a section above is still a
  placeholder, don't treat it as settled; update it as soon as the real
  answer exists.
