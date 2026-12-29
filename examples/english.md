# Example requests for rendering and speed

## The price loads late

> Source HTML, mobile screenshots and a request log are attached. Does a visitor have to expand delivery to get a price?

Locate the triggering request. Check whether each field was already in the document and which controls remain usable.

## The same links lead to different products

> Our crawl shows two links. The browser also shows two, with the same href attributes, but it opens another season. Where do we look first?

Compare the delivered HTML, document base and resolved URLs before and after the season switch. Check the canonical and a working link to help.

## The group is red

> PSI gives the origin a pass. Our mobile Search Console group has INP of 510 ms. Which product is slow?

Explain the two scopes, then define the smallest interaction test for a representative item and a working control.

## A link fails on reload

> Client navigation opens an article, but a fresh visit to that address displays the front page. Write acceptance tests.

Cover direct requests, app navigation, an unknown article and the browser back action. Keep HTTP and visual outcomes separate.
