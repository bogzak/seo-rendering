# Comparing source, rendering and mobile access

Start with the exact URL, intended visitor task and one critical element. Examples include an offer, a chapter link or the main answer. Pin a working control on the same template. Use [the evidence rules](evidence.md) for engine selection, scope and release decisions. Keep a working mobile interaction if the expected information is already accessible.

## Record each state separately

| State | What to keep | What it answers |
|---|---|---|
| Request and response | Time, device and user agent, entry URL with fragment, redirects and status, headers, raw body, truncation, cookies or location affecting the variant, resource access | What the server and cache supplied. Record only the state of consent and authentication, never the secret values |
| Fresh direct visit | Clean browser context, viewport, touch and device emulation, locale, service worker and cache state. Record at a named readiness event with a timeout, without scrolling, dismissing or clicking | What appeared automatically. Check actual text, visibility, accessible name, a working `a[href]` and destination, selected media URL, robots and canonical values |
| Interaction | Exact action, keyboard and touch when relevant, network initiator, response, browser errors and changed nodes. Test a new direct visit to a copied route | What the action fetched or only revealed. A click in one session can carry state that a shared link loses |
| Engine record | Engine, device, report kind, tested URL, last crawl and observation dates. Inspect captured HTML and loaded resources when available | What that named test saw. Record indexed status separately. A browser with a bot string does not show the engine's index |

Repeat mobile and desktop with the same product, language, market, user state and release. A narrow window tests responsive CSS. To test server variation also send the appropriate device request, inspect redirects, cache variation and compare the raw responses. Do not treat a timeout, incomplete HTML or absent screenshot as a confirmed missing element.

- **Present but folded.** Check the text or link in the DOM before interaction, then confirm the control opens it. A collapsed section may preserve full information. If CSS keeps a needed control hidden or covered after the intended action, record the visitor problem separately.
- **Missing until action.** Check network and DOM before and after the specific gesture. Put essential content and ordinary links in the initial response or make them render automatically from accessible resources. Leave optional enhancements interactive. For [lazy loading](https://developers.google.com/search/docs/crawling-indexing/javascript/lazy-loading) test viewport entry separately from a required click or scroll handler. Provide direct page links for additional batches.
- **Missing or replaced after startup.** Compare network status, CSP and blocked dependencies, script errors, hydration, state resets and readiness. Inspect initial, updated and restored canonical and robots values. Check deep URLs for a correct response on direct request, reload, back navigation and an unknown item. Do not turn every error into a successful empty shell.
- **Only a performance complaint.** Use a browser trace and field evidence for the claimed unit and time range. Crawl duration, download size and response time cannot establish LCP, INP or CLS.

## When the crawler and browser disagree

Hold location and device fixed while comparing cached and uncached responses. Repeat that comparison in each affected location. Start with the decoded response. Then check where the browser placed each element and when it changed.

- **The document ends early.** Compare the response bytes decoded by the browser and the crawler for the same variant. Repeat with scripts disabled. Record Content-Encoding, status and a marker near the end. [Resource Timing](https://www.w3.org/TR/resource-timing/) separates encoded and decoded body sizes. Cross-origin restrictions can hide both. Verify the body itself before reporting a missing element.
- **A link still looks the same.** Capture the literal `getAttribute("href")`, `document.baseURI` and [resolved link URL](https://developer.mozilla.org/en-US/docs/Web/API/HTMLAnchorElement/href) in each state. Compare the requested destination and the final response. A changed `base` can move several relative targets, including the canonical, without changing their attributes. Retest the shared component and a control link.
- **The difference involves `noscript`.** Switching JavaScript off changes [how the browser parses the head](https://html.spec.whatwg.org/multipage/parsing.html#parsing-main-inhead) even on pages with no scripts. Record each node's type, parent and selector match. [Serialized HTML](https://html.spec.whatwg.org/multipage/parsing.html#serialising-html-fragments) can look identical for a text node and a real link. An early script can also finish before `DOMContentLoaded`.

If the cause is disputed, serve the same bytes on an isolated test copy. Compare scripting off, scripting on with page code blocked, and an ordinary visit. Verify the block and trace any change in the ordinary visit. Preserve the existing policies. If using Content Security Policy (CSP), [add a separate enforced policy](https://www.w3.org/TR/CSP3/#multiple-policies). Check [event handlers](https://www.w3.org/TR/CSP3/#directive-script-src-attr) as well as script elements. Replacing a [base URL restriction](https://www.w3.org/TR/CSP3/#directive-base-uri) can change the destination by itself. A blanket block cannot identify which of several scripts made an edit.

## Check the relevant engine

For large HTML responses, [Googlebot for Search](https://developers.google.com/search/docs/crawling-indexing/googlebot?hl=en) fetches up to 2 MB measured before compression, [including HTTP response headers](https://developers.google.com/search/blog/2026/03/crawler-blog-post). Locate the complete element in the decoded source bytes. Exclude text inside comments. Character counts, compressed size and a serialized DOM can all give misleading positions. Leave close calls open when header size or the exact variant is unknown. Check critical content and links early in the response. Apply this limit only to the documented client and resource type.

For [Google mobile-first indexing](https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing), compare equivalent primary content, meaningful headings, metadata, structured data, media, links, crawler permissions and directives. Layout may differ. With separate mobile URLs test corresponding paths, status, redirects, alternate links and canonical pairing. For [JavaScript](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics) verify the document and required resources are crawlable. A source `noindex` can prevent rendering. If the agreed page should be indexable, remove the unintended block at its source and check the response headers too. Avoid relying on script removal. Prefer resilient HTML or hydration over long-term [bot-specific rendering](https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering).

For [Yandex mobile support](https://yandex.ru/support/webmaster/ru/recommendations/mobile-site), check that the mobile counterpart still serves the same need. Inspect blocked assets, redirects per deep link, and mobile alternate declarations where separate URLs exist. Inspect [JavaScript rendering settings](https://yandex.ru/support/webmaster/ru/yandex-indexing/rendering) and the [observed version](https://yandex.ru/support/webmaster/ru/robot-workings/vision). Automatic mode leaves execution to the robot. Record the current mode, any custom readiness signal, timeout and failure policy. Test a fast, slow and failed data response before proposing a site-wide change. Check that the signal represents complete useful content. A timeout can leave partial content or exclude it under the configured policy.

## Optional OpenLinx sample

For a document that ends early, compare `urls.transferred_bytes`, `size_bytes`, `content_encoding`, `body_truncated`, `parsed` and `parse_error` with the browser capture for the same response. A Page row can exist even when parsing failed. A crawler's complete read only describes that client. Check the original response fields for repeated X-Robots-Tag values.

Check [scope and fields](openlinx.md). Start with one URL per template and an unaffected control, plus any missing high-priority pages from a separate inventory. Keep exact variants for matching to the same browser visit. This query includes failed requests so a missing page row will be visible.

```sql
SELECT u.id, u.url, u.fetch_state, u.skip_reason, u.status_code, u.parsed,
       u.parse_error, u.transferred_bytes, u.size_bytes, u.content_encoding,
       (p.url_id IS NOT NULL) AS has_page,
       u.body_truncated, u.response_time_ms, p.title_1, p.h1_1, p.word_count,
       p.meta_robots_noindex, p.x_robots_tag_noindex, p.canonical_url,
       p.mobile_alternate_link, p.unique_outlinks, p.unique_js_outlinks
FROM urls AS u LEFT JOIN pages AS p ON p.url_id = u.id
WHERE u.is_internal = 1
ORDER BY u.id
```

OpenLinx 0.1.0rc1 does not populate `unique_js_inlinks`, `unique_js_outlinks` or `links.html_source`. Nulls cannot rule out a dozen links appearing after script execution. A script URL only shows a reference. A missing mobile alternate may be expected on a single responsive URL. Use the crawl to select cases, then obtain the missing observations.

## Accept the change

For the affected component report the exact step where the observation first diverges, expected behavior, evidence, owner and test. Repeat clean visits and the control with the same settings. Require the intended element without unnecessary actions and a usable interaction afterwards. Retest any known failing dependency and a direct invalid URL when relevant. Recheck engine records after a later crawl or leave them open.
