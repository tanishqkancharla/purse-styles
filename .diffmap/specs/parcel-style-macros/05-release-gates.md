# Phase 3: Release gates

**Proposed rollout.** Stop after each usable outcome; do not turn the prototype into a broad bundler-support claim. No implementation or integration tests have run in this documentation-only PR.

| Phase | Smallest usable outcome | Exit evidence |
| --- | --- | --- |
| 1 · Engine | A custom theme compiles static styles in a Parcel fixture; root runtime behavior is unchanged | Packed Node ESM imports, type inference, numeric variants, CSS output, license files |
| 2 · Maui pilot | One component ships precompiled CSS; an app also authors theme macros | Plain app needs no macro plugin; Parcel and Vite fixtures apply CSS and isolate compiler code |
| 3 · Harden | Document supported toolchain versions and publish a stable contract | Tarball, HMR, lazy chunks, SSR/hydration, and Next.js gates below pass |

## Phase goals

| Risk | Validation that can falsify the plan |
| --- | --- |
| Tarball differs from workspace | Install `npm pack` output in clean fixtures; resolve all three Purse routes and Maui `./style`; inspect JS, declarations, CSS, licenses, and NOTICE. No source aliases or monorepo links. |
| Export map breaks consumers | Test root `main`/`types` compatibility, supported deep imports, TypeScript NodeNext/bundler resolution, and the root Parcel `source` condition. New entries must resolve Node-safe built files. |
| Compiler changes semantics | Assert numeric `4` and string `"4"` match while `"04"` does not; readonly shorthands, invalid tokens, boolean conditions, allowed overrides, merge precedence, two-theme isolation, and encoder/hash collision fixtures. |
| CSS ordering or split assets | Inspect computed styles with component/app sheets loaded in either order, lazy routes, and duplicates inside versus across assets. Test explicit root layer order and mixed unlayered Purse rules. |
| Button cold-load resize | Fresh browser loads of `/components/buttons` and a real consumer: record the first second after buttons appear and measure content width/padding across frames. Static styles must exist before the first measurement; no mount-only resize or padding animation may remain, while intentional pending-state animations must still work. Switching engines alone is not a pass. |
| HMR retains stale state | Edit a token, condition, and removed style repeatedly; inspect updated CSS and generated functions without a reload. Verify no sweep timer or unbounded dynamic registry remains after cleanup. |
| Next.js is assumed compatible | Start with precompiled components + global CSS at the supported app entry; check server render, hydration, and React Aria client boundaries. Test app macro authoring separately for webpack and Turbopack; Vite success proves neither. |

```ts [Release decision: pseudocode]
const supported = {
  componentOnly: packedCssAndHydrationPass,
  parcelAuthoring: packedParcelMacroFixturePass,
  viteAuthoring: packedPluginAndLightningCssFixturePass,
  nextMacroAuthoring: false // advertise only after its own compiler fixture passes
};
// Retain existing unit and browser suites unchanged as root API regression gates.
```

Existing gates: [[src/purse.test.ts]], [[src/cssVar.test.ts]], [[e2e/purse.browser.test.tsx]], [[package.json]], [[.github/workflows/ci.yml]]. Add focused public-contract tests and real consumer fixtures during implementation; do not replace existing runtime coverage with macro snapshots.

Cold-load evidence: the [Maui investigation](https://ampcode.com/threads/T-d1c1175c-ae8a-49e8-87fe-bea8dcb8b273) observed child measurement before ancestor runtime style injection (**46.906px → 40.203px** content), plus an independent **150ms padding 6px → 12px** transition. Pre-mount settled CSS held outer width at **64.203px**; a naive insertion-effect rename failed with provider attachment ordering implicated. These controls motivate the gate, not a verified macro/StyleX fix. See [comparison details](06-compare-options.md#cold-load-timing).

**Deferred:** automatic Maui migration, a CSS-variable helper, arbitrary boolean-name inference, cross-theme merge guarantees, universal CSS deduplication, and unverified Next.js macro support. Decide stable namespace/version policy and supported bundler versions before publishing the pilot.
