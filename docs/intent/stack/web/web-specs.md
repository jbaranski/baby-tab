# Web — EARS Specs

## App

- [ ] **STACK-WEB-001**: The web frontend shall be a zoneless, signal-based Angular app in `apps/web`, styled with Tailwind.
- [ ] **STACK-WEB-002**: The `apps/web` `deploy` target shall build the app and publish the production build to Netlify with `netlify-cli`.

## Sign-in

- [ ] **STACK-WEB-010**: The web app shall sign users in with AWS Amplify v6 through the Cognito hosted UI using the authorization code grant with PKCE.
- [ ] **STACK-WEB-011**: When a signed-out user navigates to a route that requires sign-in, a functional route guard shall send them to sign-in.
- [ ] **STACK-WEB-012**: When the web app sends a request to the API, an HTTP interceptor shall attach the signed-in user's Cognito ID token in the `Authorization` header.

## Loading Indicator

- [ ] **STACK-WEB-020**: While an `HttpClient` request without the `SKIP_SPINNER` context token is in flight, the web app shall show the global spinner.
- [ ] **STACK-WEB-021**: When a request shown by the global spinner completes or fails, the spinner interceptor shall hide the spinner.
- [ ] **STACK-WEB-022**: When an `HttpClient` request carries the `SKIP_SPINNER` context token set to true, the spinner interceptor shall not show the spinner for it.
- [ ] **STACK-WEB-023**: Each `HttpClient` call that runs in the background without the user waiting on its result shall set the `SKIP_SPINNER` context token; calls the user waits on shall not.

## Display Formatting

- [ ] **STACK-WEB-030**: Angular templates shall transform values for display only with pipes (built-in or custom `@Pipe`), never by calling a component method or a formatting method such as `toFixed()` or `toLocaleDateString()`.

## Hosting and Content Security Policy

- [ ] **STACK-WEB-040**: `apps/web/netlify.toml` shall rewrite every path not matching a file to `/index.html` with status 200.
- [ ] **STACK-WEB-041**: `apps/web/netlify.toml` shall set `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin` headers for every path.
- [ ] **STACK-WEB-042**: The Content-Security-Policy `script-src` shall allow inline scripts only by sha256 hash.
- [ ] **STACK-WEB-043**: When `make build` runs in `apps/web`, `apps/web/scripts/update-csp-hash.js` shall write into `script-src` the sha256 hash of each inline script in the source HTML files.
- [ ] **STACK-WEB-044**: When `make build` runs in `apps/web`, after the production build, `apps/web/scripts/update-csp-hash.js` shall write into `script-src` the sha256 hash of each inline script that the build generates in the built `index.html`.
- [ ] **STACK-WEB-045**: Each HTML file containing an inline script whose hash is pinned in the Content-Security-Policy shall be listed in `.prettierignore`.
- [ ] **STACK-WEB-046**: `apps/web/netlify.toml` shall serve `index.html` with `Cache-Control: no-cache`, and hashed `*.js` and `*.css` files with `Cache-Control: public, max-age=31536000, immutable`.

## Web Tests

- [ ] **STACK-WEB-050**: The web unit tests shall run with Karma and Jasmine in headless Chrome using the `ChromeHeadlessNoSandbox` launcher (`--no-sandbox`, `--disable-gpu`) defined in `apps/web/karma.conf.js`.
