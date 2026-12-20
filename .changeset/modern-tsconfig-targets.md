---
"@jarsec/tsconfig": major
---

Update the configurations for TypeScript 6 and 7

- Allow TypeScript 7 as a peer dependency
- Raise `target` and `lib` from ES2022 to ES2025, which needs Node 24 or later
- Set `types` to `["node"]` in the Node configurations, which now need `@types/node`
- Write output to `dist` in the project folder instead of the installed package's folder
- Set `rootDir` to the project folder, so `src/index.ts` compiles to `dist/src/index.js`
- Remove options that TypeScript 6 and later already set or ignore
