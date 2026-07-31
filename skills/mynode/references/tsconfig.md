# tsconfig reference

## App (Vite, Next.js, Express with tsx)

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "noUncheckedIndexedAccess": true,
    "noEmit": true
  },
  "include": ["src"]
}
```

## Library (published to npm)

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "noUncheckedIndexedAccess": true,
    "declaration": true,
    "declarationMap": true,
    "outDir": "dist"
  },
  "include": ["src"]
}
```

## Monorepo (project references)

Root `tsconfig.json`:
```jsonc
{
  "files": [],
  "references": [
    { "path": "packages/utils" },
    { "path": "packages/app" }
  ]
}
```

Each package extends a shared base:
```jsonc
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src"]
}
```

## Key decisions explained

- `moduleResolution: "bundler"` — matches Vite/tsx/esbuild resolution. No `.js` extensions needed in relative imports. Do not use `"node16"` unless publishing a dual CJS/ESM package that must resolve without a bundler.
- `verbatimModuleSyntax: true` — replaces the deprecated `importsNotUsedAsValues` and `preserveValueImports`. Forces `import type` for type-only imports, making erasure explicit.
- `noUncheckedIndexedAccess: true` — `arr[i]` becomes `T | undefined`. Excellent in new code; too noisy to retrofit into large existing codebases.
- `target: "ES2022"` — top-level await, `Array.at()`, `Object.hasOwn()`, error `cause`.
- `isolatedModules: true` — required by esbuild/SWC/Vite. Ensures each file can be transpiled independently.
