# Worked decisions

## An offer appears only after opening delivery terms

The owner wants the product page to appear in search. The response has a robots noindex, a closed details element containing the delivery terms, and no price or sizes link. The app removes the tag. A desktop visit automatically loads both fields. At 390 px they appear only after a request triggered by opening the delivery panel.

- The delivery terms already exist. Keep the working disclosure and verify its keyboard control.
- The frontend owner should provide the approved price and an ordinary sizes link without depending on that action. Compare the same variant on direct visits and during initialization. Verify that changing the variant still updates price and size choices.
- The template owner should remove the unintended source block. Capture final headers, raw tags and the DOM again. Check the browser and each relevant engine separately. Keep intentionally private URLs protected.

## Two links before and after the page loads

The HTML links to `/fixed` and `/old` and declares `/list` as canonical. After the load event, the two links lead to `/fixed` and `/new`. The app adds a second canonical pointing to `/other`. A third link to `/page-2` appears only after pressing a button.

Compare destinations and declarations at each stage. The unchanged count hides a different product. Confirm the intended product with its ID, then test direct access to it and the next page. If both must be discoverable without interaction, verify both routes in a fresh session before clicking. Retain the working link to `/fixed` and check for a single intended canonical. The browser test alone cannot identify the URL chosen by a search engine.

## The same 200 response produces different documents

In a local test, two consecutive gzip members carried one 500-byte HTML document. OpenLinx 0.1.0rc1 read all 500 bytes. Chromium 159 exposed only the first 101 bytes, even with JavaScript disabled. Both links, the canonical and the robots tag were in the missing portion. Packaging the same HTML as one member restored all four. Switching back reproduced the loss.

If a document ends early, have the delivery team compare the uncompressed control and a single gzip member at the same URL. Repeat through the actual cache or CDN, checking the last expected element. Keep the result specific to the tested clients. This test gives no evidence about a search engine's fetch.

## Who created the canonical?

A local page serves `<noscript><link rel="canonical" href="/item"></noscript>` inside the head. An inline script replaces the contents of `noscript` with a link. On an isolated copy, add a separate `Content-Security-Policy: script-src 'none'` header for the first two visits. All three visits give the same `outerHTML`. Inspect the child of `noscript` after load.

| Visit | Child | What happened |
|---|---|---|
| JavaScript off, extra policy present | `LINK` | The parser created the link. |
| JavaScript on, same policy | `#text` | The browser reported that the only inline script was blocked. The selector matched no link. |
| JavaScript on, no extra policy | `LINK` | The script logged `#text -> LINK` before `DOMContentLoaded`. |

The first pair isolates the parser setting. The last pair tests execution. If only the first and last snapshots are available, leave authorship open. For a page that needs a consistent declaration, have the template owner put one intended canonical directly in the valid head, outside `noscript`. Retest the initial response, the loaded document and an unaffected page. Check search engine selection separately.

## A relative link moves with the base

The attribute stays `href="sku7"`. The base path changes from `/winter/` in the response to `/spring/` after load and `/summer/` after a key press. The same link now leads to three different addresses across the test. A relative canonical moves too. Check which season the page should represent on a fresh visit. Verify the link, the canonical and a working root-relative help link at each stage.

## A link copied from the application loses the item

Selecting a chair updates the address to `/items/41`. A clean visit redirects to the catalog, and an unknown item returns a blank 200. Give the router owner two controls. A valid deep link must resolve its intended object on first load, refresh and back navigation. An invalid item should return the intended missing-item state and appropriate HTTP response. Test server rewrites apart from transitions inside the app. A working click does not establish a working entry URL.

## The report says good but interaction is slow

A phone PSI report falls back to the origin, LCP 2500 ms, CLS 0.10 and insufficient INP. A Search Console mobile group lists INP 510 ms. The two results can coexist. Record the PSI pass for the origin, unknown origin INP, and a poor group INP. Do not assign 510 ms to a particular product. Inspect real interactions on representative products and compare with a control. An improved trace tomorrow cannot settle a 28-day field result.

## Only designs exist

The narrow layout hides specifications behind a tab. Specify that essential details must be available without a second request triggered by the tab, the tab must open from a keyboard, and the product route must work when shared. Provide a sample state for sold-out stock and a separate valid item. Ask for the built page or recorded responses for acceptance. No current indexing or speed verdict follows from the design.
