---
name: interface-craft
description: Review, improve, or build a whole interface across usability, task flow, microcopy, system states, accessibility, theming, layout resilience and visual polish. Use for broad requests like "review this screen/UX", "improve this interface", "make this form/onboarding/checkout better", "UX audit", "fix the empty/error/loading states", "check dark/light mode", "cards have different heights", "button does nothing / tap opens the wrong thing", "keyboard covers the button", "breaks on iPad/small screens", "inconsistent spacing/fonts", "arayüzü iyileştir", "bu ekranı incele", "dark/light mode tutarsızlıklarını denetle", "kartlar aynı boyda değil", "buton tıklanmıyor", "looks generic / AI-made", "make it feel polished", "animations feel off", "çok jenerik duruyor", "gözden kaçan şeyler var". For narrow requests prefer a narrower installed skill (design:ux-copy for copy only, make-interfaces-feel-better for visual polish, design:accessibility-review for WCAG audits, ui-compliance for HIG/Material compliance); if none is installed, handle it here with only the relevant reference. When the complaint is speed rather than clarity (slow load, jank, long waits, slow API, "site yavaş", "uygulama yavaş açılıyor") prefer performance-craft if installed. Not for backend-only work or marketing copy.
---

# Interface Craft

Infer the mode from the request; do not present a menu:
- **Review**: report actionable issues; do not edit.
- **Improve**: review, implement scoped fixes, verify.
- **Create**: build the screen or component with these principles from the start. Before code, name the surface (operate / persuade / read) and write the short direction in [generic tells](references/generic-tells.md); build the real states, not only the happy path.

**Scope the scan to the request.** Broad requests ("review this screen", "improve this flow"): scan all seven dimensions below. Narrow requests ("only microcopy", "just the error states", "keep the layout"): check only those dimensions plus states directly affected by your change (e.g. a longer label must still fit and stay accessible). In both cases change only what has a real problem.

**Theme consistency is always in scope** when the product supports light and dark appearances and the task touches UI colors, surfaces, overlays or a screen review. Invisible or low-contrast text in one theme is a priority-1 accessibility issue. Use the [theming](references/theming.md) reference.

## Workflow
1. **Inspect** the interface, relevant code, design tokens, existing components, user-facing text, and the main task. For screenshots, separate what is visible from behavior you cannot see. Ask only when missing information blocks the work.
   **Web UI that can be opened in a browser (URL, dev server, .html): render and measure before judging.** Run `node scripts/render_audit.mjs <url> --out ui-audit`, then do the region scan in [visual scan](references/visual-scan.md): every tile, every lens, in both themes. Add `--stress` for broad reviews (longer Turkish text and 2× text expose breaks the sample data hides) and `--states …` when states are reachable by URL ([stress and states](references/stress-and-states.md)). For a screenshot the user sent, tile it with `--tile-image` and do the same scan. A visual review is not finished until every tile has been opened. For broad reviews, finish with the fresh-eyes/persona pass (visual scan, Pass D). Skip this only for narrow copy-only or code-only requests.
2. **Scan** the in-scope dimensions (all seven for broad work): task/flow, information & decision load, microcopy, interaction, visual craft, system states (empty/loading/error/success), accessibility. For broad reviews, walk all ten Nielsen heuristics (interaction reference).
3. **Diagnose**: each issue = observed trigger → user consequence → concrete fix. Mark hypotheses as hypotheses. Never claim conversion gains or user testing from an expert review.
4. **Prioritize**: (1) task blockers and accessibility, (2) errors, ambiguity, decision burden, (3) wording, hierarchy, consistency, (4) decorative polish. Merge overlapping findings into one fix.
   **High on sight**, whatever else is going on: content clipped or overlapping at 320px or 200% text; text or a control invisible in one theme; a control covered by another layer; state shown only by color or only by motion; the danger color on a non-destructive action (or a safe color on a destructive one); success claimed before it is confirmed; focus lost or invisible; a layout that breaks only with real-length data.
   Static lead-finders (paths relative to this skill; confirm every hit visually or in code):
   - `python3 scripts/theme_audit.py <ui-source-dir>` when the product has light and dark appearances.
   - `python3 scripts/token_audit.py <ui-source-dir>` on broad reviews or "inconsistent spacing/fonts" complaints: it finds literal font sizes, off-grid spacing, one-off radii and fonts that ignore Dynamic Type.
   - `python3 scripts/hit_area_audit.py <ui-source-dir>` on broad reviews and whenever a control "does nothing" or a tap opens the wrong thing: it finds clipped fill-scaled media whose invisible overflow still takes taps, tap targets under 44 pt / 48 dp, near-invisible layers that catch taps and full-cover web overlays.
   - `python3 scripts/legacy_ui_audit.py <ui-source-dir>` on web reviews, forms and anything with dialogs, menus or accordions: it finds blocked zoom, positive `tabindex`, `autocomplete="off"` on autofill fields, Enter handlers without an IME guard, click-outside dialog dismissal, `max-height` accordion hacks, `:invalid` shown before the user typed and scripts that `:has()` or `field-sizing` replace.
5. **Implement** the cheapest fix that solves the problem, in this order: delete something → use the platform's native behavior → reuse an existing token or component → correct a value → add something new. Work with the existing design language, tokens, components and dependencies. Before using a platform or library API, check the project's deployment target / dependency versions (web: its Baseline target or `browserslist`; none stated means Baseline Widely available) and confirm availability in current docs; use a compatible alternative or an availability guard when needed. When advice conflicts: user intent > accessibility > platform conventions > existing system > aesthetics. Do not add a library just for polish.
6. **Verify** proportionally. Use preview/browser/simulator and project checks when available; never claim a check you did not run. Web: re-run `render_audit.mjs` with the same arguments and compare counts per rule across all runs; a fix must not add hits elsewhere (often dark or 375px). Visual work: narrow + wide layouts, long text, and **both light and dark**, including overlays (sheets, menus, alerts) and every chip/button state. For layout and loading (see [layout resilience](references/layout-resilience.md)): smallest and largest widths, landscape/iPad where supported, keyboard open on forms, largest text size, slow network and a failed image load. For repeated content, render the shortest and longest real items side by side. Comparable cards in the same row, carousel or grid row should share one height (reserved text lines, fixed media ratio). Vertical lists may keep natural row heights; check that media size and alignment stay consistent there. Never change simulator or device appearance on a shared device without recording and restoring the previous value. Interaction work: keyboard/focus, loading/success/error, recovery paths. **Tap-test** (see layout resilience, Hit areas): on the widest supported layout, tap every control that sits directly above or below media or a card, and tap just outside each card edge; a control that does nothing or a tap that opens the neighbour means a hit area does not match what is drawn.

## Platform routing
- **Web (HTML/CSS/React/Tailwind)**: visual-craft values are the starting point; existing tokens and observed rendering win.
- **Native iOS (SwiftUI/UIKit) / Android (Compose)**: use the SwiftUI/Compose column in visual-craft; follow HIG/Material 3 over web values. For component-level platform compliance, also load `ui-compliance` if available; otherwise apply HIG/Material 3 directly.
- If `make-interfaces-feel-better` is installed and the task is heavy on web animation/surface code, load its reference files for full code samples.
- If Chrome's `modern-web-guidance` skill is installed, use it for the exact code and support status of a web platform feature (dialog, popover, anchor positioning, view transitions, customizable `<select>`…) before writing it, and its `legacy-scan` as an extra lead-finder on modernization requests. This skill still decides whether the interface works for the user.
- If `performance-craft` is installed, hand measured speed problems to it (load time, Core Web Vitals, jank, app launch, slow endpoints behind a screen): it measures before/after with `perf_audit.mjs`, Instruments, Macrobenchmark or endpoint timing. Keep the loading-state design (skeleton parity, layout shift, perceived speed) here; `render_audit.mjs --slow` still shows blank-while-loading.

## Reference routing (load only what the task needs)
- [Visual scan](references/visual-scan.md): web render audit (`scripts/render_audit.mjs`: overflow, clipping, overlap, real contrast, near-miss alignment, lopsided select/dropdown chevrons, Turkish glyph fallback and faked weights, off-centre labels, native control details, page-wide component consistency, uneven gaps, unequal cards, covered/small targets, focus, images, token inventory) + region-by-region tile scan. Default for any visual review of web UI.
- [Stress and states](references/stress-and-states.md): `--stress` runs, break harness with worst-case content, state workbench (`?__state=`), variants on one axis. Use when reviewing components/flows and when building.
- [Generic tells](references/generic-tells.md): surface types (operate/persuade/read), direction before code, generic-look tells and copy tells (EN/TR). Use for Create, redesigns and "looks generic" complaints.
- [Visual craft](references/visual-craft.md): design-token consistency (`scripts/token_audit.py`), surface separation (tone / line / shadow), radius, typography and spacing values, motion (frequency gate, easing tokens, durations, the animation principles applied to UI, gestures), hit areas, performance - web and native.
- [Interaction and feedback](references/interaction-and-feedback.md): ten Nielsen heuristics, forms, navigation, states, recovery, help; platform-first web primitives (dialog, popover, details, `inert`, `:has()`, `field-sizing`) with support targets, and form help from the browser (`:user-invalid`, autofill tokens, IME-safe Enter), `scripts/legacy_ui_audit.py`.
- [Cognitive principles](references/cognitive-principles.md): Laws of UX - choice, memory, grouping, progress, attention; structure of profile/settings screens and list-row density.
- [Microcopy](references/microcopy.md): labels, buttons, helper text, errors, empty states, confirmations, localization (incl. Turkish).
- [Theming](references/theming.md): light/dark consistency - fixed vs adaptive color pairing, overlays, assets, audit procedure, `scripts/theme_audit.py`.
- [Layout resilience](references/layout-resilience.md): safe areas, keyboard, narrow/wide/iPad/landscape, large text, clipped controls, extreme data; loading states, skeleton parity, layout shift, image fallbacks.
- [Accessibility](references/accessibility.md): semantics, keyboard, focus, contrast, targets, reduced motion, screen readers.

## Hard rules
- Every change must solve a named problem.
- Never: fake progress, false urgency, guilt-based opt-outs, hidden costs, hover-only actions, placeholder-as-label, arbitrary "max 7 items" menus, animating everything, blocked pinch zoom, `autocomplete="off"` on fields autofill should fill.
- A web feature outside the project's support target ships only behind `@supports` or a feature check, with a fallback that still completes the task.
- Don't ship a fixed/adaptive color pairing (e.g. `Color.white` background with a dynamic text token, `bg-white` with `text-foreground`) unless its contrast is verified in both themes. The default is a background and foreground from the same theme source.
- Motion: no animation on high-frequency or keyboard-driven actions; never `ease-in` in UI (exits use a strong ease-out, shorter than the enter); never start from `scale(0)`.
- Surfaces: tone separates regions, lines mark boundaries people must find (inputs need 3:1), shadows mean elevation. No resting decorative shadows, no border + wide shadow on one element.
- Never trade readable labels, discoverability, user control or accessibility for decoration.
- Preserve product claims, prices and business behavior unless changing them is in scope.
- For library/framework API details, use the environment's documentation workflow (e.g. Context7); do not rely on remembered syntax.

## Output
Lead with the outcome in one or two sentences. Respond in the user's language; keep the interface's existing locale unless asked.

For substantial reviews or edits, one table sorted by priority. Omit dimensions with no findings - never pad. Give each visual finding its run (viewport + theme, state, stress) so it can be found again. Then:
- **Verification performed**: runs, states, tiles and checks actually done. Mark anything you could not check as "Not verified".
- **Considered and rejected**: audit hits or ideas you dropped, one line each with the reason.
- **Verdict** for reviews: Block / Needs changes / Approve. Do not approve a screen that has an open "high on sight" finding.

Example (review of a sign-up form):

| # | Priority | Location | Before | After | User impact |
| --- | --- | --- | --- | --- | --- |
| 1 | Blocker | `SignUp.tsx:42` | Submit stays enabled while pending; repeated taps send repeated requests | Disable during request, show spinner + "Hesap oluşturuluyor…" | Reduces repeat submissions while pending; visible status. Not verified: whether the backend deduplicates (idempotency) - flag for follow-up |
| 2 | A11y | `SignUp.tsx:18` | Email field has placeholder only, no label | Persistent `<label>` "E-posta"; placeholder `ornek@alanadi.com` | Label stays visible while typing; screen readers announce it |
| 3 | Error | `validation.ts:9` | "Invalid input" | "E-posta adresinde @ işareti eksik." next to the field | User knows exactly what to fix |
| 4 | A11y (Dark) | `FilterSheet.swift:120` | Sheet uses `Color(hex: "F8FAFC")` and chips `Color.white`, but text uses the adaptive `ink` token → white on white in dark mode | Surface and chip backgrounds use adaptive surface tokens; verified in both themes | Chip labels and section titles readable in dark mode |
| 5 | Polish | `Card.tsx:7` | `rounded-xl` on card and inner button with `p-2` | Card `rounded-2xl` (8 + 8), button `rounded-lg` | Nested corners look concentric |

For a small copy edit: the revised text plus one line of reasoning is enough.
