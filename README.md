# Classical

Classical is a Drupal 11 custom theme with five selectable, year-inspired layouts.

## Installation

1. Place this theme in `web/themes/custom/classical`.
2. Enable it: `drush theme:enable classical`
3. Set it as the default: `drush config:set system.theme default classical`
4. Rebuild caches: `drush cache:rebuild`
5. Choose **Appearance > Classical settings > Site layout**.

## Layout samples

Select a year in the theme settings to switch the page template and matching stylesheet:

- **1998:** compact, centered table-style portal (`page--classical-layout--1998.html.twig`).
- **1999:** colored masthead with a left navigation rail (`page--classical-layout--1999.html.twig`).
- **2000:** three-column portal layout (`page--classical-layout--2000.html.twig`).
- **2003:** centered fixed-width page (`page--classical-layout--2003.html.twig`).
- **2004:** fluid, content-first layout with responsive columns (`page--classical-layout--2004.html.twig`).

Twig page templates are in `templates/`; shared styles are in `css/base.css` and year-specific styles in `css/layouts/`. The `header`, menu, sidebar, content, and footer regions remain Drupal-rendered so blocks and configured menus appear in each sample.
