# Base44 alternatives: what code export really costs, which free plans allow private apps, and where Bolt's 1M free tokens fit

Base44's cheapest paid plan is $16 a month billed yearly, but pulling your code out starts two tiers higher, at Builder, $40 a month billed yearly or $480 paid up front. Bolt.new lets you export from the free plan, which comes with 1M tokens a month and a 300,000-token daily cap, and Pro is $25 a month for 10M tokens. If code ownership and credit burn are why you are shopping, Bolt is the shortest path out; the rest of this page covers what that costs, what Bolt does badly, and which alternatives fit the cases it does not cover.

> **Most readers:** rebuild on Bolt's free plan first (1M tokens a month, no card), then move to Pro at $25 a month when you need a custom domain, private sharing and no daily cap. Bolt Pro costs $300 a year at the monthly rate. Staying on Base44 to unlock GitHub sync costs $480 a year.
> 👉 [Start on Bolt's free plan and see the token tiers](https://bolt.cello.so/1jCAVtlxjfe)

## Bolt's plans, including the free tier

| Plan | Tokens | Price | What changes | Get it |
| --- | --- | --- | --- | --- |
| Free | 1M/month, 300K/day, no rollover | $0 | Public and private projects, up to 3 collaborators, "Made in Bolt" badge, 10GB bandwidth and 333,333 requests a month with a hard cap | [ Free plan](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro | From 10M/month, rollover, no daily limit | From $25/month | Custom domains, badge removed, private sharing, 100MB uploads, connectors and MCPs, unlimited collaborators, 30GB and 1M requests a month | [ Pro plan](https://bolt.cello.so/1jCAVtlxjfe) |
| Teams | From 10M per member | $30 per member/month | Central billing, admin controls, org-wide sharing, private npm registries, SSO, priority support | [ Teams plan](https://bolt.cello.so/1jCAVtlxjfe) |
| Enterprise | Custom | Custom | Audit logs, advanced security reviews, dedicated infrastructure, data governance, 24/7 support | [ Enterprise](https://bolt.cello.so/1jCAVtlxjfe) |

Pro is not a single price point. Bolt uses a slider with larger token tiers, and its billing help cites $50 a month for 26M tokens and $100 a month for 55M tokens as examples. Bolt sells monthly and yearly plans; the yearly toggle on its pricing page lowers the effective monthly rate for Pro and Teams. SSO arrives on Teams, while audit logs stay on Enterprise.

## Why people leave Base44

The complaints that show up repeatedly are about cost per change, not about output quality.

Fixes that used to be cheap now take **2 to 5 credits each**, according to users on the Base44 subreddit. When the AI stops halfway through a request, pressing "Continue" costs another credit. Credits also drain from things you would not call a build: backend function runs consume them, and one user's school app with a built-in AI assistant burned 52 of its 100 free integration credits in a single day.

Platform bugs get billed to you. One user reported spending about 50 credits on each of two issues that turned out to be Base44 bugs, then getting 35 of roughly 100 credits back after asking for a refund. Others have asked for a way to buy extra credits instead of waiting for the monthly reset; Base44's docs mention top-ups, but the pricing page still routes you to a plan upgrade.

Three structural limits matter more than the credit math:

- **Free plan apps must be public.** Private apps need a paid plan, and the free tier stops at 25 message credits and 100 integration credits a month.
- **Code export starts at Builder.** You can edit code inside Base44 from Starter, but GitHub sync and ZIP download require Builder or higher, which is $480 a year billed yearly.
- **The mobile build is a web view.** Base44 can generate App Store and Google Play files, but they wrap your published web app; Face ID and fingerprint login, background location and passkeys are not supported, and downloading those files also needs Builder.

Hosting is single-page only with no server-side rendering. SCIM and audit logs sit in a custom-quoted Enterprise plan, and governance only covers apps built and hosted on Base44, not apps your staff build in Claude Code or Cursor. On G2, Base44 sits at 3.8 out of 5 across 4 reviews.

## What Bolt actually gives you

Bolt is a browser-based builder from StackBlitz that turns a prompt into a hosted full-stack JavaScript app, with Bolt Database or Supabase as the backend. It opens existing GitHub repos and pushes changes back, and it produces Expo prototypes when you ask for mobile.

The free tier is unusually generous for a tool that also lets you leave. 1M tokens a month, capped at 300,000 a day, no card, and code export through GitHub or download on every plan, including Free. In a head-to-head build test, Bolt produced a working first version in about 3 minutes for roughly 100K tokens with zero fix prompts, against Base44's roughly 4 minutes and 1 message credit. At 100K tokens a first draft, the free monthly allowance covers about ten builds from scratch.

The free plan is also less restrictive than most comparison posts claim: it includes both public and private projects. What it does not include is private sharing, custom domains, the removal of the "Made in Bolt" badge, or access to the newest models.

Where Bolt is weaker, in ways that affect real projects:

- **Stripe support is in private beta.** If checkout on day one is the whole point of the app, plan around it.
- **Mobile is Expo prototypes, not native.** Face ID, background location and passkeys are out, same as Base44.
- **Free hosting has a hard wall.** 10GB of bandwidth and 333,333 requests a month, and the site goes offline for the rest of the month if you cross it. Hosting limits apply to the whole account, not per project.
- **Token accounting has rules worth reading.** On paid plans unused tokens roll over for two months and the oldest are spent first. Token reloads are limited to the highest monthly Pro tier or an annual Pro plan. Cancelling ends access to all allocated tokens at the end of the billing cycle, and downgrading an annual plan waits until the next renewal.

👉 [Compare Bolt's Pro token tiers before you commit](https://bolt.cello.so/1jCAVtlxjfe)

One more detail that decides a lot of switches: using a Supabase database requires Pro or Teams. Bolt Database has no cap on the free plan.

## The real annual cost of switching

Numbers, not positioning.

| Path | What you pay in year one | What you get |
| --- | --- | --- |
| Base44 Starter, yearly | $192 | Code editing inside Base44, no GitHub sync, no ZIP, public apps only |
| Base44 Builder, yearly | $480 | GitHub sync and ZIP download, private apps, mobile file downloads |
| Bolt Free | $0 | 1M tokens a month, code export, public and private projects, badge and no custom domain |
| Bolt Pro, monthly | $300 | 10M+ tokens, custom domain, private sharing, 30GB hosting |
| Lovable Pro, yearly | $252 | 100 credits a month, Git sync on free, ZIP on paid |

Bolt Pro at $300 a year undercuts Base44 Builder by $180 and includes code export, which Base44 charges $480 for. Lovable's yearly Pro rate is the cheapest of the three paid options, and Lovable is the closest like-for-like replacement if you liked Base44's chat-first workflow.

The arithmetic changes with usage. A single Bolt build consumes roughly 100K tokens, so 10M tokens is around 100 first drafts or a mix of drafts and fixes. Base44's credit system is harder to forecast because fixes, "Continue" clicks and backend function runs all draw from the same pools.

## The two thresholds that decide most switches

Code export and private apps are where the plans actually diverge.

| Tool | Cheapest way to get code out | Private apps on the free plan |
| --- | --- | --- |
| Base44 | Builder, $40/month billed yearly ($480/year) | No, free apps must be public |
| Bolt | Free, on every plan | Yes, but private sharing needs Pro |
| Lovable | Git sync on Free, ZIP on paid | Yes |
| Softr | No code export | Yes, logins and private apps included |
| Bubble | No code export | No, free is build-only, no publishing |

If "can I take the code with me" is the question that brought you here, Bolt answers it at $0 and Lovable answers it at $0 for Git sync. Base44 answers it at $480 a year.

## The other alternatives, priced

| Tool | Starting paid price | Good at, or limited by |
| --- | --- | --- |
| Lovable | Pro $25/month ($21 billed yearly), Business from $50/month | Polished React front ends, Supabase backend, private apps on free; one credit pool pays for builds, Lovable Cloud and running app AI calls, with credit packs scaling to $2,250/month on Pro |
| Replit | Core $20/month ($18 billed yearly, up to 5 builders), Pro $100/month | Native iOS and Android, built-in PostgreSQL, Stripe on paid plans, a full IDE around the agent |
| Softr | Basic $19/month billed yearly | Business apps with logins and permissions, SOC 2 Type II, data hosted in Germany; manual edits never spend AI credits; no code export |
| Bubble | Starter $32/month billed yearly, web only | Visual logic and data control; free plan cannot publish; no code export |
| v0 by Vercel | Plus $30/user/month | Next.js projects, GitHub integration, deployment on Vercel; free tier is $5 in credits with a daily message limit |
| Glide | Basic $25/month | Apps built from spreadsheets and Airtable; free plan is drafts only |
| Emergent | Standard $20/month ($17 billed yearly) | Tests front end and back end before calling an app done, GitHub push on paid, Expo with store submission, built-in MongoDB |
| FlutterFlow | Basic $39/month | True native iOS and Android; export is paid only |
| Zite | Pro $20/month billed yearly | Small internal tools, 50 free credits a month, unlimited users, invite-only private apps on free |

Replit and Emergent are the two to look at if store submission is the goal. G2 puts Replit around 4.4 stars across 421+ reviews and Lovable around 4.6.

## Who should not pick Bolt

A few requirements rule Bolt out, and it is cheaper to learn that now.

**You need real native mobile.** Face ID, background location and passkeys need a native build. Replit, Emergent and Rork produce native iOS and Android; Bolt's Expo output is a prototype.

**You need field-level permissions and audit trails.** Pave starts at $20 a month with field-level permissions, role-based testing, a draft-to-publish gate and 350+ connectors; Retool runs $10 per builder plus $5 per internal user a month billed yearly and has been the internal-tools incumbent since 2017. Bolt's audit logs require an Enterprise quote.

**You want to wire logic visually rather than by chat.** Bubble's editor gives you that, at $32 a month billed yearly, with no code export.

**You need payments on launch day.** Bolt's Stripe integration is in private beta. Base44, Lovable and Replit have live payment paths today.

## FAQ

**Can I use Bolt's free plan for a commercial project?**
Yes. Projects are yours and export works on every plan. The published site carries a "Made in Bolt" badge, custom domains are Pro-only, and free hosting is capped at 10GB and 333,333 requests a month. SOC 2, GDPR and ISO 27001 apply across all plans, including Free.

**Can I download the code without paying?**
Yes. GitHub integration and project download are available on the free plan, which is the clearest difference from Base44's Builder requirement.

**What happens when tokens run out?**
Your daily bar refreshes each day and your monthly bar resets on the 1st. On paid plans unused tokens roll over for two months, but rollover is not available on Free. Bolt describes upgrading as the most cost-effective option; token reloads are restricted to the highest monthly Pro tier or an annual Pro plan.

**Are Bolt subscriptions refundable?**
Bolt's billing documentation states that subscriptions are non-refundable. Cancelling mid-cycle keeps the plan active until the period ends, then your token limit drops to the free tier. Annual downgrades take effect at your next renewal date.

**Is Bolt a native mobile app builder?**
No. It produces Expo prototypes. If your app depends on biometric login or background location, use a native builder instead.

## How to decide

Match the tool to what you are actually doing:

- **Validating an idea this week:** Bolt's free plan. 1M tokens, code export, no card.
- **Shipping something and keeping the repo:** Bolt Pro at $25 a month, or Lovable Pro at $21 a month billed yearly if you prefer its workflow.
- **Needing private apps on a $0 budget:** Lovable or Softr. Base44's free tier will not do it.
- **Needing store-ready native builds:** Replit or Emergent.
- **Needing governed internal tools with field-level permissions:** Pave or Retool.

Two things to confirm before you pay: pick your Pro token tier deliberately, since the slider sets both price and allowance, and check whether you can live without live Stripe payments during the beta if checkout matters.

👉 [Check Bolt's current plans and start on the free tier](https://bolt.cello.so/1jCAVtlxjfe)
