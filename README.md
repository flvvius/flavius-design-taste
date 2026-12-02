# Flavius design taste

Agent skills that carry my design taste and working method. Each folder in `skills/` is self-contained: copy it and it works. No build step, no dependencies.

| Skill | Use it for |
| --- | --- |
| [design-taste](skills/design-taste/SKILL.md) | Default taste for app UI: flat layered surfaces, everything rounded, one blue accent, decision-first screens |
| [flavius-design](skills/flavius-design/SKILL.md) | Auditing or redesigning an existing app, or building a new site. Holds the shared principles, voice and anti-patterns |
| [editorial-calm](skills/editorial-calm/SKILL.md) | Direction: type, whitespace and quiet rows for recurring task work |
| [personal-room](skills/personal-room/SKILL.md) | Direction: handwriting, meaningful objects and paper or navy palettes for personal sites |

The two directions link to the shared files in `flavius-design/references/`, so install `flavius-design` alongside them.

## Install

```sh
git clone https://github.com/flvvius/flavius-design-taste.git
cp -R flavius-design-taste/skills/* ~/.claude/skills/   # Claude Code
cp -R flavius-design-taste/skills/* ~/.codex/skills/    # Codex
```

Or copy only the folders you want. Use `.claude/skills/` inside a project for a project-local install.

## Editing tokens

Each direction keeps its colours in `assets/tokens.json` and `assets/tokens.css`. Change both together.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Bundled fonts keep their own licences in each `assets/fonts/` folder.
