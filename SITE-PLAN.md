# Chatbot Global — Site Plan

Living document. Update it whenever a decision is made or a step is finished. If this file and the code disagree, ask the owner which is right.

## Business goal
Chatbot Global gives small businesses a **free chatbot** (owner, 2026-11-04). Paid upgrades will come later; their number, names and prices are undecided, so the site says nothing about them yet. (Before 2026-11-04 the model was pay per completed job; see the Decisions log.) **Service companies are the focus (owner, 2026-10-31), replacing carpet cleaning as the first focus.** Which service companies are in scope is TBD in the business plan. The sections below that describe carpet cleaning pages reflect the earlier plan and what is already built; see Open question 00 before building more of them.

## Business context
The full business plan lives in a separate project: `C:\Users\Alfred Johnson\Documents\Chatbot Global\03-Branding\BUSINESS-PLAN.md`. It is not loaded here. Only the facts the website needs are kept below in Positioning; if a business decision changes them, update this section.

## Positioning
- **Core message: a free chatbot (changed by owner 2026-11-04; was no-risk pay per completed job).** Business owners are tired of paying for products that don't work. Lead with the free chatbot and a working demo to try. Do not mention paid upgrades, a number of upgrades, prices, or pay-per-job anywhere on the site until the owner decides. Whether to mention upgrades on the home page at all is open (Open question 0c).
- **Home page headline direction (owner, 2026-09-24):** "Get a free chatbot for your business so you never miss another customer." For details, visitors talk to the assistant, which is the chatbot on the home page itself.
- Hook line candidate: "Are you tired of paying for products that don't work?"
- **Delivery (owner, 2026-11-04; applied across home, carpet-cleaning and privacy pages the same day; there is now no "demo" step on the home page, only chat, share details, get code, install):** after the visitor shares their details, the owner sends them a code for the bot, they install it on their own site, and it is up and running the same day. Say this on the home and carpet-cleaning pages. The code is sent by email (owner, 2026-11-04). Open: whether "same day" holds for every site platform.
- **Demo requests (owner, 2026-11-04):** the home-page assistant will be on all pages. Visitors request a demo with a "Get a demo by email" button (home page hero, free strip and closing banner; carpet-cleaning free strip and closing banner). It opens a small form (service + email, `demo-request.js`) that POSTs JSON `{ email, service, page, requestedAt }` to `https://n8n.chatbotglobal.com/webhook/demo-request`. The n8n workflow "Demo Request → Email Demo Bot" (ID Mq6GV7JHnVEAs0kY) exists and is active as of 2026-11-09: it picks the demo bot for the service and emails the visitor its link. The live form has not been tested end to end yet. The assistant points visitors to the button and never gives a demo link in the chat. **Service list (owner, 2026-11-04):** the form lists 20 service types alphabetically plus "Other"; the master list, priorities and demo-bot status are in `08-Aminos/demo-services.md`, and names must match it exactly (n8n looks them up). Open: whether the demo and the install code are one email or two; whether the carpet-cleaning page keeps its own demo bot or also uses the all-pages assistant (Open question 00).
- **Sign-up page (owner, 2026-11-04):** `get-started/index.html` at chatbotglobal.com/get-started. Form: name, email, business name, website, kind of service (same 20-item list plus Other; `?service=hvac` preselects), can they edit their website, phone (optional), and since 2026-11-11 three optional fields: Google business listing (link or city), "Send new leads to" email (blank = their email), and "Anything your chatbot should know?". POSTs JSON to `https://n8n.chatbotglobal.com/webhook/signup` (n8n workflow "Chatbot Sign-up → Alert Owner + Confirm", ID LPqI1s87a0X1kRpJ, active): the sign-up is logged to the Sign-ups tab of "n8n leads", the owner gets every detail by email, and the visitor gets a short confirmation. Claude then builds the client's bot from the form, their website and their Google listing, and the owner approves it before the code is sent (08-Aminos/client-bots/README.md). All 19 Aminos demo pages (platform.simplebotinstall.com/demo/services/<service>-demo) have a "Get your free bot now" button linking here, so this page must be published before those buttons work. Not yet linked from the home page.
- **Why the chatbot is free, the "catch" (owner, 2026-11-04):** "Yes, there is a catch. I could easily sell this chatbot for $49 a month. I'm giving it away because I want to help you get new clients, so you'll use me for the other services I offer." Shown in the owner's voice in a "So what's the catch?" section on the home page (after the Free section) and as a carpet-cleaning FAQ entry (also in its FAQPage schema). Other services are mentioned only as existing and always the visitor's choice; they are not named or priced.
- Wording caution: say only that the chatbot is free to get started. Do not promise a number of leads or jobs, and do not claim "no card", "no catch" or similar until the owner confirms exactly what is promised.
- **Home page** advertises Chatbot Global as a **free chatbot** for service companies. Chatbot details will be added later by the owner, so keep chatbot specifics generic until then.
- **Service pages:** one page per service, each with a demo bot for that service that also sells the chatbot. Carpet cleaning is the first (owner, 2026-11-01).
- **No pricing section or plans on the site.** The chatbot is free (owner, 2026-11-04). Say that simply; do not show tiers, a pricing table, or any count of paid upgrades. The old `index.html` Starter/Growth/Enterprise plans must stay dropped.
- **Superseded 2026-11-04:** the pay-per-completed-job model and the flat $10 per job (owner, 2026-11-01). Kept here only as history; do not put either on the site. Whether $10 per job survives as part of a paid upgrade is undecided.

## Home page chatbot (centerpiece)
The home page is built around a live assistant chatbot (SimpleBot embed, bot 3791), not a static brochure. Since 2026-10-21 it is a floating corner chat icon (`chat_plugin.js`), not an in-page chat card, so it is visible without scrolling. Every "Chat with the assistant" / "Try the demo" button carries `data-open-chat` and opens that corner chat. The hero's right column is a short "Free demo" panel explaining the three steps. Confirmed flow (owner, 2026-10-01):
- Visitor chats with the assistant for all questions (free bot).
- Visitor shares their details in the chat.
- The home page bot is a lead generator. Demos live on service pages, one demo bot per service (owner, 2026-11-01). The bot links the visitor to the matching service page if one exists. The per-visitor demo page built by n8n is dropped for now, which replaces the 2026-10-01 flow.

## Audience
- **Ideal customer (owner, 2026-09-24): anyone who controls their business website, any industry.** Service companies are now the focus (2026-10-31); whether this wider "any industry" audience still stands is being confirmed in the business plan. The bot should confirm the visitor controls the site, since the demo and install depend on it.
- Primary carpet buyer size (owner-operator vs multi-crew): still open.
- What they care about: TBD

## What the bot does
TBD — confirm with owner before writing copy. Candidates: lead capture, booking jobs, answering pricing questions, after-hours coverage, service-area checks, repeat-cleaning follow-ups. **Do not invent features not listed here.**

## Site structure
```
/                              Home: umbrella brand + industry tabs
/carpet-cleaning/              Landing page (build first)
/carpet-cleaning/<city>/       Location pages aimed at carpet cleaning companies in each area (owner plans many)
/carpet-cleaning/how-it-works/ Supporting pages (SEO); explains the free chatbot
/carpet-cleaning/faq/
/carpet-cleaning/lead-capture-chatbot/
/hvac/  /plumbing/  ...        Later industries, same template
/blog/                         Articles targeting industry search terms
/about/  /contact/
/shared/                       Common CSS, logo, chat widget code
```

### Home page tabs
- Tab bar: Carpet Cleaning | HVAC | Plumbing | Landscaping (placeholders except carpet cleaning).
- Each tab shows a short preview of the offer plus a button to that industry's landing page.
- **Decision:** panel content lives in the HTML (not JS-only) so it can be indexed, and each tab links to a real URL.
- Carpet cleaning is featured; other industries are "coming soon."

### Landing pages
- One per industry, own URL, title, meta description, and keywords.
- Later industries copy the carpet-cleaning template and swap copy, examples, and demo conversation.

## Location pages (carpet cleaning)
- Purpose: rank for carpet cleaning companies searching in a given city/area. The visitor is the cleaning company, not its end customer.
- Each page needs genuinely unique content (local details, examples, a demo bot in that area's context), not a swapped city name. Near-duplicate pages risk being ignored or penalised by search engines.
- Open: which locations first, and a URL pattern (e.g. /carpet-cleaning/las-vegas/).

## SEO
- Larger site with many supporting pages per industry helps ranking; each links back to its landing page.
- Per page: unique title + meta description, one H1, clean URLs.
- Site-wide: sitemap.xml, robots.txt, schema markup (Organization, FAQ, Service).
- Target keywords (owner, 2026-11-16, from OpenSEO US volumes): target the problems owners search for, not "chatbot" ("free chatbot for website" is KD 56 and describes our product, not their problem). Carpet page: carpet cleaning leads (90/mo, KD 0), lead generation (70), advertising (170, KD 4), marketing (50), SEO (170). Total demand is small (~550/mo), so SEO supports cold email rather than replacing it.
- **Later page (not built): missed calls / after-hours answering.** General, not carpet-specific. Keywords: small business answering service (720/mo, KD 28), after hours answering service for small business (110, KD 23). Angle: customers who call or visit while the owner is on a job. Check how the free chatbot differs from a phone answering service before writing it (the chatbot answers website visitors, not phone calls).

## Tech
- Static HTML, Tailwind prebuilt into `styles.css` (since 22 November, see CLAUDE.md), served locally with `node serve.mjs` (see CLAUDE.md for design and screenshot rules).
- Revisit a static site generator (e.g. Astro) if the page count grows large enough that shared templates are needed.

## Brand
- Assets are in `brand_assets/` (logo, light logo, icon). Use them; do not invent brand colors.

## Build order and status
- [~] 1. Home page: owner prefers the ORIGINAL index.html design (cream/coral, Fraunces + DM Sans) with Scrollcraft scroll effects added (2026-09-24). Effects done: layered hero parallax, pinned how-it-works, magnetic CTA. Copy rewritten 2026-11-01 for service companies, then again 2026-11-04 to a free-chatbot message (no pay-per-job, no paid-upgrade mention); awaiting owner review. The dark chat-workspace alternative is kept at scrollcraft/builds/home/ (SimpleBot embed, bot 3791). Original saved at scrollcraft/builds/index.original.html.
- [~] 2. Carpet-cleaning landing page: first draft at carpet-cleaning/index.html (2026-10-21). Same design as home, same corner bot (3791). Sections: hero + example conversation, why it matters, knows carpet cleaning, how it works, no risk, FAQ (with FAQPage/Service schema), CTA. Copy avoids unconfirmed features and prices; moved to the free-chatbot message 2026-11-04; awaiting owner review.
- [ ] 3. Supporting pages (how it works, FAQ, use cases) and shared SEO files
- [ ] 4. Blog
- [ ] 5. Additional industries

Note: the existing `index.html` is an earlier generic "multilingual support chatbot" page and will be replaced by step 1.

## Decisions log
- **Free Forever offer (owner, 2026-11-27; built locally, NOT committed or deployed).** Replaces the 30-day pilot and the "$79 / one SEO fix every 60 days" rule below. Home page and all 20 trade pages now say: free forever, up to 25 visitor chats a month, no credit card, no expiration date; unlimited chats $49/month, fee waived while working with us on flat-rate fixes; fixes $200 to $300, zero retainers; lead alerts are instant email plus live dashboard (no SMS). "So what's the catch?" uses the owner's exact text (home page). Home pricing section is now Free Forever / Flat-Rate Google Fixes (Optional) / Unlimited Chats $49. `/seo-menu` has the owner's new headline and subheadline, says Unlimited Monthly Chats are included free for 60 days with every fix, and the second card is now $49/month unlimited chats. Bot 3791 (Globa) matches: instructions, knowledge, welcome message; it links to /#try and /get-started/ and does not collect details in chat. The old "Chatbot Lead → Branded Demo Page → Email" n8n flow was unpublished (it was the only user of OpenRouter). Open: Aminos 25-chat cap unverified; the get-started form and confirmation email may still say "free chatbot"; the custom-demo n8n workflow is still unpublished.
- **20 trade pages, home catch section, SEO menu (owner, 2026-11-26; built locally, NOT yet published).** All 20 trade pages now frame the offer as a free 30-day pilot that stays free while the client orders at least 1 flat-rate SEO fix every 60 days, or $79/month standalone; lead alerts are email plus the live lead dashboard, with no SMS wording. Each page has a "Get a custom demo trained on your website" form (`custom-demo.js`, shared with the home page; posts to `https://n8n.chatbotglobal.com/webhook/custom-demo`, the n8n workflow "Custom Demo Request → Queue + Alert Owner", ID 67p0KP7AEblNxApX, created 2026-11-26 and NOT yet published, so the form does not work until it is; it logs a New row to the Demo Requests tab of the leads sheet and emails creator@; procedure in 08-Aminos/demo-bots/CUSTOM-DEMO-PROCEDURE.md) and one extra FAQ about it. Unique title, meta description, canonical and FAQPage JSON-LD were checked on all 20. Home page has a "So what's the catch?" section again, reworded for the 30-day rule. Unlisted `seo-menu/index.html` (noindex, not in sitemap, robots or any nav) lists the 7 fixes and the $79 option; its order buttons are mailto links to hello@chatbotglobal.com until Stripe links exist. Still to do: the meta keywords tag on the trade pages still says "free chatbot for ..." (Google ignores it); get-started and privacy still have the SMS consent wording; demo bots and bot 3791 are next (owner).
- **Home page rewritten for the AI receptionist plan (owner, 2026-11-26; built locally, NOT yet published).** Message: free 30-day pilot of a 24/7 AI website receptionist, email-only lead alerts, live lead dashboard, day-30 review of leads and missed searches. Pricing section is now on the home page: free pilot, Active Growth Partner ($0 chatbot with one $200 to $300 SEO fix every 60 days), Chatbot-Only $79/month. This reverses the earlier "no pricing, no SEO on the site" rules for the home page (owner, 2026-11-26); the 20 service pages and the carpet page still use the old free-chatbot wording and need a decision. Copy changes Claude made to the owner's text: FAQ "Never" softened to "built not to", step 1 "never guesses" softened the same way, fix turnaround shown as 3 to 7 days (the plan's range, not 5). The old "catch" section ($49 a month) and the free strip were removed. The custom-demo form (website, name, email) posts to the sign-up webhook with requestType "custom-demo"; the n8n workflow has NOT been checked for it, and no flow builds a demo bot from a URL yet (the owner would build it by hand). Bot 3791's greeting still talks about a free chatbot. Previous home page backed up outside the repo; git has the old version.
- SMS consent (2026-11-15, owner asked for it for Twilio A2P 10DLC registration): the privacy page has a "Text messages (SMS)" section and lists an SMS provider; the get-started form has an optional, unticked SMS consent checkbox under Phone (requires a phone number if ticked) and sends `smsConsent` + `smsConsentText` to the sign-up webhook. The n8n Sign-up workflow does not store those fields yet. Registration answers: 07-Automations/n8n/TWILIO-10DLC.md.
- Page sections stay (full real HTML text, not trimmed to just hero + chat), because real crawlable copy is better for SEO than a page that defers everything to the chat widget (chat content is not reliably indexed). Each section's job is still to fun­nel toward the chat. Decided 2026-10-01.
- Site is one brand with one landing page per industry (not a single page).
- Tabs on the home page are real links for SEO.
- **Free chatbot, paid upgrades later (owner, 2026-11-04).** Replaces the pay-per-completed-job model (owner, 2026-11-01), which had replaced pay per lead. Older entries below that mention pay per job or pay per lead are history, not current. The site does not mention paid upgrades or how many there will be; the home page's treatment is open (Open question 0c). Home, carpet-cleaning pages updated; `privacy/index.html` still has invoicing wording (Open question 0d).
- The business focus moved from carpet cleaning to service companies (owner, 2026-10-31). The earlier decisions to build carpet cleaning first and make it the second page are under review (Open question 00).
- Home page message is a free chatbot (owner, 2026-11-04; was pay per completed job, 2026-11-01; was pay per lead before that).
- No pricing structure on the site: free chatbot, no paid-upgrade details yet (updated 2026-11-04).
- Home page centers on a live chatbot that offers a demo in the visitor's own site style and shows autonomous actions (follow-up email, auto-created demo bot). Headline: free chatbot so you never miss a customer.
- Core message is a free chatbot with a working demo to try first (updated 2026-11-04). Replaces the 2026-11-01 "client completes a job before we get paid" message.
- The site does not mention a guaranteed number of leads, and does not mention website, SEO, or other add-on services. Those upsells go in a follow-up email after leads are delivered.
- The chatbot is a floating corner icon (SimpleBot `chat_plugin.js`), replacing the in-page chat card and the coral #launcher button. The owner did not like having to scroll to reach the card. Decided 2026-10-21.

## Open questions
00. UPDATE 2026-11-16: carpet-cleaning/index.html now loads the carpet demo bot (14491) and its copy was rewritten around lead keywords (not published yet). Older note, 2026-11-01: carpet-cleaning/index.html still loads the home page bot (data-bot-id 3791). Its copy now says the chat is a carpet cleaning demo, so swap in the demo bot's ID before pushing. Do the city pages and industry tabs still apply? Hold further carpet-specific building until the owner decides.
0b. Original index.html copy conflicts with this plan: pricing tiers, 60+ languages, and invented stats/testimonial/logos. Rewritten to the free-chatbot message 2026-11-04.
0c. Partly resolved 2026-11-04: the home page now says other services exist (in the catch section) without naming or pricing them. Still open: should the home page mention that paid upgrades exist, and if so where and how (footer, FAQ, chat only)? The owner is unsure. Default: no mention. Also decide whether to name a number of upgrades.
0d. Open (2026-11-04): `privacy/index.html` no longer mentions invoicing or billing (reworded to setup details). Add billing wording back when paid upgrades are decided, and fill in the [LEGAL BUSINESS NAME] / [CONTACT EMAIL] placeholders. The business now has Google Workspace email (2026-11-07): creator@, hello@, demo@ and billing@chatbotglobal.com; which one is the site's contact email is the owner's choice. The legal name waits on registering the business (BUSINESS-PLAN.md, Legal and admin).
0e. Open (2026-11-04): the SimpleBot assistant (bot 3791) greeting and flow are edited in the bot platform; make sure it no longer talks about paying per job.
0a. RESOLVED 2026-09-24, updated 2026-10-21: the home chat is the owner's SimpleBot corner widget (script https://platform.simplebotinstall.com/w/chat_plugin.js, data-bot-id 3791; it renders its own #widget-chat-host in a shadow root). The earlier in-page version used chat_form_plugin.js with <div id="chat_form">. Greeting text, colors and flow are edited in the bot platform, not on the site. Open: does the bot itself collect website/business/email/phone and send the follow-up email and build the demo bot?
0. Does the home page still use industry tabs, or is it now a single free-chatbot pitch that links to the carpet page? (Tabs were discussed earlier; confirm.)
1. Who is the primary carpet-cleaning buyer?
2. What exactly does the bot do?
3. Which industries appear as tabs?
4. Is there pricing, a demo, or a booking link for the call to action? (Default: "Book a demo" placeholder.)
- Free for the first 10 clients (owner, 2026-11-17, number set 2026-11-21). The carpet page says "free for our first clients" (live 21 November, owner approved). The home page, its FAQs and the demo bots still say "The chatbot is free" with no limit; change them only with the owner’s yes. What client 11 onward pays is undecided (BUSINESS-PLAN.md, open question 00). Do not promise it stays free.

## 2026-11-27 — Month-to-month billing, retainer message
- Owner: billing is month to month. A month over 25 chats costs $49 for that month; the fee is waived in any month we're working together on a fix. Not "forever" and not "60 days".
- Right-hand "So what's the catch?" card on the home page now reads "Tired of $2,000/Month SEO Retainers?" (owner's exact text). The catch FAQ answer on the 20 trade pages carries the same message (fix it yourself, or flat $200–$300 per fix, zero retainers).
- SEO menu changed from "free for 60 days with every fix" to "free in any month we're working on a fix".
- Blog posts carry no pricing message (only "Get my free chatbot" buttons), so nothing changed there.
- DECIDED: the free limit is 25 customer chats a month (chats, not leads or messages). Aminos cannot enforce it; count chats by hand each month for now.

## 2026-11-27 — Unlimited price is $22.95
- Owner: unlimited chats cost $22.95 a month (was $49). Changed on the home page, the 20 trade pages, the SEO menu, BUSINESS-PLAN.md and the local copies of the bot prompts in 08-Aminos. Earlier dated entries above still say $49 as history. The owner's original "catch" quote ("I could easily sell this chatbot for $49 a month") is left as written in BUSINESS-PLAN.md.
- The live Aminos bots (Globa and the demo bots) still say $49 until their settings are updated; the Aminos connection was down when this changed.
- New page /demo/ (custom demo request form, same pipeline as the home form; `custom-demo.js` now reads the optional service menu).

## 2026-11-28 — Trade pages redone, Globa everywhere, monthly report
- DECIDED (owner): Globa (bot 3791) is the chat on every page, generic, not trade-specific. Its one job is getting the visitor to request a demo. Demo bots are what get sent to prospects, not what sits on the pages. Globa knows all 20 trades. The page button and Globa lead to the same request form (custom demo, n8n workflow 67p0KP7AEblNxApX, checked ACTIVE). This replaces Open question 00 and the 16 Nov carpet decision (14491).
- DECIDED (owner): no client dashboard for now. Clients get one email report a month (chats vs the 25 cap, leads, top questions, questions the site doesn't answer, suggested fixes). Process in 08-Aminos/monthly-reports. "Live lead dashboard" wording changed to the monthly report on the home page, all 20 trade pages, seo-menu, and live in Globa.
- All 20 trade pages (local, NOT committed or published): title "<Trade> Leads: Free 24/7 AI Receptionist | Chatbot Global"; "Most <trade> websites leak leads every night" problem copy; how-it-works = train it / it emails you leads / monthly report; new "What you get" section with an example lead alert built from each page's hero chat; hero price line "Free for up to 25 chats a month. $22.95 only in months you go over."; free strip removed; main buttons go to #custom-demo, chat is secondary; duplicate demo FAQ removed (visible FAQ and FAQPage schema match); "Google fix" → "website fix"; Offer (price 0) added to the Service schema; related-industries link bar (5 per page) above the footer. Script and backups in that session's scratchpad.
- Skipped on purpose: SoftwareApplication schema (no ratings to show). Still to do: a per-trade "real questions it handles" section, checked against each demo bot's knowledge, so the 20 pages aren't near-duplicates.
- Globa live settings updated ($49 → $22.95, dashboard → monthly report); copy in 08-Aminos/globa-live-2026-11-28.md. Its website knowledge still needs a re-crawl after publishing.
- PUBLISHED 28 Nov (chatbot-global f35387a): the trade pages above, home, seo-menu, sitemap dates. Blog post 2 held back (awaiting owner's yes).
- Later 28 Nov: Globa now asks which of the 20 services the visitor wants a bot for. Owner reconsidered putting each trade's demo bot on its page, then confirmed Globa on all 20 pages. Generic demo bots are never sent; each prospect gets a custom bot built from their website (08-Aminos/demo-bots/CUSTOM-DEMO-PROCEDURE.md).
- Later 28 Nov (local, NOT published yet): new "Real questions it handles" section on all 20 trade pages, just before How it works: 6 customer questions per trade, each with a one-line summary of the answer in 08-Aminos/demo-bots/services/<trade>.md (source noted in an HTML comment), then a "See it trained on your website" link to #custom-demo. Opening paragraph on the 19 non-HVAC pages now quotes a trade question instead of only "Do you serve my area?". These questions are a starting point: the owner wants them replaced with real visitor questions once chats come in (monthly report).
