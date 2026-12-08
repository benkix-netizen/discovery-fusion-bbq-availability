# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

The site has two primary audiences, weighted equally:

- **DJs** rostered at Discovery Fusion BBQ. They are mostly on a phone and often on the go. They tell the owner which nights they're free, check when they're on, add their sets to their calendar, and send time reports after a set.
- **The owner (Buttons, Redline Artistry).** The owner builds the roster by hand in Google Sheets, and uses the roster page to check it and to export promo cards for socials.

## Product Purpose

This is Discovery Fusion BBQ's DJ site. It has two pages:

- **`index.html`** is the monthly availability form. A DJ enters their name, email and month, then marks each night Yes, Maybe or No.
- **`roster.html`** is the published roster. It has:
  - month navigation
  - a "Your name" picker
  - "Add all my sets to Calendar" and per-set calendar invites
  - a "Share this month" section with weekly and whole-month promo card downloads
  - post-set time reports (actual start and end, plus an optional note)

Success means DJs submit their availability quickly and correctly, and always know when they're on.

## Positioning

The site is built around how Discovery actually runs:

- nights are split into set-time slots
- the owner picks the DJs by hand
- promo cards come out in Redline's own style

It is part of the Redline Rostering Range hub (`redline-rostering-range`), which links here.

## Operating Context

- Static GitHub Pages site (`benkix-netizen/discovery-fusion-bbq-availability`): plain HTML, CSS and JS with no build step.
- The backend is a Google Apps Script web app bound to the Discovery Google Sheet. That script is not stored in git.
- The roster is read from the sheet's monthly `MMM YY` grid tab. That tab doubles as the invoice tab and contains weekly totals rows between the weeks.
- Availability and time-report submissions are posted to the Apps Script.

## Capabilities and Constraints

- The owner stays in control. There is no auto-picking, no auto-swapping and no automated messages to DJs. The site shows context and leaves decisions to the owner.
- Manual picks are never overwritten, and DJs can be typed in by hand.
- No paid services or new subscriptions.

## Brand Commitments

- Venue name: **Discovery Fusion BBQ**, part of Redline Artistry. Its identity colour is amber, as used on its hub card.
- Voice: casual, witty and short. Emoji are welcome. Keep it non-technical, in the owner's own voice to the crew.
- The banner images in the repo are existing assets.

## Evidence on Hand

- Real roster data and DJ names come live from the sheet.
- There are no testimonials, stats or press, and none should be invented.

## Product Principles

1. **Phone-first, half a minute.** Submitting availability or finding your sets should be quick and easy one-handed.
2. **Show, don't decide.** Surface the roster and context, and leave every pick to the owner.
3. **Never lose a submission.** Make it obvious what was sent and when.
4. **One Redline family.** Each venue stays recognisable, but stays consistent with the hub and the sister venues.
