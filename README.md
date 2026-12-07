# Web Crawler for AI Agents: What Firecrawl Costs per Page, Which Plan Fits, and When Self-Hosting Is Cheaper

Firecrawl's free tier covers 1,000 credits a month with no card, and the paid tiers run from $19/month for Hobby (5,000 credits) to $749/month for Scale (1,000,000 credits), with annual billing taking 16–20% off. The monthly price is the least useful number on the page. What decides your bill is how many credits one page of *your* workload burns: a plain markdown scrape is 1 credit, a JSON extraction is 5, and a browser session is billed by the minute.

Below is every plan on the pricing page, the multipliers that turn a cheap-looking tier expensive, year-one totals on monthly versus annual billing, and the volume where self-hosting an open-source crawler is simply the better call.

## The short answer

> - Testing whether an agent can read the web at all: **Free**, 1,000 credits a month, no card.
> - A prototype or side project under about 5,000 plain pages a month: **Hobby**, $19 monthly or $16/month on annual billing ($192 for the year).
> - A production RAG or agent pipeline near 100,000 pages a month: **Standard**, $99 monthly or $83/month annual ($996 a year), with 25 concurrent requests.
> - Past roughly 220,000 credits a month: **Growth** ($399 monthly, $333 annual) works out cheaper than Standard plus overage credits.

👉 [See the current Firecrawl plans and start on the free tier](https://firecrawl.link/frvps)

## Every Firecrawl plan currently on the pricing page

| Plan | Credits per month | Monthly price | Annual price (per month, billed yearly) | Start |
| --- | --- | --- | --- | --- |
| Free | 1,000 | $0 | — | [Free tier](https://firecrawl.link/frvps) |
| Hobby | 5,000 | $19 | $16 ($192/yr) | [Hobby](https://firecrawl.link/frvps) |
| Standard | 100,000 | $99 | $83 ($996/yr) | [Standard](https://firecrawl.link/frvps) |
| Growth | 500,000 | $399 | $333 ($3,996/yr) | [Growth](https://firecrawl.link/frvps) |
| Scale | 1,000,000 | $749 | $599 ($7,188/yr) | [Scale](https://firecrawl.link/frvps) |
| Enterprise | Custom | Custom | Custom | [Enterprise](https://firecrawl.link/frvps) |

The feature comparison that runs alongside these plans puts the same security items on every tier, Free included: third-party audits of security controls, scheduled penetration testing, two-factor sign-in, signed webhooks so you can prove a payload came from Firecrawl, and the ability to strip personal data out of scrape output. Four things sit behind Enterprise: zero data retention, locking a key to chosen formats and endpoints so no request can override it, IP allowlisting for team keys, and dedicated outbound IPs your own systems can allowlist.

Credits are shared across endpoints. One balance covers scrapes, searches and browser minutes, which is convenient until you realise a search-heavy month eats the same pool as a crawl-heavy one.

## What one credit actually buys

| Operation | Credits | Detail |
| --- | --- | --- |
| Scrape | 1 per page | A page answering 403 or 404 is still returned to you and still costs 1 |
| Crawl | 1 per page | The same per-page options apply to every page crawled |
| Map | 1 per call | URLs only, no content |
| Search | 2 per 10 results | Rounded up per 10, so 11 results bill 4 |
| JSON, question or highlights format | +4 per page | 5 credits for a structured scrape |
| PDF parsing | +1 per PDF page | On top of the page credit |
| PII redaction | +4 per page | Available on all plans, billed per page |
| Prompt-injection check | +4 per page | 5 credits billed if the scrape then fails |
| Interact session | 2 per browser minute code-only, 7 with a prompt | One-minute minimum |
| Enhanced proxy | +0 | Same 1 credit, escalated retries not billed twice |
| Agent | Dynamic | 5 free runs a day |

A scrape that returns no result isn't charged. A scrape that returns an error page is. That distinction matters more than it sounds: if your URL list is full of dead links, a crawl of 10,000 URLs can bill close to 10,000 credits while handing you very little content.

The bigger multiplier is the format. Asking for structured JSON, an LLM answer or highlighted passages adds 4 credits to every page. That is the difference between Hobby buying 5,000 pages and Hobby buying 1,000.

## The real cost per page, and the year-one total

| Plan | Year 1, monthly billing | Year 1, annual billing | Per 1,000 plain pages (annual) | Per 1,000 JSON pages (annual) |
| --- | --- | --- | --- | --- |
| Hobby | $228 | $192 | $3.20 | $16.00 |
| Standard | $1,188 | $996 | $0.83 | $4.15 |
| Growth | $4,788 | $3,996 | $0.67 | $3.33 |
| Scale | $8,988 | $7,188 | $0.60 | $2.99 |

Hobby's per-page price is about 3.8× Standard's. Same endpoints, same features, different volume discount. If you are reasonably sure you will clear 100,000 credits in your first couple of months, paying $19 for Hobby first is money spent twice.

The steps between plans are uneven. Hobby to Standard is 20× the credits for 5.2× the price. Standard to Growth is 5× the credits for 4× the price. Growth to Scale is 2× the credits for 1.9×. There is no $40 or $50 tier, so if your usage lands at 20,000 credits a month, Standard is the only self-serve option above Hobby and you are buying headroom you will grow into rather than usage you need today.

Overage changes the math at the top. Standard's plan block quotes 2,000 extra credits for $5, which is $2.50 per 1,000 credits, or 2.5× what included credits cost on that plan. Buying your way through a spike is fine. Paying that rate every month is not: at 220,000 credits a month you would pay Standard's $99 plus $300 of extra credits, exactly Growth's $399, for two-thirds of Growth's included volume.

👉 [Compare the per-plan prices on the Firecrawl pricing page](https://firecrawl.link/frvps)

## Which plan fits your agent workload

Count your monthly credits before you count pages. Take your page volume, multiply by 5 if you extract structured JSON on every page, add search volume at 2 credits per 10 results, and add browser minutes for anything that needs clicking or form filling.

- **Under 1,000 credits a month.** Stay on Free. It refreshes monthly and needs no card.
- **1,000 to 5,000 credits.** Hobby. At $19 it is cheaper than an hour of your own time debugging a browser pool, and the annual price drops it to $16.
- **5,000 to 100,000 credits.** Standard. The concurrency limit is 25 parallel requests, and jobs beyond it queue rather than fail, which suits batch pipelines more than interactive agents.
- **Above 100,000 credits.** Run the overage arithmetic from the section above. Sustained volume past roughly 220,000 credits means Growth, and past 600,000 means Scale is worth pricing out.

### Who shouldn't buy this

If you already run Playwright or a browser farm and your volume is under about 10,000 pages a month, a hosted crawler is buying you a convenience you have already built. The open-source route costs you licence fees of zero and server time you are paying for anyway.

If the job is a technical SEO audit, meaning status codes, redirect chains, canonicals, hreflang and indexability conflicts, that is a different tool category and a scraping API is the wrong purchase.

If you handle regulated data and need zero data retention, note that ZDR is listed as Enterprise-only on the plan comparison. Self-serve plans don't get it at any price.

## Where the open-source options win

**Crawl4AI** is Apache-2.0 and free to self-host, with a hosted cloud from $10/month and 1,000 free credits monthly. Current release is v0.9.6, published 20 November 2026. One string attached for commercial use: the README requires a badge or text attribution in your project.

**OpenSpider** is Apache-2.0, free, with no URL cap and no licence key. Version 1.0.0 shipped 20 November 2026. It has desktop apps for macOS and Windows; Linux gets the core and CLI only, with no desktop build, no .deb/.rpm and no arm64 release. Its built-in MCP server defaults to read-only tools, and crawled content is treated as untrusted data rather than instructions. On its own benchmark, run on a local synthetic site, it crawled 1,000,000 URLs in 12 minutes 51 seconds at roughly 1,300 URLs/s and a peak of about 1.05 GB of RAM. Real sites are slower once politeness limits and server response times apply.

**OpenCrawl** is MCP-first and currently invite-only, with no public pricing. Worth watching, not worth planning around.

What the paid tiers buy that the free options don't: managed browsers and proxies, one key across scrape, crawl, map, search, interact and agent, and the ability to put the charge on an AWS or Google Cloud bill. On Google Cloud a private offer also draws down your committed spend, which is the kind of thing that decides a purchase inside a large organisation regardless of per-page price.

## Questions that decide the purchase

**Do I have to run my own browser?**
No. Firecrawl runs them. The docs define "concurrent browsers" as how many pages Firecrawl processes for you at once, and jobs beyond your plan's limit wait in a queue until a slot opens.

**What about JS-heavy pages and bot walls?**
Two different meters apply. Ordinary pages go through the 1-credit scrape. Multi-step browser work goes through Interact, at 2 credits per browser minute without a prompt and 7 with one, one-minute minimum. Enhanced proxy, including automatic escalation when a basic request fails, is billed at the same 1 credit. Ask which bucket your specific targets fall into before you size a plan: the gap between 1 credit per page and 7 credits per minute is the largest unknown in any budget built from the pricing page alone.

**What happens when I run out of credits?**
Standard's block lists 2,000 extra credits per $5. Compare that against the next tier's monthly price before you buy a large block, because at sustained volume the upgrade usually wins.

**Are failed requests charged?**
A scrape that returns no result is free. A page that responds 403 or 404 is returned to you as a document and costs 1 credit. If a prompt-injection check runs and the scrape then fails, 5 credits are billed.

**Can my agent call it directly, including over MCP?**
The documented surface is an HTTP API: scrape, crawl, map, search, interact and agent endpoints, all behind one key. The pricing page and billing docs describe that API, not an MCP server. If MCP-native wiring is a hard requirement for your stack, confirm it before you pay rather than assuming it.

**Is there a trial or a refund window?**
The free tier, 1,000 credits a month with no card, is the trial. Annual billing is the discount. Confirm cancellation and refund terms before you take the annual rate, since that is a twelve-month commitment at a lower monthly price.

## Before you pick

Size the plan on credits, not pages. Multiply your monthly page count by 5 if you extract JSON, add search at 2 credits per 10 results, and add browser minutes separately. Then confirm two things with the vendor before you enter a card: whether rendering for your target sites is covered by the 1-credit scrape or lands in Interact minutes, and what the overage rate is on the specific tier you choose, since Standard's quoted $2.50 per 1,000 extra credits is 2.5× its included rate.

If you are below 5,000 credits, start free and move to Hobby when the balance runs dry. If you are building a pipeline that will clear 100,000 credits, skip Hobby entirely and take Standard on annual billing.

👉 [Pick the tier that matches your monthly credit count](https://firecrawl.link/frvps)
