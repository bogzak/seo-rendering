# Field evidence and reproducible performance checks

For each claim specify URL or group, template, exact device segment, country if available, collection dates, source, release, percentile, units and sample coverage. Note whether the value concerns an exact page, a group of similar URLs, an origin or your own cohort. Pin the displayed unit even when the report starts with a single URL.

## Read the report first

- [PageSpeed Insights field data](https://developer.chrome.com/docs/crux/guides/pagespeed-insights) can fall back to the origin. Its CrUX window covers the previous 28 days. Keep Lighthouse diagnostics separate. A single Lighthouse run cannot measure a field distribution. [Total Blocking Time](https://web.dev/articles/tbt) is a lab clue. Do not relabel it as INP.
- [Search Console](https://support.google.com/webmasters/answer/9205520?hl=en) reports groups by device. With sufficient LCP and CLS data, the worst reported metric determines group status. A sample URL is a lead. Group status does not establish a measurement for each URL. An omitted group may lack sufficient data.
- For site instrumentation verify how visits, page lifecycle, interactions and missing values were collected. Obtain percentiles from the underlying distribution for each comparable cohort. Never average daily p75s or pool page percentiles by weighting traffic. Record exclusions and limited samples. A visit with [no qualifying interaction](https://web.dev/articles/inp) cannot supply a zero INP.

Apply [the documented cutoffs](https://web.dev/articles/defining-core-web-vitals-thresholds) to field p75 for the same scope. Use raw precision if supplied. At a rounded boundary preserve any status actually reported.

| Metric | Good | Needs improvement | Poor |
|---|---:|---:|---:|
| LCP, ms | ≤ 2500 | > 2500 to 4000 | > 4000 |
| INP, ms | ≤ 200 | > 200 to 500 | > 500 |
| CLS, unitless | ≤ 0.10 | > 0.10 to 0.25 | > 0.25 |

For a complete three-metric assessment check [all three p75s](https://web.dev/articles/vitals) per device. Preserve the [PageSpeed Insights exception](https://developers.google.com/speed/docs/insights/v5/about). With insufficient INP, PSI can show a pass when LCP and CLS are both good. Keep INP unknown. Missing LCP or CLS prevents this assessment. A blank column in someone else's export does not prove that PSI applied the exception.

## Isolate the slow step

Choose a bad cohort, a comparable healthy control and one high-value route. Match viewport, CPU, network, location, consent, cache state, variant and browser. Repeat the same load and interactions on each build. Compare a representative trace and spread. Verify the proposed cause by changing one dependency in a safe test environment.

| Symptom | Evidence to inspect | Example acceptance |
|---|---|---|
| [LCP](https://web.dev/articles/optimize-lcp) | Identify the actual largest painted element for this viewport. Separate response delay, resource discovery, transfer and render delay. For text check blocking fonts, CSS and client initialization | The intended hero starts loading earlier without starving other critical resources. Verify the actual element still paints sooner. A smaller file can leave a late script as the limiting step |
| [INP](https://web.dev/articles/optimize-inp) | Identify the interaction, input delay, callback processing and delay until the next paint. Inspect main-thread tasks and layout. Record asynchronous completion separately | The filter responds promptly and announces progress while the correct results finish loading. Retest repeated use, keyboard and touch |
| [CLS](https://web.dev/articles/optimize-cls) | Inspect unexpected shift events, including after load. Find what changed above the moved element. Check eligibility after recent input and the affected session window | Reserving space for the actual media or banner removes the unexpected shift without covering a control. Retest delayed content and consent choices |

Report the immediate browser outcome separately from the next comparable field window. If windows overlap a deployment, show the overlap and keep the field result pending until enough post-change observations exist. Do not infer the cause of a traffic drop from a metric crossing a cutoff. [Google](https://developers.google.com/search/docs/appearance/page-experience) uses Web Vitals among many considerations. For [Yandex](https://yandex.ru/support/webmaster/ru/yandex-indexing/page-speed) use its own guidance and the observed visitor impact. Do not transfer a Google group status into a Yandex ranking claim.
