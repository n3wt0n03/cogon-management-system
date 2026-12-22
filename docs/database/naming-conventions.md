# Database Naming Conventions

**Project:** Cogon Management System  
**Database:** PostgreSQL  
**ORM:** Prisma 7  
**Status:** Approved

## 1. General Naming Principles

- Use `snake_case` for PostgreSQL database identifiers.
- Use descriptive and meaningful names.
- Prefer consistency over abbreviations.
- Use Prisma's `@map` and `@@map` attributes to maintain idiomatic naming in application code while following database naming conventions.

## 2. Tables

- Use plural `snake_case` names.
- Use descriptive names that represent the records stored in the table.

Examples:
- `players`
- `game_sessions`
- `transactions`
- `facility_courts`
- `queue_groups`

## 3. Columns

- Use `snake_case`.
- Use descriptive names.
- Avoid unnecessary abbreviations.

Examples:
- `first_name`
- `last_name`
- `created_at`
- `updated_at`
- `transaction_status`

## 4. Primary Keys

- Use `id` as the primary key column name.
- Use `BIGINT` identity columns for auto-generated numeric primary keys, unless the ERD establishes a specific exception.

Example:
- `players.id`
- `transactions.id`

## 5. Foreign Keys

- Follow the format `{referenced_entity}_id`.
- Use the singular entity name.

Examples:
- `player_id`
- `game_session_id`
- `facility_id`
- `transaction_id`

## 6. Timestamps

Use the following standard timestamp column names:

- `created_at` — record creation timestamp.
- `updated_at` — last modification timestamp.

Use PostgreSQL `TIMESTAMPTZ` for timestamp fields.

## 7. Boolean Columns

- Use the `is_` or `has_` prefix.
- Use names that clearly communicate a true or false condition.

Examples:
- `is_active`
- `is_available`
- `has_paid`

## 8. Enumerations

- Use descriptive singular `snake_case` names for PostgreSQL enum types.
- Use uppercase values for enum members where appropriate.

Examples:
- `transaction_status`
- `session_status`
- `player_status`

Example values:
- `PENDING`
- `COMPLETED`
- `FAILED`
- `VOIDED`
- `REFUNDED`

## 9. Prisma Naming Conventions

Use Prisma's standard naming conventions in application code:

- Model names: `PascalCase`.
- Field names: `camelCase`.
- Enum names: `PascalCase`.
- Enum values: uppercase where appropriate.

Use `@map` for database column names and `@@map` for database table names.

Example:

```prisma
model Player {
  id        BigInt   @id @default(autoincrement())
  firstName String   @map("first_name")
  createdAt DateTime @default(now()) @map("created_at")

  @@map("players")
}
```

This produces a PostgreSQL table named `players` with columns named `id`, `first_name`, and `created_at`.

## 10. Consistency Requirements

- Follow these conventions for all new database models and migrations.
- Do not introduce alternative naming styles without team agreement.
- Keep Prisma models and PostgreSQL identifiers consistently mapped.
- Update this document whenever an approved convention changes.

---

**Applies to:** All developers working on the Cogon Management System database.