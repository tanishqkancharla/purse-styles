# Add style macros

**Proposed · planning only.** Add an opt-in atomic CSS compiler beside runtime Purse, not in place of it. Maui can migrate components incrementally, publish their CSS, and expose its own token-aware macro to apps. This PR changes no library code or package configuration.

```ts [Three layers, two consumption paths: pseudocode]
const engine = "purse-styles/macro";        // generic Node compiler
const maui = defineTheme(engine, tokens);   // Maui owns ./style and helpers
const componentApp = consume(maui.components, maui.css); // no macro plugin
const authoringApp = compile(maui.style, appSource);    // opt-in macro setup
// Engine → design system → consumer app. Only class selection runs in browser.
```

| Runtime Purse today | Proposed macro path |
| --- | --- |
| Arbitrary runtime objects; no bundler plugin | Static build inputs; Parcel or macro plugin required for authors |
| `StyleElement` + provider inject rules | Class strings/functions + shipped CSS; no provider for macro styles |
| Runtime CSS compilation and lifecycle | More publish/build work; only class selection runs in browser |

## Implementation

- [Phase 1: Public API](01-public-api.md) keeps the root export intact and defines the opt-in contracts.
- [Phase 1: Compiler core](02-compiler-core.md) vendors the minimal Apache 2.0 core with targeted fixes.
- [Phase 2: Publish CSS](03-publish-css.md) connects library publishing, app compilation, and CSS optimization.
- [Phase 2: Style composition](04-style-composition.md) sets cascade, overrides, and runtime-value boundaries.
- [Phase 3: Release gates](05-release-gates.md) validates real tarballs and integration risks before widening support.
- [Compare styling options](06-compare-options.md) weighs runtime Purse, the proposed macro, and StyleX, including measured performance and its limits.

Current contracts: [[src/index.ts]], [[src/purse.tsx#style]], [[src/purse.tsx#useStyles]], [[src/cssVar.test.ts]], [[e2e/purse.browser.test.tsx]]. Macro `StyleString` is not a runtime Purse `StyleElement`.
