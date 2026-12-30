# Changelog

## 2.0.0

### Breaking changes

- Requires Magento 2.4.6 or newer, PHP 8.1 or newer and Hyvä Theme 1.3.11 or newer. Use version 1.x for older
  versions.
- Requires `infrangible/m2-google-maps` 2.0.

### Changed

- The templates replace the ones of the base module through the compatibility module fallback of Hyvä. The layout
  update for all pages, which also changed stores with other themes, is gone.
- The API is loaded with the URL of the base module; the API key and the language are escaped.

### Fixed

- The autocomplete widget works without component restrictions.

### Added

- The map and autocomplete templates work with a strict Content Security Policy.
- Styles for the autocomplete field.
