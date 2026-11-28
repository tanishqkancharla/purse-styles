# Phase 1: Compiler core

**Proposed MVP.** Vendor and adapt only `style-macro.ts`, `types.ts`, and `runtime.ts` from Adobe's [S2 style core](https://github.com/adobe/react-spectrum/tree/aadf9e27c03df966bc8caa4ae1d8f06d894b2aa2/packages/%40react-spectrum/s2/style). Inspection baseline: `aadf9e27c03df966bc8caa4ae1d8f06d894b2aa2`. Its external type dependency is `csstype`; its current compiler also imports Node `fs` and local `properties.json`. No Adobe/Spectrum package is imported.

| Adaptation | Acceptance boundary |
| --- | --- |
| Replace `__dirname` + package-version file read with `classPostfix` | Import packed ESM from Node with no filesystem lookup |
| Drop S2's reported 56 KB property table | Use the existing djb2/base62 fallback; preserve parseable class segments |
| Replace hardcoded `_.*` layers with `layerPrefix` | No `_` leaks from style generation or helper defaults |
| Remove dev `window.__styleMacroDynamic__` five-minute sweep | No timer/global retention; verify HMR separately, not assumed solved |
| Match numeric variant keys as strings and numbers | `gap={4}` and `gap="4"` match; `gap="04"` does not |
| Accept `readonly string[]` shorthand tuples | `as const` infers tokens without a cast |

The five compiler cleanups above came from the supplied Maui Vite 8.4 + macro-plugin + Lightning CSS prototype. That report is a starting point, not a reproduced integration result in this PR. Verify each against the pinned copy when implementing.

## Phase goals

```ts [Numeric variant regression: proposed generated behavior]
const matchesFour = (props: { gap?: string | number }) =>
  props.gap === "4" || props.gap === 4;
// Not Number(props.gap) === 4: that would incorrectly accept "04".
```

Preserve upstream macro context forwarding, extracted assets, and generated function serialization. `createTheme` is a normal Node call; its returned `style` must run under a macro context. Retain an actionable error when an app calls it without macro transformation.

Keep upstream's `is*` / `allows*` boolean render-prop convention in the MVP (for example React Aria's `isHovered`). Other boolean names require explicit variant maps; arbitrary boolean-name inference is deferred. Scope the public API to the requested exports, not all upstream helpers.

## Attribution gate

Keep Adobe copyright and Apache 2.0 headers, add prominent modification notices, and ship a full Apache 2.0 license plus a `NOTICE` naming Adobe, the source path, pinned revision, and local adaptations. Carry any applicable upstream NOTICE text from the chosen revision; a root `NOTICE` was not found at the inspected baseline. Preserve Purse's MIT license for original code; do not relabel vendored code as MIT. Review package license metadata for the mixed-license distribution.

The implementation must include these legal files in the published tarball, not just Git. None are vendored in this planning PR.
