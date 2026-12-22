# Contributing Guidelines

These guidelines establish the development standards for the Cogon Management System.

All developers must follow these conventions to maintain consistency, readability, and collaboration.

## 1. Branch Naming Convention

Use the following formats:

- `feature/<feature-name>` – New features
- `fix/<issue-name>` – Bug fixes
- `refactor/<module-name>` – Code restructuring
- `docs/<documentation-name>` – Documentation changes
- `chore/<task-name>` – Maintenance and configuration

Examples:
- `feature/iam-authentication`
- `feature/player-management`
- `fix/login-validation`
- `docs/api-documentation`

## 2. Commit Message Convention

Follow the Conventional Commits format:

`<type>: <description>`

Common types:

- `feat` – New feature
- `fix` – Bug fix
- `docs` – Documentation changes
- `style` – Formatting changes
- `refactor` – Code restructuring
- `test` – Adding or updating tests
- `chore` – Maintenance tasks

Examples:
- `feat: add user authentication`
- `fix: correct player registration validation`
- `docs: update project setup instructions`

## 3. Naming Conventions

### TypeScript and JavaScript

- Variables and functions: `camelCase`
- Classes and React components: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- File names for React components: `PascalCase.tsx`
- Utility files: `camelCase.ts`

Examples:

- `getUserById`
- `PlayerManagement.tsx`
- `MAX_PLAYERS`
- `dateUtils.ts`

### Database

- Table names: `snake_case`, plural
- Column names: `snake_case`
- Primary keys: `id`
- Foreign keys: `<referenced_table_singular>_id`
- Timestamp columns: `created_at`, `updated_at`

Examples:

- `users`
- `facility_courts`
- `user_id`
- `created_at`

## 4. Pull Request Guidelines

- Never push directly to `main`.
- Create a feature or fix branch before making changes.
- Submit a Pull Request when the work is ready.
- Provide a clear title and description.
- Test your changes before requesting a review.
- Resolve review comments before merging.

## 5. General Development Guidelines

- Keep code readable and maintainable.
- Avoid duplicating existing functionality.
- Use meaningful names for variables, functions, and files.
- Do not commit `.env` files, passwords, API keys, or sensitive data.
- Follow the established project folder structure.
- Coordinate changes involving shared database structures with the other developer.

## 6. Database Guidelines

- Use Prisma migrations for database schema changes.
- Do not modify the database manually without documenting the change.
- Coordinate shared schema changes before creating migrations.
- Never commit real production data or database credentials.

---

**Note:** These guidelines may be updated as the project grows. All developers are expected to follow the latest version.
