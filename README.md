# Newly Alternatives: What Each One Actually Fixes, the Prices Behind the Headlines, and When Newly Is Still the Better Buy

Most people searching for Newly alternatives aren't browsing — they've hit one specific wall. Either the $25 entry price with no free plan stung, they read that credits expire every month and decided that's a rental, they need actual Swift code instead of React Native, or they want a database they control. Each of those points at a different replacement, and some of them point back at Newly once you do the math.

One disclosure before anything else: links to Newly in this article are affiliate links, so I earn a commission if you subscribe through them. That's exactly why the rest of this page is built to survive your renewal bill — every price below was checked against Newly's own billing documentation and pricing pages in December 2026, and the section near the end lists what can go wrong, because a subscriber who feels ambushed in month three is worth nothing to either of us.

## Why people actually leave Newly

Newly is a Stockholm-based AI app builder that turns a chat into a React Native and Expo app — real native code for iOS and Android from one codebase, not a webview wrapper. Forbes Advisor named it Best for Mobile Apps in its October 2026 roundup, it raised more than $2 million in a round led by PSV Tech, and its Trustpilot rating sits at 4.0. That last number comes from only 27 reviews, so treat it as a weak signal either way.

The friction points are real, though, and Newly's own docs confirm them:

- **There is no free plan.** New accounts start with 0 credits. You need a positive balance before the agent will build anything. (Newly does hand out gift links that grant one free month of the $25 plan — but those come from Newly itself, expire in 30 days, and only work on accounts without a plan.)
- **Plan credits expire at the end of each monthly allowance.** Annual billing gets you 20% off, but the credits still arrive monthly and still expire monthly. A top-up lasts 12 months instead, but costs about 16% more per credit.
- **Credit burn is unpredictable.** Credits are spent per agent message with no fixed rate — a quick question can cost a fraction of a credit, the first build of a new app can eat dozens. Previews, native builds, TestFlight uploads and Newly Backend hosting don't use credits, which softens the blow.
- **It's React Native and Expo only.** No Swift or SwiftUI output path exists at any price.
- **The backend is a walled garden.** When your app needs accounts or shared data, the agent adds Newly Backend — sign-in, an API service, file storage and a Postgres database per environment. Newly's docs state it does not connect to Supabase, Firebase, or any other backend provider.

If one of those five is your dealbreaker, jump to the matching section below. If you're just price-comparing, start here.

## Newly's current plans

Every tier includes the same features — the Newly Agent, iOS and Android builds, TestFlight and store publishing, landing pages and domains, human chat support — and every tier works out to 4 credits per $1 on monthly billing. The only variable is how many credits land each month.

| Plan | Monthly price | Credits/month | Annual (20% off) | Subscribe |
| --- | --- | --- | --- | --- |
| Apex 100 | $25 | 100 | $240/yr | [ Start on Newly's $25 plan](https://newly.app/?ref=li1t) |
| Apex 200 | $50 | 200 | — | [ Get the 200-credit plan](https://newly.app/?ref=li1t) |
| Apex 400 | $100 | 400 | — | [ Get the 400-credit plan](https://newly.app/?ref=li1t) |
| Apex 800 | $200 | 800 | — | [ Get the 800-credit plan](https://newly.app/?ref=li1t) |
| Apex 1,600 | $400 | 1,600 | — | [ Get the 1,600-credit plan](https://newly.app/?ref=li1t) |
| Apex 3,200 | $800 | 3,200 | — | [ Get the 3,200-credit plan](https://newly.app/?ref=li1t) |
| Apex 6,400 | $1,600 | 6,400 | — | [ Get the 6,400-credit plan](https://newly.app/?ref=li1t) |

Annual billing is set via the Billing Cycle option and covers all tiers at 20% less, though you can't switch an annual plan back to monthly inside the app — support has to do it. One-time top-ups run from $5.80 to $2,900, last 12 months, and Newly may require an active plan before selling you one. Apple Developer and Google Play Console accounts are separate and paid by you, as are domains and connected services. Only the organization owner can buy credits or change plans.

Worth knowing if you've read an older review: several third-party pages still quote 50 credits on the $25 plan. That matched earlier in 2026; the official billing docs now say 100.

## What the $25 actually buys

The reason people switch *to* Newly rather than away from it is density. For $25 you get an agent that works in Build, Plan, Ask and Design modes, checks its own work in a simulator, and takes automatic fix turns when a build fails or the app crashes. A built-in backend appears when you need accounts or shared data. iOS builds upload to TestFlight straight from the chat, Android builds come out as APK and AAB files, and the flow extends to App Store and Google Play publishing. Your code is yours — ZIP, CLI and GitHub export are all included, and there's a Mac app for people who prefer working locally.

One honest flag here, because I'd rather you ask before paying than dispute after: a December 2026 hands-on benchmark from Benchmark Lab still logged Newly's store publishing as "coming soon, per vendor," while Newly's own pricing page lists TestFlight, App Store and Google Play publishing as included features. The official page is the more current and authoritative source, but if shipping to the stores *this week* is the entire reason you're buying, spend two minutes confirming with Newly's human chat support first. That conversation costs nothing and either kills or confirms your dealbreaker.

## The alternatives, sorted by the problem they solve

No competitor links here — just what each one costs and what it actually changes, so you can go verify on their sites directly.

**If the problem is the entry price or the missing free plan.** Rork Pro costs $20 a month for 100 credits and has a free tier, but the free tier is limited to public projects with a handful of credits — the moment you want an app kept private or published, you're paying, and its credits don't carry over either. Pricing scales with AI message volume, with top tiers around $1,800 a month, and there's no built-in database or authentication; the backend is a separate service you connect. Bolt.new has a real free plan, starts at $18 a month billed yearly ($25 monthly on Pro), builds web apps by default and Expo apps if "mobile app" is in your first prompt, and rolls unused credits over one extra month — but publishing goes through Expo EAS with your own developer accounts, so you're assembling the pipeline yourself. Replit (from $18 billed annually, $20 monthly, free plan) gives you an AI agent inside a full development environment with hosting included, and guided iOS publishing. Fastshot, a YC-backed builder, is free to start, claims a first version in roughly 5 to 7 minutes, and publishes to both stores — its own pages are the source for those numbers, so verify them.

**If you want the most included for $25.** Blink.new is the most direct head-on competitor: one React Native codebase, with database, sign-in (including Apple and Google), storage, hosting, RevenueCat in-app purchases plus Stripe subscriptions, publishing to both stores, and a GitHub repo you own from day one, starting at $25 a month with a free tier. Benchmark Lab scored it 68/70 against Newly's 44/70 in December, with the gap driven mainly by store publishing — see the flag above before treating that as final. Its acknowledged weakness is a smaller template library than the older visual builders.

**If you need native Swift.** Newly can't do it at any tier. Vibecode builds Swift, Expo or web apps and submits to the App Store from inside the product, starting at $16.67 a month billed annually ($20 monthly) with a free first build. Superapp generates native Swift and SwiftUI for iPhone, iPad, Watch and Mac at $25 a month for 50 credits, with automated App Store publishing and a 1x credit rollover — per its own site. Rork locks its most advanced native output, including iPad, Apple Watch and Vision Pro targets, behind a $200/month Max tier. This is the one category where leaving Newly is clearly correct.

**If you want visual control and deep code ownership.** FlutterFlow is a mature drag-and-drop builder generating Flutter apps, with the largest plugin and agency ecosystem of the builders in this space. Basic runs $39 a month with a yearly discount, code export is paid-tiers-only, and the database — usually Firebase or Supabase — is a separate account and a separate bill. It's a steeper learning curve for non-developers because you build on a canvas, not from prompts, but you own the output in a way prompt-tools don't match.

**If you're actually building a web app.** Lovable is not a Newly alternative for mobile — it has no native path to the App Store or Google Play — but if your deliverable is a React and Supabase web app, it starts at $21 a month billed annually ($25 monthly), has a free plan, and held the best consumer sentiment score in Forbes Advisor's roundup at 8.0. Plenty of people searching for Newly alternatives actually wanted this.

**If open source matters.** Onlook is the Apache-2.0 option, around 28,000 GitHub stars, self-hostable and free. It's not a full hosted mobile-app pipeline with publishing, but nothing in this space is both open source and complete.

**Two to rule out fast.** Thunkable's free plan cannot publish at all, publishing starts on a paid Builder plan, and its own FAQ warns that if your subscription lapses, your published apps become unavailable to end users. Adalo produces hybrid apps on its own runtime with no source code export. If owning your code is anywhere on your list, both fail the test.

**One warning the roundups haven't caught up to.** Anything — which at least one currently-ranking "best Newly alternatives" article still recommends near the top of its list — is shutting down. New sign-ups are closed, its editor turned off on December 11, 2026, hosting goes dark on January 4, 2027, and unexported projects and databases get deleted on March 4, 2027. If you have an app there, export it now. And if a list you're reading recommends it as a going concern, that list wasn't checked recently.

## The short version

| Your situation | Better pick |
| --- | --- |
| Native Swift/SwiftUI is non-negotiable | Vibecode, Superapp, or Rork Max |
| You need a free way to start | Fastshot, Replit, Bolt.new, or Lovable's free plans |
| You want backend + publishing included at $25 | Newly or Blink.new — compare the two directly |
| You want a database you control (Supabase/Firebase) | FlutterFlow, Replit, or Blink.new |
| You're building a web app, not a mobile one | Lovable |
| You want to self-host or own the stack | Onlook (open source) |
| One React Native codebase, everything assembled for you, code you can walk away with | Newly |

## The fine print, so your renewal bill is a non-event

The complaints on Newly's Trustpilot page cluster around two things: credits not lasting past the month, and cancellation being hard to find. Both are worth addressing before you buy. The credit expiry is documented policy — plan credits expire at the end of each monthly allowance, annual plans included — so the practical move is sizing your plan to what you'll actually build in a month, and using a 12-month top-up for the credits you want to keep. Given that a first build can consume dozens of credits, the 100-credit plan is realistically a couple of new apps plus iteration, not a month of unlimited building.

On cancellation: the button exists, under Billing & Credits → "Cancel subscription" in the bottom-left corner, and Newly's team has publicly replied to reviewers walking them through it. Several reviewers still called it hidden, so know where it is on day one. Refunds are not covered in the billing documentation, one independent reviewer reported an APK build taking longer than advertised, and the same reviewer caught the agent inventing inflated star ratings in his test app — a reminder that anything user-facing the agent generates deserves your own fact-check before it ships. Developer accounts, domains and connected services are always extra, on every plan, from every tool in this space.

If that list reads like terms you can live with, and your checklist is "real native app, backend handled, code I can export, publish when I'm ready" — [👉 start on Newly's $25 Apex plan](https://newly.app/?ref=li1t) and spend your first credits on a build rather than on more comparison tabs.

## Frequently asked questions

**Is there a free alternative to Newly?**
Yes. Fastshot, Replit, Bolt.new and Lovable all have free plans, Rork has a limited free tier for public projects, and Vibecode includes a free first build. Newly has no free plan — new accounts start with 0 credits — though its gift links grant one free month of the $25 plan when Newly issues them.

**Which Newly alternative publishes to both the App Store and Google Play?**
Fastshot and Blink.new publish to both stores from the same project, FlutterFlow does with your own developer accounts, and Newly's pricing page lists publishing to TestFlight, the App Store and Google Play among its included features — confirm current status with its support chat if publishing timing is critical.

**Can I export my code from Newly or its alternatives?**
Newly offers full ZIP, CLI and GitHub export. Rork exports via GitHub, Blink.new gives you a GitHub repo from day one, Replit and Bolt.new offer ZIP and GitHub. Avoid Thunkable and Adalo if export matters — Adalo runs apps on its own runtime with no export at all.

**Is Newly open source?**
No. If you need open source, Onlook is the Apache-2.0 option and can be self-hosted.

**Rork or Newly?**
Rork is $5 a month cheaper at entry and has a free tier; Newly includes a built-in Postgres backend, TestFlight uploads and a guided publishing flow that Rork makes you assemble yourself, plus a larger credit allowance at the same entry tier (100 on both, but Newly's tier is $25 vs Rork's $20 — wait, check that against their live pages before deciding, because both have changed prices more than once this year).
