# White Label Conversational AI Platform: Which CloseBot Plan Includes White Labeling, What $0.012 per Message Costs at Scale, and How It Compares to Stammer, Ethora and Convocore (Full Plan Table)

CloseBot puts its white label client portal on one plan only: Agency, at $397/mo as last publicly stated, plus $0.012 per message you can re-bill at whatever markup you set. The Business plan at $97/mo ($81/mo billed yearly) includes neither white labeling nor re-billing, and that gap is the most expensive misunderstanding in this category. Agencies selling AI lead qualification and appointment booking into HighLevel or HubSpot should price out the Agency tier; a single business that wants a chatbot on its own site can stay on the free plan and ignore most of this article.

> **Quick pick:** resellers go to the Agency plan ($397/mo plus $0.012 per message). Solo operators go Free (100 AI replies a month) or Business ($97/mo, $81/mo billed yearly). 👉 [Compare CloseBot's current plans](https://closebot.com/plans?fpr=li87)

One warning before the table. CloseBot's own pages don't agree on price. The help docs dated April 2026 list the agency message rate at $0.006; the plans page dated June 2026 says $0.012. A third-party pricing tracker updated in November 2026 quotes $0.012 and $397/mo for Agency, but also lists a $64 "Core" plan with a white label portal included, which contradicts CloseBot's own statement that white labeling sits on the agency plan. Confirm the number on the checkout screen before you build a margin on it.

## CloseBot plans compared

| Plan | Replies, seats and limits | White label and re-billing | Price and billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | 100 AI replies/mo, 1 seat, unlimited agents, connections and uploads | No | $0, then $0.08 per reply past 100 | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | Up to 100,000 AI replies, unlimited team seats, unlimited training uploads, advanced agent actions, 15+ templates | No. Re-billing and white labeling are agency-plan features | $97/mo month to month; $81/mo billed yearly ($970/yr) | [See Business pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | White label client portal, wallet-based re-billing at your markup, 1 user included, $5/mo per additional user | Yes | $397/mo as last publicly stated, plus $0.012 per message | [Open the Agency plan](https://closebot.com/plans?fpr=li87) |
| **Growth** | Custom: HIPAA support, SLAs, quarterly audits, priority uptime | Not stated on the pages captured | Custom quote | [Ask about Growth](https://closebot.com/plans?fpr=li87) |

All paid plans are month to month with a 7-day trial. There are no refunds, so the trial is your only risk buffer.

## Which CloseBot plan actually includes white labeling?

Only Agency. CloseBot's plans page says it plainly: the business plan "doesn't give you a view of setting up re-billing, white labeling, and more that the agency plan offers." The Agency plan carries the white label client portal, and it runs on two wallets. Your clients top up their own wallet, those payments land in your Stripe account, and your wallet pays CloseBot. Whatever markup you configure between those two numbers is your profit. One user is included; additional users cost $5/mo each, and you can mark those up as well.

That structure matters more than the feature list. You are not reselling a seat license, you are reselling message volume with a margin you control, which means your per-client economics depend entirely on the message rate and your own token costs.

## White label covers six surfaces, and a logo is one of them

Most platform pages use "white label" to mean your logo in the corner. Callibre publishes the most complete definition I found, and it works as a checklist regardless of which vendor you buy: custom domain on the client portal, branded dashboard your team builds in, client-facing portal, invoices issued in your name, support tickets routed to your inbox, and notification emails sent from your domain.

Run CloseBot against that list. The client portal is white labeled, and billing runs through your own Stripe account, so items three and four are covered. The plans page and help docs don't describe a custom portal domain, ticket routing to your inbox, or notification emails sent from your domain. Ask support those three questions before you sign, because a client who gets a system email from a domain they don't recognize is a client who starts shopping.

The reverse case is worth knowing too. Stammer's $49 Standard plan states "No White Labeling" directly in its feature list, with white label restricted to Pro and Enterprise. Any platform advertising a white label tier under $50 deserves a check of which plan the branding actually sits on.

## The first-year cost, once you add tokens

The $0.012 message fee is CloseBot's charge, not the total. CloseBot V2 requires your own API keys for OpenAI, Anthropic or another provider, and the docs are explicit that token costs are not covered by the subscription. Your real per-message cost is the platform fee plus whatever the model charges for that conversation.

Message counting has a second wrinkle. One message equals one segment by default, but if you use the Agent Node with unlimited instructions and a large tool set, you are billed token costs instead, and a single message can consume several segments. Long, tool-heavy agents cost more per conversation than the headline rate suggests.

Rough platform-side math, before tokens:

| Messages per month across all clients | CloseBot message cost at $0.012 | Agency base | Subtotal |
| --- | --- | --- | --- |
| 5,000 | $60 | $397 | $457 |
| 20,000 | $240 | $397 | $637 |
| 50,000 | $600 | $397 | $997 |
| 100,000 | $1,200 | $397 | $1,597 |

Add your LLM token spend on top, plus $5/mo for each team member past the first. If you bill clients $0.03 per message, 20,000 messages bring in $600 against $240 of platform cost; at $0.05 you collect $1,000. Tokens come out of that difference, so test your real cost on one client's traffic before you publish a rate card.

The free plan is a bad place to run client volume. Overage there costs $0.08 per reply, roughly seven times the agency rate, which is CloseBot's way of pushing anything with real traffic onto a paid tier. 👉 [Check the current per-message rate before you set your markup](https://closebot.com/plans?fpr=li87)

## How the main alternatives price white label

| Platform | White label tier | Price | Notes |
| --- | --- | --- | --- |
| Stammer.ai | Pro and Enterprise only; Standard says "No White Labeling" | Standard $49/mo: 500 AI replies, 120 voice minutes, $0.01 per extra reply, $0.10 per extra minute. Pro price not published on the page captured | 20% off annual; Pro allows your own OpenAI or Anthropic keys for chat; takes no percentage of what you charge |
| Ethora | Per-site AI Assistant plan is white label; dedicated branded server available | List $49 per client site/mo; reseller $34.30 (1–4 sites), $29.40 (5–9), $24.50 (10+); dedicated server at 50/50 revenue share or from $299/mo | Suggests billing $79–$149 per site; 12-month client attribution; HIPAA and SOC 2 in correctly configured deployments |
| Convocore | White Label $199/mo, or $133/mo billed yearly ($1,596/yr); Elite $349/mo adds SaaS mode | White Label includes 60,000 credits and 20 sub-accounts; Elite adds client self-signup and unlimited seats | Chat runs 100–300 messages per $1; voice is $0.05–$0.10/min for the AI stack plus a 2¢/min markup, with Twilio billed separately |

Two pricing traps show up across this set. The first is the $49 headline: Stammer's $49 excludes white label, Ethora's $49 includes it and drops to $24.50 at ten sites. The second is billing period. Convocore's $199 is the monthly list price and $133 is the annual equivalent; CloseBot's Business plan is $97 monthly against $81 on annual billing. Quoting one against the other without matching the cycle produces a comparison that collapses the moment a reader checks.

## Which tier fits your situation

**One website, no reselling.** Free covers 100 replies a month at no cost. Cross that and Business at $97/mo gives you up to 100,000 replies with no per-message charge inside the limit. The Agency plan would add roughly $300/mo for a portal and re-billing you have no use for.

**An agency with 5 to 50 clients on HighLevel or HubSpot.** Agency. The wallet structure lets each client fund their own usage while you keep the spread, and CloseBot's native CRM integrations are the reason to pick it over a generic chatbot builder.

**Voice agents on the same invoice.** CloseBot's published pricing covers replies, not voice minutes. Stammer bundles 120 voice minutes into its $49 tier with $0.10/min overage, and Convocore prices voice at $0.05–$0.10/min plus a 2¢ markup on top of Twilio. Compare those rate cards against your call volume before assuming one platform handles both channels.

**Clients who sign themselves up.** Convocore's Elite tier at $349/mo exists for that SaaS-style model. No self-signup mode appears in CloseBot's plan descriptions; its portal is agency-managed.

**Healthcare or regulated clients.** CloseBot's Growth plan is the HIPAA route, quoted custom. Ethora offers a dedicated or self-hosted server with a signed BAA on Enterprise.

## Questions that come up before signing

**Can my clients work out which platform runs underneath?** On a properly white-labeled setup, no. Callibre commits to your domain, your dashboard, your portal, your invoices and your ticket routing, and states the platform name doesn't appear on client-facing surfaces. Ethora puts your brand on the widget, the admin panel, the domain and the emails. CloseBot's Agency plan white labels the client portal; confirm the domain, notification emails and invoice branding before you migrate a book of clients.

**If I cancel, do I keep the clients?** Depends on the contract, so read it. Ethora attributes a client to the agency for at least 12 months and routes direct enquiries back to you, with conversation export available at any time. Callibre states its team never contacts your clients during or after cancellation, and that contacts, logs and workflows export cleanly. CloseBot's captured pages don't publish exit terms, and there are no refunds, so get the data-export answer in writing first.

**Do I have to bring my own LLM key?** With CloseBot V2, yes. Budget for provider tokens separately from the $0.012 message fee. Stammer allows your own keys on Pro for chat only; Ethora lets you bring an OpenAI key or run a local model.

**What happens when a client blows past their reply limit?** On Business, there's no per-message fee inside the 100,000-reply ceiling, and wallet-based overage protection can be switched on to keep agents running. On Free, anything past 100 replies bills at $0.08 each.

**Is there a trial?** A free plan plus a 7-day trial on paid tiers. Refunds are not offered, so use the trial to run one real client conversation flow end to end.

## Before you pay

Match the tier to the job: Free or Business if you are the only customer, Agency if you resell, Growth if a client needs HIPAA. Then confirm two numbers on the checkout page, because both move: whether the tier in your cart includes white labeling and re-billing (Business does not), and the current per-message rate plus whether token costs land on you (on V2, they do). Get those two answers and the margin math above holds.

👉 [Start on CloseBot's free plan and run one client through it](https://app.closebot.com/a?fpr=li87) before committing to Agency pricing.
