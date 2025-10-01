Mikio includes several options to customise the look and feel of your wiki:  
logos, hero images, dark mode support, and custom themes.

----

## Custom Images

The following images can be used to replace content in the template.  
Images can be placed in:
  * `TEMPLATE_ROOT/images/`
  * `TEMPLATE_ROOT/themes/THEME/images/`
  * or in the namespace

Supported formats: **png, jpg, gif, svg**

  * `logo` : site logo in the navbar
  * `breadcrumb-prefix` : breadcrumb prefix
  * `breadcrumb-sep` : breadcrumb separator
  * `hero` : hero image for hero element

----

## Dark Mode

Mikio supports dark mode! When the user prefers a dark theme (or selects it in the settings),  
the `<html>` tag will set the dataset to `theme-dark`; otherwise it will be `theme-light`.

Detect in CSS:

```css
:root[data-theme="theme-dark"] {
  /* CSS selectors here */
}
```

Detect in JavaScript:

```js
const html = document.querySelector('html');
if(html.dataset.theme == 'theme-dark') {
  // ...
}
```

You can also upload `logo-dark.png` to switch branding automatically in dark mode.

----

## Themes

Themes should be placed in the `themes` directory under their own folder.  
Mikio supports LESS files for advanced styling.