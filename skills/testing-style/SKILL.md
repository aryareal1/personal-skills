---
name: testing-style
description: Test directory layout and organization conventions across apps and frameworks. Use when creating, organizing, moving, refactoring, or reviewing test files and test folders.
---

Personal test layout conventions. Apply every rule below unless the target repository's existing convention or language toolchain requires otherwise (e.g., Go `_test.go` colocation).

## 1. Test Directory Placement

- **App-root test directory**: Keep tests in a dedicated directory at the app root, alongside the source directory (`src/`, or `lib/` in Flutter). Keep test files out of `src/` / `lib/`.
- **Framework-standard naming**: Match the framework's idiomatic folder name (`tests/` in most TypeScript/JavaScript projects, `test/` in Flutter, etc.).

```text
# Good: TypeScript / Bun / Node app
app/
  src/
    routes/
      posts/
  tests/
    posts.test.ts

# Good: Flutter app
app/
  lib/
    features/
      posts/
  test/
    posts_test.dart

# Bad: tests colocated inside src/
app/
  src/
    routes/
      posts/
        index.ts
        index.test.ts
```

## 2. Modularizing Tests

- **Flat when small**: Put test files directly inside the root test directory while there are only a few files.
- **Subdirectories when growing**: Group tests by module or feature directory once the file count grows (`tests/posts/`, `tests/users/`, etc.). Keep nesting consistent rather than mixing unrelated flat and nested tests for the same layer.

```text
# Good: small suite (flat)
tests/
  posts.test.ts
  users.test.ts

# Good: larger suite (modular by feature/module)
tests/
  posts/
    create.test.ts
    list.test.ts
  users/
    profile.test.ts
```
