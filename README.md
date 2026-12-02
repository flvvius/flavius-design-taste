# Flavius design taste

Use the workflow skill to guide the work and choose one style for the look. The skills install by copying their folders.

| Skill | Use it for |
| --- | --- |
| [ui-style-rounded](skills/ui-style-rounded/SKILL.md) | Default taste for app UI: flat layered surfaces, everything rounded, one blue accent, decision-first screens |
| [ui-design-workflow](skills/ui-design-workflow/SKILL.md) | Auditing or redesigning an existing app, or building a new site. Holds the shared principles, voice and anti-patterns |
| [ui-style-monochrome](skills/ui-style-monochrome/SKILL.md) | Modern, minimalist black-and-white interfaces with clean type, whitespace and subtle dividers |
| [ui-style-handcrafted](skills/ui-style-handcrafted/SKILL.md) | Portfolios and expressive pages with handwriting, illustrations and meaningful objects |

Install `ui-design-workflow` alongside `ui-style-monochrome` and `ui-style-handcrafted` so they can open the shared references.

## Install

```sh
git clone https://github.com/flvvius/flavius-design-taste.git
cp -R flavius-design-taste/skills/* ~/.claude/skills/   # Claude Code
cp -R flavius-design-taste/skills/* ~/.codex/skills/    # Codex
```

Or copy only the folders you want. Use `.claude/skills/` inside a project for a project-local install. If you’re upgrading, replace the old folders to avoid loading the same skills twice.

## Editing tokens

Each direction keeps its colours in `assets/tokens.json` and `assets/tokens.css`. Change both together.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Bundled fonts keep their own licences in each `assets/fonts/` folder.
