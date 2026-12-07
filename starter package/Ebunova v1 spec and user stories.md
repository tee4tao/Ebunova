# Ebunova v1 spec and user stories

Dec 2, 2026 · @Taofeek Adeniyi

## Overview

**Ebunova: give it a new home.** Ebunova is a web app where University of Chester students give away, sell and ask for personal items, so good things get reused instead of binned. "Ebun" means gift and "nova" means new.

**Problem.** Students who are moving, or just clearing out, have shoes, books, pots and kitchen items in good condition. Today they offload them to friends, then charity shops or paid collection services, and some items end up in the bin. Some items are also awkward to dispose of because of council rules.

**Goal.** A real service measured by adoption, not a demo. V1 is student-to-student exchange only. It is open all year, and the May to June 2027 move-out is the launch moment.

**Pilot targets, by 30 June 2027:**

| Measure | Target |
| --- | --- |
| Verified students | at least 50 |
| Listings created | more than 50 |
| Give away items collected | at least 40% |

**Timeline.** The working core is ready by early May 2027, with the launch push two weeks before halls move-out. Interviews with students continue while the app is built.

## Users and roles

Anyone with a verified @chester.ac.uk address can join, from any campus. The role comes from the email format.

| Role | How it is detected | Can do |
| --- | --- | --- |
| Student | All-digits local part, e.g. 1234567@chester.ac.uk | Browse, Give away, Sell, Wanted, request, chat |
| Staff | Any other local part, e.g. j.doe@chester.ac.uk | Browse, Give away, request, reply to Wanted, chat |
| Admin | Set by hand in the database | Everything, plus the admin page |

- Sign-in is a 6-digit code sent to the uni email. There are no passwords.
- Each account re-verifies once a year. If the email bounces or isn't re-verified, the account becomes read-only.
- The data model has a University table, so other universities can be added later. Only Chester is enabled in v1.

## User stories

Each one reads "As a \_\_\_, I want \_\_\_ so that \_\_\_" and has checks that prove it is done. The IDs (US-01 and so on) are referenced by the build tickets.

### Account and sign-in

**US-01 Sign up with my uni email.** As a Chester student, I want to sign up with my uni email so that only real Chester people are on the app.

- Non-@chester.ac.uk addresses are rejected with a clear message.
- A 6-digit code is emailed and expires after 10 minutes. Five wrong tries locks the code.
- The role is set from the email format: all digits means student, anything else means staff.
- Terms and the privacy notice must be accepted before the account is created.

**US-02 Set up my profile.** As a new user, I want to set a display name and my home campus so that people know who they're dealing with and I see nearby items first.

- Display name is required. A photo is optional.
- A campus must be picked from the fixed list.

**US-03 Stay verified.** As the platform, I want each account to re-verify once a year so that people who have left the university lose access.

- Twelve months after the last verification, the user is asked for a new code on their next sign-in.
- Unverified (read-only) accounts can browse but not list, request or chat. Their Available listings are hidden until they re-verify. Exchanges already open carry on, chat included.

**US-04 Delete my account.** As a user, I want to delete my account so that my data is removed.

- The profile, listings and photos are deleted.
- Old chats show "Deleted user".
- Any open exchange ends at once with no no-show. If I was the requester, the listing goes back to Available and the lister is emailed.

### Listing items

**US-05 Give something away fast.** As a student or staff member, I want to list a free item in under a minute so that it finds a new home before I move.

- Fields: 1 to 4 photos, title, category, condition, short description, campus, pickup spot, and a "gone by" date.
- Photos are shrunk in the browser before upload.

**US-06 Sell a personal item.** As a student, I want to sell something I no longer use, such as a textbook, so that I get a little money back.

- The same fields as Give away, plus a price in GBP from £1 to £500.
- I must tick "This is my own used item".
- At most 5 active Sell listings per person, with a quantity of 1 each.
- The form shows a price hint: well below the new price.
- Staff cannot create Sell listings.

**US-07 Ask for something I need.** As a student, I want to post a Wanted post so that someone who has it can offer it to me.

- Fields: title, category, campus, description and 0 to 4 optional example photos, labelled "example photo".
- Wanted posts appear in their own section. They are not listings: no requests, pickup spot or exchange.
- Any student or staff member can send a Wanted reply, which opens a chat with the poster. It does not create an exchange or count in the stats.
- Wanted posts expire after 30 days, with no email. The poster can post again.

**US-08 Choose a safe pickup spot.** As a lister, I want to choose a public pickup spot so that I never reveal where I live.

- Pick from a preset list of public spots for each campus (halls, campus buildings). There are no free pins.
- My home address is never asked for or shown.

**US-09 Edit or remove my listing.** As a lister, I want to edit or delete my listings so that they stay accurate.

- Everything can be edited while the listing is Available, even with pending requests.
- While Reserved, the type and price are locked. The pickup spot and time change only by agreement in chat.
- Collected and Expired listings can't be edited. An Expired listing can be relisted as a copy.
- "Gone elsewhere" closes an Available listing whose item left outside the app. Pending requesters see this in the app. It doesn't count as Collected.

### Finding items

**US-10 Browse what's near me.** As a student, I want to browse listings on my campus first so that what I see is reachable.

- Filters: type (Give away, Sell), category, campus, and free only. Wanted posts have their own section with the same category and campus filters.
- Text search on the title and description.
- Newest first by default.

**US-11 See items on a map.** As a student, I want to see pickup spots on a map with the distance from me so that I can judge the trip.

- The map shows pickup spots only, never anyone's home.
- Distance uses my browser location if I allow it, or my campus if I don't.

**US-12 View an item.** As a student, I want an item page with photos, details, the pickup spot and the lister's track record so that I can decide.

- Shows the lister's completed exchanges, no-shows and member-since date.

### Exchanging items

**US-13 Ask for an item.** As a student, I want to press "I want this" with a short message so that the lister knows I'm interested.

- One request per person per listing. There is no limit on how many listings a person can request.
- The lister gets an email.
- I can withdraw a pending request. If someone else is picked, my request shows "Reserved for someone else", or "Collected" once the item has gone. No email is sent.

**US-14 Choose who gets it.** As a lister, I want to see all requests and pick one person so that I stay in control.

- Picking someone sets an agreed pickup time, within 14 days, and marks the item Reserved. This starts an exchange.
- Other requests stay pending.
- Each listing goes to exactly one person. Several things listed together are one bundle.

**US-15 Chat to arrange the pickup.** As a lister or chosen requester, I want a private chat so that we can agree the details without sharing phone numbers.

- Messages arrive in real time while the chat is open.
- An email is sent if the other person hasn't had the chat open in the last 10 minutes, at most once every 6 hours per chat.

**US-16 Mark it collected.** As either side of an exchange, I want to mark the item Collected so that it closes and counts.

- Either the lister or the recipient can mark it ("I've got it"). Collected is the one end state for Give away and Sell; there is no "sold".

**US-17 Exchange lapses.** As a lister, I want to be asked what happened when a pickup isn't marked collected so that the item is never shown as available when it has already gone.

- 48 hours after the agreed pickup time, an exchange that isn't marked Collected lapses. The listing becomes Lapsed: hidden from browse, visible only to me.
- I get one email with two buttons: "It was collected" (marks it Collected) and "Make it available again" (back to Available, with the other pending requests still there so I can pick again). Requesters are not emailed.
- If both sides answer "Yes" to "Did this go OK?", the listing becomes Collected.
- If I never respond, the listing becomes Expired at its gone-by date, with no second disposal email.
- A lapse never records a no-show by itself. See docs/adr/0001-lapse-does-not-reopen-listing.md.

**US-18 Item not collected by its date.** As a lister, I want to be told what to do if nobody takes my item so that it doesn't end up in the bin by default.

- After the "gone by" date the listing hides itself.
- The lister gets an email linking to the disposal guide page.
- The date is only checked while the listing is Available. A Reserved listing runs until it is Collected or lapses. If it lapses after the gone-by date, "Make it available again" sends it to Expired instead.

**US-19 Rate how it went.** As either side of an exchange, I want to answer "Did this go OK?" so that others can see who is reliable.

- Asked only after the item is marked Collected or the exchange lapses.
- Answers: Yes, No-show, Not as described, Other problem.
- Profiles show counts, never stars. Any "No" answer is flagged to the admin.
- A no-show is recorded only when the other side answers "No-show".

### Safety and admin

**US-20 Report a problem.** As a user, I want to report a listing, Wanted post or profile so that bad behaviour is handled.

- Reasons: banned item, looks like a business, scam, offensive, other.
- 3 reports from different users hide a listing or Wanted post until it's reviewed.
- Profile reports go to the admin page only; nothing happens automatically.

**US-21 Moderate.** As the admin, I want one page of reports and flagged exchanges so that I can hide listings and suspend accounts.

- Only the admin suspends accounts. Nothing suspends one automatically.
- Suspending hides all the user's listings and Wanted posts. Their open exchanges end with no no-show for the other person, whose listing goes back to Available.

**US-22 See the pilot numbers.** As the admin, I want a stats page so that I can track the targets.

- Shows verified users, listings by type, Wanted posts, the Give away collected percentage, median days to collection, and weekly active users.
- Give away collected % = Give away listings Collected ÷ Give away listings Collected or Expired. Listings that are Available, Reserved, Lapsed, deleted, Hidden or Gone elsewhere are not counted.

**US-23 Read the rules.** As a user, I want clear terms, a privacy notice, a banned items list and a disposal guide so that I know where I stand.

- The terms say sales are private between individuals and Ebunova is not a party to them.

## Product rules

### Listing lifecycle

&#91;embedded content: listing lifecycle · 5 states\]

> The diagram above predates 7 December 2026. There are now 6 states:

- **Available**: open to requests.
- **Reserved**: has an open exchange.
- **Collected**: handed over, marked by either side. Final.
- **Lapsed**: the exchange lapsed and the lister hasn't said what happened. Only the lister sees it.
- **Expired**: the gone-by date passed while Available, or a lapse was not resolved by the gone-by date. Final.
- **Hidden**: taken down by 3 reports or the admin. Returns to its previous state when unhidden.

A lapsed listing goes back to Available only when the lister says so. A pickup time can be set for any day within 14 days, because the 48 hours count from the agreed pickup time. Deleting a listing and "Gone elsewhere" are lister actions, not states.

### Listings

- **Types:** Give away, Sell, Wanted.
- **Photos:** 1 to 4 for Give away and Sell. 0 to 4 optional example photos for Wanted posts.
- **One recipient:** each listing goes to exactly one person.
- **Categories (fixed):** Books & study, Kitchen, Bedding & home, Clothes & shoes, Electronics, Furniture, Other. Add more only if Other passes 20% of listings.
- **Campus:** picked from the University of Chester campus list.
- **Pickup spot:** a public place chosen by the lister from the preset list for each campus. The map pins only this spot.
- **Sell limits:** one item per listing, at most 5 active per person, a price from £1 to £500, "my own used item" ticked, and a price hint shown.
- **Banned:** food and drink, alcohol, tobacco and vapes, medicines, weapons, counterfeit goods, animals, and anything illegal.

### Trust

- After each exchange, both sides answer "Did this go OK?". There are no star ratings.
- Profiles show completed exchanges, no-shows and the member-since date.
- A report button sits on every listing and profile. 3 reports from different users hide a listing.
- Only the admin suspends accounts.

### Privacy and legal

- Terms of use: sales are private between individuals, Ebunova is not a party to them, and the banned list and conduct rules apply.
- A privacy notice covers UK GDPR. Only email, display name, campus, listings, photos and messages are stored.
- Chats are deleted 6 months after an exchange closes. Wanted reply chats are deleted 6 months after the last message or the post's expiry, whichever is later. Accounts can be deleted at any time.
- Home addresses are never collected. The map shows only pickup spots.

### Email

- Emails go out only for sign-in codes, new requests, new messages while away (at most once every 6 hours per chat), lapses (to the lister) and expired listings.
- SPF, DKIM and DMARC are set on the domain from day one.
- Sign-in uses a code rather than a link only, because uni Microsoft 365 link scanning can use links up before the user clicks.




## Out of scope and open questions

**Not in v1:** in-app payments, business accounts and offers, food listings, star ratings, a native app, matching alerts for Wanted posts, and summer storage between move-out and move-in.

**Later phases:**

1. Business and organisation offers: discounts, surplus goods, freebies, with admin approval.
2. Surplus food, with food-safety rules.
3. Sustainability features: a moving-out mode, keyword alerts, a summer storage scheme with the sustainability office, and reuse stats for the university.
4. Other universities.

**Open questions:**

- [ ] Will the sustainability office partner, and does the university's data protection team need to review the app?
- [ ] Confirm the full University of Chester campus list and the preset pickup spots.
