# sim-template app scaffold

This folder provides a starting point for building a new Sim-style application without copying over implementation details. Use it to recreate the repo's layout locally before filling in features.

## Layout
- `public/`: static assets.
- `src/app/`: application routes and server components.
- `src/components/`: shared UI pieces.
- `src/styles/`: global and module stylesheets.
- `src/lib/`: utility modules and helpers.
- `scripts/`: project-specific scripts (e.g., seeding, setup helpers).
- `tests/`: integration and e2e test harnesses.
- `config/`: environment-aware configuration files.

Add your own tooling (Next.js, API handlers, or socket server) inside `src/app/` and build up from this scaffold.
