---
name: elysia-v2-style
description: ElysiaJS v2 feature-based architecture, route/model/service/repository/plugin conventions, and v2 API rules. Use when writing, editing, refactoring, or reviewing ElysiaJS v2 projects.
---

Target **Elysia 2.0 RC** (`2.0.0-rc.0+`) exclusively (not deprecated Elysia v1 or 2.0 beta APIs). Pair with `ts-style` for general TypeScript conventions and `testing-style` for test directory layout.

**Universal ban on `create*()` wrappers**: Never wrap routes, services, repositories, or plugins in factory/builder/setup functions such as `createPostsRoute(deps)`, `createPostsService(deps)`, `createPostsRepo(deps)`, `createLogger()`, or `setup*()`. Export modules directly using the patterns below (for plugins, export the named plugin function itself, e.g., `export function logger(...)`, never `createLogger(...)`).

## 1. Project & Folder Structure (Feature-Based)

Organize everything under `src/`:

```text
src/
  index.ts                # Server entrypoint: startup tasks (optional) and app.listen(...)
  app.ts                  # Main Elysia instance chaining plugins and routes via .use(...)
  lib/
    constants.ts          # Static SCREAMING_SNAKE_CASE constants
    types.ts              # Shared/global types and interfaces
    utils.ts              # Multi-purpose utilities (or utils/*.ts single-purpose modules)
    db/                   # Client libraries (also storage/, redis/, etc.)
  plugins/                # Reusable Elysia plugins (macros, request guards, middleware)
  routes/
    posts/                # One folder per feature domain
      index.ts            # Controller (Elysia instance with route chains)
      model.ts            # TypeBox schemas
      service.ts          # Business logic
      repository.ts       # Optional: complex DB queries only
tests/                    # App-root tests (follow testing-style)
```

## 2. Entrypoint & App Setup

- **`src/app.ts`**: Export `export const app = new Elysia()` and chain all plugins and feature routes via `.use(...)`.
- **`src/index.ts`**: Keep focused on bootstrap. Import `app` from `./app`, call `app.listen(...)`, and run startup tasks as needed (e.g., starting cron jobs, cleaning cache, or running DB migrations in production). Zero routes or feature business logic.

```ts
// Good: src/app.ts
import { Elysia } from 'elysia';
import { logger } from './plugins/logger';
import { posts } from './routes/posts';

export const app = new Elysia()
  .use(logger({ level: 'info' }))
  .use(posts);

// Good: src/index.ts (minimal, or with startup tasks as needed)
import { app } from './app';
import { runMigrations } from './lib/db/migrate';
import { startCronJobs } from './lib/utils/cron';

if (process.env.NODE_ENV === 'production') {
  await runMigrations();
}

startCronJobs();
app.listen(Number(process.env.PORT ?? 3000));

// Bad: mixing routes, logic, and listener in src/index.ts
import { Elysia } from 'elysia';

const app = new Elysia()
  .get('/posts', () => {
    return [];
  })
  .listen(3000);
```

## 3. Feature Module Rules (`src/routes/<feature>/`)

### Controller (`routes/<feature>/index.ts`)

- Export exactly **one** Elysia instance directly: `export const <feature> = new Elysia({ prefix: '/<feature>' })`, chaining routes (`.get()`, `.post()`, etc.).
- **No functions or wrappers**: Do not declare `function`, arrow functions, or wrappers around `new Elysia()` (see universal `create*()` ban above).
- **No extra declarations**: Do not declare any other `const`, `type`, or `interface` in controller `index.ts`. Delegate logic to `service.ts` and schemas to `model.ts`.
- **Route comments**: Place a single-line comment above each route in the format `// <METHOD> <full-path> - <Short description>`, separated by a blank line between routes.

```ts
// Good: src/routes/posts/index.ts
import { Elysia } from 'elysia';
import { PostsModel } from './model';
import { Posts } from './service';

export const posts = new Elysia({ prefix: '/posts' })
  // GET /posts - List recent posts
  .get('/', () => Posts.list())

  // POST /posts - Create a new post
  .post('/', { body: PostsModel.createBody }, (context) => Posts.create(context.body));

// Bad: factory/builder wrapper around Elysia instance
export function createPostsRoute(deps: { service: typeof Posts }) {
  const defaultLimit = 20;

  return new Elysia({ prefix: '/posts' })
    .get('/', () => deps.service.list(defaultLimit));
}
```

### Model (`routes/<feature>/model.ts`)

- Place all TypeBox schemas as properties on a single exported object: `export const <Feature>Model = { ... }`.
- When enums exist, declare one `const enums = { ... }` above using `t.UnionEnum(...)` (not `t.Enum` or `t.Union` of literals) and include it inside `<Feature>Model`. In `elysia@2.0.0-rc.10`, `t.Enum([...])` omits `"type": "string"` and Elysia's `~elyTyp: 9` fast path, whereas `t.UnionEnum([...])` emits both.
- **No functions or extra constants**: Do not declare any `function`, and do not declare any `const` other than `enums` and `<Feature>Model`.
- **Minimize `type` exports**: TypeBox 1.x removed schema `.static`. Declare `type` only when genuinely needed using `UnwrapSchema<typeof PostsModel.createBody>` (imported as `type UnwrapSchema` from `'elysia'`; use `UnwrapModels` when unwrapping a model map).

```ts
// Good: src/routes/posts/model.ts
import { t, type UnwrapSchema } from 'elysia';

const enums = {
  status: t.UnionEnum(['draft', 'published']),
};

export const PostsModel = {
  enums,
  createBody: t.Object({
    title: t.String(),
    status: enums.status,
  }),
  listQuery: t.Object({
    limit: t.Optional(t.Number()),
  }),
};

export type CreatePostInput = UnwrapSchema<typeof PostsModel.createBody>;

// Bad: loose schema constants, helper function, and redundant type aliases
export const createPostBody = t.Object({ title: t.String() });
export type PostTitle = string;
export function buildPostSchema() {
  return t.Object({ title: t.String() });
}
```

### Service (`routes/<feature>/service.ts`)

- Encapsulate all business logic as method shorthand inside a single exported object: `export const <Feature> = { ... }`.
- Only **dynamic** (`camelCase`) constants may live at the top of `service.ts`. Put static `SCREAMING_SNAKE_CASE` constants in `src/lib/constants.ts` or `src/lib/utils`.
- **No top-level functions or factory wrappers**: Do not declare `create*()`/`setup*()` factories or top-level helper functions. Move shared helpers to `src/lib/utils` and complex queries to `repository.ts`.
- **JSDoc on every method**: Document every method in `service.ts` with a JSDoc block (`/** ... */`) following `ts-style` (short description, `@param` for each parameter, optional `@returns`, no TypeScript types in tags).
- **Return errors instead of throwing**: Returning an `Error` / `HTTPError.id(...)` (rather than throwing) lets TypeScript, Eden Treaty, and OpenAPI statically infer error responses while still passing through error hooks. Returning `status()` / `problem()` sends an ordinary response and skips error hooks.
- Follow `ts-style`: omit redundant service interfaces (e.g., `interface PostsService`), and use positional parameters or one named non-destructured object parameter.

```ts
// Good: src/routes/posts/service.ts
import { db } from '../../lib/db';
import { type CreatePostInput } from './model';
import { PostsRepo } from './repository';

const defaultFeedWindow = Number(process.env.FEED_WINDOW_DAYS ?? 30);

export const Posts = {
  /**
   * Lists recent posts within the configured feed window.
   * @param limit Maximum number of posts to return.
   */
  list(limit?: number) {
    return PostsRepo.findRecent({ limit: limit ?? 20, windowDays: defaultFeedWindow });
  },
  /**
   * Inserts a new post record.
   * @param input Validated post payload.
   */
  create(input: CreatePostInput) {
    return db.posts.insert(input);
  },
};

// Bad: redundant interface, static constant, top-level helper, destructured parameter
interface PostsService {
  create(input: CreatePostInput): Promise<unknown>;
}

const DEFAULT_LIMIT = 20;

function normalizeTitle(title: string) {
  return title.trim();
}

export const PostsBad: PostsService = {
  async create({ title }: CreatePostInput) {
    return db.posts.insert({ title: normalizeTitle(title) });
  },
};
```

### Repository (`routes/<feature>/repository.ts`, optional)

- Add only for complex database queries beyond basic CRUD handled in `service.ts`.
- Match `service.ts` rules exactly: single `export const <Feature>Repo = { ... }` with method shorthand, JSDoc on every method (same `ts-style` format, no TypeScript types in tags), no `create*()`/`setup*()` factories, no top-level `function`, no redundant interface, positional or non-destructured object parameters.

```ts
// Good: src/routes/posts/repository.ts
import { db } from '../../lib/db';

export const PostsRepo = {
  /**
   * Queries recent posts within the given day window.
   * @param options Query limit and time window.
   */
  findRecent(options: FindRecentPostsOptions) {
    return db.posts.queryRecent(options.limit, options.windowDays);
  },
};


interface FindRecentPostsOptions {
  limit: number;
  windowDays: number;
}

// Bad: top-level helper function and redundant repository interface
interface PostsRepository {
  findRecent(options: { limit: number; windowDays: number }): Promise<unknown>;
}

function buildWindowStart(days: number) {
  return Date.now() - days * 86_400_000;
}

export const PostsRepoBad: PostsRepository = {
  async findRecent({ limit, windowDays }) {
    return db.posts.querySince(limit, buildWindowStart(windowDays));
  },
};
```

## 4. Plugins (`src/plugins/`)

- Export **one primary named plugin function** per file (e.g., `logger`, never `createLogger` or `setupLogger`) accepting optional or required config and returning an Elysia plugin instance. No factory wrappers or extra top-level functions.
- Type object config with a named `interface` at the bottom of the file.
- Apply plugins via `.use(pluginName({ ... }))` on each Elysia instance (`app.ts` or feature controller) that needs them.

```ts
// Good: src/plugins/logger.ts
import { Elysia } from 'elysia';

export function logger(config: LoggerPluginConfig) {
  return new Elysia({ name: 'logger' })
    .onBeforeHandle('plugin', (context) => {
      if (config.level === 'info') {
        console.log(context.request.method, context.path);
      }
    });
}


interface LoggerPluginConfig {
  level: 'info' | 'silent';
}

// Bad: create* wrapper name, unconfigured global instance, or v1 { as: 'scoped' } hook
export function createLogger() {
  return new Elysia({ name: 'logger' });
}

export const loggerBad = new Elysia({ name: 'logger' })
  .onBeforeHandle({ as: 'scoped' }, (context) => {
    console.log(context.request.method, context.path);
  });
```

## 5. Path Aliases

- **Standalone repo**: Define aliases in `tsconfig.json` under `compilerOptions.paths` using the `@` prefix.
- **Monorepo**: Define aliases in `package.json` under `imports` using the `#` prefix.
- Use these exact mappings:
  - `@` maps to `./src` (or `./src/index.ts`) in `tsconfig.json` only (omit bare `#` in `package.json` `imports`)
  - `@/*` / `#/*` maps to `./src/*`
  - `@lib` / `#lib` maps to `./src/lib` (or `./src/lib/index.ts`)
  - `@lib/*` / `#lib/*` maps to `./src/lib/*`
- Note: `#/*` subpath imports require Node v24.14+/v25.4+ (supported in current Bun).

```json
// Good: standalone repo (tsconfig.json)
{
  "compilerOptions": {
    "paths": {
      "@": ["./src/index.ts"],
      "@/*": ["./src/*"],
      "@lib": ["./src/lib/index.ts"],
      "@lib/*": ["./src/lib/*"]
    }
  }
}
```

```json
// Good: monorepo package (package.json)
{
  "imports": {
    "#/*": "./src/*",
    "#lib": "./src/lib/index.ts",
    "#lib/*": "./src/lib/*"
  }
}
```

```ts
// Good: using configured aliases
import { db } from '#lib/db';
import { posts } from '#/routes/posts';

// Bad: mixing @ paths inside a monorepo package.json imports setup,
// or using long relative paths across modules
import { db } from '../../../lib/db';
```

### Recommended `tsconfig.json`

Use this base config for Bun + Elysia projects supporting `package.json` `imports` (in standalone repos, add `compilerOptions.paths` shown above).

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ESNext"],
    "types": ["bun"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*.ts", "tests/**/*.ts"]
}
```

- Keep `tsconfig.json` alongside (or below) the `package.json` defining `imports`.
- `verbatimModuleSyntax: true` enforces explicit `import type` (aligned with `ts-style`).
- Include `tests/**/*.ts` so `tsc --noEmit` typechecks root tests (aligned with `testing-style`).
- If an older TypeScript version rejects `#/*`, upgrade TypeScript (see `microsoft/TypeScript#62841`) or rename the subpath prefix (e.g., `#app/*`).

## 6. Elysia v2 Breaking Changes

Avoid deprecated Elysia v1 APIs:

- **Route parameter order**: Pass the hook/schema object **before** the handler (`.post('/', { body }, (context) => ...)`), never after.
- **`derive` instead of `resolve`**: `resolve` is removed; `derive` runs at `beforeHandle`.
- **`'plugin'` scope instead of `'scoped'`**: Pass `'plugin'` as the scope string (e.g., `.onBeforeHandle('plugin', fn)` or `.as('plugin')`); `{ as: 'scoped' }` is removed.
- **Lifecycle hook names (`on` prefix kept)**: Elysia 2.0 RC reverted removing the `on` prefix. Instance methods use `onRequest`, `onParse`, `onTransform`, `onBeforeHandle`, `onAfterHandle`, `onAfterResponse`, `onError`, `onStart`, and `onStop`. Only `derive`, `mapResponse`, and `trace` keep bare names. Route-level option keys stay bare (`beforeHandle`, `error`, etc.).
- **`guard` / `group` override by default**: Guards override matching route schema slots by default in Elysia 2.0 RC. Specify `schema: 'merge'` when both schemas must be satisfied.
- **No `aot: false`**: Removed in Elysia v2; AOT mode is always active.

```ts
// Good: Elysia 2.0 RC
export const posts = new Elysia({ prefix: '/posts' })
  .derive('plugin', () => ({ requestedAt: Date.now() }))
  .guard({ schema: 'merge', query: PostsModel.listQuery })

  // POST /posts - Create a new post
  .post('/', { body: PostsModel.createBody }, (context) => Posts.create(context.body));

// Bad: deprecated Elysia v1 APIs
export const postsBad = new Elysia({ prefix: '/posts', aot: false })
  .resolve({ as: 'scoped' }, () => ({ requestedAt: Date.now() }))
  .post('/', (context) => Posts.create(context.body), { body: PostsModel.createBody });
```
