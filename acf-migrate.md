# ACF Migration Workflow

You are performing a full ACF (Advanced Custom Fields) migration on a WordPress theme. This workflow replaces all hardcoded copy in PHP templates with ACF fields, generates an importable field group JSON, documents original content, and creates a WP-CLI population script.

## Starter files location
Starter templates are stored at: `M:/Dropbox/Development/Claude Code/_starters/wp-acf/`

- `acf-fields-starter.json` — pre-built ACF field group JSON template. Read this file at the start of every migration and use it as the base structure for the new `acf-fields.json`. Replace all `THEME` placeholders with the actual theme slug and `template-name.php` with real template filenames.
- `_populate-content-starter.php` — skeleton WP-CLI populate script. Read this file at the start of every migration and use it as the base for the new `_populate-content.php`. Duplicate the template page block for each page, fill in real field names and content values.

**Always read both starter files before generating output** — do not build from scratch.

---

## Step 1 — Audit

Read every PHP template in the theme root. Identify:
- All hardcoded text (headings, paragraphs, URLs, phone numbers, addresses)
- Repeated global content (phone, address, social URLs, footer copy) → these go on an **Options Page**
- Page-specific content → these go in per-template field groups

---

## Step 2 — Rewrite Templates

**This is a strict 1:1 swap.** Replace only the hardcoded value with the ACF field call. Never change element order, nesting, tag structure, or surrounding HTML. If the original HTML is `<li><icon><a href="hardcoded">text</a></li>`, the output must be `<li><icon><a href="<?= acf_url ?>">text</a></li>` — identical structure, values from ACF.

For each PHP template, replace hardcoded content with ACF calls:

**Output (echo) a field:**
```php
<?php the_field('field_name'); ?>
```

**Output inside an attribute:**
```php
<?php echo esc_url(get_field('field_name')); ?>
<?php echo esc_attr(get_field('field_name')); ?>
```

**Options page fields (global business info):**
```php
<?php the_field('field_name', 'option'); ?>
<?php echo esc_url(get_field('field_name', 'option')); ?>
```

**Repeater:**
```php
<?php if ( have_rows('repeater_name') ) : while ( have_rows('repeater_name') ) : the_row(); ?>
  <?php the_sub_field('sub_field_name'); ?>
<?php endwhile; endif; ?>
```

### Field naming conventions
- `snake_case` always
- Heroes: `hero_heading`, `hero_heading_span`, `hero_subheading`
- Sections: `section_heading`, `section_subheading`, `section_content`
- Repeater rows: descriptive prefix — `tip_heading`, `tip_content` / `q_heading`, `q_content`
- Global: `facebook_url`, `youtube_url`, `instagram_url`, `facebook_messenger_url`, `address_line_1`, `address_line_2`, `phone_display`, `phone_href`, `footer_cta_heading`, `footer_cta_subheading`, `copyright_text`

### Field type decisions
- Single line of text → `text`
- Multi-line plain text → `textarea`
- HTML / multiple `<p>` tags → `wysiwyg`
- URLs → `url`
- Lists of repeating items → `repeater` with sub-fields
- Use **individual fields** (not a repeater) when items map to hardcoded images/assets — e.g. team members each with a dedicated image

---

## Step 3 — Generate acf-fields.json

Create a complete ACF importable JSON file. One field group per template + one for the Options Page.

### Location rules
| Page type | Rule |
|---|---|
| Options page | `options_page == business-info` |
| Front page | `page_type == front_page` |
| 404 page | `page_type == 404` |
| Custom template | `page_template == template-name.php` |

### Presentation settings (apply to ALL field groups)
```json
"position": "normal",
"style": "default",
"label_placement": "top",
"instruction_placement": "label",
"hide_on_screen": ["the_content", "excerpt", "discussion", "comments", "slug", "author", "format", "featured_image", "categories", "tags", "send-trackbacks"]
```

### Field group key format
`group_itm_PAGENAME` — e.g. `group_itm_home`, `group_itm_options`

### Field key format
`field_itm_GROUPPREFIX_FIELDNAME` — e.g. `field_itm_home_hero_heading`

### Required top-level fields per field group
```json
{
  "key": "group_itm_pagename",
  "title": "Human Readable Title",
  "fields": [...],
  "location": [[{"param": "...", "operator": "==", "value": "..."}]],
  "menu_order": 0,
  "position": "normal",
  "style": "default",
  "label_placement": "top",
  "instruction_placement": "label",
  "hide_on_screen": ["the_content","excerpt","discussion","comments","slug","author","format","featured_image","categories","tags","send-trackbacks"],
  "active": true,
  "description": ""
}
```

### Register the Options Page in functions.php
```php
if ( function_exists('acf_add_options_page') ) {
  acf_add_options_page(array(
    'page_title' => 'Business Info',
    'menu_title' => 'Business Info',
    'menu_slug'  => 'business-info',
    'capability' => 'edit_posts',
    'redirect'   => false,
  ));
}
```

---

## Step 4 — Generate _content-backup.md

Create a markdown file documenting ALL original hardcoded copy, organized by page and field name. Format:

```markdown
# Content Backup

## Page Name (`template-name.php`)

**field_name:** Field value here

**repeater_name:**
- Row 1: sub_field_a: "value" | sub_field_b: "value"
- Row 2: sub_field_a: "value" | sub_field_b: "value"
```

For wysiwyg fields, include the full HTML.
Note pages where copy was not available: "enter from live site."

---

## Step 5 — Generate _populate-content.php

Create a WP-CLI `eval-file` script. Run with:
```bash
wp eval-file wp-content/themes/THEMENAME/_populate-content.php --path=/path/to/wordpress/
```

### Script structure
```php
<?php
/**
 * ACF Content Population Script
 * Run: wp eval-file wp-content/themes/THEME/_populate-content.php --path=/path/to/wp/
 * DELETE this file from the server after running.
 */

if ( ! defined('ABSPATH') ) { die('Run via WP-CLI only.'); }

$errors = [];

// Helper: find page by template filename
function itm_get_page_id( $template ) {
  $pages = get_pages([
    'meta_key'   => '_wp_page_template',
    'meta_value' => $template,
    'number'     => 1,
  ]);
  return ! empty( $pages ) ? $pages[0]->ID : null;
}

// --- OPTIONS PAGE ---
echo "→ Business Info (options page)\n";
update_field( 'field_name', 'value', 'option' );
echo "  ✓ Done\n";

// --- PAGE TEMPLATE ---
$page_id = itm_get_page_id('template-name.php');
if ( $page_id ) {
  echo "→ Page Name (ID: $page_id)\n";
  update_field( 'field_name', 'value', $page_id );
  // Repeater:
  update_field( 'repeater_name', [
    [ 'sub_field_a' => 'value', 'sub_field_b' => 'value' ],
  ], $page_id );
  echo "  ✓ Done\n";
} else {
  $errors[] = 'Page Name: no page found with template "template-name.php".';
  echo "  ✓ SKIPPED – page not found\n";
}

// --- FRONT PAGE ---
$home_id = (int) get_option('page_on_front');
if ( $home_id ) {
  echo "→ Home Page (ID: $home_id)\n";
  update_field( 'field_name', 'value', $home_id );
  echo "  ✓ Done\n";
}

echo "\n==================================\n";
echo "Content population complete.\n";
if ( ! empty($errors) ) {
  echo "\nWARNINGS:\n";
  foreach ( $errors as $e ) echo "  - $e\n";
}
echo "\nRemember to DELETE this file (_populate-content.php) from the theme.\n";
echo "==================================\n";
```

### Key rules
- Always use `update_field('field_name', $value, $post_id)` — not `update_post_meta()`
- Options page fields: `update_field('field_name', $value, 'option')`
- Repeaters: pass an array of associative arrays keyed by sub-field name
- Front page: `(int) get_option('page_on_front')`
- 404 page: no targetable post — leave a note, skip
- Pages with unavailable copy: skip with `$errors[]` warning

---

## Starter files

Starters are at `M:/Dropbox/Development/Claude Code/_starters/wp-acf/` — always read them before generating output, never build from scratch.

---

## Deployment checklist

1. Import `acf-fields.json` via **ACF → Tools → Import**
2. Run WP-CLI with the **full absolute path** to the file and `--allow-root` if on a root shell:
   ```bash
   wp eval-file /full/path/to/themes/THEME/_populate-content.php --path=/full/path/to/wordpress/ --allow-root
   ```
3. Manually fill pages flagged as "enter from live site"
4. **Delete** `_populate-content.php` from the server
