---
paths:
  - "backend/migrations/**"
  - "backend/app/models/**"
---

# Migration conventions

Migrations live in `backend/migrations/versions/`. Flask-Migrate +
Alembic generate them; SQLite is the target dialect.

- **Always test new migrations against a fresh DB.** Generated SQL can
  silently drop constraints. Run `flask db upgrade` on an empty
  `instance/parity.db`, then inspect the resulting schema with
  `SELECT type, name, sql FROM sqlite_schema WHERE tbl_name = '<table>'`
  to confirm what actually landed.
- **`op.batch_alter_table` is required for column renames and
  constraint changes** on SQLite (it does a move-and-copy). Pass
  `copy_from=<sa.Table>` with the *source* shape if the table has
  named CHECK constraints — reflection loses those.
- **`batch_op.create_unique_constraint` does not reliably end up in
  the recreated table** on SQLite in our setup. Use
  `op.create_index(..., unique=True)` outside the `batch_alter_table`
  block instead; SQLite treats a unique index as equivalent to a
  unique constraint.
- **Partial expression indexes need raw SQL.** Example, the symmetric
  uniqueness on `relationship`:

  ```sql
  CREATE UNIQUE INDEX uq_relationship_user_pair
    ON relationship (
      MIN(inviting_user_id, invited_user_id),
      MAX(inviting_user_id, invited_user_id)
    )
    WHERE status != 'rejected';
  ```

  This is the *sole* symmetric-uniqueness mechanism between two users.
  Don't add a redundant unconditional `UNIQUE(inviting, invited)`; it
  would block re-invites after rejection.
- **`sa.Enum` on SQLite is just `VARCHAR` with no CHECK.** Enum value
  validation happens at the SQLAlchemy layer only. If you need
  DB-level enforcement, add a CHECK explicitly.
