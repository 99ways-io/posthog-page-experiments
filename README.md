# PostHog Page Experiments

Code-first page experiments for PostHog. Apply A/B and multivariate variants to existing websites with eligibility checks, URL QA overrides, and safe fallbacks.

Use it when PostHog should handle assignment and analysis, but the tested experience lives in an existing page that you need to change with JavaScript or targeted DOM updates.

> [!NOTE]
> This is an independent community project from [99Ways](https://99ways.io). It is not affiliated with or endorsed by PostHog.

## Why it exists

A direct `posthog.getFeatureFlag()` call is enough for a simple product branch. Page experiments tend to repeat more browser-side work:

- wait for the page and PostHog to become ready;
- exclude visitors who cannot receive the change before recording an exposure;
- map variants and apply several DOM or custom-code steps;
- fall back safely when a flag is late, disabled, or misconfigured;
- let reviewers force a variant through the URL.

PostHog Page Experiments packages that execution logic without replacing PostHog's feature flags, experiment analysis, or no-code tools.

## Install

```bash
npm install @99ways/posthog-page-experiments posthog-js
```

The package has no runtime dependencies. It works with an existing PostHog browser client, whether you pass that client directly or expose it as `window.posthog`.

## Quick start

```ts
import { runExperiment } from '@99ways/posthog-page-experiments'
import posthog from 'posthog-js'

posthog.init('YOUR_PROJECT_KEY', {
  api_host: 'https://us.i.posthog.com',
})

const activeVariant = await runExperiment('pricing-page-headline', {
  posthog,

  // Checked before PostHog evaluates the flag. Ineligible visitors return null
  // and are not included in the experiment by this call.
  isEligible: () => document.querySelector('.pricing-hero') !== null,

  variants: {
    control: [],
    test: [
      {
        selector: '.pricing-hero h1',
        updates: {
          innerText: 'A clearer reason to choose the product',
        },
      },
    ],
  },
})

console.log(activeVariant) // 'control', 'test', another configured variant, or null
```

The default variant must be present in `variants`. An empty `control: []` keeps the original page unchanged while making fallback behavior explicit.

### Direct browser script

The minified browser build is available from npm CDNs:

```html
<script src="https://cdn.jsdelivr.net/npm/@99ways/posthog-page-experiments@0.3.0/dist/posthog-page-experiments.min.js"
  integrity="sha384-niixhQFgoIM4i3+RkNZKh6oTkPZyOEoXwND4Ut0H7CNADtxpFqxVnUjKwmptW6Vs"
  crossorigin="anonymous"></script>
<script>
  window.runExperiment('pricing-page-headline', {
    isEligible: () => document.querySelector('.pricing-hero') !== null,
    variants: {
      control: [],
      test: [
        {
          selector: '.pricing-hero h1',
          updates: { innerText: 'A clearer reason to choose the product' },
        },
      ],
    },
  })
</script>
```

Load PostHog before the experiment code, or let the package wait up to `featureFlagTimeoutMs` for a late-loading `window.posthog` client.

## Protect experiment validity with eligibility

PostHog records an experiment exposure when your code evaluates the flag. If a visitor cannot receive the page change—because the relevant page, state, or element is absent—evaluate that condition first:

```ts
runExperiment('checkout-reassurance', {
  isEligible: async () => {
    const checkout = document.querySelector('[data-checkout]')
    const hasExistingOrder = await hasCompletedOrder()
    return checkout !== null && !hasExistingOrder
  },
  variants: {
    control: [],
    test: [
      {
        selector: '[data-checkout-reassurance]',
        updates: { innerText: 'Free returns within 30 days' },
      },
    ],
  },
})
```

`isEligible` runs after `DOMContentLoaded` and before the URL override or PostHog is read. It may be synchronous or asynchronous. A false result resolves `runExperiment()` to `null`; an error rejects the promise without evaluating the flag.

Eligibility should describe who can actually receive the tested experience. It is not a replacement for audience targeting in PostHog.

## QA a variant through the URL

Add a query parameter whose name is the feature-flag key:

```text
https://example.com/pricing?pricing-page-headline=test
```

A configured URL variant takes precedence over PostHog, which makes review possible before a rollout exists. Eligibility still runs first. An unknown variant falls back to the configured default.

## See why a variant was shown

Each run logs one assignment summary to the browser console:

```text
[Experiment:pricing-page-headline] Variant 'control' (from posthog). {
  featureFlag: 'pricing-page-headline',
  variant: 'control',
  source: 'posthog',
  flagValue: false,
  reason: 'Out of rollout bound',
  deviceId: null,
  distinctId: 'anonymous-visitor-id',
  note: "PostHog returned no variant, and this browser has no PostHog device ID. Flags that bucket by device cannot assign it, so 'control' is shown."
}
```

- `source` is `posthog`, `url` (a URL override), `fallback` (PostHog unavailable, timed out or failed) or `ineligible`.
- `reason`, `deviceId` and `distinctId` appear when the PostHog client exposes them. Recent `posthog-js` versions do.
- `note` explains plainly when the default variant was shown for a specific cause.

Reading these values does not record a feature-flag call.

For the step-by-step lifecycle, add `?experiment-debug` to the URL; `?experiment-debug=flag-a,flag-b` limits it to the listed flags. Alternatively, pass `log: 'debug'`. Use `log: 'silent'` to turn all output off.

## Choose the right tool

Use this package when:

- you are changing an existing server-rendered or static page;
- the variant needs a few DOM changes or custom browser functions;
- PostHog already owns assignment and experiment analysis;
- eligibility, fallback, and repeatable QA matter.

Use raw PostHog feature-flag calls when the flag is already part of your application's render logic. Use PostHog's no-code tooling when the change can be authored and maintained there without custom execution logic. This package is deliberately not a visual editor, framework wrapper, or experiment-analysis SDK.

## API

### `runExperiment(featureFlag, options)`

Returns `Promise<string | null>`:

- the applied variant name when the visitor is eligible;
- `null` when browser globals are unavailable or the visitor is not counted: `isEligible` returns false, no element matches `selector`, the page is older than `maxPageAgeMs`, or the hidden element was shown before a variant could be chosen.

The promise rejects if eligibility or a variant handler throws.

| Option | Type | Default | Purpose |
| --- | --- | --- | --- |
| `variants` | `Record<string, VariantHandler \| string \| null>` | Required | Complete map of supported variants. Must include the default. A text replaces the text of `selector`; `null` changes nothing. |
| `defaultVariant` | `string` | `control` | Used for unavailable, disabled, empty, timed-out, or unknown flag values. |
| `isEligible` | `() => boolean \| PromiseLike<boolean>` | `() => true` | Runs before the flag is evaluated. |
| `posthog` | `PostHogClient` | `window.posthog` | Explicit initialized client for module use. |
| `featureFlagTimeoutMs` | `number` | `4000` | Maximum wait for PostHog and its first feature-flag notification. |
| `log` | `'summary' \| 'debug' \| 'silent'` | `'summary'` | Console output: one assignment summary, plus step-by-step diagnostics with `debug`, or nothing. |
| `debug` | `boolean` | `false` | Shorthand for `log: 'debug'`. Ignored when `log` is set. |
| `selector` | `string` | — | The element the experiment changes. Text variants replace its text, `hideUntilReady` hides it, and a visitor whose page has no match is not counted. |
| `hideUntilReady` | `boolean` | `false` | Hides `selector` from the call until a variant is applied or the default is shown. Requires `selector`. |
| `hideTimeoutMs` | `number` | `featureFlagTimeoutMs + maxPageAgeMs` (`+ 1000` without `maxPageAgeMs`) | The longest `selector` stays hidden, from the call. A variant not ready by then is not shown, the flag is not read, and the visitor is not counted. The default keeps every visitor who can still be counted hidden until their variant is applied. Requires `hideUntilReady`. |
| `maxPageAgeMs` | `number` | — | Counts the visitor only when the page's HTML started arriving no more than this long before the eligibility check. A page already older when `runExperiment` is called is not hidden; a hidden element is shown as soon as a still-loading page passes this age. A prerendered page counts from the moment the visitor opens it. |

All four settings are optional; without them the runner behaves as before. A URL override (`?<flag>=<variant>`) ignores `maxPageAgeMs` and the hiding time, so a variant can be checked on a slow device. Wrong settings, such as an invalid CSS selector, an empty text variant or `hideTimeoutMs` without `hideUntilReady`, throw an error before anything is hidden.

Boolean flags map `true` to `test` and `false` to the default variant. String-valued flags map directly to the matching configured variant.

### Variant handlers

A variant can be one function or an ordered array containing DOM changes and functions:

```ts
runExperiment('offer-card', {
  variants: {
    control: [],
    test: [
      {
        selector: '.offer-card',
        updates: {
          style: {
            backgroundColor: '#111827',
            color: '#ffffff',
            padding: '24px',
          },
          innerText: 'A focused offer',
          callback(element, variant) {
            element.dataset.experimentVariant = variant
          },
        },
      },
      () => {
        document.documentElement.dataset.hasOfferExperiment = 'true'
      },
    ],
  },
})
```

- Every matching element is updated.
- Style names may be camelCase, kebab-case, or CSS custom properties. Values are stringified and applied with `!important`; include units such as `'24px'` when needed.
- `innerText` replaces plain text.
- `innerHTML` is assigned without sanitization. Only use trusted markup.
- Element callbacks and custom functions run synchronously in array order. Returned promises are not awaited.

### Short form for one element

When a test changes one element's text, name the element once and list the texts:

```html
<script>/* the runner, pasted inline or loaded before this script */</script>
<script>
  runExperiment('homepage-headline', {
    selector: '.hero h1',
    hideUntilReady: true,
    maxPageAgeMs: 3500,
    featureFlagTimeoutMs: 3000,
    variants: {
      control: null,
      test_group_1: 'First new headline',
      test_group_2: 'Second new headline',
    },
  })
</script>
```

Place both scripts **before** the element in the page, so the element is hidden before the browser can draw it. A script placed after the element can only hide it once it may already be on screen; with `log: 'debug'` the runner warns when that happens.

## Flicker and loading strategy

This package waits for DOM readiness, eligibility, and the PostHog flag before changing the page. A client-rendered visual treatment can therefore flash the original experience.

For visible above-the-fold changes:

1. load PostHog and the experiment code as early as your performance budget allows;
2. bootstrap or cache PostHog flags when your architecture supports it;
3. hide only the specific experiment target with a short, fail-safe timeout when a flash would be worse than a brief concealment;
4. prefer server-side or application-rendered variants when flicker-free rendering is essential.

The package never hides the whole page. `hideUntilReady` hides only the named element, from the moment `runExperiment` is called, and always shows it again: after the variant is applied, when the visitor is not counted, after `hideTimeoutMs`, or, through a CSS animation 500 ms later, even if the script stops running.

## Current boundaries

- Variants apply once. The package does not observe later SPA mutations, revert changes, or clean up effects.
- Selectors that match nothing are skipped. Set `selector`, or use `isEligible`, when a missing target means the visitor must not enter the experiment.
- Handlers are synchronous from the package's perspective; asynchronous work inside them is not awaited.
- A thrown handler error stops the remaining steps and rejects the returned promise.
- The package runs in browsers. Importing it during server rendering is safe, but calling it without browser globals resolves to `null`.

## Compatibility and versioning

The distributed JavaScript targets modern evergreen browsers and uses standard browser APIs including `Promise`, `URLSearchParams`, and `querySelectorAll`.

There is no runtime dependency on `posthog-js`. Compatibility is structural: the client must expose `__loaded`, `onFeatureFlags()`, and `getFeatureFlag()`. The assignment summary also reads `featureFlags.getFeatureFlagDetails()`, `get_property()`, and `get_distinct_id()` when they exist. CI tests the current release against `posthog-js` 1.433.9 in Chromium, Firefox and WebKit.

The project follows Semantic Versioning. Before `1.0.0`, breaking public-API changes may ship in a minor release; they will be called out in the changelog. The internal experiment class is not part of the public contract.

## Try the local demo

```bash
bun install
bun run demo
```

Open the URL printed in the terminal. The demo uses the same URL override as production QA, so it works without a PostHog account.

More neutral examples are in [`examples/`](./examples).

## Development

```bash
bun install
bun run typecheck
bun run test
bun run build
bun run check:package
```

Unit tests cover the execution contract. Playwright loads the shipped IIFE bundle in Chromium, Firefox and WebKit (Safari's engine) with an actual `posthog-js` client.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidance and [SECURITY.md](./SECURITY.md) for private vulnerability reporting.

## License

© 99Ways. Free to use under the [PolyForm Shield License 1.0.0](./LICENSE): you may use, change, and share this package for any purpose except providing a product that competes with it or with a product 99Ways provides using it. Versions up to 0.2.0 were released under the MIT license.
