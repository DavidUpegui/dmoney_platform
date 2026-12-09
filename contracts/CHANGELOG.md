# Contract Changelog

All notable changes to the shared HTTP contract. Contract-level semver:
**major** = breaking wire change, **minor** = additive, **patch** = docs only.

## [Unreleased]

### Added
- `Category` and `Subcategory` expose nullable `archivedAt`, and archive /
  unarchive actions are available at
  `POST /api/categories/{id}/archive|unarchive` and the subcategory equivalent.
  Archived rows remain readable; new or reassigned movements cannot use them.
  Additive, non-breaking (minor).
- Category and subcategory merge actions move the affected movements to a target
  subcategory and delete the source, returning the moved counts. Additive,
  non-breaking (minor).
- Error responses gain an optional `details` object. The in-use `409` on delete
  now reports `movementCount` and the available `actions`. Additive,
  non-breaking (minor).

### Changed
- Documented that deleting a tag detaches it from its movements and keeps the
  movements. Semantics only, no wire change (patch).

## [0.2.0] - 2026-11-02

### Added
- `Category` and `Subcategory` gained optional `icon` and `color` fields, both
  nullable and opaque to the back-end (max 48 and 32 chars). The back-end
  stores and returns the client's text without validating it against a catalog
  or palette and without supplying defaults. `PATCH` clears a field with an
  empty string; on a subcategory `null` means "inherit from the category".
  Additive, non-breaking (minor).

## [0.1.0] - 2026-10-12

### Added
- Initial contract migrated from the root `API_CONTRACT.md` bridge.

### Notes
- Baseline: contract migrated from the root `API_CONTRACT.md` bridge and
  consolidated as hand-maintained documentation. There is no generated spec and
  no automation.
