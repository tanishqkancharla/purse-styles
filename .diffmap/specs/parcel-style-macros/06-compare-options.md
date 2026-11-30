# Compare styling options

**Decision guide, not a migration verdict.** Runtime Purse minimizes setup; the proposed macro preserves Maui's helper authoring while moving CSS to the build; StyleX trades stricter authoring for a maintained compiler ecosystem. The macro column describes planned behavior, not a released Purse feature.

| Trade-off | Runtime Purse today | Proposed Purse macro | StyleX |
| --- | --- | --- | --- |
| CSS delivery | JavaScript compiles styles and the provider injects rules at runtime. | Static build-time CSS; browser JS only selects classes and variable values. | Static build-time CSS; runtime composition and dynamic variables remain. |
| Consumer setup | No styling bundler plugin. | None for precompiled library components plus their CSS import. Direct callers need Parcel, or unplugin-parcel-macros + Lightning CSS; the tested Vite recipe consolidates macro CSS into one chunk. | @stylexjs/unplugin for supported bundlers; include Maui in externalPackages when it ships StyleX requiring transformation. Other frameworks have their own official setup. |
| Authoring and helpers | Ordinary JS calls and object spreads work at runtime. | Ordinary JS helpers and spreads run at build time; fits Maui's `flex()` / `focusRing()` and generated functions selecting React Aria render-prop states. Inputs must be available at build time. | `stylex.create` raw objects forbid helper calls and spreads (StyleX APIs are exceptions). Compose compiled styles with `stylex.props`; React Aria state selection is still possible outside `create`. |
| Same-element overrides | Separate simple classes have equal specificity `(0, 1, 0)`; CSS injection/mount order, not class-string order, can decide collisions. | Shorthand expansion + priority `@layer`s + `mergeStyles` / `allowedOverrides` resolve compatible macro properties without mount-order dependence. | `stylex.props` resolves property conflicts before emitting props; optional priority `@layer`s govern CSS ordering. Not dependent on component mount order. |
| Continuous runtime values | Dynamic padding or hex `variantColor` creates rules for distinct values unless bridged with CSS vars. | Static variable-referencing rule + inline CSS vars; no per-value CSS generation and no dedicated helper in the MVP. | Built-in dynamic style functions emit static CSS-variable rules and set inline variable values. |
| Ownership and ecosystem | Tiny engine you own; simple integration, but lifecycle, cascade, and optimization remain your work. | Own the roughly 1,740-line Apache 2.0 forked core (reported upstream snapshot), attribution, and compiler fixes; younger `unplugin-parcel-macros` ecosystem. | Meta-maintained compiler with official ESLint and framework tooling; adoption requires authoring and build-pipeline changes. |

## Composition boundary

```tsx [One element: pseudocode; each column uses its own style representation]
const runtimeClass = joinClasses(text(), monospace); // both font-family rules survive
const macroClass = mergeStyles(textMacro, monospaceMacro); // compatible property merge
const stylexProps = stylex.props(styles.text, styles.monospace); // resolved properties
// React Aria state selection remains runtime: state.isHovered && styles.hovered.
```

The runtime row explains the [reported Maui `text()` + `monospace` collision](https://github.com/tanishqkancharla/maui/commit/150589e78e6a93c189f3e7c9b3aa0ca19c13b2c3); it is not a new reproduction here. Purse can merge raw declarations in one call, but separately composed classes retain overlapping rules. Neither compiler's same-element resolution fixes unlayered global resets or a parent's `> * + *` selector targeting children. Put resets/Prose in deliberate lower-priority layers; normal unlayered CSS outranks layered styles. StyleX's `useCSSLayers` defaults to **false**: enable and order it explicitly for this comparison. See [composition](04-style-composition.md).

## Cold-load timing

The [real Maui investigation](https://ampcode.com/threads/T-d1c1175c-ae8a-49e8-87fe-bea8dcb8b273) reproduced a mount-time Button resize on cold `/components/buttons` loads and a minimal non-StrictMode source consumer. `ButtonContentLayer`'s child layout effect measured before ancestor `Button`'s `useStyles` layout effect installed static styles: **46.906px at inherited 14px regular → 40.203px at 12px/500**. Motion animated the width correction. Independently, an unconditional **150ms** left-padding transition animated browser-default **6px → 12px**, growing the visible outer button **~58.20 → 64.20px**.

Supplying settled CSS before mount made the outer width **64.203px stable**; that was a browser-only causal control, not a shipped fix. A naive Purse layout-effect → insertion-effect rename failed; source ordering implicated child insertion effects running before provider stylesheet attachment (no captured exception trace). Static macro or StyleX CSS can avoid this injection race **only if the relevant CSS loads before measurement**. Preserve intentional pending animations and pass the [fresh-load release gate](05-release-gates.md). These are observed Chromium/medium-scale widths, not universal dimensions; installed-package and external-consumer verification remain open.

## Performance evidence

| Reported Chromium scenario | Baseline Purse 0.2.6 | Tuned Purse | Compiled StyleX 0.19.2 |
| --- | --- | --- | --- |
| Matched 1,000-row dynamic native fixture | 105.9 ms | 18.9 ms | 19.5 ms |
| Real Maui, unchanged 1,000-row updates | 139.2 ms | 114.8 ms | Not ported/measured |

These are **synchronous React commit + forced style/layout** measurements, not paint, INP, or network delivery. The matched fixture is **not a full Maui port**. Its tuned Purse combines cache + CSSOM + non-inheriting local CSS variables, an authoring change; theme variables must still inherit. The real Maui comparison uses cache + CSSOM only. Stress-test results are not typical-screen or cross-browser guarantees, and 18.9 vs. 19.5 ms does not establish a universal winner.

**Parcel macros were not run in that benchmark suite.** Separately, the Vite 8.4 Maui scratch prototype reported a **224 ms build** and **7.01 kB CSS / 2.07 kB gzip**, after single-chunk consolidation and Lightning CSS minification. Those are build/output metrics, not render-time results or a whole-app size. A single CSS chunk helps this recipe deduplicate rules; it is not a universal macro requirement, and cross-asset deduplication is not automatic. See [pipeline](03-publish-css.md).

Sources: [benchmark/prototype provenance](https://ampcode.com/threads/T-01a1c3b4-c9a0-71e9-8e00-67a347867a7b) (reported experiments, not rerun in this PR); current Purse [[src/purse.tsx#style]], [[src/purse.tsx#PurseProvider]], [[src/clsx.ts]]; official StyleX [authoring constraints and dynamic styles](https://stylexjs.com/docs/learn/styling-ui/defining-styles), [composition](https://stylexjs.com/docs/api/javascript/props), and [unplugin configuration](https://stylexjs.com/docs/api/configuration/unplugin). A fully precompiled, zero-consumer-plugin StyleX distribution was not validated here; do not treat dependency transformation as an unavoidable limitation of every possible packaging strategy.
