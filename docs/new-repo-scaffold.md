# Creating a sim-style scaffold in a fresh repository

Use this guide when you want to mirror the structure of this project in a brand-new repository without copying the existing codebase.

## Prerequisites
- Bun installed locally.
- Git initialized for the new repository.

## 1) Initialize a workspace root
1. From your empty repository, run `bun init -y` to create a base `package.json`.
2. Add workspace settings to `package.json` so packages resolve across the monorepo:

```json
{
  "name": "your-new-workspace",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "packageManager": "bun@1.x",
  "devDependencies": {
    "turbo": "^2.0.0"
  }
}
```

3. Add `bunfig.toml` (for consistent scripts) and `turbo.json` (for task pipelines). You can copy the ones in this repo and trim pipelines you do not need yet.

## 2) Create the folder layout
Create the key directories and placeholder READMEs to explain intent:

```bash
mkdir -p apps/sim-template/public
mkdir -p packages/sim-template-api/{routes,services,config,helpers}
mkdir -p packages/sim-template-shared/{components,hooks,utils}
```

- Add minimal `README.md` files in each new directory to remind future contributors what belongs there.
- Optionally add empty `.keep` files inside otherwise-empty folders to ensure they commit.

## 3) Add package manifests for each workspace
Each workspace should declare its own `package.json` so Turbo/Bun can resolve tasks:

```json
// apps/sim-template/package.json
{
  "name": "sim-template",
  "version": "0.0.1",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "lint": "biome check ."
  },
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  }
}
```

Repeat with tailored scripts for `packages/sim-template-api` (e.g., `lint`, `test`) and `packages/sim-template-shared` (e.g., `build` for reusable components).

## 4) Capture environment expectations early
- Add `.env.example` files to each workspace to document required variables.
- Reference the samples in this repo for names like `DATABASE_URL`, `BETTER_AUTH_SECRET`, and any third-party API keys.

## 5) Wire up basic scripts
- In the root `package.json`, add scripts you plan to run across workspaces (e.g., `dev`, `lint`, `build`).
- In `turbo.json`, define pipelines such as `dev` and `lint` with the `dependsOn` and `cache` behavior you prefer.

## 6) Confirm everything resolves
Run these in your new repository:

```bash
bun install
bunx turbo lint --filter=...
```

Adjust package names in the filters as you add code. This sanity check confirms your workspace wiring before adding real implementations.

## 7) Keep parity as you grow
When you start implementing features, use the corresponding directories in this repo as references for structure (e.g., `apps/sim` for Next.js app routes, `packages/db` for Drizzle migrations). Copy configs selectively rather than wholesale to keep the new repository minimal.
