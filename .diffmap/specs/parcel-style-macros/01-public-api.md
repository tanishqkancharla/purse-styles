# Phase 1: Public API

**Proposed MVP.** A theme author gets a Node-runnable style factory; existing apps keep every root export. The root already exports more than the four headline APIs, so preserve its complete surface. See [[src/index.ts]] and [[package.json]].

```ts [Proposed package routes; not a package.json edit]
const exports = {
  ".": { types: "./dist/index.d.ts", import: "./dist/index.js" },
  "./macro": { types: "./dist/macro/index.d.ts", import: "./dist/macro/index.js" },
  "./runtime": { types: "./dist/runtime.d.ts", import: "./dist/runtime.js" }
};
// Keep main/types and the existing root source entry for compatibility.
// Macro/runtime routes resolve built ESM, not the browser-targeted source entry.
```

| Import | Public contract |
| --- | --- |
| `purse-styles` | Existing `style`, `useStyles`, `defineVars`, `PurseProvider`, and all other current exports |
| `purse-styles/macro` | `createTheme`, `css`, `keyframes`, `MappedProperty`, `ArbitraryProperty`, `ColorProperty`; types `Theme`, `StyleString`, `StyleFunction` |
| `purse-styles/runtime` | React-free `mergeStyles`; no compiler, injection, or provider |

## Phase goals

```ts [Maui ./style: normal Node imports]
import { createTheme, MappedProperty } from "purse-styles/macro";
export const style = createTheme({
  layerPrefix: "maui", classPostfix: "m",
  properties: { gap: new MappedProperty("gap", { 4: "4px", 8: "8px" }) },
  shorthands: { space: ["gap"] as const },
  conditions: { hover: "&:hover" }
});
// Maui may export flex and other helpers from this same Node module.
```

```tsx [App source: opt-in macro imports]
import { style, flex } from "@tanishqkancharla/maui/style" with { type: "macro" };
const classes = style({ gap: 4 }); // becomes a StyleString plus extracted CSS
// flex is a Maui-owned macro helper, not an additional Purse export.
```

Require explicit, CSS-safe `layerPrefix` and encoding-safe `classPostfix` (MVP: simple identifier segments); reject invalid options early. Keep both on the theme instance, not mutable globals. Maui owns a unique, stable postfix and changes it when token meaning or encoding changes; `m` alone cannot isolate incompatible releases.

Accept readonly shorthand tuples. Static calls return branded class strings; conditional calls return generated prop-to-class functions. Invalid tokens fail the build. Keep root/runtime/macro dependency graphs separate; the package's existing React peer remains for compatibility, even though the new modules do not import React.

Adding an exports map can block existing deep imports: audit supported paths and packed resolution before release. Do not silently redirect root `source` to macro code or convert `defineVars` into a build-time API.
