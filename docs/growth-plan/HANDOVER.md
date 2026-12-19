# Handover: Door Growth Plan (draft v1)

**For:** Claude Code on Duncan's desktop, which has the full business context.
**From:** a cloud Claude Code session (7 Nov 2026) that had only partial context: the live Hostfully listings, public web research, and this repo (which holds only `your-key-field-form.html`).
**Your job:** review and correct the draft using what you know about the business, then turn it into a plan we can run.

---

## 1. What Duncan asked for

> "I want to create a plan for growth of our business. Strategically how can we grow and what are the main flows of new units.
> Right now we depend on inbound leads from Google, word of mouth, and existing clients.
> What I am thinking of is if we can start to target smaller operators with 5–10 units that might be struggling to compete and we can offer to buy them out at a low amount. We don't want to pay a premium for a company that feels they are the best. We want to put together 10–20 deals of 5–20 (or more) units that the company has under management.
> Get cr stove and research how people build similar companies in more mature, competitive markets like Florida."

- "cr stove" was unclear. The cloud session read it as **"get creative"** and added a creative-plays section. **Ask Duncan what he meant.**
- His requirements: no premium prices, target struggling or tired operators, and 10–20 deals of 5–20+ units each, which adds roughly 100–250 units.

## 2. What was produced

- **Published plan (private page):** https://claude.ai/artifact/RpHoAaEpcbcxpVXHmbZvHx
  - Read it with the Artifact tool (`action: "read"`), not WebFetch. To update the same page, publish with that `url`.
- **Source file:** `docs/growth-plan/growth-plan.html` (a copy of the published page, including a small JavaScript deal calculator).

Plan sections: (1) where we stand, (2) six flows of new units, (3) the acquisition program, (4) the deal calculator, (5) lessons from Florida and the US, (6) creative plays, (7) 12-month roadmap, (8) risks, (9) next 30 days.

## 3. Facts the cloud session used (check these)

| Fact | Source | Confidence |
|---|---|---|
| 139 active Hostfully listings, estimated at **~130 real units** after removing duplicates ("NEW" copies) and combined listings ("Entire House", "3 Suites") | Your Key Ops MCP `hostfully_properties` | Medium. You know the true count |
| Clusters: 1010 6th St SW (~14), 135 13th Ave SW (~9), Sage Hill Rise (6), 10136 95th St NW Edmonton (6), 730 2nd Ave SW (5) | Same | Medium |
| Other locations: Airdrie, Chestermere, Cochrane, De Winton | Same | High |
| 3,937 rows on Calgary's open-data "Map of Short Term Rentals" (dataset `xmzy-ebse`); detail columns came back blank through the public API | data.calgary.ca, row count via the Socrata API | High for the count; usefulness for prospecting unknown |
| "~3% share of Calgary STRs" | 130 / 3,937, including non-Calgary units | Rough |

## 4. Assumptions to replace with real numbers

The cloud session did not know these. Every figure in the plan that depends on them is illustrative:

- **Management fee %.** Calculator default is 20%.
- **Average gross booking revenue per unit per year.** Default is $38,000.
- **Contribution margin on fee revenue.** Default is 40%.
- **Current owner retention or churn rate.**
- **Unit targets by flow** (e.g. inbound +25–35/yr, referrals +20–30/yr). These are planning guesses. Replace them with actual sign-ups by source over the last 12–24 months.
- **Roadmap curve** (~145 → 190 → 250 → 300 units by quarter in 2027). Rebuild it from real capacity: coordinators, cleaners and cash.
- **Referral fee** ($250–500) and **per-door bounty** ($1,000–2,500). Check these against current owner acquisition cost.

## 5. The strategy in brief (so you can challenge it)

1. **Six flows of new units:** inbound/SEO; formalized referrals; **buying out small operators (the main bet)**; converting owners who self-manage; density in buildings and with developers; adjacent markets (Edmonton, Airdrie, Cochrane, Okotoks, Bow Valley).
2. **Acquisition approach:** buy owner contracts, not companies. Use **asset deals** where each owner signs our management agreement, and **pay only for units we keep.**
   - A. Revenue-share exit: no cash at close; the seller gets 20–30% of fees on their units for 24 months. This is the default.
   - B. Per-door bounty: $1,000–2,500 per unit still with us after 90 days.
   - C. Small cash at close (15–25%) plus a 12–24 month earnout, for books of 15+ units.
   - D. Merge-in for equity or profit share (a small-scale version of Pavilion).
   - Market reference: brokers quote 1.0–2.0x annual management fees for small managers. Our target is about 0.3–1.0x, justified by focusing on tired, owner-dependent sellers.
3. **Volume:** about 150 operators identified → 75 contacted → 40 conversations → 25 term sheets → 15 closes. Calgary alone likely doesn't have 150 operators of this size.
4. **Lessons from mature markets:**
   - Vacasa: about 200 acquisitions run centrally, high owner churn, sold to Casago for about $130M.
   - VTrips (Florida): regional, dense roll-up.
   - Pavilion (Oct 2026): 20 operators in one closing; sellers rolled equity and kept local brands; back office centralized.
   - Common lesson: retention is what matters.
5. **Creative plays:** "try before you buy" back-office service for small operators; a public exit offer; groups of 3–4 tiny operators joining at once; cleaning companies as scouts; realtor and developer channel; mid-term and corporate stays to keep owners.

## 6. What the desktop session should do

1. **Correct the facts:** true unit count, markets, fee structure, economics, team size and ops capacity.
2. **Reality-check the strategy against what you know:**
   - Have we tried buying a book before? What happened?
   - Do we know operators who are already struggling? Name them.
   - Are any competitors also buying up operators?
   - What are cash and financing limits for earnouts?
   - Which markets do we actually want? Is the Bow Valley realistic?
   - Can our ops team absorb 15–20 new units a month?
3. **Build the target list:** small operators and co-hosts in Calgary, Edmonton and nearby towns, with signals of motivation (see the plan, §3).
4. **Verify regulation:** whether Calgary's April 2025 STR "company licence" applies to managers like Your Key, and Canmore's rules for managers based outside the town.
5. **Produce the documents to run the program:**
   - Template letter of intent (LOI), revenue-share agreement and non-solicit, for a lawyer to review.
   - Owner transition letter.
   - 90-day integration checklist, building on the existing onboarding form.
   - Outreach scripts.
6. **Update the plan:** republish the artifact with the same `url`, or write a new version, and replace every placeholder number.

## 7. Open questions for Duncan

- What did "cr stove" mean?
- Is the 10–20 deal goal for 12 months or longer?
- How much cash is available for acquisitions, and is there appetite for debt or investors?
- Is giving equity to sellers (option D) acceptable at all?
- Who on the team owns the acquisition pipeline?

## 8. Sources used

- Skift, Pavilion roll-up (Oct 2026): https://skift.com/2026/10/05/how-pavilion-rolled-up-20-vacation-rental-property-managers-in-a-business-model-twist-exclusive/
- Florida broker valuation article: https://www.yourfloridabusinessbroker.com/6127-2/
- CT Acquisitions valuation guide (sell-side): https://ctacquisitions.com/guides/vacation-rental-management-business-valuation/
- CT Acquisitions M&A guide (buyer landscape: iTrip, Casago, Evolve, AvantStay): https://ctacquisitions.com/ma-advisor-for-vacation-rental-management/
- Parkland valuation multiples: https://parklandcp.com/guides/property-management-valuation-multiples-2026-guide/
- RedAwning acquisition guide: https://www.redawning.com/pm/post/how-to-acquire-vacation-rental-management-company
- Largest Florida managers: https://rapideyeinspections.com/blog/largest-vacation-rental-management-companies-florida/
- VTrips deals (Rentals United): https://rentalsunited.com/blog/vacation-rental-ma-investment-deals/
- Vacasa: https://en.wikipedia.org/wiki/Vacasa
- Calgary STR open data: https://data.calgary.ca/Business-and-Economic-Activity/Map-of-Short-Term-Rentals/xmzy-ebse
- Calgary STR licence changes: https://calgary.ca/for-business/licences/short-term-rentals/business-licence-changes.html
- Canmore STR rules: https://canmore.ca/your-business/permits-and-licenses/bnbs-and-short-term-rentals

Caveat: valuation multiples come mostly from sell-side brokers and advisors. Treat them as asking-price benchmarks, not proof of what deals close at.
