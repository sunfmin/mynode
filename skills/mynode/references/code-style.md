# Code style reference

## Named exports only

```ts
// good
export function formatDate(date: Date): string {
  return date.toISOString().slice(0, 10);
}

// bad — default export
export default function formatDate(date: Date): string { ... }
```

Exception: framework-mandated default exports (Next.js `app/page.tsx`, Vite `vite.config.ts`).

## Type-only imports

```ts
// good — explicit erasure
import type { Config } from "./config";
import { loadConfig } from "./config";

// bad — mixed import when Config is only used as a type
import { Config, loadConfig } from "./config";
```

## satisfies over as

```ts
// good — keeps inference, catches excess properties
const routes = {
  home: "/",
  about: "/about",
} satisfies Record<string, `/${string}`>;

// bad — loses key inference, silently accepts typos
const routes: Record<string, string> = {
  home: "/",
  about: "/about",
};
```

## as const for literal objects

```ts
// good
const DIRECTIONS = ["north", "south", "east", "west"] as const;
type Direction = (typeof DIRECTIONS)[number];

// bad — enum
enum Direction { North, South, East, West }
```

## No any

```ts
// good
function parse(input: unknown): Result {
  if (typeof input !== "string") throw new TypeError("expected string");
  return JSON.parse(input) as Result;
}

// bad
function parse(input: any): any {
  return JSON.parse(input);
}
```

If `any` is truly unavoidable (e.g. broken third-party types), add a one-line justification:
```ts
// @ts-expect-error -- library exports incorrect types for v3
const client = createClient(config) as any;
```

## No barrel files

```ts
// bad — src/utils/index.ts re-exporting everything
export { formatDate } from "./format-date";
export { parseUrl } from "./parse-url";

// good — import from the specific module
import { formatDate } from "./utils/format-date";
```

## Function style

```ts
// exported public API — function declaration (hoisted, named in stack traces)
export function createServer(config: ServerConfig): Server { ... }

// callbacks and local helpers — arrow functions
const items = list.filter((item) => item.active);
const double = (n: number) => n * 2;
```

## File naming

| Kind | Convention | Example |
|------|-----------|---------|
| Module | kebab-case.ts | `format-date.ts` |
| React component | PascalCase.tsx | `UserProfile.tsx` |
| Test file | colocation | `format-date.test.ts` next to `format-date.ts` |
| Config | dotfile or kebab | `vitest.config.ts`, `.npmrc` |

## Error handling

```ts
// custom error classes for domain errors
export class ValidationError extends Error {
  constructor(
    message: string,
    public readonly field: string,
  ) {
    super(message);
    this.name = "ValidationError";
  }
}

// never swallow
try {
  await riskyOperation();
} catch (err) {
  // bad: empty catch
}

// good: handle or rethrow
try {
  await riskyOperation();
} catch (err) {
  logger.error("operation failed", { cause: err });
  throw new OperationError("could not complete", { cause: err });
}
```
