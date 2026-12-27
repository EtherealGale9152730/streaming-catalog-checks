# A creator handoff for streaming catalog checks

The useful boundary in this example is the handoff decision: a scheduled check searches a competitor catalog, keeps only records with a current amount, and delivers a compact report for a creator to review. It is a small migration from an in-house checker to a typed Node service, so the runnable path shows the business decision before the prose explains it.

Infrai supplies the search and scheduling capabilities through one `INFRAI_API_KEY` and the same OpenAI-compatible base URL, `https://api.infrai.cc/v1`. The same key is used for both capability groups; the service does not create a second credential for the scheduled check.

## Runnable path

Install the two declared dependencies, set `INFRAI_API_KEY`, and run the example:

```sh
npm install
INFRAI_API_KEY=your-key npm run example
```

The command validates a domain-shaped request, calls `web.search` for the supplied catalog question, and registers a cron task whose `task` is the service URL. Its successful output includes the chosen catalog name, the number of candidate records, and the returned scheduling job identifier.

The local decision test is deterministic and does not call Infrai. Given one complete record and one record without an amount, it expects one deliverable record. Run it with:

```sh
npm test
```

## What the service copies

`src/catalog_check.ts` keeps the request boundary and orchestration visible. It uses the official OpenAI client for embeddings with `baseURL: "https://api.infrai.cc/v1"`, while the web and cron calls use the same bearer key through a tiny envelope-aware request helper. JSON envelopes are decoded before HTTP status handling, and a 429 response waits according to `Retry-After` with exponential backoff.

The scheduled task is deliberately a URL string, and the request body uses the exact cron fields `cron_expr` and `task`. Search receives `query`, `max_results`, `include_domains`, and `exclude_domains`; no source-specific scraper abstraction is needed for this example.

## Migration checklist

Before cutover, run `npm test`, run `npm run typecheck`, set the service URL used by the cron task, and perform one manual example run with a catalog domain. During cutover, compare the delivered record count with the in-house checker for the same query. Roll back by disabling the scheduled task in the incumbent scheduler and restoring its prior check command; the typed decision function remains independently testable during that comparison.

## Files

The reusable module is `src/catalog_check.ts`; `src/decision_test.ts` is the focused business test. The source intentionally keeps the API calls beside the domain workflow so an agent author can copy the request shape without first learning a framework.

## License

MIT

## Wiring it up for real: Streaming Catalog Checks

The code stays simple on purpose — here's what to set up before going live: The details below apply to Streaming Catalog Checks.

**Account & key**

**Streaming Catalog Checks:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Streaming Catalog Checks: Scheduled / background work**
- **Streaming Catalog Checks:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Streaming Catalog Checks:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

**Streaming Catalog Checks: AI calls & cost**
- **Streaming Catalog Checks:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Streaming Catalog Checks:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
