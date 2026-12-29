# AGENTS.md — OpenLyceum SceneryStack Simulations

General guidance for AI assistants working on **any** OpenLyceum SceneryStack simulation repository.

Each sim repo has its own `AGENTS.md` with **sim-specific** context only (architecture, key files, physics, quirks). Read that file first, then use this document for shared conventions.

Community files (contributing, license, issue templates) live in [OpenLyceum/.github](https://github.com/OpenLyceum/.github). Orchestration — reusable CI/CD workflows, the repo catalog, and the compliance audit — lives in [OpenLyceum/Baton](https://github.com/OpenLyceum/Baton). Simulation READMEs follow a fixed six-section outline enforced by Baton's compliance check.

This document is the broad shared guide. For a single subsystem there is a deeper per-topic
reference in [`Baton/skills/`](https://github.com/OpenLyceum/Baton/tree/main/skills) — each
`SKILL.md` says when it applies; see the [index](https://github.com/OpenLyceum/Baton/blob/main/skills/README.md).
**Read the matching skill before editing that subsystem.** Structural and accessibility
conventions: [Baton/CONVENTIONS.md](https://github.com/OpenLyceum/Baton/blob/main/CONVENTIONS.md),
[Baton/ACCESSIBILITY.md](https://github.com/OpenLyceum/Baton/blob/main/ACCESSIBILITY.md).

Task → skill (load `Baton/skills/<name>/SKILL.md`):

| Task | Skill |
|---|---|
| CRC / pre-release code review | `scenerystack-code-review` (+ `references/functional-review.md`) |
| TypeScript style / optionize | `scenerystack-coding-conventions`, `scenerystack-optionize` |
| Property / DerivedProperty / Multilink | `scenerystack-axon` |
| Model `step`/`reset`, TModel | `scenerystack-model` |
| Magic numbers / `*Constants.ts` | `scenerystack-constants` |
| Colors / projector contrast | `scenerystack-color-profiles` |
| Sliders, Reset All, Panel chrome | `scenerystack-ui-controls` |
| Drag + keyboard drag | `scenerystack-drag-listener` |
| Memory leaks / dispose | `scenerystack-disposal`, `scenerystack-testing` |
| Unit / fuzz / browser / soak tests | `scenerystack-testing` |
| WebGPU / `common/gpu/` | `scenerystack-webgpu` |
| Strings / locales | `scenerystack-strings`, `scenerystack-i18n` |
| Keyboard-help `?` dialog | `scenerystack-keyboard-help-dialog` |
| PDOM / screen reader | `scenerystack-accessibility` |
| Preferences / query params | `scenerystack-preferences`, `scenerystack-query-parameters` |
| New sim from template | `scenerystack-new-sim` |

## Tech stack

| Tool | Version | Notes |
|---|---|---|
| SceneryStack | ^3.0.0 | Simulation framework (PhET-derived) |
| Vite | ^8 | Build tool and dev server |
| TypeScript | ^7 | `erasableSyntaxOnly` — no `enum` or `namespace` |
| Biome | ^2 | Linting + formatting (not ESLint, not Prettier); GritQL convention plugins in `biome-plugins/` |
| vite-plugin-pwa | ^2 | PWA / offline / installable |
| Vitest | ^5 | Unit tests on `happy-dom` (`tests/`) |
| Playwright | ^1 | Fuzz smoke (`tests/fuzz/`) and optional browser specs (`tests/browser/`) |

Some sims add OpenCV.js, astronomy-engine, KaTeX, … — see the sim's `AGENTS.md` and `package.json`. Exact versions are pinned in `SceneryStackTemplate/package.json`. The shared `overrides` (`lodash`, `three`, `brace-expansion`) are explained in that repo's `AGENTS.md`; a sim's `AGENTS.md` mentions an override only when its pin differs.

## Bootstrap import chain

`src/main.ts` must have `import "./brand.js"` as its **very first import**. This triggers the import chain:

```
main.ts → brand.ts → splash.ts → assert.ts → init.ts
```

`init.ts` executes first, then `assert.ts`, `splash.ts`, and `brand.ts`. **Never reorder these imports.** SceneryStack fails silently or throws cryptic errors if the chain breaks.

Standard bootstrap files in every sim:

| File | Purpose |
|---|---|
| `src/init.ts` | Sim name, version, locales — start of chain |
| `src/assert.ts` | Enables runtime assertions |
| `src/splash.ts` | Splash screen while loading |
| `src/brand.ts` | Brand registration (logo, copyright, links) |
| `src/main.ts` | Entry point — imports `brand.js` first |

`src/init.ts` also owns shared framework switches such as `availableLocales`, `allowLocaleSwitching`, and `colorProfiles` (including `"projector"` when Projector Mode is enabled).

## Standard layout

Most single-screen sims follow:

```
src/
  init.ts assert.ts splash.ts brand.ts main.ts
  *Colors.ts *Constants.ts *Namespace.ts   ← *Namespace.ts at src/ root, never in common/
  i18n/StringManager.ts strings_*.json
  preferences/
    *PreferencesModel.ts *PreferencesNode.ts *QueryParameters.ts  ← *QueryParameters.ts is lowercase-first camelCase
  <sim-screen>/
    *Screen.ts
    model/   ← state, physics, step(dt), reset()
    view/    ← Scenery nodes, layout, input
scripts/generate-icons.ts  test-fuzz.ts
tests/
  setup.ts  memory-leak.test.ts  helpers/memoryLeak.ts  fuzz/fuzz.spec.ts
public/
  favicon.ico
  icons/icon.svg  icon-192.png  icon-512.png  apple-touch-icon.png
  screenshots/wide.png  narrow.png
.github/workflows/ci.yml   ← calls OpenLyceum/Baton reusable CI
```

Multi-screen sims add one folder per screen (e.g. `composer-screen/`, `single-oscillator/`). Shared code often lives in `src/common/`. There is no top-level `src/model/` or `src/view/` — those live inside a screen folder.

### Template-owned files

Configs, workflows, hooks, `tests/setup.ts`, the fuzz runner/spec/config, the leak harness,
`scripts/generate-icons.ts` and the bootstrap `assert`/`brand`/`splash` files are **owned by
SceneryStackTemplate** and must match it (after the sim-name substitution). The list is
[Baton/config/template-manifest.json](https://github.com/OpenLyceum/Baton/blob/main/config/template-manifest.json);
`Baton/scripts/check-template-drift.sh <Sim>` reports drift and `--fix` copies the template
version. Change such a file **in the template first**, then propagate — never edit it in one sim.
A deliberate deviation is an explicit bullet under the sim's `AGENTS.md` →
`## Compliance carve-outs`: ``- `path/or-script`: reason`` (or a `**Template drift**` bullet naming it).

The full structural convention and per-sim checklist live in [Baton/CONVENTIONS.md](https://github.com/OpenLyceum/Baton/blob/main/CONVENTIONS.md) (the structural companion to [Baton/ACCESSIBILITY.md](https://github.com/OpenLyceum/Baton/blob/main/ACCESSIBILITY.md)), enforced by Baton's compliance check.

## Coding conventions

- **No `enum`** — use `const SomeEnum = { ... } as const` (`erasableSyntaxOnly`)
- **No `namespace`** — use modules or classes with static members
- **`import type`** required for type-only imports (`verbatimModuleSyntax`)
- **Formatter**: 2-space indent, 120-char line width, double quotes, always semicolons
- **Colors** → `*Colors.ts` as `ProfileColorProperty` — never hardcode hex/rgb in views
- **Strings** → `strings_*.json` + `StringManager` — never hardcode display text in views
- **Layout** → `this.layoutBounds` and shared layout constants — avoid magic pixel values
- **Model/view split** — model classes must not import from view

## SceneryStack patterns

### Properties (reactive state)

```typescript
import { NumberProperty, DerivedProperty } from "scenerystack/axon";

const massProperty = new NumberProperty(0.25);
massProperty.link((value) => { /* react */ });

const frequencyProperty = new DerivedProperty(
  [massProperty, springConstantProperty],
  (m, k) => Math.sqrt(k / m) / (2 * Math.PI),
);
```

Use `TReadOnlyProperty<T>` for read-only constructor parameters. Full Property /
`Multilink` / read-vs-write patterns: [`scenerystack-axon`](https://github.com/OpenLyceum/Baton/blob/main/skills/scenerystack-axon/SKILL.md).

### Color profiles

```typescript
import { ProfileColorProperty, Color } from "scenerystack/scenery";

const springProperty = new ProfileColorProperty(namespace, "spring", {
  default: new Color(255, 100, 100),
  projector: new Color(204, 0, 0),
});
```

### Model–view–screen

```typescript
class MyScreen extends Screen<MyModel, MyScreenView> {
  constructor(options: ScreenOptions) {
    super(() => new MyModel(), (model) => new MyScreenView(model), options);
  }
}
```

Models implement `step(dt)` and `reset()`. Views update from model properties via `.link()` or `step(dt)`.

### Internationalization

Add keys to `strings_en.json` and **every** locale file. Expose via `StringManager` getters. TypeScript errors if locales diverge — intentional.
JSON order is `title`, `screens`, domain groups, `a11y`, `preferences`; getters are `get<Group>Strings()`;
fill `{{placeholders}}` with `PatternStringProperty` or `StringUtils.fillIn`, never `String.replace`. Full layout:
[Baton/CONVENTIONS.md §4](https://github.com/OpenLyceum/Baton/blob/main/CONVENTIONS.md#4-internationalization).

### Keyboard-help dialog

Wire the navigation-bar `?` dialog through each **Screen** (`createKeyboardHelpNode`), never
in `main.ts`/`init.ts`. Full pattern, stubs to avoid, and HotkeyData sharing:
[`scenerystack-keyboard-help-dialog`](https://github.com/OpenLyceum/Baton/blob/main/skills/scenerystack-keyboard-help-dialog/SKILL.md).

### Bugs that lint, types and tests don't catch

These keep coming back in reviews. Check each one that applies before you call a view finished,
even in a one-function change:

- **Every action a student takes says its result.** A button whose effect is only visible (Zero, Clear, Check,
  Jump, Next) needs `addAccessibleContextResponse`. Speak on every press, after all derived state has updated, and
  only claim what really happened: nothing changed means no "added" message.
- **Reset All restores every control on the screen**, including view-only state that `model.reset()` doesn't reach.
  Don't bind an on-screen checkbox straight to a Preferences Property: give the screen its own Property that starts
  from the preference, and have Reset All set it back to the preference's value. Never reset the preference itself.
- **SceneryStack names both step buttons "Step Forward".** Give the step-back button its own `accessibleName`
  whenever `includeStepBackwardButton` is on.
- **Set `shiftKeyboardStep` whenever you set `keyboardStep`.** Its default is 1/100 of the range, which can be
  coarser than your step or off its grid. Shift must be finer, or equal if there is nothing finer.
- **A drag's `end` also runs when the drag is cancelled or interrupted** (`event` is `null`, or
  `listener.interrupted` is true). Don't drop, place or commit the object then; put it back.
- **Text built from strings must list every string it reads as a dependency**, including names looked up by
  id inside helpers. A locale change can update the format string before the name. Leave a result displayed,
  switch through two translations without changing the model, and compare with a fresh view in each language.
- **A `CanvasNode` doesn't follow colours by itself.** Link each colour Property it paints with to `invalidatePaint()`.

`node ../Baton/scripts/check-skill-conformance.mjs <Sim>` (from the sim) finds the ones a script can see.

## SceneryStack module paths

```
scenerystack/sim          Sim, Screen, ScreenView, PreferencesModel, onReadyToLaunch
scenerystack/axon         Property, BooleanProperty, NumberProperty, DerivedProperty, PatternStringProperty, TReadOnlyProperty
scenerystack/scenery      Node, Rectangle, Circle, Text, ProfileColorProperty, VBox, HBox
scenerystack/scenery-phet ResetAllButton, ArrowNode, NumberControl, NumberDisplay
scenerystack/dot          Vector2, Vector2Property, Dimension2, Range, Bounds2, Complex
scenerystack/phetcommon   ModelViewTransform2
scenerystack/sun          Panel, Checkbox, ComboBox, dialog controls
scenerystack/tandem       Tandem
scenerystack/phet-core    Namespace, optionize
scenerystack/chipper      LocalizedString
scenerystack/joist        TModel
scenerystack/query-string-machine  QueryStringMachine
scenerystack/utterance-queue        Utterance, UtteranceQueue, AriaLiveAnnouncer
scenerystack/init         init, madeWithSceneryStackSplashDataURI
scenerystack/brand        brand, TBrand
scenerystack/assert       enableAssert
scenerystack/splash       (side-effect import)
```

Import `.ts` sources with `.js` extensions in import paths.

## Adding simulation content

1. **Model** — add `Property<T>` fields; reset each in `reset()`
2. **View** — create `Node` subclasses; link to model properties
3. **Colors** — add `ProfileColorProperty` entries to `*Colors.ts`
4. **Strings** — add keys to all locale JSON files; expose in `StringManager`
5. **Preferences** — extend `PreferencesModel` options in `src/main.ts` when needed
6. **Accessibility** — give interactive nodes an `accessibleName`; keep the `ScreenView`'s `screenSummaryContent` and `pdomOrder` current (see below)

## Accessibility

All sims follow one shared accessibility pattern so they behave the same internally. The
canonical reference is `SceneryStackTemplate`; the full convention and per-sim checklist live in
[Baton/ACCESSIBILITY.md](https://github.com/OpenLyceum/Baton/blob/main/ACCESSIBILITY.md).
Three required layers:

1. **PDOM names** — every interactive node has an `accessibleName` (and `accessibleHelpText` where useful), sourced from `StringManager`'s `a11y` string group.
2. **Screen summary** — each `ScreenView` registers a `*ScreenSummaryContent` via the `screenSummaryContent` option, with a live `currentDetailsContent`.
3. **Keyboard** — deterministic traversal order via a wrapper `Node`'s `pdomOrder` (`ScreenView` throws if you set `pdomOrder` on itself), `KeyboardDragListener`/`KeyboardListener` on draggable objects, and a `*KeyboardHelpContent`.

Add a11y strings under `a11y.<screenKey>` (one group per `screens` key) in every locale JSON and expose
them via `StringManager.getA11yStrings()` (whole tree) and `get<Screen>A11yStrings()`. Voicing and sound are
optional opt-ins, set the same way in `init.ts` and the `PreferencesModel`; see the
[feature-flag table](https://github.com/OpenLyceum/Baton/blob/main/ACCESSIBILITY.md#feature-flags-the-same-in-every-sim).

## Common commands

Run before opening a PR:

```bash
npm run lint && npm run check && npm test && npm run build && npm run test:fuzz:quick
```

| Command | Description |
|---|---|
| `npm start` / `npm run dev` | Vite dev server → http://localhost:5173 |
| `npm run build` | Type-check + production build → `dist/` |
| `npm run preview` | Preview production build |
| `npm run check` | TypeScript (`tsc --noEmit` on app, scripts, and tests) |
| `npm run lint` | Biome check with `--error-on-warnings` (a `"warn"` rule fails CI and pre-push) |
| `npm run check:unused` / `npm run knip` | Manual unused-file, export, and dependency report |
| `npm run check:architecture` | Dependency-cruiser layer and cycle checks on `src/` |
| `npm run test:architecture` | Architecture rule CLI regression fixtures |
| `npm run format` | Biome format |
| `npm run fix` | Biome check --write |
| `npm test` | Vitest unit tests (includes the memory-leak suite) |
| `npm run test:fuzz` / `:quick` / `:long` | Playwright fuzz smoke — pointer + keyboard, `?ea` — 30 s / 10 s / 300 s |
| `npm run icons` | Regenerate PWA icons from `public/icons/icon.svg` |
| `npm run release` | check + lint + architecture + build + test, then `npm version patch` and push tags |
| `npm run clean` | Remove `dist/` |

Knip (`check:unused`) runs both default and production modes as a step of the CI build job.
Every SceneryStack simulation and SceneryStackTemplate uses `unused-mode: required`
(see [Baton/doc/knip-reviewed-baselines.md](https://github.com/OpenLyceum/Baton/blob/main/doc/knip-reviewed-baselines.md)).
The shared `knip.json` enables entry-export checks, circular-dependency reporting
(`cycles` as errors), and failing config hints; see
[Baton/doc/knip.md](https://github.com/OpenLyceum/Baton/blob/main/doc/knip.md)
for `@public` / `@internal` / remove-`export` guidance. Architecture checks
(`check:architecture`) are enforced across the SceneryStack fleet in pre-push, release
and CI (`run-architecture: true` in the Baton reusable CI caller). When onboarding a new
sim, keep the template config, regression fixtures, hook, package scripts and CI opt-in
(`unused-mode: required`). The template owns `knip.json`, `.dependency-cruiser.cjs` and
`tests/architecture.node-test.ts`.

Architecture rules reject model→view imports (including through helpers), shared→screen
imports (including from root modules other than `main.ts`), cross-screen imports, runtime
cycles, unresolved or undeclared packages,
browser→Node imports, app→tooling imports and app→bootstrap imports. Model value imports
of `scenery`/`sun` are errors; type-only UI imports are allowed. Orphans are errors.
Models must not value-import `*Colors.ts`. Source modules must be reachable from `main.ts`
(ambient declarations excepted); only the template keeps three explicit starter entry points.
Browser resolution is enabled, duplicate dependency categories are errors, and installed
package deprecations are warnings.
Local `.dependency-cruiser.local.cjs` overlays may add rules; excludes and rule omissions
require explicit AGENTS carve-outs. Parser/resolver/traversal overrides are rejected.
See [Baton/doc/knip.md](https://github.com/OpenLyceum/Baton/blob/main/doc/knip.md) and
[Baton/doc/dependency-cruiser.md](https://github.com/OpenLyceum/Baton/blob/main/doc/dependency-cruiser.md).

## TypeScript notes

- `erasableSyntaxOnly` rejects `enum` and `namespace`
- `verbatimModuleSyntax` requires explicit `import type` for type-only symbols
- `noUncheckedSideEffectImports` — side-effect imports must be in package exports

## CI

Each sim's `.github/workflows/ci.yml` calls the reusable workflow:

```yaml
uses: OpenLyceum/Baton/.github/workflows/ci.yml@main
```

On push/PR to `main`: `npm ci`, a security audit of direct dependencies, `npm run lint`,
`npm run check`, `npm test`, `npm run build`, plus Baton's compliance check, dependency review
and CodeQL. Compliance requires the shared architecture config, fixtures and commands to match
the template. The general template-drift check is advisory. Callers also pass `run-architecture: true`
and `unused-mode: required` so the reusable workflow runs dependency-cruiser and the Knip step
in the build job (both default and production modes). The `ci` and `compliance` caller jobs skip
the weekly `schedule` run on private repos, which bill Actions minutes. Baton's weekly `fleet-health` additionally runs
`npm run test:fuzz:quick` for every active sim. The required-Knip baseline roster lives in
[Baton/doc/knip-reviewed-baselines.md](https://github.com/OpenLyceum/Baton/blob/main/doc/knip-reviewed-baselines.md).

Each sim's `.github/workflows/deploy.yml` calls the reusable Pages deploy and must allow
`workflow_dispatch` (publish without a push, same pair of triggers as Baton's `pages.yml`):

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
```

## Unit tests

Every sim has them, in a **root `tests/` folder** (mirroring the source tree), with the
template's `tests/setup.ts` and `vitest.config.ts` (`happy-dom`) — never co-located next to
source and never in `__tests__/` directories. `tests/memory-leak.test.ts` passes the sim's
disposable objects to `describeDisposalLeaks()` from the template-owned
`tests/helpers/memoryLeak.ts`.

```typescript
import { describe, it, expect, beforeEach } from "vitest";
```

```
tests/
  setup.ts
  **/*.test.ts     ← unit tests
  fuzz/fuzz.spec.ts  ← template-owned fuzz smoke (npm run test:fuzz)
  browser/*.spec.ts  ← optional sim-specific Playwright specs
vitest.config.ts   ← include: ["tests/**/*.test.ts"]; setupFiles: ["./tests/setup.ts"]
```

See [Baton/CONVENTIONS.md §5](https://github.com/OpenLyceum/Baton/blob/main/CONVENTIONS.md).

## Git hooks

All SceneryStack sims ship `.githooks/pre-commit` and `.githooks/pre-push`:

| Hook | Action |
|---|---|
| **pre-commit** | `npm run fix` on staged `.ts`/`.js`/`.json`/`.html` files, then re-stage |
| **pre-push** | `npm run lint`, `npm run check`, plus `npm run check:architecture` |

Hooks activate automatically on `npm install` via the `prepare` script. Activation runs
only at the current Git repository root; a source-only copy inside a parent repository
must not change the parent's hook configuration:

```json
"prepare": "test \"$(git rev-parse --show-toplevel 2>/dev/null)\" = \"$PWD\" && git config core.hooksPath .githooks || true"
```

To bypass hooks in an emergency: `git commit --no-verify` / `git push --no-verify`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Do not add per-repo `CONTRIBUTING.md` or `LICENSE` — org defaults apply.
