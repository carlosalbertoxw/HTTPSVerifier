## What and why

<!-- What this changes and why. Link the issue if there is one. -->

## Checklist

See "What a change needs" in [CONTRIBUTING.md](../CONTRIBUTING.md).

- [ ] `npm run lint`, `npm run format:check` and `npm run test:coverage` pass.
- [ ] The permissions in `manifest.json` do not change, or the change was
      discussed first in an issue.
- [ ] New logic comes with unit tests, kept in pure modules where possible
      (`insecure-url.js`, `issues.js`).
- [ ] New user-facing texts are in **all** locales in `_locales/`.
- [ ] New files the extension needs at runtime are in `PACKAGE_ENTRIES`
      (`scripts/build.mjs`).
- [ ] Changes to what is detected keep the manual test page in sync
      (`EXPECTED` in `tests/manual/server.mjs`) and `npm run test:e2e` passes.
- [ ] User-visible changes are listed under `Unreleased` in `CHANGELOG.md`.
- [ ] No network requests, analytics or remote code.
