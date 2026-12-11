# Wivy AI Free Trial: Is There One, What Do Credits Really Cost, and Which "Wivy" Did You Mean?

If you came looking for a Wivy AI free trial with a set number of days, there isn't one advertised. As of this writing, wivy.ai publishes no day-based trial, no fixed signup bonus, and no free tier with a monthly allowance of generations. What it does sell is a pay-per-generation credit balance you can use without any subscription, plus promotional credits when an offer is running.

Below is what the free part actually consists of, what individual generations cost, when money gets held rather than charged, and how to tell Wivy apart from two similarly named apps that genuinely do have free trials.

> **Short version:** Wivy is a generative-media API (video, image, audio, 3D) billed from one credit balance, per second or per image. No subscription is required. Subs exist as an option and come with bonus credits attached. There is no day-count trial, so the cheapest way to test it is a small top-up against the cheapest model in the rate card.
> 👉 [Create a Wivy account and check which credit offers your dashboard shows](https://wivy.ai/sign-up?ref=likk)

## What you actually choose between

Wivy doesn't sell the plan structure people expect when they search for a free trial. The public pages show a per-model rate card, and the subscription is priced inside the purchase flow rather than on a public tier grid. So the table below compares the billing options that exist, not invented plan names.

| Option | What it is | What to check before committing |
| --- | --- | --- |
| Pay-as-you-go credits | One prepaid balance. Each generation deducts that model's per-second or per-image price | A request may reserve funds before it runs; the final charge follows the recorded outcome |
| Subscription | Optional, authorized at checkout, and it carries bonus credits | Price, renewal interval and bonus amount appear at checkout or in billing settings |
| Promotional credits and cashback | Occasional offers attached to specific campaigns | Eligibility and amount are set by that offer, and they are not a promise of cash withdrawal |
| Automatic top-up | Refills the balance when it falls below a threshold you set | Turning it off does not reverse a payment already accepted |

The pay-as-you-go row is the important one. One balance covers the app, MCP clients and the raw API, and generation is metered rather than capped by a monthly quota.

## What a generation costs

Wivy's own account quotes Seedance 2.5 at "from $0.04/s." A user breakdown posted on December 9, 2026 lists the wider set of models and rates below. Treat these as a starting point for budgeting, since model pricing moves and the live table on the site is what you're actually charged against.

| Model | Type | Rate quoted on 9 Dec 2026 |
| --- | --- | --- |
| Seedance 2.5 | Video | from $0.04/s |
| Kling 4.0 (720p) | Video | $0.09/s |
| Wan 3.0 | Video | $0.015/s |
| MAGI-2 (1080p) | Video | $0.078/s |
| HappyWan | Video | from $0.03/s |
| GPT Image 2.5 | Image | $0.0288/image |
| Nano Banana 3 (2K) | Image | $0.0576/image |
| Eleven v4 | Audio | $0.0672 per 1k characters |

The practical takeaway: a single test render on a cheap model costs cents, not dollars. If you want to see whether the pipeline fits your workflow before funding anything substantial, run the cheapest model first and work upward.

👉 [Open the live rate card before you pick a model](https://wivy.ai/?ref=likk)

## The free part, layer by layer

**Layer one: no subscription required.** This is the closest thing to a trial Wivy offers. You can hold a small balance and generate only when you need to, with no monthly commitment and no minimum. The cost of "trying it" is the cost of the generations you actually run.

**Layer two: promotional credits and cashback.** These exist, but the terms are explicit that they're subject to the eligibility and conditions displayed for the specific offer, and that they are not a promise of cash withdrawal. In plain terms: a promo credit is a discount on usage, not store credit you can cash out, and the amount you receive depends on whatever campaign is live when you sign up. Check the offer page and your dashboard rather than assuming a fixed figure.

**Layer three: bonus credits bundled with a subscription.** If you do subscribe, bonus credits are part of the package. That's a reason to subscribe if you were going to spend the money anyway; it is not a reason to subscribe in order to get free generations, because the subscription is charged on its own renewal interval regardless.

One detail worth knowing: test balances and test transactions in the beta or staging environment have no cash value. If you're building an integration, don't confuse test-mode credits with real ones.

## Same price in the app, in Claude, and in your own code

A common assumption is that using Wivy through MCP inside Claude, ChatGPT or Cursor costs more than hitting the API directly. It doesn't. The official FAQ states that every model has a per-second or per-image price and that the same prices apply in the app, via MCP and through the API, all drawing on the same credit balance.

That matters for two kinds of buyer. If you're wiring an agent into Cursor, you use a scoped API key in the client's credential settings and pay the same rate as a script calling the endpoint. If you'd rather generate inside ChatGPT or Claude, you sign in to Wivy and pick a workspace. Either way there's no second price list and no separate wallet to top up.

## Wivy, Wivvy, Vivy: three products, three different answers

Search results for "free trial" mix these up constantly, and the confusion is understandable. They are unrelated products.

**Wivy** (wivy.ai) is the generative-media API described in this article. It sells credits for AI video, image, audio and 3D models from providers including Seedance, Kling, Veo, GPT Image, Nano Banana and ElevenLabs.

**Wivvy** (Style With Wivvy) is an AI fashion styling app for iOS and Android. It has a free tier with unlimited wardrobe uploads, outfit planning, laundry tracking, 3 AI try-ons per month and 3 chat messages per day, plus paid tiers at $7.99/month (Stylist) and $14.99/month (Vision). Its App Store listing mentions AI try-on with a free trial included. If you were looking for a styling app, this is the one with a free entry point.

**Vivy** (vivy.ai) is a personal vacation assistant for group trip planning. It costs $99 a year, and creating your first trip comes with a 7-day free trial that requires no credit card. Invited travelers use it free.

So if a page told you "the free trial is 7 days, no card needed," that was Vivy, not Wivy. And if a page told you there's a free plan with monthly AI credits, that was Wivvy.

## When your card actually gets charged

This is where most billing surprises come from, and the terms spell it out more clearly than most services do.

A request may **reserve funds before processing**. Your final charge is based on the accepted pricing and verified usage. Work that fails or is never submitted is settled according to its recorded outcome. Where the final cost is uncertain, reserved funds may stay pending while the result is reconciled.

Read that together and you get the answer to the question everyone asks: if a generation errors out, does it still cost me? Under the terms, a failed request settles according to what was recorded, not according to what you hoped happened, and the settlement can lag. If a hold looks wrong, the documented route is to contact support with the charge in question.

Payments run through Stripe. Refunds are assessed against the transaction, the service provided and applicable law. There is no fixed refund window published, no money-back guarantee and no "cancel any time for a full refund" promise, so don't count on one. Accepted requests and unsettled balances may still need reconciliation even after an account is restricted or closed.

👉 [Start with a small credit balance and watch how your first request settles](https://wivy.ai/sign-up?ref=likk)

## Who should fund an account, and who shouldn't

**Reasonable fit:** you're already calling two or more media models and would rather have one key, one balance and one invoice than four vendor accounts. You want the same model access from a script, from Cursor, and from inside Claude or ChatGPT without maintaining separate subscriptions. You produce ad or UGC volume where per-second pricing beats a flat monthly fee. You want to avoid a monthly minimum while you're still evaluating output quality.

**Poor fit:** you want a handful of free images and nothing else. There's no trial and no free tier, so a small purchase is the entry price. You need a fixed monthly bucket with a hard cap you can forecast, because usage-based billing scales with how much you generate, and the subscription option adds credits rather than capping spend. You need contractual uptime, since the terms state no guarantee of uninterrupted availability. You need outputs guaranteed to be unique or cleared for a specific commercial use, because the terms explicitly don't promise that.

## Two things to confirm before your first top-up

Work out which case you're in first. Testing one model to see if quality holds up: add a small balance, run the cheapest model in the rate card, and stop there. Producing at volume: go pay-as-you-go, set an automatic top-up threshold you're comfortable with, and price a representative job against the live table before you scale.

Then check two things on the site, because both change: the eligibility terms of whatever promotional credits are currently on offer, and the real-time unit price of the specific model you plan to use. The dashboard and checkout show what your account actually qualifies for; nobody else's screenshot can tell you that.

👉 [Set up a Wivy account and price your first render](https://wivy.ai/sign-up?ref=likk)
