---
parent: stack
prefix: STACK-WEB
---

# Web

## Context and Design Philosophy

The web frontend is a zoneless, signal-based Angular single-page app in `apps/web`, styled with Tailwind and hosted on Netlify. This design covers the conventions every screen follows regardless of product: how sign-in is wired, how server calls show progress, how values are formatted for display, how the app is served and protected, and how it is tested. Which screens exist, and how they look, are product decisions.

## Sign-in

Sign-in uses AWS Amplify v6 against the Cognito hosted UI (authorization code with PKCE). An auth service holds the signed-in state as signals, a functional route guard sends signed-out users to sign-in, an OAuth callback route completes the code exchange, and an HTTP interceptor attaches the Cognito ID token to every API request.

## Loading Indicator

An HTTP interceptor shows a global spinner while a request is in flight and hides it when the response or error arrives. A request opts out by setting the `SKIP_SPINNER` context token. Every new `HttpClient` call makes this choice explicitly: calls the user is waiting on — opening a view that fetches data, saving — show the spinner; background calls the user is unaware of skip it.

## Display Formatting

Templates transform values for display only through pipes: Angular's built-in pipes (`date`, `number`, …) for standard formatting and a custom `@Pipe` for anything app-specific. A component method called from a template to format or unwrap a value is never used. When the same transformation is also needed in component logic, the logic stays in the component or service for that use and the template still uses a pipe.

## Hosting and Content Security Policy

`apps/web/netlify.toml` rewrites every path to `index.html` for client-side routing and sets security headers for every path, including a Content-Security-Policy. Inline scripts are allowed only by their sha256 hash. The hashes are never pasted by hand: a script, `apps/web/scripts/update-csp-hash.js`, run by `make build`, recomputes the hash of each inline script in the source HTML and — in a second pass over the production build output — of inline scripts the build itself generates (Beasties' CSS-preload script), and writes them into `script-src`. Because a hash pins exact bytes, every HTML file containing a hash-pinned inline script is excluded from Prettier. A new inline script or style under the policy is added by extending the hash script.

A stale build-generated hash breaks the whole app, not one feature: the page renders unstyled, the main stylesheet stays `media="print"`, and the console reports a CSP violation. Nothing in CI loads the built app in a browser, so after any change to inline scripts or the policy, the built output is loaded and the console checked for CSP violations.

## Web Tests

Unit tests run with Karma and Jasmine in headless Chrome, using a `ChromeHeadlessNoSandbox` launcher (`--no-sandbox --disable-gpu`) defined in `karma.conf.js`, with Chrome supplied by Puppeteer (see `STACK-WF`).

## Decisions & Alternatives

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| Display transformations | Pipes only | Component methods called from templates | Pure pipes are memoized and run only when their input changes; template method calls run on every change detection and spread formatting logic across components. |
| Spinner opt-out | Explicit per-call decision with `SKIP_SPINNER` | Spinner on every call; no global spinner | A spinner on background calls flashes for no reason the user can see; no spinner leaves the user unsure whether an action is working. Making the choice explicit stops it from being left to the default by accident. |
| CSP inline scripts | Hashes computed by a build script | `'unsafe-inline'`; hand-maintained hashes | `'unsafe-inline'` gives up script injection protection; hand-maintained hashes go stale silently when a script or a dependency changes. |
| Hosting | Netlify, deployed by `netlify-cli` from `make deploy` | S3 + CloudFront in the CDK stack | Netlify gives HTTPS, CDN, SPA rewrites and headers from one file with no infrastructure to maintain. [inferred] |
| Visual style | Owned by each product's designs | A stack-wide visual style | Visual style depends on who uses the product and where; the stack fixes only conventions that hold for any product. |

## Open Questions & Future Decisions

### Deferred

1. An automated browser check of the built app's console for CSP violations.

## References

- `../infra/infra-design.md` — Cognito user pool and app client
- `../workflow/workflow-design.md` — `test-web`, deploy workflow and CSP commit-back
