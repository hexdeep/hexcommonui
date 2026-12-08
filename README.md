# HexUI

Shared, feature-agnostic React components for HexDeep applications.

This repository intentionally contains no application API calls, router
integration, Tauri APIs, account state, translations, or product-specific
icons. Consumers provide their own text, icons, and actions through props.

## Using HexUI

Declare the GitHub dependency in your application's `package.json` and
replace `COMMIT_SHA` with the full commit hash to install:

```json
"@hexdeep/ui": "github:hexdeep/hexcommonui#COMMIT_SHA"
```

Run `pnpm install` in the application and commit its lockfile. To upgrade
HexUI, update the commit hash and regenerate that lockfile.

Import the package stylesheet alongside Tailwind 4. HexUI's stylesheet
registers its own component source files:

```css
@import '@hexdeep/ui/styles.css';
```

`styles.css` provides semantic accent variables with indigo defaults. A product
can override `--hexui-accent-*` in its own stylesheet to retain its brand.

