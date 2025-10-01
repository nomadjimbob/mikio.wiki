# Configuration Guide

Mikio exposes many options in **Admin → Configuration Manager → Template (mikio)**.  
This page documents all available settings, grouped by function.

---

## Navbar

- `navbarUseTitleIcon` – show site logo in navbar  
- `navbarUseTitleText` – show site title  
- `navbarUseTaglineText` – show tagline (requires title text)  
- `navbarCustomMenuText` – semicolon-separated custom menu entries (`url|title;url|title`)  
- `navbarDWMenuType` – icons / text / both  
- `navbarDWMenuCombine` – category dropdowns / single items / combined dropdown  
- `navbarPosLeft`, `navbarPosMiddle`, `navbarPosRight` – assign menus to navbar sections  
- `navbarShowSub` – show sub-navbar if a `submenu` page is found  

---

## Navbar Items

Toggle which built-in DokuWiki items appear in the navbar:

-   `navbarItemShowCreate` : show the Create Page menu item
-   `navbarItemShowShow` : show the Show Page menu item
-   `navbarItemShowRevs` : show the Revisions menu item
-   `navbarItemShowBacklink` : show the Backlinks menu item
-   `navbarItemShowRecent` : show the Recent Changes menu item
-   `navbarItemShowMedia` : show the Media Manager menu item
-   `navbarItemShowIndex` : show the Sitemap menu item
-   `navbarItemShowProfile` : show the Update Profile menu item
-   `navbarItemShowAdmin` : show the Admin menu item
-   `navbarItemShowLogin` : show the Login menu item
-   `navbarItemShowLogout` : show the Logout menu item

---

## Sidebars

- `sidebarShowLeft` / `sidebarShowRight` – enable sidebars if content exists  
- `sidebarLeftRow1–4` – custom rows in left sidebar  
- `sidebarMobileDefaultCollapse` – collapse sidebars by default on mobile  

Special pages:  
- `rightsidebar` → creates right sidebar  
- `<toc>` in sidebar hides normal TOC and inserts it here  


---

## Hero Element

- `heroTitle` – show hero block  
- `heroImagePropagation` – search parents for hero images  
- `tagsShowHero` – show tags in hero  
- `tagsConsolidate` – consolidate tags from current page  

Macros:  
- `~~hero-subtitle TEXT~~`  
- `~~hero-image URL~~`  
- `~~hero-colors BG TITLE SUBTITLE BREADCRUMB_TEXT BREADCRUMB_HOVER~~`

---

## Breadcrumbs

- `breadcrumbHideHome`  
- `breadcrumbPosition` – under navbar / in hero / above content  
- `breadcrumbPrefix` + `breadcrumbPrefixText`  
- `breadcrumbSep` + `breadcrumbSepText`

---

## You Are Here

- `youarehereHideHome`  
- `youareherePosition` – under navbar / in hero / above content  
- `youareherePrefix` + `youareherePrefixText`  
- `youarehereSep` + `youarehereSepText`  
- `youarehereHome` – none / root title / “home” / icon  
- `youarehereShowLast` – number of items to show (0 = all)

---

## Page Tools

- `pageToolsFloating` – when to float tools  
- `pageToolsFooter` – show in footer  
- `pageToolsShowCreate` / `Edit` / `Revs` / `Backlink` / `Top`

---

## Search

- `searchButton` – icon or text  
- `searchUseTypeahead` – enable Bootstrap typeahead

---

## Footer

- `footerCustomMenuText` – semicolon-separated menu items  
- `footerSearch` – search bar in footer  
- `licenseType` / `licenseImageOnly` – license display

---

## Include Pages & Images

Pages: `topheader`, `header`, `contentheader`, `contentfooter`, `sidebarheader`, `sidebarfooter`, `rightsidebarheader`, `rightsidebarfooter`, `footer`, `bottomfooter`

Images: `logo`, `breadcrumb-prefix`, `breadcrumb-sep`, `hero`

---

## Advanced

- `useLESS` – compile LESS directly instead of precompiled CSS  
- `customTheme` – theme name from `themes/`  
- `showNotifications` – where admin notifications appear  
- `includePageUseACL` / `includePagePropagate` – include behaviour  
- `iconTag` – change `<icon>` tag if conflicting  
- Dark mode defaults and overrides in **Template Style Settings**

---

## Hiding Elements

Use macro `~~hide-parts topheader navbar hero~~` etc. Supported parts:  
`topheader`, `navbar`, `header`, `hero`, `contentheader`, `contentfooter`, `sidebarheader`, `sidebarfooter`, `rightsidebarheader`, `rightsidebarfooter`, `footer`, `bottomfooter`

---

## Custom Page Footer Info Text

Customise `start.txt · Last modified: …` via placeholders:

- `{file}`, `{date}`, `{user}`, `{locked}`  
- `%lastmod%` and other language strings  
- Optional text with `[LOGGEDIN= ...]`, `[USER= ...]`, `[LOCKED= …]`
Default: `{file} · %lastmod% {date}[LOGGEDIN=[USER= %by% {user}][LOCKED= · %lockedby% {locked}]]`
