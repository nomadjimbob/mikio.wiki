# Mikio — DokuWiki Template

<p align="center">
  <img src="https://raw.githubusercontent.com/nomadjimbob/mikio/main/images/screenshot.png" alt="Mikio screenshot" width="880">
</p>

Bootstrap-style, dark-mode-ready template for DokuWiki with a clean navbar, sidebars, hero element, and deep theming support.

---

## Quick Start

1. Use the theme installer inside DokuWiki to search for **mikio** and install the current release.
> Alternatively, copy the `mikio` directory from [GitHub](https://github.com/nomadjimbob/mikio/archive/refs/heads/main.zip) into `lib/tpl/mikio` to use the latest commit (may include unreleased changes and be less stable).
2. In DokuWiki → **Admin → Configuration Manager → Template**, select **mikio**.
3. (Optional) Open **Template Style Settings** to tweak colours, width, and dark-mode prefs.

> Need the plugin too? See **[Mikio Plugin](http://github.com/nomadjimbob/mikioplugin)** for extra Bootstrap-style components.

---

## Key Features

- Navbar (icons/text, dropdowns, custom slots), sub-navbar
- Left/Right sidebars, sticky options
- Hero (title, subtitle, image, colour overrides)
- Typeahead search (optional)
- Tags consolidation
- Breadcrumbs & “You Are Here” (separate, configurable)
- Icon engine (FA4/5, Bootstrap Icons, custom sets)
- Dark mode support & dark logo override
- Page tools (floating/footer), TOC full-height
- Include pages & images by convention
- Customisable page footer info text

---

## Configuration (Overview)

Common toggles:
- **Navbar:** positions (left/middle/right), DW menu mode, custom menu text
- **Sidebars:** show/hide, sticky, mobile collapse
- **Hero:** title/subtitle/image/colour sources & propagation
- **Breadcrumbs / You Are Here:** placement, prefix, separators, truncation
- **Page Tools:** which items to show, floating vs footer
- **Icons & Search:** icon set enablement, typeahead

👉 See **[Full Configuration Guide](./Configuration)** for every option and examples.

---

## Compatibility

- Supports recent DokuWiki releases (incl. Librarian)
- PHP 8.2 compatible
- Supports the following plugins:
  - Translate
  - FastWiki
  - BookCreator
  - Tag
  - Approve
  - DO
  - VersionSwitcher

> [!NOTE] 
> **Comment Syntax support** converts custom control macros such as the Mikio macro `~~hero-image ...~~` into comments. If you plan to use this extension on your site, you will need to use the alternative macro format of `-~hero-image ...~-` for Mikio to detect the information.

---

## Contributing & Support

- Found a bug or want a feature? Open an [issue](https://github.com/nomadjimbob/mikio/issues).
- PRs welcome—please describe changes clearly and include before/after where UI is affected.

---