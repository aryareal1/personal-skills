---
name: ts-style
description: TypeScript file layout, naming, typing, and syntax conventions. Use when writing, editing, refactoring, or reviewing TypeScript code, utilities, types, constants, or declarative config files.
---

Personal TypeScript style conventions. Apply every rule below unless the target repository's existing convention explicitly conflicts.

## 1. File Organization, Constants & Types

- **Static constants (`SCREAMING_SNAKE_CASE`)**: Place fixed, compile-time constants in `constants.ts` or inside `utils` (`utils.ts` / `utils/*.ts`). Keep them out of regular feature implementation files.
- **Dynamic constants (`camelCase`)**: Compute runtime values (e.g., `process.env`, file reads, function calls) as `camelCase` directly in the file where used.
- **Pure data only**: Keep `constants.ts` and library/framework config files purely declarative: no helper, factory, or callback functions inside them. Move logic into utility files.
- **Types & interfaces**: Place shared/global types and interfaces in `types.ts`. Keep lightweight single-file types at the bottom of that file.
- **Directory placement**: Follow the existing project layout for `constants.ts` and `types.ts`. In a fresh project without a special layout, create one global file at the source root.

```ts
// Good: constants.ts (pure data, static SCREAMING_SNAKE_CASE)
export const DEFAULT_TIMEOUT_MS = 5_000;
export const ALLOWED_ROLES = ['admin', 'member'] as const;

// Good: feature.ts (dynamic runtime value uses camelCase)
const apiBaseUrl = process.env.API_BASE_URL ?? 'http://localhost:3000';

// Bad: static constant or helper function inside feature/config file
const DEFAULT_TIMEOUT = 5_000;
export const config = {
  timeout: 5_000,
  resolveUrl(path: string) {
    return `${apiBaseUrl}${path}`;
  },
};
```

## 2. File Structure & Section Separators

Apply **vertical grouping** everywhere (whole file or within each section); never mix declarations by feature:

1. `const` declarations (top)
2. `function` declarations (middle)
3. Local `type` / `interface` declarations (bottom)

- **Single-purpose file** (e.g., `utils/ids.ts`): No separator comments. Separate main code (`const`/`function`) from the bottom `type`/`interface` block with **2 blank lines**.
- **Multi-purpose / multi-feature file** (e.g., `utils.ts`, `constants.ts`): Separate feature/domain sections with `// -- <Feature Name> --...` padded with `-` so the segment starting at the first `--` is **exactly 36 characters** (**39 characters** total including `// `). Inside each section, apply vertical grouping and separate main code from `type`/`interface` with **1 blank line**.

```ts
// Good: single-purpose file (utils/ids.ts), no separators, 2 blank lines before types
const ID_PREFIX = 'usr_';

/**
 * Formats a raw identifier with the user prefix.
 * @param options Prefix formatting options.
 */
export function formatUserId(options: FormatIdOptions) {
  return `${options.prefix ?? ID_PREFIX}${options.raw}`;
}


interface FormatIdOptions {
  raw: string;
  prefix?: string;
}
```

```ts
// Good: multi-purpose file (utils.ts), 36-char separator (39 w/ "// "), 1 blank line before types
// -- Auth ----------------------------
const MAX_RETRIES = 3;

/**
 * Checks whether authentication can be retried.
 * @param options Current retry state.
 */
export function retryAuth(options: AuthOptions) {
  return options.attempts < MAX_RETRIES;
}

interface AuthOptions {
  attempts: number;
}

// -- Tokens --------------------------
const TOKEN_PREFIX = 'tok_';

/**
 * Adds the standard prefix to a raw token.
 * @param value Raw token string.
 */
export function formatToken(value: string) {
  return `${TOKEN_PREFIX}${value}`;
}
```

```ts
// Bad: wrong separator length and declarations mixed by feature
// -- Auth ----
const MAX_RETRIES = 3;
interface AuthOptions {
  attempts: number;
}
export function retryAuth(options: AuthOptions) {
  return options.attempts < MAX_RETRIES;
}
```

## 3. Variables, Types, Interfaces & Parameters

- **Bindings**: Use `const` by default and `let` only when reassigned; avoid `var`.
- **No single-use variables**: Inline expressions used only once. Declare a variable only when reused or when breaking up an overly complex expression.
- **Type inference & `as const`**: Omit variable and function return type annotations when TypeScript clearly infers them. Prefer `as const` over type annotations on constant objects, arrays, and literals.
- **No single-use type aliases**: Inline simple single-use unions/primitives directly on the parameter instead of defining a `type` alias.
- **Prefer `interface` for objects**: Define object shapes with `interface`, even when used once.
- **No redundant object/function interfaces**: Do not define an `interface` or `type` solely to annotate a method-bag object literal or plain function; let TypeScript infer from the implementation.
- **Parameters (direct & non-destructured)**: Prefer positional parameters. When an object parameter is needed, accept one named parameter typed with an `interface` instead of destructuring inside the signature.

```ts
// Good
const HTTP_STATUS = { OK: 200, NOT_FOUND: 404 } as const;
export const logger = {
  info(message: string) {
    console.log(message);
  },
};

export function formatDate(value: Date, format: 'long' | 'short') {
  return format === 'short' ? value.toISOString().slice(0, 10) : value.toISOString();
}

export function connect(options: ConnectionOptions) {
  return `${options.host}:${options.port}`;
}

interface ConnectionOptions {
  host: string;
  port: number;
}

// Bad
const HTTP_STATUS_BAD: { OK: number; NOT_FOUND: number } = { OK: 200, NOT_FOUND: 404 };
type DateFormat = 'long' | 'short';
interface LoggerService {
  info(message: string): void;
}

export function formatDateBad(value: Date, format: DateFormat): string {
  const result = format === 'short' ? value.toISOString().slice(0, 10) : value.toISOString();
  return result;
}

export function connectBad({ host, port }: ConnectionOptions): string {
  return `${host}:${port}`;
}

export const loggerBad: LoggerService = {
  info(message: string) {
    console.log(message);
  },
};
```

## 4. Functions, Methods & Exports

- **Top-level scope**: Always use `function` declarations with inline `export` (`export function name() {}`), never separated export lists at the bottom of the file.
- **Inner scope & callbacks**: Use arrow functions (`() => {}`) inside other scopes and when passing arguments/callbacks.
- **Object methods**: Use method shorthand (`a() { return 1; }`), never arrow-function properties (`a: () => 1`).

```ts
// Good
const math = {
  add(a: number, b: number) {
    return a + b;
  },
};

export function mapNames(items: Item[]) {
  return items.map((item) => item.name);
}

// Bad
const mapNamesBad = (items: Item[]) => items.map(function (item) {
  return item.name;
});
export { mapNamesBad };

const mathBad = {
  add: (a: number, b: number) => a + b,
};
```

## 5. Imports & Documentation

- **Type imports**: Always mark type/interface imports with `type` (`import { type User } from './types'` or `import type { User } from './types'`).
- **Self-documenting code**: Avoid unnecessary inline comments; use descriptive variable and function names.
- **JSDoc in utilities & helpers**: Every function in `utils.ts` and `utils/*.ts` requires a JSDoc block (`/** ... */`) with a brief description, `@param` for each parameter, and optional `@returns` when behavior needs explanation. Omit TypeScript types inside JSDoc tags.

```ts
// Good
import { type User } from './types';
import type { Session } from './types';

/**
 * Builds a prefixed cache key for the given resource.
 * @param scope Logical namespace for the entry.
 * @param id Unique identifier inside the namespace.
 * @returns Normalized cache key string.
 */
export function buildCacheKey(scope: string, id: string) {
  return `${scope}:${id}`;
}

// Bad
import { User, Session } from './types';

/**
 * Builds key.
 * @param {string} scope Logical namespace.
 * @param {string} id Unique identifier.
 * @returns {string} Key string.
 */
export function buildCacheKeyBad(scope: string, id: string) {
  // combine scope and id
  return `${scope}:${id}`;
}
```
