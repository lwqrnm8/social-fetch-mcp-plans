# Social Fetch MCP review: what a lookup really costs, why the full tool list floods your context, and which plan is enough (all plans compared)

Social Fetch runs a hosted remote MCP server at `https://api.socialfetch.dev/mcp` that you attach to Claude, ChatGPT or Cursor with an OAuth sign-in, and a completed standard lookup bills 1 credit. New accounts get 100 free credits with no card, enough to pull real JSON from a handful of endpoints and see whether the shape suits your agent. Two details decide whether the bill stays predictable: a `not_found` or `private` result still bills as a finished lookup, and the unscoped server pushes every tool description into your model's context window.

Prices here come from third-party write-ups checked on 22 November and 2 December 2026. The vendor's own pricing page could not be fetched for this review, so treat the numbers as recent rather than live, and confirm at checkout.

> **Quick pick:** buy the $14 pack (1,000 credits) if you're testing, and move to Starter at $29/month for 18,000 credits once lookups run daily. The entry pack works out at $14 per 1,000 credits against roughly $1.61 per 1,000 on Starter, so the pack is a testing tool, not a volume plan.
> 👉 [Start with 100 free credits and inspect the JSON before paying](https://socialfetch.dev/r/cash20)

## Every Social Fetch plan, and who each one fits

There are six ways to pay: a one-time free allowance, non-expiring credit packs, and four monthly tiers. Monitors (saved checks that keep running) scale with the plan, and every tier bills the same per-lookup rates.

| Plan | Credits and seats | Price and billing | Fits | Link |
| --- | --- | --- | --- | --- |
| Free | 100 credits, one time, no card | $0 | Checking response shape on one or two endpoints | [Claim the free credits](https://socialfetch.dev/r/cash20) |
| Credit packs | 1,000 credits for $14 up to 230,000 for $379; a $59 pay-as-you-go pack sits mid-range; credits don't expire | One-time | Bursty projects and volume tests without a subscription | [Buy a credit pack](https://socialfetch.dev/r/cash20) |
| Starter | 18,000 credits/month, 25 monitors, 1 seat | $29/month | A single developer running daily lookups | [Start on Starter](https://socialfetch.dev/r/cash20) |
| Growth | 50,000 credits/month, 100 monitors, 5 seats | $79/month | A small team sharing one balance | [Look at Growth](https://socialfetch.dev/r/cash20) |
| Scale | 150,000 credits/month, 250 monitors, 25 seats | $225/month, priority and Slack support | Agencies and products with steady daily volume | [Choose Scale](https://socialfetch.dev/r/cash20) |
| Pro | 750,000 credits/month, custom endpoints, invoicing | from $999/month | Procurement, very high volume | [Ask about Pro](https://socialfetch.dev/r/cash20) |

Subscriptions are described as carrying a 30-day money-back guarantee, with conditions attached that the third-party write-ups don't spell out. Infrastructure failures aren't charged on any plan.

## What the MCP server actually hands your agent

Tools map onto the REST routes: profile lookups, post and comment lists, search, metrics, video transcripts, per platform. Alongside those sit four utility tools that cost nothing to call (`auth_whoami`, `billing_balance_get`, `docs_search`, `docs_read`), a natural-language router called `nl_ask_post`, and `saved_queries_run`, which fires a stored query immediately instead of waiting for its schedule and bills at that query's normal search cost, capped.

Every response uses the same envelope, `{ data, meta }`. Inside `meta` you get `lookupStatus` (`found`, `not_found`, or a retryable error), `meta.creditsCharged` for that specific call, and a request ID you can hand to support. One response shape across platforms is the main draw for agent work: your parser doesn't branch per network, though field names still differ in places (more on that below).

What you're paying for is maintained scrapers and normalized JSON. The MCP layer is how an agent reaches them; the vendor describes the product as a data-access tool rather than an AI model, and puts responsibility for platform terms and lawful use on the buyer.

## The context-window problem, and the fix most reviews skip

Tool descriptions consume context. A server that exposes every endpoint on 80-plus platforms spends a large slice of your model's attention on tool schemas before you've asked a single question, which is exactly the failure mode people hit when they connect a broad API to Claude or Cursor and find the agent forgetful or slow to choose.

Social Fetch lets you scope the tool list by URL:

- `?platforms=linkedin` exposes only LinkedIn tools; `?platforms=twitter,tiktok` combines prefixes.
- `?tools=` names a single tool.
- `?preset=starter` returns TikTok, Instagram, YouTube, X, Reddit and LinkedIn; `leads`, `creators` and `transcripts` are role-shaped presets.

Every scoped list still includes `auth_whoami`, `billing_balance_get`, `docs_search`, `docs_read` and `nl_ask_post`, so billing and docs stay reachable. A tool that isn't listed still works if your agent calls it by name.

The connection order matters. Install with the plain address first, because the one-click installs and the OAuth flow use it, then point your app at the scoped URL. Doing it the other way round tends to break the sign-in step.

## Connecting it to Claude, Claude Code, or anything else

In Claude on the web, desktop or mobile: Settings → Connectors → add a custom connector, paste the address, leave Advanced settings empty, sign in and click Allow access. A connector added on claude.ai syncs to Claude Desktop and mobile, so you configure it once.

In Claude Code, add the server, then run `/mcp` to complete the login. Adding `--scope user` makes it available across all projects instead of the current one.

Most clients trigger the OAuth prompt on their own. When one doesn't, create a key on the API Keys page, store it in an environment variable such as `SOCIALFETCH_API_KEY`, and send it as an `x-api-key` header. That same key covers headless setups where no browser is available.

There's a second, account-free route for agents that pay per call: `https://api.socialfetch.dev/x402/mcp` settles each tool call in USDC on Base through x402. Account-bound tools (`auth_whoami`, `billing_balance_get`, `nl_ask_post`, monitors, webhooks) still need OAuth or an API key, so x402 suits stateless lookups rather than a full workflow.

## Billing, line by line: where credits actually go

A completed standard lookup costs 1 credit. Heavier routes cost more, and LinkedIn profiles are the named example at 3 credits. Each response reports its own charge, so you can audit a session without guessing.

Free to call: `docs_search`, `docs_read`, `auth_whoami`, `billing_balance_get`. The routing step inside `nl_ask_post` is also free, but whichever query it selects bills at that operation's normal rate, which means a vague natural-language request can land on an expensive route. Watch the first few.

The billing rule that surprises people: `not_found` and `private` are treated as finished lookups and consume normal credits. If your agent probes handles speculatively, half of them may miss, and misses still cost. Validation errors and infrastructure failures (`lookup_failed`, a 503) aren't charged, and a failed call returns `isError: true` with an error code.

Now the per-lookup math, which is where plan choice actually gets decided:

- Entry pack: $14 for 1,000 credits, or **$0.014 per lookup**.
- Starter: $29 for 18,000 credits, about **$0.0016 per lookup** ($1.61 per 1,000).
- The largest packs land near $1.65 per 1,000, roughly level with Starter, and an annual Scale commitment is reported around $1.35 per 1,000.

The gap sits at the bottom of the range, not across it. Buying the $14 pack repeatedly is the expensive way to run volume, while the big packs and subscriptions converge on similar unit pricing. The crossover is simple arithmetic: 2,000 lookups at entry-pack rates cost about $28, which is Starter money for 18,000 credits. Anyone who expects to burn more than roughly 2,000 credits a month should be on Starter rather than packs.

Empty hits change the estimate. Budget for a miss rate, especially on user-generated handles, and your real cost per useful record is credits charged divided by records found, not the sticker rate.

👉 [Put $14 in and measure your own miss rate against real endpoints](https://socialfetch.dev/r/cash20)

## Where Social Fetch doesn't fit

Public data only. Anything behind a login is out of scope, and the platform-terms question is yours to answer, not the vendor's.

No contract SLA appears in the materials available, so production uptime guarantees aren't part of the deal at these prices.

Field naming is not fully uniform. A YouTube channel returns `metrics.subscribers` rather than `followers`, and X returns `tweets` where TikTok returns `posts`. One envelope, yes; one vocabulary, not quite. Write the adapter.

No derived metrics. You get raw counts, not precomputed engagement rate or reach estimates, so anything you'd present to a client needs your own formula on top.

LinkedIn is the slowest platform in the set and the priciest per call at 3 credits, which makes broad LinkedIn sweeps the worst value on the menu.

Two practical annoyances: the OpenAPI spec runs to 56.4 MB, too large to drop into Swagger or an LLM tool without trimming, and the free-credit signup sits behind Cloudflare Turnstile, which can block automated signups.

The vendor's own guidance on where MCP belongs is worth repeating: use it while building, let the agent inspect real JSON, try `nl_ask_post`, then pin the typed tool it found. For headless cron jobs and production pipelines, REST or the TypeScript SDK is simpler at identical billing. MCP supplies live tools, the Agent Skill supplies standing instructions about which routes exist, and Cursor and Claude users often run both.

Independent feedback is thin. The third-party review page checked for this article had no user reviews posted, and the Capterra listing shows provider-verified feature data without review text in what was visible. The vendor's own "best social media MCP servers" article opens by disclosing that Social Fetch is its product, so its ranking of itself shouldn't be read as neutral. Nothing here is based on a long-term user report because none was available.

## Alternatives, by fit rather than by hype

**Apify's MCP server** exposes its Actor marketplace as discoverable tools your agent can find and run, hosted or locally over stdio. Coverage, output shape and price depend entirely on the Actor chosen, and full-permission Actors are excluded from MCP search and execution for safety. Plans start at $19/month plus usage with $5/month of usage included; the pricing page example for an Instagram scraper is $2.30 per 1,000 results. Good when your needs are custom or niche and you don't mind per-Actor schemas.

**Bright Data's MCP server** targets public posts, comments, profiles, engagement and trends, and states it never logs in or collects private data. It installs hosted or locally, and its scraper catalogue names Facebook, Instagram, TikTok, X, LinkedIn, YouTube, Reddit, Pinterest, Snapchat, Quora and Vimeo. Pricing starts at $1.50 per 1,000 records with 5,000 free records a month. In AIMultiple's October 2026 benchmark it hit 98.9% success across 6,500 pages at about 58 seconds per page. The right pick when procurement wants a compliance story and volume is high.

**Community servers on Glama** cover a lot of the social category, most built for one platform or one job, and many of them are publishing or scheduling tools rather than data lookups. Hosting, auth and maintenance vary per server and need checking individually.

**Publer** connects to your own accounts to create, schedule and analyze posts. Useful if the job is publishing, irrelevant if you need public data.

Proxy-first options (Decodo, Oxylabs, ScraperAPI) also ship MCP servers, but their strength is unblocking and raw fetching. Oxylabs' product page names Google, Amazon and Walmart as targets rather than social networks, so verify social coverage before committing.

## Picking a plan by volume

Under about 2,000 credits total, testing an idea or one integration: the $14 pack. You keep the credits indefinitely and skip a subscription.

Daily lookups from one developer, or an agent running on a schedule: Starter at $29/month for 18,000 credits. Empty hits and 3-credit LinkedIn calls eat into that faster than the headline number suggests, so check `meta.creditsCharged` totals after a week.

Two to five people sharing a balance and 100 monitors: Growth at $79. Beyond that, Scale at $225 for 25 seats, and Pro from $999 when you need custom endpoints and invoicing.

Before you pay, confirm two things with support. The refund is described as a 30-day conditional guarantee, and the conditions aren't public in the write-ups available. Credit packs are described as non-expiring; whether unused monthly credits roll over on Starter, Growth or Scale isn't stated anywhere I could verify, and that answer changes the value of a quiet month.

👉 [Open an account with 100 free credits, then size the plan against your own lookup count](https://socialfetch.dev/r/cash20)
