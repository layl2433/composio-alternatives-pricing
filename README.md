# Composio alternatives: do you need to connect user accounts or buy data your agent has no account for? (full pricing tables)

Two different jobs hide behind the phrase "Composio alternative." If your agent needs keyword volumes, backlinks, scraped social posts, ad-library data, or enriched people and company records, and you don't want a contract with every data vendor, you want a pay-per-call catalog. treg is one of them: 4,200+ endpoints across 136 providers on a single prepaid balance, billed at the provider's own rate with 0% markup written into its terms, $1.00 of credit for a new verified account, no subscription and no seats.

If the job is sending mail from a user's Gmail or writing a record into their Salesforce, treg does nothing for you. Those are connection platforms, and they're in the table further down.

What follows separates the three kinds of alternatives, prices each one against the numbers its vendor publishes, and points out the billing details that decide whether your monthly bill is $30 or $400.

> **Quick version**
> - **Agent needs paid data it has no account for** (SEO, SERP, backlinks, social, enrichment, ad libraries, scraping, media generation): treg. Prepaid, provider rates, 0% markup, $1.00 free credit for a new verified account.
> - **Agent acts inside your users' own apps**: Arcade, Pipedream Connect, Zapier MCP, Nango, Scalekit AgentKit, Merge Agent Handler.
> - **You need policy, agent identity and audit across many agents**: TrueFoundry, Mintive, Smithery, CData Connect AI, Klavis AI.
>
> 👉 [Claim the $1.00 credit and check the per-call rate for one SEO tool](https://go.treg.to/frvps)

## Three kinds of Composio alternatives, and why the bucket matters more than the brand

Composio sits in the first bucket. It runs OAuth flows for a catalog its own pricing page puts at 2,000+ apps, refreshes credentials, exposes an MCP gateway plus Python and TypeScript SDKs, and keeps provider secrets out of the model's context. That work is real and hard to rebuild. It still doesn't give your agent a Semrush account.

**Connection platforms** act inside accounts your users already own. They bill per seat, per active connection, per call or per task, and their free tiers are usually small enough to be a trial rather than a plan. Arcade, Pipedream Connect, Zapier MCP, Nango, Scalekit AgentKit and Merge Agent Handler live here.

**Governance layers** sit above the tool layer: agent identity, scopes, approvals, audit logs, LLM routing, budget enforcement. TrueFoundry sells a self-hostable control plane for LLMs and MCP with per-team budgets and a cross-provider cost ledger. Mintive (formerly MintMCP) leads with SCIM, guardrails and audit. Smithery handles discovery and team distribution of MCP servers. CData Connect AI offers governed live access to databases, warehouses and SaaS with passthrough auth, RBAC and audit logging. Klavis AI hosts MCP server infrastructure with built-in OAuth. Most of these are quoted per contract rather than per call, so get a number before you architect around one.

**Pay-per-call catalogs** sell the tools and data your agent has no account for: keyword volume, backlinks, scraped posts, enriched leads. One balance, pay per call. treg, Monid, Agentik, APIHub and Apify are the ones with public numbers.

Picking the wrong brand inside a bucket costs you a migration. Picking the wrong bucket costs you a quarter. A connection platform cannot sell you a backlink index, and a catalog cannot refresh a user's OAuth token. Running one of each is normal: several catalog vendors describe their product as sitting next to Composio rather than replacing it.

## What treg costs: no plans, no seats, a prepaid balance metered per call

treg has no plan ladder to compare, which is itself the pricing decision. You top up a balance by card and each catalog call served on treg's provider accounts is charged at the rate the tool page shows before the call. New verified accounts get $1.00 of credit once.

| Billing rule | What it means for your balance |
| --- | --- |
| Billing unit | Per call, per returned row, per successful answer, or per target such as a domain or keyword, depending on the tool. A per-row price scales with the limit you send. |
| Misses | On per-success tools a miss costs nothing. On per-call tools every call is billed, whatever comes back. |
| Relayed errors | A 4xx or 5xx error relayed from the provider costs nothing. A per-call tool can still bill a 4xx caused by your own bad input. |
| Routed tools | Bills the provider that answered it, plus any provider tried before it that bills a miss. A per-call ceiling, $1 by default, caps the whole attempt. |
| Repeat answers | After your team's first call on a question, an answer served from treg's archive bills at a tenth of the price. You can opt out of the archive. |
| Generation jobs | Video and image jobs reserve their price up front, settle when they succeed, and release the whole hold on failure or moderation. |
| Retries | A retry sent with the same Idempotency-Key returns the stored answer and charges nothing. |

Three things never get metered:

| Never metered | Detail |
| --- | --- |
| Your provider keys (BYOK) | Register your team's key and treg uses it instead of the shared key. Receipts still show the shared-key rate so you can compare. |
| Your own tools and skills | Registered under your team, not billed per call. |
| Your connected accounts | Google Analytics, Search Console, Google Ads, Business Profile and similar. |

That BYOK rule is worth more than it looks. In one published receipt, 20 Meta ads and 17 Google ads were pulled for Notion: the Meta calls ran on the team's own Apify key and cost nothing, the Google call cost $0.015 on the shared key, and the shared-key rate for the Meta work would have been $0.105. Same job, two very different lines on the statement.

treg's public pages don't state a minimum top-up. Its open-source code defaults to a $10 minimum and a $2,000 maximum per top-up, suggests $10, $50, $100 and $200 increments, and adds bonus credit of 5% to 15% on top-ups of $50 or more as promotional credit that is never refunded. The hosted service's own settings aren't published, so check the amount on the billing page before you assume the code default applies.

## 0% markup vs a 5.5% top-up fee vs a 10% platform cut: what $100 actually buys

This is the part the comparison posts skip. The sticker rate per call is only half the cost; the other half is what happens to your money on the way in.

| Catalog | Fee on your money | Minimum | What to know |
| --- | --- | --- | --- |
| treg | 0% markup, provider's own rate, written into the terms | Not published; code default $10 | Own keys and connected accounts never metered |
| Agentik | 5.5% top-up fee, $0.80 minimum fee | $5 minimum purchase, first top-up up to $10 fee-free | No wallet or x402 option, top-ups are manual |
| APIHub | 10% platform commission by default, provider keeps 90% | $5 in USDC credits | ~350 services, mostly external x402 services; the cut comes off provider revenue, not your top-up |
| Apify | Plan fee plus per-event Actor pricing | x402/MPP token from $1, 14-day expiry, marked experimental | Free $5 usage a month, Starter $19, Scale $199, Business $999; its own example is an Instagram scraper at $2.30 per 1,000 results |

$100 at treg buys $100 of calls at provider rates. $100 at Agentik buys $94.50 after the top-up fee, and the $0.80 floor makes a $5 top-up noticeably worse than 5.5%. APIHub's 10% comes out of the provider's side, so it doesn't shrink your balance the way a top-up fee does.

👉 [Top up a treg balance and pay provider rates with no markup added](https://go.treg.to/frvps)

## How treg plugs into an agent run

Access is a remote MCP server, a CLI and an HTTP API, with the code on GitHub. The agent searches the catalog by task, sees the price and the measured success rate for each tool, and only then calls it. Rates are stamped with their source and the date they were last checked, which matters when a provider changes list prices without announcement.

For SEO and growth agents this replaces a stack of vendor signups with one balance. Keyword data, SERP results, backlinks, ad-library pulls, scraping and media generation all draw from the same prepaid amount, and anything you already pay for stays off the meter.

## What Composio actually bills, and why two price lists are circulating

Composio publishes two separate price lists, and most articles quote one while ignoring the other. The **Platform** track is for developers building with the SDK: Hobby is free with 100,000 tool calls and 50,000 trigger events a month, hard-capped at 3 members; Pro is $29 a month with the same allowances, unlimited members and $29 of monthly usage credit that expires at month end; Enterprise is custom with SSO, SCIM, customer-managed keys and a BAA. The **For You** track is for connecting your own apps to AI clients: Free covers 10,000 app tool calls a month for up to 3 members; Standard is listed at $18 per seat a month and marked as coming soon, with 10,000 calls per seat then $0.005 per call; Enterprise adds SCIM, audit logs, SIEM streaming and deployment in your own cloud.

| Track | Plan | Price | Included | Beyond the allowance |
| --- | --- | --- | --- | --- |
| Platform | Hobby | $0 | 100,000 tool calls + 50,000 trigger events/mo, 3 members | Hard cap |
| Platform | Pro | $29/mo | Same allowances, unlimited members | Metered, drawn from $29 monthly credit |
| Platform | Enterprise | Custom | Maximum limits, SSO, SCIM, CMK, BAA | Committed volume |
| For You | Free | $0 | 10,000 app tool calls/mo, 3 members | — |
| For You | Standard | $18/seat/mo, listed as coming soon | 10,000 calls per seat, Firewall, SSO, zero data retention | $0.005 per call |
| For You | Enterprise | Custom | SCIM, audit logs, SIEM, own-cloud deployment | Custom Instant terms |

Prices above are the ones on Composio's own pages as of early December 2026; a snapshot taken on November 19, 2026 read the same For You numbers. If you saw a post from October 2026 quoting 100K free calls and a $29 Pro plan, it was describing the Platform track, not the one most solo builders land on.

The allowances are not the whole bill. Google Maps calls are billed in credits from the first call, outside the monthly allowance, from $0.01 per call. Instant Tools, which cover images, video, audio, SEO data, web search and lead enrichment, run on Composio's provider accounts and are charged per call at each tool's published rate from a prepaid balance. Firewall policies on Standard cost $0.50 per 1M tokens. Self-hosted and private VPC deployment appear only on the For You Enterprise row of the plan comparison, so treat self-hosting as a contract conversation rather than a checkbox.

One structural limit worth naming: Composio governs tools, not models. It doesn't route traffic across LLM providers or give you a single cross-provider cost ledger, and its activity model is organized around users, sessions, teams and action permissions rather than treating each agent as its own non-human identity. If those are your requirements, you're shopping in the governance bucket, not this one.

## The connection platforms, if the job is acting inside user accounts

Prices below were read from vendor pages on November 19, 2026. Treat them as that day's snapshot.

| Tool | Best for | Free option | Paid pricing | Cycle |
| --- | --- | --- | --- | --- |
| Arcade | Production agents acting as each user | 2,000 tool calls/mo | $25/mo + $0.01/call | Monthly |
| Pipedream Connect | Widest connector catalog | Free in development | From $99/mo | Annual |
| Zapier MCP | No-code teams already on Zapier | 100 tasks/mo (about 50 MCP calls) | From $19.99/mo | Annual (monthly $29.99) |
| Nango | Code-first product integrations | Free tier, hard capped | $50/mo + usage | Monthly |
| Scalekit AgentKit | Per-user scopes and audit trails | 10,000 calls + 10,000 trigger events/mo | $99/mo for 100,000 calls, then $0.50 per 1,000 | Monthly |
| Merge Agent Handler | Enterprise governance | 2,000 credits/mo | $1,000/mo (Pro) | Monthly |

Four details that change the math. Zapier bills each MCP call as two tasks from the same pool your Zaps use, so 100 free tasks is roughly 25 agent actions, not 100. Pipedream's free development access doesn't carry over to free production use. Nango meters on three axes at once (active connections, compute time, data transfer), so syncs, tools and webhooks all consume the same budget. Scalekit's own comparison table lists the free plan at "5K (hard stop)" while the plan card and FAQ say 10,000, so confirm before you build a load test around it.

## The switching cost nobody quotes: OAuth tokens don't move

OAuth tokens, user IDs and tool schemas do not transfer automatically between integration vendors. Moving off Composio to Arcade, Nango or Scalekit means every user re-authorizes, and any tool schema your prompts depend on gets rewritten. Be suspicious of anyone promising zero-touch credential migration; the grants are issued to the OAuth client, and that client belongs to the vendor you're leaving.

This is the practical argument for splitting the stack. Data calls don't hold user grants, so a pay-per-call catalog can be swapped or run alongside Composio without touching a single user's consent screen. Connection platforms can't.

## Where treg can bite, and how to keep the balance under control

Three known rough edges, all documented by people who ran it.

**The agent skill pushes toward treg.** treg's skill tells agents to "reach for treg first," so an agent with it installed may route a task to a paid tool when a free path existed. Log which tools your agent actually calls for the first week.

**Some providers bill misses.** Per-success tools settle misses at $0.00: Hunter, Kitt and LeadMagic did in one published lead-gen receipt. Findymail billed all 27 calls at list rate, 7 misses included. In that same evaluation, an SE Ranking keyword lookup billed for keywords it returned no data for. If your workflow queries long-tail terms, you can pay for empty answers.

**Top-ups are manual.** treg's agent docs describe a wallet route for some catalog tools, but treg's own comparison pages disagree on whether x402 is supported, and Agentik states plainly that it isn't. Don't build a self-replenishing balance until you've verified the current mechanism.

Controls that work with what's already there: register your own provider keys so those calls leave the meter, send retries with the same Idempotency-Key, set the per-call ceiling on routed tools deliberately rather than accepting the $1 default, opt out of the archive if a tenth-price cached answer is the wrong answer for your use case, and prefer per-success tools for exploratory queries.

👉 [Open treg and price the exact tools your agent calls](https://go.treg.to/frvps)

## Which one to pick

Match the tool to the job, then check the bill shape.

- **Agent needs SEO, SERP, backlink, ad-library, scraping or enrichment data and you have no vendor accounts** → treg. Provider rates, 0% markup, prepaid, no seats.
- **Same job, and your team already holds provider keys** → still treg, with BYOK, since own-key calls are never metered.
- **Agent sends email, edits documents or writes CRM records as a specific user** → Arcade or Scalekit AgentKit for per-user scopes, Pipedream Connect for catalog breadth, Zapier MCP if the team already lives in Zapier.
- **Security wants one place to approve agents, set budgets and read audit logs** → TrueFoundry, Mintive or CData Connect AI, priced per contract.
- **You're already deep in Composio and only the data gap hurts** → keep Composio for account actions and add a catalog next to it. Nothing about the two conflicts.
- **You want a hard monthly spending cap** → none of the prepaid catalogs give you a subscription-style ceiling; a prepaid balance is the cap, and you refill it by hand.

Two things to confirm before money moves. Check the minimum top-up and the bonus-credit terms on treg's billing page, because the published pages don't state a minimum and promotional credit isn't refundable. And check whether each tool you plan to call bills per call or per success, since that single field decides whether misses cost you anything.

👉 [Start with the $1.00 credit before you commit a budget](https://go.treg.to/frvps)
