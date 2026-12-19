# Dependency maintenance

- [x] Resolve picomatch and semver advisories in both lock files without changing package.json; verify audit, tests, production build, peer checks, and preview render/reload.
- [x] Update reported transitive dependencies and regenerate both lock files without adding direct dependencies or overrides.
- [x] Verify final dependency tree, tests, type checks, and preview render/reload (live blockchain data not verified).
- [x] Remove unused @tailwindcss/typography and its pinned postcss-selector-parser 6.0.10; regenerate both lock files and confirm zero npm audit vulnerabilities.
