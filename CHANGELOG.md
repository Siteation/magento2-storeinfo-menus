# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

[Unreleased]: https://github.com/Siteation/magento2-storeinfo-menus/compare/2.0.1...main

### Added

- An ACL resource `Siteation_StoreInfoMenus::config` ("Store Menus", under Stores > Settings > Configuration) now guards the Store Menus config section.
  Admin roles that don't have full access need this resource granted to keep seeing the section.

## [2.0.1] - 2026-02-14

[2.0.1]: https://github.com/Siteation/magento2-storeinfo-menus/compare/2.0.0...2.0.1

### Added

- Tailwind 4 support for Hyvä.

## [2.0.0] - 2025-08-03

[2.0.0]: https://github.com/Siteation/magento2-storeinfo-menus/compare/1.3.0...2.0.0

### Added

- Added Hyvä CMS support, allowing the templates to be used as components.
- Added support for custom menu headers trough the admin

### Changed

- Unified the Luma and Hyvä templates.
  Styling is now passed via XML, making it easier to reuse and customize templates with a few XML arguments.
- Moved Legal menu to the copyright footer area.

### Fixed

- Usage with `tel:` and `#` links
- External links top open in new tab

## [1.3.0] - 2025-08-03

[1.3.0]: https://github.com/Siteation/magento2-storeinfo-menus/compare/1.2.1...1.3.0

### Changed

- Backend sorter code with CSP support

### Fixed

- Sorter handle position in Mage-OS theme

## [1.2.1] - 2024-12-28

[1.2.1]: https://github.com/Siteation/magento2-storeinfo-menus/compare/1.2.0...1.2.1

### Fixed

- Link style

## [1.2.0] - 2024-12-28

[1.2.0]: https://github.com/Siteation/magento2-storeinfo-menus/compare/1.1.0...1.2.0

### Added

- Option to change title trough xml arguments
- Option to show title trough xml arguments

## [1.1.0] - 2024-12-28

[1.1.0]: https://github.com/Siteation/magento2-storeinfo-menus/compare/1.0.0...1.1.0

### Added

- Template for services menu
- Option to drag the menu item position

### Changed

- Hyvä Tailwind classes to be configurable trough xml arguments

## 1.0.0 - 2024-03-16

Initial release 🎉
