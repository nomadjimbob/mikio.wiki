# Macros

Mikio includes several macros to control page display beyond configuration settings.

---

## Hero Macros

- `~~hero-subtitle TEXT~~` → Adds a subtitle below the hero title.  
- `~~hero-image URL~~` → Override the hero image. Supports DokuWiki media and external URLs.  
- `~~hero-colors BG TITLE SUBTITLE BREADCRUMB_TEXT BREADCRUMB_HOVER~~` → Override colours in the hero. Use `initial` to skip a colour.  

**Notes:**
- The hero title comes from the page title (removed from content).
- Namespaces can set defaults for all child pages in a page named `theme`.
- Recommended hero image size: at least 480×240px (2:1 ratio).

---

## Hiding Elements

Hide specific template parts using: `~~hide-parts topheader navbar hero sidebarfooter~~`

---

## Alternative Macro Syntax

If using the [Comment Syntax](https://www.dokuwiki.org/plugin:commentsyntax) plugin, Mikio macros can also be written as:

`-~hero-image URL~-`
`-~hide-parts hero navbar~-`

This avoids comment conversion conflicts.