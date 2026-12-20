---
name: drizzle-style
description: Drizzle ORM RC PostgreSQL folder layout, snakeCase schema casing, inline constraints, defineRelations, and TypeBox validation reuse. Use when writing, editing, refactoring, or reviewing Drizzle ORM database code.
---

Target **`drizzle-orm@rc`** exclusively (not `drizzle-orm@latest`). Use RC APIs such as `defineRelations` and `snakeCase.table`, never legacy v0 APIs (`relations()`). Pair with `ts-style` for general TypeScript conventions and `elysia-v2-style` when used in an ElysiaJS project.

## 1. Drizzle Folder Structure

Place the database module according to the project layout. Alongside `elysia-v2-style`, put it at `src/lib/db/` (or `apps/api/src/lib/db/` in a monorepo).

```text
src/lib/db/
  schema/
    enums.ts        # Shared pgEnum definitions
    users.ts        # Domain tables separated by file
    posts.ts
  relations.ts      # Table relations via defineRelations (RC API)
  index.ts          # Entrypoint: export db instance only
  types.ts          # Inferred TS types and drizzle-orm/typebox schemas
```

- **`index.ts`**: Export only the configured `db` instance (passing `relations` into `drizzle(...)`). Keep queries, schemas, and helpers out of `index.ts`.
- **`relations.ts`**: Define all relations in one file using `defineRelations` from `drizzle-orm`.

```ts
// Good: src/lib/db/relations.ts (drizzle-orm@rc)
import { defineRelations } from 'drizzle-orm';
import { posts } from './schema/posts';
import { users } from './schema/users';

export const relations = defineRelations({ users, posts }, (r) => ({
  posts: {
    author: r.one.users({
      from: r.posts.authorId,
      to: r.users.id,
    }),
  },
  users: {
    posts: r.many.posts({
      from: r.users.id,
      to: r.posts.authorId,
    }),
  },
}));

// Good: src/lib/db/index.ts
import { drizzle } from 'drizzle-orm/postgres-js';
import { relations } from './relations';

const databaseUrl = process.env.DATABASE_URL ?? '';

export const db = drizzle(databaseUrl, { relations });

// Bad: deprecated v0 relations() API
import { relations as legacyRelations } from 'drizzle-orm';

export const postsRelationsBad = legacyRelations(posts, ({ one }) => ({
  author: one(users, { fields: [posts.authorId], references: [users.id] }),
}));
```

## 2. Schema Naming & Casing

- Write TypeScript column keys in `camelCase`.
- Import `snakeCase as pg` from `drizzle-orm/pg-core` and declare tables with `pg.table(...)` so column names map automatically to `snake_case` in PostgreSQL without repeating string column names.

```ts
// Good: src/lib/db/schema/users.ts
import {
  snakeCase as pg,
  pgEnum,
  text,
  timestamp,
  uuid,
} from 'drizzle-orm/pg-core';

export const userRoleEnum = pgEnum('user_role', ['admin', 'member']);

export const users = pg.table('users', {
  id: uuid().defaultRandom().primaryKey(),
  fullName: text().notNull(), // -> full_name in DB
  createdAt: timestamp().defaultNow().notNull(), // -> created_at in DB
});

// Bad: pgTable with redundant explicit snake_case strings on every column
import { pgTable, text, timestamp, uuid } from 'drizzle-orm/pg-core';

export const usersBad = pgTable('users', {
  id: uuid('id').defaultRandom().primaryKey(),
  fullName: text('full_name').notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
});
```

## 3. Constraints & Indexes

- **Inline modifiers**: Put single-column constraints directly on the column chain (e.g., `userId: uuid().unique().notNull()`).
- **Table-level callback (3rd argument of `pg.table`)**: Reserve this **only** for composite primary keys/uniques (e.g., `(userId, date)`) or partial unique indexes (e.g., `WHERE is_equipped = true`).

```ts
// Good: inline single-column modifier + callback only for composite/partial constraints
import { sql } from 'drizzle-orm';
import {
  boolean,
  date,
  snakeCase as pg,
  primaryKey,
  uniqueIndex,
  uuid,
} from 'drizzle-orm/pg-core';
import { users } from './users';

export const userProfiles = pg.table('user_profiles', {
  id: uuid().defaultRandom().primaryKey(),
  userId: uuid().references(() => users.id).unique().notNull(),
});

export const dailyCheckins = pg.table(
  'daily_checkins',
  {
    userId: uuid().references(() => users.id).notNull(),
    checkinDate: date().notNull(),
  },
  (table) => [primaryKey({ columns: [table.userId, table.checkinDate] })],
);

export const userBadges = pg.table(
  'user_badges',
  {
    id: uuid().defaultRandom().primaryKey(),
    userId: uuid().references(() => users.id).notNull(),
    isEquipped: boolean().default(false).notNull(),
  },
  (table) => [
    uniqueIndex('user_badges_one_equipped_idx')
      .on(table.userId)
      .where(sql`${table.isEquipped} = true`),
  ],
);

// Bad: putting a single-column unique constraint inside the table callback
export const userProfilesBad = pg.table(
  'user_profiles',
  {
    id: uuid().defaultRandom().primaryKey(),
    userId: uuid().references(() => users.id).notNull(),
  },
  (table) => [uniqueIndex('user_profiles_user_id_idx').on(table.userId)],
);
```

## 4. Querying Relations

- **Prefer `.query` over `.select` for relations**: When fetching data across related tables, use the Relational Query API (`db.query.<tableName>.findMany({ with: ... })` or `findFirst`) instead of manual `.select().leftJoin()` / `.innerJoin()` or multiple separate queries per table.
- Reserve `.select()` for simple single-table queries, aggregations (`count`, `sum`, etc.), or cases where relational queries do not fit.

```ts
// Good: relational query API
const rows = await db.query.posts.findMany({
  with: {
    author: true,
  },
});

// Bad: manual join or multiple queries
const rowsBad = await db
  .select()
  .from(posts)
  .leftJoin(users, eq(posts.authorId, users.id));
```

## 5. Validation Reuse (`drizzle-orm/typebox`)

- Export TypeBox schemas from `types.ts` via `drizzle-orm/typebox` (`createInsertSchema`, `createSelectSchema`, `createUpdateSchema`) so Elysia `model.ts` files reuse database schemas directly instead of redefining them manually.
- Export inferred TypeScript types using `$inferSelect` and `$inferInsert` only when needed.
- Follow `ts-style`: always use `import type` when importing types, and avoid redundant interfaces that duplicate table shapes.

```ts
// Good: src/lib/db/types.ts
import {
  createInsertSchema,
  createSelectSchema,
  createUpdateSchema,
} from 'drizzle-orm/typebox';
import { posts } from './schema/posts';
import { users } from './schema/users';

export const userSelectSchema = createSelectSchema(users);
export const postInsertSchema = createInsertSchema(posts);
export const postUpdateSchema = createUpdateSchema(posts);

export type User = typeof users.$inferSelect;
export type NewPost = typeof posts.$inferInsert;

// Good: src/routes/posts/model.ts reuses db schema directly
import { postInsertSchema, postUpdateSchema } from '../../lib/db/types';

export const PostsModel = {
  createBody: postInsertSchema,
  updateBody: postUpdateSchema,
};

// Bad: duplicating DB columns manually as TypeBox objects and redundant interface
import { t } from 'elysia';

export const createPostBodyBad = t.Object({
  title: t.String(),
  authorId: t.String(),
});

export interface PostEntityBad {
  id: string;
  title: string;
  authorId: string;
}
```
