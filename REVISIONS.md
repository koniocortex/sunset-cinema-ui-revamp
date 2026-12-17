# Revisions from the Nov 4 review with Sanchit

Next review: **Thu Nov 12, 11:30.** `[ ]` to do · `[x]` built · `[!]` blocked on someone else.

## Global
- [x] Nav: Events · Venues · Private Screening · Gift Card · FAQ · More (Gallery, About Us)
- [x] First-visit city pop-up; selected city persists across pages
- [x] Compact page headers so content starts above the fold (desktop + mobile); section rhythm on Home stays generous
- [x] Remove breadcrumbs site-wide
- [x] Footer: Instagram, Facebook, LinkedIn icons

## Home
- [x] Hero carousel: 3 images + 1 video
- [x] Keep hero subheading, shorter (final copy from Sanchit)
- [x] View All Events: button below the listings, not top right
- [x] Destination section: ~70% gallery / 30% text
- [x] Private screening CTA goes to the new page

## Event cards
- [x] Two-line event names hold up ("SCC Gourmet Cinema: The Grand Budapest Hotel")
- [x] IP icon before the badge text
- [x] Date and time as separate fields with icons
- [x] Multi-day range: "Sat 29 – Sun 30 Aug" + single start time
- [x] View Details outlined (~60/40 against Buy Now)

## Event details
- [x] Replace Explore Venue with Buy Tickets; Buy Tickets ~80/20 over Watch Trailer
- [x] Date, time, venue as three separate data points
- [x] Right column is poster only: no details, no price
- [x] Persistent Buy Tickets bar on desktop after the banner (Sanchit to approve), always on for mobile, never disappears
- [x] Order: banner → description incl. F&B → poster → venue details → venue images → other events
- [x] Full address above the map
- [x] Terms & Conditions behind a tab next to Venue Details
- [x] Event Gallery → Venue Images; Recently Viewed → Other Events in Your City
- [x] Remove Keep Me Informed

## Checkout + membership
- [x] Info tooltip: inclusions only, no price or "each"
- [x] Proceed to Pay shows no amount
- [x] Member RSVP ticket type (₹0, switchable per event) + Membership ID on step 2, ending in Submit Order

## Other pages
- [x] Events: 9 before Load More; remove Keep Me Informed
- [x] Venues: filter by IP only; remove venue-type filter and tags
- [x] Gift Card: presets + custom amount; single form with Your Details, straight to payment; voucher stays
- [x] FAQ: remove search
- [x] Join the Club: How It Works + Benefits sections
- [x] New page: Private Screening contact form
- [x] New page: About Us (placeholder copy until Sanchit's arrives)
- [x] Gallery: All Cities stays the default (agreed in the meeting, no change)

## Blocked
- [!] Partner + media logos: need the files from Figma / Sanchit
- [!] Hero montage video: needs `assets/video/hero-montage.mp4`
- [!] LinkedIn URL: not on the live site
- [!] Final copy: hero, private screening, About Us, Join icons (Sanchit)
- [!] Full IP list for icons: 4 done; live site also has Picnic, Sky and Kids Cinema (Sanchit)

## Follow-ups outside the build
- [ ] Vasu: email Sanchit the GitHub vs Figma handoff question for Mahesh
- [ ] Sanchit: settle sessions pop-up vs separate page with Mahesh, send Mahesh's other points

## To confirm
- [ ] Sanchit: approve the desktop sticky Buy Tickets bar ("show me before final go-ahead")
- [ ] Sanchit: "Buy" vs "Book" wording. Cards and the event page say Buy; the sessions pop-up says Book Tickets; ₹0 member orders end in Submit Order
- [x] City pop-up is now a dropdown (Nov 28 feedback) with all 12 live-site cities; one `CITIES` list in `js/main.js` feeds the pop-up, header menu, footer and city fields
- [ ] Sanchit: SCC is in 13 cities but the live site and his screenshot list 12. Which is the 13th?
- [ ] Sanchit: gift card custom amount limits (₹500 to ₹50,000 are placeholders)
- [x] Vasu: promo strip now sticks inside the header on every page incl. Home; left off Join (that page is the pitch)
- [x] Vasu: removed the "Not a member yet? Join the Club" banner from the cart
- [x] Vasu: mobile buy bar now slides in once the banner's Buy Tickets scrolls off (same as desktop): one CTA on screen at all times
- [x] Vasu: contact details switched to the live site's contact@sunsetcinemaclub.in and 022-48930438 (footer, FAQ, List your Venue)

## Dec 17 review with Sanchit (~95% signed off)
- [x] Home: "Members watch free" strip removed (kept on every other page except Join)
- [x] Event page: "Other events in your city" was hidden on Bangalore/Hyderabad events because the demo data had no other events there. Added 2 demo events each for Bangalore and Hyderabad; the logic (same city as the event, hidden when none) is unchanged
- [x] Event page: poster can rotate up to 3 images (posters / partner logos) via `posters: [...]` on an event in `js/main.js`; demo on La La Land (both) and The Grand Budapest Hotel (Bangalore). Others keep a single poster
- [ ] Vasu: send Sanchit the zip of this build for Mahesh (code vs Figma handoff)
- [!] Sanchit: decide with sales whether "Members watch free" stays sitewide; copy may change (Gourmet Cinema isn't free for members)
- [!] Sanchit: Private Screening copy, About Us content; gift card default (preset vs custom)
- [!] Sanchit: call with Mahesh (~Sun Dec 20), then a feedback doc
