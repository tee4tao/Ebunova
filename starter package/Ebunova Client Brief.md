# Ebunova Client Brief

Dec 7, 2026 · @Aduragbemi

## Overview

Ebunova is a free, mobile-first web app where University of Chester students give away, sell and ask for used personal items, so good things get a new home instead of the bin. Version 1 launches for the May 2027 move-out and stays open all year.

**Tagline:** Ebunova: give it a new home. The name joins "Ebun" (gift) and "nova" (new).

### The problem

Students regularly have items they no longer need but that are still in good condition: shoes, books, kitchenware, bedding. Without an easy outlet, many of these get thrown away. Some items, such as pots and bulky goods, are also awkward to dispose of because of local waste rules. The problem peaks when students move out of halls, but it happens all year.

Early conversations with students show what they do today: one gave items to friends in her accommodation and took the rest to a charity shop; another paid a collection service to take some items away. Ebunova has to be faster and easier than those options.

### Who it is for

- **Students** at any University of Chester campus, who give away, sell or ask for items.
- **Staff** at the university, who can give items away to students.
- **The university's sustainability office**, a possible future partner (not yet confirmed).

### What makes it different

University-only marketplaces (Hazaar) and give-away apps (OLIO, Facebook Marketplace) already exist. Ebunova focuses on a verified Chester-only community, giving items away fast, safe pickup spots on campus, and a disposal guide for items nobody collects.

## Goals and success measures

Ebunova is a real service for real students, and adoption is the measure of success. It leads with move-out reuse: getting unwanted items collected quickly and for free.

**Pilot target, by end of June 2027:**

| Measure | Target |
| --- | --- |
| Verified students | At least 50 |
| Listings | More than 50 |
| Give away items collected | At least 40% |

The app will also track median days from listing to collection and weekly active users. All of these come straight from the app's own database through an admin stats page, so no paid analytics tool is needed. Any environmental figures will be reported as observed activity (items reused), not as claims about carbon or waste avoided.

## Features

Version 1 is student-to-student exchange only. Businesses, food and in-app payments come later, once the student side works.

### Version 1 features

| Feature | What it does |
| --- | --- |
| Sign-in with uni email | A 6-digit code is emailed to a @chester.ac.uk address; no passwords. An all-digits address (student number) is a student; any other is staff. |
| Profile and campus | Display name and home campus, set on first sign-in. Profile shows facts such as exchanges completed and member since. |
| Give away listings | The main, fastest flow: under a minute to list. Photos, title, category, condition, description, campus, pickup spot and a "gone by" date. |
| Sell listings | Personal used items only, paid in person (cash or transfer between the two people). One item per listing, at most 5 active, a price from £1 to £500, an "own used item" tick box and a price hint. Students only. |
| Wanted posts | Posts for things a student needs, with a description and 0 to 4 optional example photos, in their own section. They are not listings. Any student or staff member can reply, which opens a chat. Posts expire after 30 days. |
| Photos | 1 to 4 per listing (0 to 4 for a Wanted post), shrunk on the phone before upload. |
| Categories | Books & study, Kitchen, Bedding & home, Clothes & shoes, Electronics, Furniture, Other. |
| Browse, filter and search | Defaults to the student's own campus. Filters by type, category, campus and free only. |
| Map of pickup spots | A free OpenStreetMap map that pins only the pickup spot the lister chose from a preset list for each campus, with distance from the viewer. No free pins, so never anyone's home. |
| "I want this" requests | One request per person per listing; a request can be withdrawn while pending. The lister picks one person and sets a pickup time within 14 days; the item becomes Reserved. |
| Real-time chat | One-to-one chat between the lister and the chosen person, or between a Wanted poster and someone who replies. Email alert if the recipient hasn't had the chat open for 10 minutes, at most once every 6 hours per chat. Contact details are never shared automatically. |
| Mark collected and feedback | Either side marks Collected; both sides answer "Did this go OK?". No star ratings. A lister can also close a listing as "Gone elsewhere" if the item left outside the app. |
| Reports and moderation | Report button on every listing, Wanted post and profile, including a "looks like a business" reason. 3 reports from different users hide a listing or Wanted post until reviewed. Profile reports go to the admin only. |
| Admin page | Lists reports and flagged exchanges; hide or unhide listings, suspend or unsuspend users. Only the admin suspends, never the system. |
| Stats page | Verified users, listings by type, Wanted posts, Give away collected % (collected out of those collected or expired), median days to collection, weekly active users. |
| Rules pages | Terms of use, privacy notice, banned items list and a Chester disposal guide. |
| Delete my account | Removes profile, listings and photos and ends any open exchange without a no-show; old chats show "Deleted user". |
| Installable web app | Works one-handed on a phone and can be added to the home screen on Android and iPhone. |

### Later features (after version 1)

- **Local business offers:** student discounts, surplus goods and freebies from approved businesses and organisations.
- **Surplus food:** end-of-day food at low prices, with food-safety rules, collection windows and quantities.
- **In-app payments**, if ever needed.
- **Wanted alerts:** keyword matching, if people actually use Wanted.
- **More universities:** the system is built to support them from day one.
- **Summer storage scheme:** a possible joint scheme with the sustainability office to bridge the June move-out and September move-in gap.

## How it works

An item moves from Available to Reserved to Collected, with automatic rules for pickups that don't happen and items nobody wants. Each listing goes to exactly one person; several things listed together are one bundle.

### The exchange flow

1. A student lists an item with photos, a campus, a pickup spot and a "gone by" date. It is **Available**.
2. Other students press "I want this" and add a short message.
3. The lister picks one person and agrees a pickup time. The item is **Reserved** and a private chat opens between the two.
4. They meet at the pickup spot. Either of them marks the item **Collected**.
5. Both sides answer "Did this go OK?". Any problem goes to the admin page, and profile counts update.

**If nobody marks it collected:** the exchange lapses 48 hours after the agreed pickup time. For example, a Saturday pickup that isn't marked collected lapses on Monday. Often the handover did happen and nobody opened the app again, so the item does not go back on the app by itself. It becomes **Lapsed** (visible only to the lister), and the lister gets one email with two buttons: "It was collected" or "Make it available again". Only the second puts it back to Available, where the other waiting requests still stand and the lister picks again. If both sides answer "Yes" to "Did this go OK?", it counts as Collected. A no-show is recorded only when the other side answers "No-show", never automatically. If the lister never responds, the listing expires at its "gone by" date. See docs/adr/0001-lapse-does-not-reopen-listing.md.

**If nobody collects by the "gone by" date:** the listing expires and hides itself, and the lister is emailed a link to the Chester disposal guide (charity shops, council bulky waste and recycling). The date is only checked while the item is Available; a reserved item runs until it is collected or lapses.

### Accounts and safety

- Anyone with a verified University of Chester email can join, on any campus. Staff can give items away, request items and reply to Wanted posts, but cannot sell or post Wanted.
- Everyone re-verifies their email once a year. An account whose email stops working becomes read-only: its available listings are hidden until it re-verifies, but exchanges already arranged carry on.
- A suspended account's listings and Wanted posts are hidden, and its open exchanges end without a no-show for the other person.
- Banned items include weapons, alcohol, medication and, in version 1, food.
- Sales are private deals between individuals. Ebunova is not a party to them and is not liable; buyers should check items before paying. This is written into the terms that users accept at sign-up.
- Chat messages are deleted 6 months after an exchange closes. Wanted reply chats are deleted 6 months after the last message or the post's expiry, whichever is later.

### Technology and budget

The target running cost is £0 a month, with only the domain name paid for (about £10 a year). Every service below has a free tier.

| Part | Choice |
| --- | --- |
| App | Next.js, TypeScript and Tailwind, as a mobile-first installable web app |
| Hosting | Vercel (free Hobby plan) |
| Database | Supabase Postgres with Prisma |
| Chat | Supabase Realtime (messages pushed instantly, nothing runs while idle) |
| Images | Cloudflare R2 (10 GB free, no fee for serving images) |
| Email | Resend, with SPF, DKIM and DMARC set up so codes reach uni inboxes |
| Map | Leaflet with OpenStreetMap |
| Error monitoring | Sentry free tier |

The app is built solo by Aduragbemi with Claude Code, at about 10 hours a week.

## Key decisions

These were agreed during the planning discussion on 2 December 2026, with the last two added on 7 December 2026.

| Topic | Decision | Why |
| --- | --- | --- |
| Purpose | A real service, measured by adoption | Real exchanges at one university matter more than a polished app nobody uses |
| Launch scope | University of Chester only, every campus | A marketplace needs enough nearby items to be useful; code supports more universities later |
| Lead problem | Move-out reuse, but open all year | It's the original problem and happens at a predictable time; people also give things away any time |
| Businesses | Not in version 1 | Businesses only join once there are active students to reach |
| Payments | None in the app | Keeps the build simple; buyers and sellers pay each other in person |
| Staff | Give away only | Adds free items at almost no build cost |
| Map | Pins pickup spots only | Showing where students live, even roughly, is a safety and data protection risk |
| Sell limits | One item per listing, max 5 active, own-item tick, price hint | Stops Sell turning into a shop |
| Ratings | "Did this go OK?" instead of stars | Avoids revenge ratings in a small community |
| Chat | Supabase Realtime instead of refreshing every few seconds | Instant, and costs nothing while idle as users grow |
| Platform | Installable web app, not a native app | A native app would cost weeks before May |
| Validation | Keep interviewing students while building | Real listings and collections are stronger evidence than opinions |
| Lapsed pickups | A lapse never puts an item back on the app or records a no-show by itself | Most lapses are handovers nobody marked; reopening them shows items that are already gone and blames the wrong person |
| Pickup spots | Preset spots for each campus only, no free pins | A free pin could be dropped on someone's home |

## Open questions and risks

### Still open

- [ ] **Collection service name:** one student paid a service to take items away. Its name and price are unknown; Aduragbemi will ask the student. It is a direct competitor.
- [ ] **Sustainability office partnership:** there is a chance of working with them, but nothing is agreed. If they join, ask whether the university's data protection team needs to review the app.
- [x] **Wanted post expiry:** confirmed on 7 December 2026: Wanted posts expire after 30 days, with no email.
- [ ] **Campus list and pickup spots:** the full list of University of Chester campuses and the preset pickup spots for each.
- [ ] **Summer gap:** students leave in June and new students arrive in September. Version 1 does not try to bridge this; a storage scheme with the sustainability office is an idea, not a plan.

### Risks

- **Login emails landing in Junk:** university Microsoft 365 inboxes can quarantine mail from new domains. If sign-in codes don't arrive, nobody can join, so this is tested in the first weeks.
- **Email limits:** Resend's free tier allows 100 emails a day, which a busy move-out week could reach.
- **Free database pausing:** Supabase pauses free projects after 7 days with no activity. A daily ping keeps it awake.
- **Empty app on launch day:** first visitors must see real items, so 20 to 30 listings are seeded from friends before launch.
- **Competition:** Hazaar, OLIO and Facebook Marketplace already exist. Ebunova has to win on speed and convenience for giving things away.

## Timeline and launch

Version 1 is due launch-ready by 2 May 2027, two to four weeks before the summer move-out.

| Milestone | Target date | What's done |
| --- | --- | --- |
| M0 Foundations | 3 Jan 2027 | App skeleton, database, domain and email, sign-in |
| M1 First real listing | 31 Jan 2027 | Profiles, photos, Give away, browse and search; 5 to 10 friends test it |
| M2 Full exchange loop | 14 Mar 2027 | Requests, chat, collected and feedback, daily expiry rules, Sell, Wanted |
| M3 Safety, admin, polish | 18 Apr 2027 | Reports, admin and stats pages, map, rules pages, account deletion |
| M4 Launch-ready | 2 May 2027 | Installable app, rate limits and monitoring, launch kit |

**If time runs short**, features are cut in this order: the map (show the pickup spot name instead), Wanted, Sell, then the mobile speed target. Email setup, the daily expiry rules, reports, the admin page and the rules pages are never cut.

### Launch plan

Two weeks before move-out: hall posters with a QR code, messages in hall WhatsApp groups, a one-page pitch to the sustainability office, and at least 20 live listings seeded from friends.

The detailed ticket-by-ticket plan is in build-plan.md, and the full user stories are in [Ebunova v1 spec and user stories](https://claude.ai/artifact/KJ3e84hN98oMiBgKAVwPXf).
