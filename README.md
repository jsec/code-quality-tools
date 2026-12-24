# jsec's Code Quality Tools

> [!IMPORTANT]
> This repository is no longer maintained. The active packages moved to [jsec/packages](https://github.com/jsec/packages) in December 2026.

The package names on npm are the same. Versions published from this repository stay on npm, and their release notes are still on this repository's [releases page](https://github.com/jsec/code-quality-tools/releases).

## Packages

| Package                   | Configures       | Status     | Code                                                                                  |
| ------------------------- | ---------------- | ---------- | ------------------------------------------------------------------------------------- |
| `@jarsec/oxlint-config`   | oxlint and oxfmt | Moved      | [jsec/packages](https://github.com/jsec/packages/tree/develop/packages/oxlint-config) |
| `@jarsec/eslint-config`   | ESLint           | Moved      | [jsec/packages](https://github.com/jsec/packages/tree/develop/packages/eslint-config) |
| `@jarsec/tsconfig`        | TypeScript       | Moved      | [jsec/packages](https://github.com/jsec/packages/tree/develop/packages/tsconfig)      |
| `@jarsec/prettier-config` | Prettier         | Deprecated | [packages/prettier](packages/prettier/README.md)                                      |
| `@jarsec/biome-config`    | Biome            | Deprecated | [packages/biome-config](packages/biome-config/README.md)                              |

The Prettier and Biome packages are deprecated on npm. Use `@jarsec/oxlint-config` instead.
