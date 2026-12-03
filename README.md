# facebook lead ads ai chatbot: how do you follow up on a form lead, what does CloseBot cost per message, and when is a Messenger bot the wrong buy?

A Facebook Lead Ads form leaves you a name, a phone number, an email and whatever custom question you added to the form. It does not leave you a chat thread to answer in. What an AI does with that lead happens outside a chat window: it reaches the number or address the form just collected within seconds, writes the answers into your CRM, and alerts whoever is on call. Replying inside Messenger two seconds after a message lands is a different job on a different surface, and treating the two as one purchase is the expensive mistake in this category.

Below: how the two channels differ and why it decides what you buy, CloseBot's plans and per-message costs as published, the Meta window that governs whether your follow-up is even allowed, the free automation worth exhausting first, and the authorization step that quietly breaks a lot of DIY setups.

## The short answer on CloseBot

> CloseBot charges per message on top of a plan. Free includes 100 messages a month and bills $0.08 for each one after that, enough to push a single campaign's leads through a real qualifying conversation and see whether the agent books anything. Business plans include 500 messages with a ceiling you can raise monthly at bulk pricing. Agency plans are built for people reselling agent builds to clients, not for a two-truck plumbing outfit.

👉 [See CloseBot's current plans and per-message pricing](https://closebot.com/plans?fpr=li87)

Budget for one more line item. CloseBot V2 requires your own Anthropic or OpenAI API key, and those token costs sit outside what you pay CloseBot. The per-message fee covers the orchestration; the model bill arrives separately, from your provider account.

## CloseBot's three plans, side by side

CloseBot's documentation (checked April 2026) splits its offering into Free, Business and Agency. Free targets small businesses doing little volume with little complexity, Business targets businesses running agents continuously, Agency targets agencies packaging and reselling done-for-you agent services. The base monthly fee for Business plans isn't published in the docs, so the plans page is where that number lives. The message economics are public, and they're where the real cost sits.

| Plan | Included messages | Message cost | Built for | Sign-up |
| --- | --- | --- | --- | --- |
| Free | 100 per month, included | $0.08 per message above 100 | One campaign, testing whether the agent qualifies and books | [Start on the Free plan](https://closebot.com/plans?fpr=li87) |
| Business | 500 per month, ceiling raised monthly | No per-message charge under the ceiling; overage at 2× the normal rate, drawn from your wallet | A live campaign producing leads every week | [See Business plan pricing](https://closebot.com/plans?fpr=li87) |
| Agency | Billed per message, re-billable to clients | $0.012 per message flat on the plans page (June 2026) | Agencies reselling agents; 7-day trial | [Open the Agency plan sign-up](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Four details that change the maths:

- **The agency rate is stated twice, differently.** The plans page (June 2026) says a flat $0.012 per message that agencies can re-bill. The docs page (April 2026) says $0.006. If you're building a reseller margin on top of that number, confirm which one applies before you quote a client.
- **A message is a segment, sometimes more.** One message equals one segment unless you use the Agent Node with unlimited instructions and tools unlocked, in which case you're billed token costs and a single message can consume several segments.
- **Knowledge storage is billed on text size.** Only the actual text content counts, so a 1MB upload is roughly 1,000 pages of text; video is billed on its transcript.
- **Feature tiers vary.** The plans page lists 15+ templates, 50+ extra templates, advanced AI agent actions, up to 100k AI replies, unlimited team seats, unlimited training uploads, a white-label client portal and cost re-billing. Check which tier carries which before assuming the cheap one has the template you want.

Run the arithmetic on your own volume. Take 300 leads a month at eight messages per conversation: 2,400 messages. On the Free plan that's 2,300 over the cap at $0.08, or $184 in overage, plus your OpenAI bill. Free is a test bench, not a home for a campaign that's actually spending.

👉 [Compare the Business ceiling against your monthly message volume](https://closebot.com/plans?fpr=li87)

## A form lead and a Messenger lead are two different inboxes

|  | Messenger | Lead Ads form |
| --- | --- | --- |
| What arrives | The name on the profile and the full thread; phone and email only if the person types them | Every field the form asked for, usually name, phone, email plus custom questions like the service needed |
| First action | A reply in the thread | No thread to reply in. Contact the phone or email just submitted, optionally trigger an instant AI voice callback, write to the CRM and alert the team |
| After that | Qualifying questions, a booking offer, follow-ups that stop when the customer replies or books | The lead sits in the CRM and someone gets an SMS, Slack, Telegram or email |
| How it's billed | Per connected Page | Per Page running Lead Ads |

Two vendors describe the Lead Ads side in ways that can't both be right. MyChatBot's release note (April 2026) says its agent "opens a Messenger thread instantly" after a form submit and runs the follow-up sequence there. Auto-Respond's page (May 2026) says a Lead Ads form has "no chat to reply in" and that its Lead Ads channel sends no text and runs no follow-up sequence at all. Both are vendor claims and neither has been independently verified. The technical question underneath is whether the form carries a Messenger entry point or the person has messaged you before, which neither page states.

Practical move: before you buy a Lead Ads tier from anyone, ask support to walk your own form through their flow and show you where the first outbound message actually lands. If the answer is "phone, email or WhatsApp", that's fine. Just don't buy expecting a Messenger thread that doesn't exist.

## The 24-hour window decides whether your follow-up is allowed

Meta gives a business a standard messaging window after each message a person sends: 24 hours for most messages, and up to 7 days when someone writes first after clicking a Click-to-Messenger ad (Meta for Developers, Messenger Platform policy overview, checked October 2026). Outside that window Meta limits what a business may send. A fast reply buys attention and permission at the same time. Reply the next afternoon to someone who wrote at 9pm and you may be outside the window entirely.

On how much speed is worth: contacting a lead within an hour makes it about 7× more likely to qualify than contacting it an hour later (Harvard Business Review, 2011). That study is old and the exact multiple shouldn't be treated as current, but nothing I found contradicts the direction.

Quoted response times vary widely, and the variance is real. Auto-Respond claims under 2 seconds on Messenger; MessageMind says "in seconds". CloseBot doesn't publish a figure, and a 2024 public walkthrough from a pressure-washing operator recorded replies landing in 20 to 30 seconds, consistently, which he argued is fine because humans take longer than that anyway. A 20-second agent and a 2-second agent are different products solving different problems. If your lead is filling a form at 9pm and going to bed, 20 seconds is irrelevant. If they're mid-conversation in Messenger, it isn't.

## What CloseBot actually does with a lead

CloseBot's docs describe it as AI agents working inside your CRM for lead qualification and booking, sold both to businesses and to agencies reselling that build. The 2024 walkthrough shows the mechanics: the agent runs a list of objectives such as email, phone, address and job description, skips any objective already filled in from the contact record, answers an off-topic question, then steers back to the missing objective. Answers get written into the CRM contact as they arrive, in that case GoHighLevel.

For a Lead Ads campaign this has a direct consequence: put the fields the agent would otherwise have to ask for onto the form. A field that isn't on the form doesn't arrive. Adding "service needed" and "when" in Ads Manager costs nothing and shortens every conversation that follows.

What the documentation doesn't claim is Messenger inbox coverage. If your Page also takes DMs, ad-click chats and comments, confirm with support which of those the agent handles before you cancel whatever is answering them now.

## Try the free option first if your volume is small

Meta Business Suite's Inbox has built-in automations, an auto reply and an away message, checked October 2026. Every one of them sends text you wrote in advance. They can't read a question about a sliding door that's come off its track, quote a price range, ask for the one detail that decides the quote, or offer a Saturday slot.

They're enough when three things hold: your Page gets a handful of messages a week, most of them ask for opening hours or the address, and someone checks the inbox several times a day. If any of those is false, canned text starts costing you booked jobs, and a per-message agent starts looking cheap.

## Building it yourself: Zapier, Make, and the permission nobody mentions

If all you need is the lead data moved somewhere, don't buy a conversation tool. Zapier connects Facebook Lead Ads as a trigger to a chatbot platform action such as "Send a Message" with no code. It lists 9,000+ apps and 450+ AI tools, has a free tier, and the average user assembles a Zap in under six minutes. Its developer SDK is TypeScript only, with no Python package, which matters if you planned to drive the logic from a Python service.

Make plus OpenAI does more of the thinking: score the lead, write a personalized first message, translate it for a different market, generate a quote from the form answers, extract structured fields out of free text. No coding, runs around the clock.

The step that breaks these builds isn't the workflow, it's the permission. Authorizing Facebook inside Make is not sufficient.

1. Create the Facebook Lead Ads connection in Make and grant the requested permissions.
2. Open Facebook Business Manager in a separate tab, go to Settings, then Integrations, then Leads Access.
3. Switch to the CRMs tab and click Assign CRMs.
4. Find Make in the list, tick it, and click Assign.
5. Submit a test lead and confirm it arrives before you switch the campaign on.

Skip step 3 and the scenario runs cleanly with zero leads coming through, which looks like a broken automation and is actually a missing permission. The same pattern applies to any third-party tool that pulls Lead Ads data.

## What the other tools publish

| Tool | Lead Ads handling | Messenger handling | Published price |
| --- | --- | --- | --- |
| Auto-Respond (page dated May 2026) | Captures the lead, writes to CRM, sends team alerts, optional instant AI voice callback. States it sends no text and runs no follow-up on this channel | AI reply in the thread, follow-ups on day 1, 3 and 7 that stop when the customer replies or books | $19/month per Page for Lead Ads; $49/month per Page for Messenger; AI voice +$10/month per number plus $1/minute; $10 one-off for a voice number bought outside the trial; 7-day full-feature trial; no setup or per-lead fee |
| MessageMind (page dated November 2026) | Welcome message on WhatsApp, SMS or email within seconds, two qualifying questions, books a survey | Full inbox AI, public comment replies with DM follow-up, product carousels, payment links, team takeover mid-thread | Not published; priced by plan and conversation volume, Page count rises with the plan |
| MyChatBot (page dated April 2026) | Real-time capture, CRM record, instant AI follow-up it says happens in a Messenger thread, per-region message variants | Not described separately | Not published |

All three price points and capabilities are the vendors' own claims, not tested here. Auto-Respond is the only one in this group publishing a full rate card, which makes it the easiest to compare against CloseBot's per-message model: $19 a month for Lead Ads routing is cheaper than most per-message maths until you're having real conversations, and the two aren't selling the same thing.

## Who shouldn't buy any of this

- **A handful of Page messages a week, mostly hours and directions.** Meta Business Suite's free automations cover it. Spend the money on the ad creative.
- **You only need the lead in Slack or your CRM.** Zapier or Make, no AI conversation layer, no per-message bill.
- **Phone-first business where nobody answers the phone.** An AI that books a slot your team then fails to confirm is worse than no automation. Fix the callback first.

## How to decide

**Form leads only, and you want a conversation that qualifies and books.** Start on CloseBot's Free plan, run one campaign's leads through it for a month, and watch whether the agent reaches its objectives without a human stepping in. Move to Business when you're over 100 messages most months. 👉 [Start on CloseBot's Free plan and run your next campaign through it](https://closebot.com/plans?fpr=li87)

**Form leads plus a busy Messenger inbox.** You need a tool that covers both surfaces, and you need to see your own form's flow before paying. CloseBot's documentation centres on CRM-based qualification and booking, so ask specifically what happens to a Messenger DM and to a comment on an ad.

**A technical team that only wants the data pushed.** Zapier or Make. Don't pay per message for something a webhook does.

Two things to confirm before you enter a card number anywhere:

1. Does the tool run on Meta's official Messenger Platform and Lead Ads webhook APIs, and does it respect the 24-hour window and approved message tags? Anything that scrapes or automates around Meta's terms puts your Page standing at risk.
2. Does your form give the tool a lawful way to continue in Messenger, through a Messenger entry point or a prior opt-in? If not, plan the follow-up on phone, email or WhatsApp and choose the tier that does that well.
