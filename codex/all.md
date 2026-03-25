# Dependency Selection Policy

When selecting new libraries or frameworks, all choices must satisfy the following requirements:

1. **Latest stable version** — always use the current stable release, not pre-release or legacy versions.
2. **First-class TypeScript support** — must ship its own type definitions or have well-maintained `@types/*` packages. No `any`-typed wrappers.
3. **Maturity** — must have stable releases, broad community adoption, and proven production use. No bleeding-edge or experimental frameworks.
4. **Lightweight dependency footprint** — prefer libraries with minimal transitive dependencies. Avoid packages that pull in large dependency trees.
5. **Permissive license only** — license must be MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, or 0BSD. **No copyleft licenses** (GPL, LGPL, MPL, AGPL, etc.).
