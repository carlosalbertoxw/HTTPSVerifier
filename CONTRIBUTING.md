# Contributing

Thanks for your interest in HTTPS Verifier.

## Before you start

- For bugs and ideas, open an issue first. For changes to what gets notified or
  to the permissions the extension asks for, wait for a short discussion before
  writing the code.
- Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## Development

Requirements: Node.js 22.13 or 24+ (`.nvmrc`), and Chrome 102 or later.

```
npm ci
npm run lint
npm run format  # Prettier; CI runs npm run format:check
npm test
npm run test:coverage  # what CI runs: fails below 90 % coverage
npm run test:e2e  # Chrome for Testing via Puppeteer, against the test page
npm run build   # creates dist/https-verifier-<version>.zip
```

To try the extension, load the project folder from `chrome://extensions` with
**Developer mode** and **Load unpacked**, then run `npm run test-page` and
open http://localhost:8080/: the page shows the result it must produce (see
"Manual test page" in the README). Changes to what is detected must keep that
page in sync: `npm run test:e2e` loads the extension in Chrome for Testing and
checks it against the result the page expects (`EXPECTED` in
`tests/manual/server.mjs`). CI runs it as a separate job that does not block
the merge.

## What a change needs

- `npm run lint`, `npm run format:check` and `npm run test:coverage` pass (CI
  runs them on every pull request).
- Permissions in `manifest.json` do not change without a discussion first: any
  new permission disables the extension for existing users until they accept
  it (see "Permissions" in the README).
- New logic comes with unit tests. Keep the logic in pure modules
  (`insecure-url.js`, `issues.js`) so it can be tested without Chrome.
- New user-facing texts are added to **all** locales in `_locales/`. A test
  fails if a key or placeholder is missing.
- A new file the extension needs at runtime is added to `PACKAGE_ENTRIES` in
  `scripts/build.mjs`. The build fails if a packaged file references one that
  is not packaged.
- User-visible changes are listed under `Unreleased` in
  [CHANGELOG.md](CHANGELOG.md).
- No network requests, analytics or remote code: see the
  [privacy policy](https://carlosalbertoxw.com/HTTPSVerifier/PRIVACY.html).

## Commits and branches

- Work on a branch and open a pull request against `master`. Its template
  turns "What a change needs" into a checklist.
- One topic per commit, written in English, using
  [Conventional Commits](https://www.conventionalcommits.org/):
  `feat: detect insecure form actions`, `fix: ...`, `docs: ...`, `chore: ...`.
- Code written with the help of AI tools is welcome, under the same rules as
  any other: whoever submits the change has read and understood every line,
  answers for it in the review, and has the right to submit it under the MIT
  license. Credit the tool with a `Co-Authored-By:` trailer if you want to.

## Releasing (maintainer)

1. Move the `Unreleased` entries in `CHANGELOG.md` to the new version.
2. Bump the version in `manifest.json`, `package.json` and `package-lock.json`
   (`npm version 1.6.0 --no-git-tag-version` updates the last two).
3. Commit (`chore(release): 1.6.0`) on a branch and open a pull request:
   `master` only accepts changes whose required checks passed.
4. Once it is merged, tag the merged commit and push only the tag:
   `git checkout master && git pull && git tag v1.6.0 && git push origin v1.6.0`.
5. CI checks that the tag matches the manifest and attaches the ZIP to a GitHub
   release, with a build provenance attestation. Verify it with
   `gh attestation verify` and upload that ZIP to the Chrome Web Store (see the
   README).
