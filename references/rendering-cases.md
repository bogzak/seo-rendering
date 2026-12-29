# Worked decisions

## An offer appears only after opening delivery terms

The owner wants the product page to appear in search. The response has a robots noindex, a closed details element containing the delivery terms, and no price or sizes link. The app removes the tag. A desktop visit automatically loads both fields. At 390 px they appear only after a request triggered by opening the delivery panel.

- The delivery terms already exist. Keep the working disclosure and verify its keyboard control.
- The frontend owner should provide the approved price and an ordinary sizes link without depending on that action. Compare the same variant on direct visits and during initialization. Verify that changing the variant still updates price and size choices.
- The template owner should remove the unintended source block. Capture final headers, raw tags and the DOM again. Check the browser and each relevant engine separately. Keep intentionally private URLs protected.

## Two links before and after the page loads

The HTML links to `/fixed` and `/old` and declares `/list` as canonical. After the load event, the two links lead to `/fixed` and `/new`. The app adds a second canonical pointing to `/other`. A third link to `/page-2` appears only after pressing a button.

Compare destinations and declarations at each stage. The unchanged count hides a different product. Confirm the intended product with its ID, then test direct access to it and the next page. If both must be discoverable without interaction, verify both routes in a fresh session before clicking. Retain the working link to `/fixed` and check for a single intended canonical. The browser test alone cannot identify the URL chosen by a search engine.

## A link copied from the application loses the item

Selecting a chair updates the address to `/items/41`. A clean visit redirects to the catalog, and an unknown item returns a blank 200. Give the router owner two controls. A valid deep link must resolve its intended object on first load, refresh and back navigation. An invalid item should return the intended missing-item state and appropriate HTTP response. Test server rewrites apart from transitions inside the app. A working click does not establish a working entry URL.

## The report says good but interaction is slow

A phone PSI report falls back to the origin, LCP 2500 ms, CLS 0.10 and insufficient INP. A Search Console mobile group lists INP 510 ms. The two results can coexist. Record the PSI pass for the origin, unknown origin INP, and a poor group INP. Do not assign 510 ms to a particular product. Inspect real interactions on representative products and compare with a control. An improved trace tomorrow cannot settle a 28-day field result.

## Only designs exist

The narrow layout hides specifications behind a tab. Specify that essential details must be available without a second request triggered by the tab, the tab must open from a keyboard, and the product route must work when shared. Provide a sample state for sold-out stock and a separate valid item. Ask for the built page or recorded responses for acceptance. No current indexing or speed verdict follows from the design.
