# AZN Classic

AZN Classic is a Drupal 11 custom theme with multiple selectable layouts.

## Installation

1. Place this repository in `web/themes/custom/azn_classic`.
2. Enable the theme: `drush theme:enable azn_classic`
3. Set it as the default: `drush config:set system.theme default azn_classic`
4. Clear caches: `drush cache:rebuild`
5. Choose **Appearance > AZN Classic settings > Site layout**.

## Layouts

- Classic
- Magazine
- Left sidebar
- Full width

Each layout supplies its own `page.html.twig`, header, navigation, sidebar, and footer partial under `templates/layouts/<layout>/`.
