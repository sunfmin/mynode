# pnpm reference

## .npmrc (project root)

```ini
strict-peer-dependencies=false
auto-install-peers=true
```

## package.json essentials

```jsonc
{
  "name": "my-app",
  "type": "module",
  "packageManager": "pnpm@10.14.0",
  "engines": {
    "node": ">=22"
  }
}
```

## Monorepo workspace

`pnpm-workspace.yaml`:
```yaml
packages:
  - "packages/*"
  - "apps/*"
```

Internal dependency in `packages/app/package.json`:
```jsonc
{
  "dependencies": {
    "@myorg/utils": "workspace:*"
  }
}
```

## Commands

| Task | Command |
|------|---------|
| Install all deps | `pnpm install` |
| Add runtime dep | `pnpm add <pkg>` |
| Add dev dep | `pnpm add -D <pkg>` |
| Add to specific workspace pkg | `pnpm add <pkg> --filter @myorg/app` |
| Run script | `pnpm run <script>` or `pnpm <script>` |
| Run in specific workspace | `pnpm --filter @myorg/app run build` |
| Run in all workspaces | `pnpm -r run build` |
| Execute one-off binary | `pnpm dlx <pkg>` |
| Remove dep | `pnpm remove <pkg>` |
| List outdated | `pnpm outdated` |
| Dedupe lockfile | `pnpm dedupe` |

## Hoisting escape hatch

If a tool cannot resolve a dependency due to pnpm's strict isolation, add a targeted pattern to `.npmrc`:

```ini
public-hoist-pattern[]=some-broken-plugin
```

Never use `shamefully-hoist=true` — it recreates npm's flat node_modules and defeats pnpm's guarantees.

## Lockfile hygiene

- Always commit `pnpm-lock.yaml`.
- Never edit it by hand.
- Run `pnpm install --frozen-lockfile` in CI to catch drift.
- After removing a dependency, run `pnpm install` to prune the lockfile.
