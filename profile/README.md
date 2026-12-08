<p align="center">
  <img src="https://migration-script-runner.dev/images/msr-logo-color-glass-translucent.png" alt="Migration Script Runner logo" width="180">
</p>

# Migration Script Runner

**Database migrations, under control.**

MSR is an open-source ecosystem of repositories and tools for managing database
migrations. Use its CLI or library APIs with plain SQL, JavaScript, or
TypeScript migration files, and connect databases through adapters.

**MSR Core** provides the shared migration engine, runner API, and CLI. It
handles versioned migrations, validation, execution history, and configurable
backup and rollback workflows. Database adapters provide database-specific
operations, while custom integrations remain possible. MSR does not require a
particular ORM.

## The MSR ecosystem

- **[MSR Core](https://github.com/migration-script-runner/msr-core)** — shared
  migration API, CLI, and workflow.
- **[MSR Firebase](https://github.com/migration-script-runner/msr-firebase)** —
  adapter for Firebase Realtime Database.
- **[MSR PostgreSQL](https://github.com/migration-script-runner/msr-postgres)** —
  PostgreSQL adapter in development.
- **[MSR MySQL](https://github.com/migration-script-runner/msr-mysql)** —
  MySQL adapter in development; MariaDB compatibility will be assessed.
- **[MSR MongoDB](https://github.com/migration-script-runner/msr-mongodb)** —
  MongoDB adapter in development.
- **[MSR Firestore](https://github.com/migration-script-runner/msr-firestore)** —
  Cloud Firestore adapter in development.

## Get started

- [Documentation](https://core.migration-script-runner.dev/)
- [Quick Start](https://core.migration-script-runner.dev/getting-started)
- [Core on npm](https://www.npmjs.com/package/@migration-script-runner/core)
- [Official website](https://migration-script-runner.dev/)
- [Community discussions](https://github.com/migration-script-runner/msr-core/discussions)
