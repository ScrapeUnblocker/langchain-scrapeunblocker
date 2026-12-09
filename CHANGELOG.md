# Changelog

## 0.3.0

- `ScrapeUnblockerGoogleSearch` takes an optional `language` (default `None`): the language of the Google interface, as a language code such as `de`, `fr`, `pt-BR` or `zh-TW` (Google's `hl`). English when omitted. Google ranks by it too, so `language="de"` with `proxy_country="DE"` returns what a German user sees. Sent to the API only when set; a value that is not a language code makes the API answer 422.
- The artifact (the full results page) also carries the page's short videos, images, discussions, related websites, hotels and sponsored products, and the `language` used; the docs list them.
- Needs `scrapeunblocker>=0.26.0`, the SDK version whose `serp()` takes `language`.

## 0.2.1

- `ScrapeUnblockerSearchAndRead` no longer reads a result whose page Google had not given out yet. Until Google releases a result's link, the API has only the site's home page as its `url` (the breadcrumb `displayedUrl` still names the deeper page), so the tool read the site's home page under the result's title. Such a result is now passed over for the next one and listed under Other results.
- `ScrapeUnblockerGoogleSearch` without `full_urls` adds a note saying how many organic results have only the site's home page as their URL.

## 0.2.0

- `ScrapeUnblockerGoogleSearch` takes an optional `full_urls` (default `False`): wait until Google gives out every result's real URL. Google releases a results page's links a few at a time, the last ones up to about 40 seconds after the search. Without it the search returns sooner, and a result whose link has not come yet has the site's home page as its `url` (or a Google redirect link when Google shows no site). With it, the search takes up to about 40 seconds longer. Billed the same. The model is told to set it when it needs the exact URL of every result, e.g. to cite or open them.
- Needs `scrapeunblocker>=0.19.0`, the SDK version whose `serp()` takes `full_urls`.

## 0.1.0

First release: `ScrapeUnblockerMarkdown`, `ScrapeUnblockerSearchAndRead`, `ScrapeUnblockerGoogleSearch`, `ScrapeUnblockerParsedData`, `ScrapeUnblockerListPlugins`, `ScrapeUnblockerRunPlugin` and `ScrapeUnblockerToolkit`, sync and async, passing LangChain's standard tool tests.
