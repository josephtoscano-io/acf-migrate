# Installation

## Requirements

- [Claude Code](https://claude.ai/code) with local skills enabled
- WordPress with [ACF Pro](https://www.advancedcustomfields.com/pro/)
- [WP-CLI](https://wp-cli.org/)

---

## Option 1 — Clone directly into Claude skills

```bash
git clone https://github.com/josephtoscano-io/acf-migrate ~/.claude/skills/acf-migrate
```

Restart your Claude Code session. The skill is available immediately.

---

## Option 2 — Manual install

1. Download or clone this repo
2. Copy the folder to `~/.claude/skills/acf-migrate/`
3. Confirm `SKILL.md` exists at the root of that folder
4. Restart Claude Code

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
