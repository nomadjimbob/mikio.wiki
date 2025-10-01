Mikio includes an **icon engine** that lets you easily add icons to your DokuWiki content and menus.

---

## Using Icons

Add an icon with the `<icon>` tag:

```html
<icon fa-home>
<icon bi-gear>
<icon el-user>
```

The prefix determines which icon set is used:

- fa- → FontAwesome

- bi- → Bootstrap Icons

- el- → Elusive

## Configuration

- **iconTag** - change the tag name (default: `icon`). Useful if another plugin conflicts with `<icon>`. Example: set `iconTag = i` and use `<i fa-home>`.

Supported Icon Sets

Mikio includes several sets out of the box:

Prefix | Library | Notes
-- | -- | --
`fa-` | FontAwesome 4 | Enabled by default
`fa5-` | FontAwesome 5 | Uncomment in icons.php
`bi-` | Bootstrap Icons | Uncomment in icons.php
`el-` | Elusive 2 | Uncomment in icons.php

To enable additional sets, edit `/icons/icons.php` and uncomment their inclusions.

## Adding Custom Sets

You can add your own icon sets:

- **Webfont-based** sets - include the font + CSS, then register it in icons.php.
- **SVG libraries** - supported too; point to the folder of SVGs.

See comments inside `/icons/icons.php` for integration details.