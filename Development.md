# Development

TypeScript sources live in `src/` (`types`, `platform`, `i18n`, `icons`, `core`, `background`, `popup`). The `.js` files in the project root are generated: edit the TypeScript.

```sh
npm ci
npm run build              # strict type check + compile
npm test                   # tests in tests/notifier.test.ts
npm run package:extensions # builds releases/<version> for the 5 browsers
```

## Languages

Translations are in `_locales/<language>/messages.json`. To add a language, copy `_locales/en`, translate each `message` and add the code to `LOCALES` in `build-extension.py`. Every new key must exist in all three languages.

## Icons

Lucide style (20 px, stroke 2), imported in `src/icons.ts`. License in `LICENSE-lucide.txt`.

## Fixing defects

Test first: write a test that reproduces the defect, confirm it fails, fix it in `src/`, then run `npm test`.
