# Browser Testing

## Selecting and filtering elements

### Semantic browser locators

(1.2.0)

`page.getByRole(role, options)` matches ARIA roles and supports filters such as `name` (string or regular expression), `checked`, and `level`. The page also supports `getByLabel()` for HTML and ARIA labels, `getByAltText()`, `getByPlaceholder()`, `getByTitle()`, `getByTestId()` for `data-testid`, and `getByText()`, each accepting a string or regular expression.

```javascript
await page.getByLabel('Username').fill('admin');
await page.getByRole('button', { name: /^Submit$/ }).click();
```

### Scoped semantic locators

(1.3.0)

The `getBy*()` methods are now available on frames, locators, and `FrameLocator` instances. Use them to search within the selected frame or element.

```javascript
await page.locator('form.checkout').getByLabel('Email').fill('user@example.com');
```

### Text-filtered locators

(1.3.0)

`locator.filter()` creates a new locator with `hasText` or `hasNotText` filters, each accepting a string or regular expression. The same filters can be passed when creating locators from a page, frame, locator, or `FrameLocator`.

```javascript
const products = page.locator('#inventory');
const available = products.locator('li', { hasNotText: /sold out/i });
await available.filter({ hasText: 'Green apples' }).click();
```

### Counting browser locator matches

(1.1.0)

`locator.count()` returns the current number of matching elements immediately, including hidden matches.

```javascript
const count = await page.locator('input').count();
```

### Selecting browser locator matches by position

(1.1.0)

Use `locator.nth(index)`, `locator.first()`, or `locator.last()` to narrow a locator to a single match by position.

```javascript
const items = page.locator('li');
const item = await items.nth(4);
const first = await items.first();
const last = await items.last();
```

### DOM order in browser query results

(1.4.0)

The browser’s `QueryAll` methods now return matching elements in DOM order.

### Selecting browser options by label

(1.2.0)

`locator.selectOption()` supports matching option labels by string.

### Character-by-character locator input

(1.5.0)

`locator.pressSequentially(text, { delay })` fires `keydown`, `keypress`, and `keyup` for each character. Set `delay` in milliseconds to exercise input handlers that depend on the time between keystrokes.

```javascript
await page.locator('#search').pressSequentially('test query', { delay: 100 });
```

## Frames and element evaluation

### Locator-based iframe access

(1.3.0)

Call `contentFrame()` on the locator for an iframe to get a `FrameLocator`. Use its `locator()` method to target elements inside the iframe.

```javascript
const frame = page.locator('iframe[name="checkout"]').contentFrame();
await frame.locator('button[type="submit"]').click();
```

### Nested browser frame locators

(1.6.0)

`frameLocator(selector)` is available on pages, frames, locators, and frame locators. Chain calls to target elements inside nested iframes.

```javascript
const inner = page.frameLocator('#outer-frame').frameLocator('#inner-frame');
await inner.locator('#nested-content').click();
```

### Evaluating JavaScript through locators

(1.4.0)

`locator.evaluate(fn, arg)` runs the function in the page context with the matching element first and the optional argument second. `locator.evaluateHandle(fn, arg)` returns a `JSHandle` for the result.

```javascript
const title = page.locator('h1');
const text = await title.evaluate((element, suffix) => element.textContent + suffix, '!');
const handle = await title.evaluateHandle((element) => ({ text: element.textContent }));
console.log(await handle.jsonValue());
```

## Geometry, visibility, and absent elements

### Locator geometry

(1.3.0)

`await locator.boundingBox()` uses locator auto-waiting and returns `{ x, y, width, height }`. It returns `null` for an invisible element.

### Browser viewport intersection

(2.1.0)

`locator.isInViewport({ ratio, timeout })` waits up to `timeout` for the element to attach, then measures its viewport intersection once. Set `ratio` from `0` to `1` to require a visible fraction of the element, or use the default of `0` to match any visible pixel.

```javascript
const inView = await page.locator('#submit').isInViewport({ ratio: 0.5 });
```

### Locator visibility retries

(1.3.0)

Locator actions that require visibility now retry when the matched element is hidden, so an action can proceed if the element becomes visible before the timeout.

### Browser waits for absent elements

(2026-09-grafana-k6-release-notes)

Waiting for the `hidden` or `detached` state now succeeds when the element is already absent.

### Missing element handles in v1.8.3

(2026-11-grafana-k6-release-notes)

Calling `click()` on a missing browser element handle now throws a catchable `TypeError`.

## Navigation, network waits, and events

### Waiting for a browser URL

(1.2.0)

Pages and frames support `waitForURL()` with a string pattern or regular expression. It waits for the load state if the current URL already matches, or waits for a matching navigation otherwise. `waitForNavigation()` also accepts a `url` option.

```javascript
await Promise.all([
  page.waitForURL(/\/contacts\.php/),
  page.locator('a[href^="/contacts.php"]').click(),
]);
```

### Waiting for browser responses

(1.3.0)

`page.waitForResponse()` accepts an exact URL string or a regular expression. Start the wait before the action that triggers the request.

```javascript
await Promise.all([
  page.waitForResponse(/\/api\/orders$/),
  page.getByRole('button', { name: 'Load orders' }).click(),
]);
```

### Waiting for browser requests

(1.4.0)

`page.waitForRequest()` resolves with the outgoing request when its URL matches an exact string or a regular expression. Start the wait before triggering the request.

```javascript
const [request] = await Promise.all([
  page.waitForRequest(/\/api\/orders$/),
  page.getByRole('button', { name: 'Load orders' }).click(),
]);
```

### Waiting for browser page events

(1.5.0)

`page.waitForEvent(event, predicateOrOptions)` resolves with a matching event, such as a console message or response. Pass a predicate directly or use an options object with `predicate` and `timeout` in milliseconds. Start the wait before triggering the event.

```javascript
const pending = page.waitForEvent('console', {
  predicate: message => message.text().includes('ready'),
  timeout: 5000,
});
await page.evaluate(() => console.log('ready'));
const message = await pending;
```

### Browser request completion events

(1.6.0)

Register `requestfailed` for network errors or aborted requests and `requestfinished` for successfully completed requests. Both handlers receive the browser request object.

```javascript
page.on('requestfailed', request => console.log('Failed', request.url()));
page.on('requestfinished', request => console.log('Finished', request.url()));
```

### Browser events across redirects

(1.7.0)

`page.on('response')` and `page.on('requestfinished')` now report intermediate requests in a redirect chain as well as the final request.

## Routing requests and reading headers

### Browser request routing

(1.2.0)

Register `page.route(pattern, handler)` with a glob string or regular expression to intercept matching requests. The handler can call `route.abort()`, `route.continue()` with request overrides, or `route.fulfill()` with a mock response.

```javascript
await page.route('**/api/users', async (route) => {
  await route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify([{ id: 1 }]),
  });
});
```

### Undefined headers in browser routes

(1.3.0)

`route.continue()` and `route.fulfill()` now omit headers whose values are `undefined`.

### Removing browser routes

(1.4.0)

Pass the same pattern to `page.unroute()` that you used to register the route. Call `await page.unrouteAll()` to remove every route registered on the page.

```javascript
await page.route(/\/api\/orders$/, (route) => route.continue());
await page.unroute(/\/api\/orders$/);
```

### Browser request event overrides

(2026-11-grafana-k6-release-notes)

Request objects reflect URL, method, header, and body overrides from `route.continue()` by the time request events are emitted.

### Raw browser response headers

(2.2.0)

`response.allHeaders()`, `headerValue()`, `headerValues()`, and `headersArray()` now return wire headers, including `Set-Cookie`, for the corresponding redirect hop. `headerValues()` matches names case-insensitively and splits repeated values on newlines, and `browser_data_sent` and `browser_data_received` now count raw header bytes.

## Browser sessions and contexts

### Connecting to a running Chromium browser

(2.2.0)

`chromium.connectOverCDP()` from `k6/browser` takes a WebSocket endpoint at runtime, so an iteration can use a session URL obtained in `setup()`. k6 closes the connection at the end of the iteration, or you can release it earlier with `browser.close()`.

```javascript
import { chromium } from 'k6/browser';

export default async function () {
  const browser = await chromium.connectOverCDP(__ENV.BROWSER_CDP_URL);
  const page = await browser.newPage();
  await page.goto('https://example.com/');
}
```

### Browser context proxies

(2.1.0)

Pass `proxy` to `browser.newContext()` to route that context's traffic through a proxy. The option requires `server` and accepts a comma-separated `bypass` list.

```javascript
const context = await browser.newContext({
  proxy: { server: 'http://proxy.test:8080', bypass: 'localhost,127.0.0.1' },
});
```

### Browser context page order

(2026-11-grafana-k6-release-notes)

`browserContext.pages()` returns pages in attachment order, and closing a page preserves the relative order of the remaining pages.

## Screenshots

### Browser screenshot timeouts

(2026-09-grafana-k6-release-notes)

When a browser command stalls during screenshot capture, the script can catch the timeout and run cleanup while the page is still open.

### Browser screenshot output values

(2026-11-grafana-k6-release-notes)

`K6_BROWSER_SCREENSHOTS_OUTPUT` now preserves embedded `=` characters in configuration values.

## Browser metrics and thresholds

### Browser received-data thresholds

(2026-11-grafana-k6-release-notes)

In v2.4.0, `browser_data_received` uses the encoded transfer size reported by DevTools when each response finishes, including redirects. Recheck thresholds and baselines, especially for compressed responses.

### Browser redirect metrics

(1.8.0)

The browser module emits metrics once for each request in a redirect chain. Earlier redirects no longer contribute duplicate samples when later redirects occur.

### Web Vitals across same-tab navigation

(2026-09-grafana-k6-release-notes)

Browser results now include Web Vitals from intermediate pages when a test navigates multiple times in one tab.

## Assertions

### Preview assertions library

(1.2.0)

The preview `k6-testing` library exports `expect()` for protocol values and browser locators. Await browser assertions such as `await expect(page.locator('button')).toBeVisible()`.

```javascript
import http from 'k6/http';
import { expect } from 'https://jslib.k6.io/k6-testing/0.5.0/index.js';

export default function () {
  const response = http.get('https://quickpizza.grafana.com/');
  expect(response.status).toBe(200);
}
```
