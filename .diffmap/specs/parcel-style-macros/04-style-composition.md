# Phase 2: Style composition

**Proposed contract.** CSS layers control cascade priority; class-name order alone does not. Preserve upstream atomic priority sublayers and declare their order before rules, including every priority in use. Add a reserved reset layer before prose: `@layer maui.reset, maui.prose, maui.a, …;` (ellipsis is explanatory, never emitted CSS).

```ts [Cascade order: pseudocode]
const applicationLayerOrder = ["maui", "app"]; // app establishes this before either sheet
const themeLayerOrder = ["maui.reset", "maui.prose", "maui.a", "maui.b"];
// Generate remaining priority layers in upstream order, not lexical sorting.
// Normal unlayered runtime Purse rules outrank layered normal macro rules.
```

Maui should wrap `css(content, layer)` so its default is `maui.a`, not upstream's `_.a`; explicit foreign layers must not reintroduce hardcoded `_` ordering. Keep named `css`/`keyframes` exports for direct macro use, with a documented neutral Purse default for `css` and explicit layer selection for theme authors. Preserve keyframe naming isolation. Test both helper paths with two themes in one build.

## Phase goals

```tsx [Allowed overrides, then composition: proposed calls]
import { style } from "@tanishqkancharla/maui/style" with { type: "macro" };
import { mergeStyles } from "purse-styles/runtime";
const button = style({ gap: 4 }, ["gap"]);
const appStyles = style({ gap: 8 });
const classes = button({}, appStyles); // only allowed properties pass through
const combined = mergeStyles(appStyles, style({ gap: 4 })); // later gap wins
```

`allowedOverrides` filters incoming macro classes and suppresses conflicting defaults; readonly shorthand lists expand to longhands. Validate unsupported override properties at build time. It is an API guardrail, not a security boundary: arbitrary external CSS and inline styles still participate in the cascade.

`mergeStyles` uses the compiler's property encoding, not a generic string join. Preserve later-style precedence, conditional groups, null/undefined handling, and the coupled encoder/parser contract when removing the property table. Support compatible classes from the same theme/encoding first; cross-theme and cross-version merging is not promised. Do not feed runtime Purse `StyleElement`s or arbitrary CSS classes into it.

```tsx [Continuous values: CSS-variable bridge, no new helper in MVP]
const buttonClass = style({ backgroundColor: "[var(--maui-button-color)]" });
function Button({ variantColor }: { variantColor: string }) {
  return <button className={buttonClass}
    style={{ "--maui-button-color": variantColor } as React.CSSProperties} />;
}
```

Finite variants select precompiled classes; arbitrary values such as `#336699` update the inline variable without emitting new rules. Document fallback values and application-level value validation. Keep runtime `defineVars` provider registration separate: macro-only consumers must receive token definitions in shipped CSS, not rely on runtime injection. Mixed components can join independent class strings, but overlapping properties need an explicit cascade policy; migration is not automatic equivalence.
