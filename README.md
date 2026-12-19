# Liquid Glass skill for Claude Code

A [Claude Code](https://claude.com/claude-code) skill that teaches Claude to build real liquid glass UI on the web with **[Liquid Glass](https://github.com/millkivey/liquid-glass)** by **millkivey** ([live demo](https://duskyr.com/glass/)).

Ask Claude for "a liquid glass tab bar", "glass buttons over this photo" or "an iOS-style glass menu in React", and it will install the library the right way and use its `data-glass` attributes, CSS variables and JS API.

## What the skill covers

- Install: CDN script tag, npm, React wrapper, Vue directive
- Every `data-glass` type: `panel`, `tabs`, `button`, `menu`, `clear`, `switch`, `slider`, `scrubber`, `text`
- `data-glass-source`, so glass still refracts in **Safari and Firefox**
- All `--glass-*` and `--glass-drop-*` CSS variables
- The JavaScript API (`glass()`, `glass.get()`, events, menus, letters, sound)
- Design rules for readable, fast glass

## Install

**As a plugin (recommended)** - inside Claude Code:

```
/plugin marketplace add BJR-developer/liquid-glass-skill
/plugin install liquid-glass@liquid-glass-skill
```

**Manually** - copy the skill folder into your skills directory:

```bash
git clone https://github.com/BJR-developer/liquid-glass-skill
cp -r liquid-glass-skill/skills/liquid-glass ~/.claude/skills/
```

(Use `.claude/skills/` inside a project to share it with your team.)

## Files

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   lets /plugin marketplace add this repo
skills/liquid-glass/SKILL.md      the skill
LICENSE                           MIT (this skill + the original library notice)
NOTICE, NOTICE.upstream           credits and the library's own NOTICE
```

## Credit

All the glass is the work of **millkivey** (Duskyr): https://github.com/millkivey/liquid-glass, MIT License. The library's loupe drop is made after [AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) by Kyant (Apache-2.0). This repo contains no library code, only instructions for Claude. Please star the original repo.

Not affiliated with millkivey, Duskyr or Apple. "Liquid Glass" is the name Apple gave its design language.

## License

[MIT](LICENSE)
