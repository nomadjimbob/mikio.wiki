# Hero Element

The **Hero** is the large banner block displayed at the top of your DokuWiki pages when using Mikio.  
It’s designed to give each page a strong visual identity with a **title, optional subtitle, image, and colours**.

---

## What the Hero Shows

- **Title** - automatically taken from the page title (and removed from body content).  
- **Subtitle** - optional, set by macro.  
- **Image** - pulled from a `hero` image in the current namespace, or propagated from a parent namespace.  
- **Colours** - configurable globally or overridden with macros.  
- **Tags** - optionally displayed in the hero if enabled.

---

## Image Guidelines

- Default hero image area is **240px tall** and **33% of window width**.  
- Recommended minimum size: **480×240px** (2:1 ratio).  
- Larger images will be scaled and cropped responsively.  
- Images can be set via namespace (`hero.png` / `hero.jpg`) or overridden with a macro.

---

## Configuration Options

The following options are available in **Admin - Configuration Manager - Template (mikio)**:

- `heroTitle` – show/hide the hero block  
- `heroImagePropagation` – search parent namespaces if no hero image is found  
- `tagsShowHero` – show tags in the hero block  
- `tagsConsolidate` – consolidate tags from the current page

👉 Full list: [Configuration Guide](./Configuration)

---

## Hero Macros

Add these inside your page content to customise the hero:

- `~~hero-subtitle TEXT~~` - adds a subtitle  
- `~~hero-image URL~~` - override the hero image (wiki or external)  
- `~~hero-colors BG TITLE SUBTITLE BREADCRUMB_TEXT BREADCRUMB_HOVER~~` - override colours

👉 More: [Macros](./Macros)

---

## Namespace Themes

You can apply hero settings to all child pages by creating a page named `theme` in the namespace.  
For example:  
- `wiki:project:theme` - applies to all pages under `wiki:project:*`.

---

## Hiding the Hero

If you don’t want a hero on a specific page, you can use:

`~~hide parts-hero~~`

👉 See [Macros](./Macros#hiding-elements) for details.

---