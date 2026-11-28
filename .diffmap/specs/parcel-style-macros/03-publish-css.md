# Phase 2: Publish CSS

**Proposed integration.** Maui compiles its own components before publishing. Parcel forbids macro calls inside `node_modules`: an app must not be asked to compile installed Maui component source. The library's `./style` export stays ordinary Node ESM that imports `purse-styles/macro` normally.

```services
service Build "Build: Maui theme + macro evaluator"
  state assets = source macro calls
service Optimize "Lightning CSS + asset emission"
  state css = unprocessed extracted rules
service Browser "Browser"
  state page = unstyled components
start "Compile once, ship CSS"
  > Run this at Maui publish time for components, and at app build time only for app-authored macros.
step "Parcel or unplugin-parcel-macros evaluates calls"
  Build.assets = transformed JS and extracted CSS
    > The evaluator calls Maui's Node ./style export, which uses the Purse engine.
step "Optimize the emitted stylesheet"
  Build -> Optimize: extracted rules plus layer declarations
  Optimize.css = lowered and minified CSS, duplicates removed within processed asset
step "Emit JavaScript and CSS"
  Build -> Optimize: transformed JS; optional manualChunks policy
  Optimize.css = emitted CSS alongside JS, declarations, and Node style export
step "Load the published or app-built assets"
  Optimize -> Browser: published components and explicit CSS import
  Browser.page = atomic CSS applied; functions select classes only
```

## Phase goals

```tsx [Component-only consumer: no macro setup]
import "@tanishqkancharla/maui/styles.css"; // proposed public CSS route
import { Button } from "@tanishqkancharla/maui";
const view = <Button>Save</Button>;
```

Extend the current single-entry browser build ([[scripts/build.ts]]) with separate macro ESM and lightweight runtime outputs, plus declarations for all entries. Maui owns its own precompile and CSS export. Preserve CSS via package `sideEffects` metadata if tree shaking would drop stylesheet imports; never blanket-mark CSS as side-effect-free.

For Vite, configure `unplugin-parcel-macros` and Lightning CSS in the actual emitted-CSS/minification path; selecting Lightning CSS for transforms alone is not proof of final deduplication. Deduplication is not global across independently processed CSS assets. Maui's prebuilt CSS and app CSS may still repeat rules.

Keep `manualChunks` optional and toolchain-specific: it controls JavaScript placement, not CSS deduplication. First measure default chunking; then test any explicit policy for missing async-route CSS, duplication, and load order. The compiler must not land in browser/vendor chunks. Parcel supplies its own pipeline and needs a separate fixture.
