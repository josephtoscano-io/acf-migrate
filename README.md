# acf-migrate

A Claude Code skill that performs a complete ACF (Advanced Custom Fields) migration on a WordPress theme. Point it at a theme and it audits every PHP template, replaces hardcoded copy with ACF field calls, generates an importable `acf-fields.json`, backs up all original content, and produces a ready-to-run WP-CLI population script.

---

## What it does

| Output | Description |
|---|---|
| Rewritten PHP templates | All hardcoded text replaced with `the_field()` / `get_field()` calls |
| `acf-fields.json` | Fully structured, importable ACF field group JSON |
| `_content-backup.md` | Original copy documented by page and field name |
| `_populate-content.php` | WP-CLI script to push content into ACF fields on first run |

Global content (phone, address, social URLs, footer copy) goes onto an ACF **Options Page**. Page-specific content gets its own field group per template.

---

## Requirements

- [Claude Code](https://claude.ai/code) with local skills enabled
- WordPress site with [ACF Pro](https://www.advancedcustomfields.com/pro/) installed
- [WP-CLI](https://wp-cli.org/) for the population script step
- PHP templates in a standard WordPress theme structure

---

## Installation

See [INSTALL.md](./INSTALL.md) for full setup instructions.

**Quick start:**
```bash
curl -o ~/.claude/commands/acf-migrate.md \
  https://raw.githubusercontent.com/josephtoscano-io/acf-migrate/master/acf-migrate.md
```

Then invoke in Claude Code:
```
Use the acf-migrate skill on this theme
```

---

## Usage

Point Claude at a WordPress theme directory and invoke the skill:

```
/acf-migrate
```

Claude will:
1. Audit all PHP templates for hardcoded copy
2. Rewrite templates with ACF field calls
3. Generate `acf-fields.json` ready to import via ACF → Tools → Import
4. Write `_content-backup.md` with all original copy
5. Generate `_populate-content.php` for WP-CLI population

### After the skill runs

```bash
# Import field groups
# ACF → Tools → Import → acf-fields.json

# Populate content
wp eval-file wp-content/themes/YOURTHEME/_populate-content.php --path=/path/to/wordpress/

# Delete the population script from the server — it's sensitive
rm wp-content/themes/YOURTHEME/_populate-content.php
```

---

## Field naming conventions

The skill enforces consistent field names across every migration:

- **Heroes:** `hero_heading`, `hero_heading_span`, `hero_subheading`
- **Sections:** `section_heading`, `section_subheading`, `section_content`
- **Global:** `phone_display`, `phone_href`, `address_line_1`, `facebook_url`, `copyright_text`, etc.
- **Keys:** `group_itm_PAGENAME` / `field_itm_GROUPPREFIX_FIELDNAME`

---

## License

MIT — see [LICENSE](./LICENSE)
