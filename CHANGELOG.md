# Changelog

## 0.1.0-rc.5

- Separate HTML parsing from script execution when a canonical appears inside `noscript`. Compare node types and trace early changes even when the final HTML looks identical.
- Preserve the document's base URL policy when testing whether a script changed a destination.

## 0.1.0-rc.4

- Distinguish a missing Page from an incomplete response. Confirm original canonical references before blaming a rendered change.
- Show the number of parameter filters, Page availability and response completeness in the shared OpenLinx queries.
- Explain how to replace a manual installation without retaining files from older versions.

## 0.1.0-rc.3

- Compare the HTML each client decoded before attributing missing elements to scripts. Check the position of essential markup in large responses.
- Trace changes to the document base when unchanged links lead to different destinations.

## 0.1.0-rc.2

- Check link destinations when the count stays the same. State the intended search visibility before removing a restriction.

## 0.1.0-rc.1

- Compare the source, fresh mobile and desktop visits, interactions and engine evidence.
- Separate field and lab measurements, device groups and missing metrics.
