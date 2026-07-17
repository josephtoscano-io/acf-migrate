# Installation

## Requirements

- [Claude Code](https://claude.ai/code) with local skills enabled
- WordPress with [ACF Pro](https://www.advancedcustomfields.com/pro/)
- [WP-CLI](https://wp-cli.org/)

---

## Option 1 — curl the command file

```bash
curl -o ~/.claude/commands/acf-migrate.md \
  https://raw.githubusercontent.com/josephtoscano-io/acf-migrate/master/acf-migrate.md
```

On Windows the target is `C:\Users\<you>\.claude\commands\acf-migrate.md`. Reload Claude Code and run `/acf-migrate`.

---

## Option 2 — Manual install

1. Download or clone this repo
2. Copy `acf-migrate.md` into `~/.claude/commands/`
   (Windows: `C:\Users\<you>\.claude\commands\`)
3. Reload Claude Code

Only that one file is needed — the rest of the repo is documentation.

---

## Invoking the skill

Open a Claude Code session in your WordPress theme directory and run:

```
/acf-migrate
```

Or reference it naturally:

```
Use the acf-migrate skill to migrate this theme
```

---

## Starter files (optional)

The skill references starter templates for `acf-fields.json` and `_populate-content.php` at:

```
M:/Dropbox/Development/Claude Code/_starters/wp-acf/
```

If you're adapting this skill for your own setup, update those paths in `SKILL.md` to point at your own starter templates, or remove the references and let the skill build from scratch.
