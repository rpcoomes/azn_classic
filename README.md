# Classical

Classical is a Drupal 11 custom theme with five selectable, year-inspired layouts.

## Installation

1. Place this repository in `web/themes/custom/azn_classic`.
2. Enable the theme: `drush theme:enable azn_classic`
3. Set it as the default: `drush config:set system.theme default azn_classic`
4. Clear caches: `drush cache:rebuild`
5. Choose **Appearance > Classical settings > Site layout**.

## Layouts

- 1998
- 1999
- 2000
- 2003
- 2004

Each layout supplies its own `page.html.twig`, header, navigation, sidebar, and footer partial under `templates/layouts/<layout>/`.
