# ADR 0003 — Category lifecycle: archive, merge, then delete

- **Status:** Accepted
- **Date:** 2026-12-08

## Context

A movement always references a category and a subcategory, and the category
carries the income/outcome type that gives the movement its meaning. Deleting a
category or subcategory that is still referenced is therefore not a local
operation: it touches historical movements and reports.

Today both deletes are blocked with `409` when movements exist. That protects
data, but it gives the user no way forward. Cascading the delete would destroy
financial history; setting the reference to `null` would break the model and
the reports.

## Decision

Separate three lifecycle actions instead of overloading "delete":

1. **Archive** — the category or subcategory stops being offered for new
   movements but remains resolvable in history and reports. Reversible.
2. **Merge** — the user picks a destination of the same type; the back-end
   moves the movements transactionally and deletes the source. The source
   category's subcategories are deleted with it.
3. **Delete** — hard delete only when nothing references the row. The current
   `409` stays as the safety net, extended with the movement count and the
   available archive/merge actions.

No cascade deletes movements. The database enforces the invariants:

- `movement (cat_id, subcat_id)` references `subcategory (category_id, id)` with
  `ON DELETE RESTRICT`, so a movement cannot point to a missing or mismatched
  subcategory.
- `archived_at` is the soft-delete marker; the default lists and pickers read
  only active rows, while historical reads keep resolving archived ones.

## Rationale

- Financial history must remain interpretable; archiving preserves it and
  merging changes it only on explicit request.
- The three verbs match the user's intent: "hide it", "consolidate it", "I never
  used it".
- This is the common pattern in finance and ERP products: deactivate master
  data, require a destination before removing a classification, and never
  silently cascade transactions.
- Database constraints are the last line of defence; application checks alone
  are not enough under concurrency or direct SQL.

## Consequences

- New back-end requirements `CAT24`–`CAT28` and a phased implementation:
  schema groundwork, archive, merge, then the delete sheet.
- New endpoints (archive/unarchive and merge actions) and a structured `409`
  body with counts; the contract changes when each phase lands, not before.
- The front-end needs a delete sheet with counts and the archive/merge choices,
  plus archived badges and an archived section.
- Hard deletes remain for unused rows, so the dataset does not grow forever.

## Alternatives considered

- **Cascade delete movements** — rejected: silent data loss.
- **Set the category/subcategory to `null`** — rejected: movements require both,
  and reports lose their classification.
- **Hidden "Uncategorized" bucket** — rejected for now: it needs to be a
  first-class system category per type, visible and explainable, or it becomes
  an invisible source of confusion.
- **`DELETE` with a reassignment payload** — possible, but explicit
  `archive`/`merge` actions are easier to document, audit and retry.
