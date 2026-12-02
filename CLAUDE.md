# Notes for Claude sessions

## Stale `claude/dopecuts-online-continue-e0ro7u` branch

The local working copy of this branch was reset onto `main` and had a single
commit cherry-picked onto it to resolve a merge conflict with PR #56 (phone
number update, merged into `main`). That left the remote branch under this
same name holding an older, now-superseded commit history that the local
copy no longer builds on, so a plain `git push` is rejected as
non-fast-forward.

This is expected and intentional, not a problem to fix. All real work that
was ever on this branch has already been merged into `main`:
- PR #53 — reschedule/cancel 403 fix
- PR #56 — business phone number update

Syncing the stale remote branch would need a force-push, which this
environment's permission system blocks by default. The user explicitly
approved leaving it alone (2026-11-29) since nothing of value lives there
that isn't already in `main`. Don't force-push to "fix" this unless the
user asks again.

## "Temporary Change" -- contact-info edits (2026-12-02)

Reference name: **Temporary Change**. When the user says "the temporary
changes," "Temporary Change," or asks to revert the temporary changes,
this is the section they mean -- list the items below and wait for their
explicit go-ahead before touching anything.

The user made a batch of public-facing contact-info changes and explicitly
said these are temporary: "we are going to change them back to normal, but
not now. I will let you know." Do not revert any of this on your own --
wait for the user to ask. When they do, this is the before/after reference.

**Phone number**
- Original: `(365) 323-3680`
- Current (live): `(647) 556-4991` (PR #56 changed it to `(365) 800-1014`
  first, then PR #58 changed it again to the current number)
- Locations: `client/components/Hero.tsx`, `client/components/Footer.tsx`,
  `client/components/BookingCTA.tsx`, `client/app/contact/page.tsx`,
  `client/app/book/page.tsx` (two spots), `client/app/not-found.tsx` (two
  spots), `client/app/dopecuts-ca/page.tsx`,
  `server/src/utils/bookingNotifications.ts` (`SHOP_PHONE`)

**Public contact email**
- Original: `leeroy@dopecuts.ca`
- Current (live, public-facing only): `lilfig@rocketmail.com` (PR #61 did
  the contact page; PR #63 did the rest)
- Locations changed: `client/app/contact/page.tsx`, `client/app/book/page.tsx`
  (`SHOP_EMAIL`), `client/app/not-found.tsx`, `client/components/Footer.tsx`
- Left unchanged on purpose (backend/functional, not public display):
  `server/src/controllers/auth.controller.ts` (`ALLOWED_ADMIN_EMAILS`,
  `OTP_SMS_EMAILS` -- this is the admin login allowlist, changing it would
  affect who can log into the admin panel), `server/src/scripts/seed.ts`
  (`ADMIN_EMAIL`), `server/src/utils/bookingNotifications.ts` (`SHOP_EMAIL`,
  used in the booking confirmation email template)

**Shop address / location (PR #64)**
- Original: `646 Upper James Street, Hamilton, ON L9C 2Z2`, shop name
  "DopeCuts (inside Elite Barber)"
- Current (live): removed entirely from every public page --
  `client/app/contact/page.tsx` (the whole "Location" card, including its
  `DopeCuts (inside Elite Barber)` subtitle removed earlier in PR #62, plus
  the embedded Google Map "Find Us" section), `client/app/book/page.tsx`
  (post-booking confirmation's address/Get Directions block, and the
  booking-steps sidebar "Contact Info" address line -- the `DopeCuts
  (inside Elite Barbershop)` business-name line was kept, only the address
  was removed), `client/components/BookingCTA.tsx` (the "Location" stat
  column, grid changed from 3 columns to 2), `client/components/Footer.tsx`
  (the "Visit Our Shop" block)
- Left unchanged on purpose: `server/src/utils/bookingNotifications.ts`
  (`SHOP_ADDRESS`) and `server/src/services/emailService.ts` still use the
  real address in the actual booking confirmation email, so a customer who
  completes a booking still receives it.

**dopecuts.ca "moved" page copy (PRs #59, #60)**
- Original: a "Visit Us" card (shop name + address + call/text) and the
  line "Same barber, same shop, new website."
- Current (live): no Visit Us card -- just the intro text, "Call / Text:
  (647) 556-4991" (now update this if the phone number above changes
  again), and the Book Now button. Copy reads "Same shop, new website."
  (dropped "same barber").
- File: `client/app/dopecuts-ca/page.tsx`

When the user asks to revert: restore the original values above in each
listed file/location, following the same workflow used throughout this
session (reset the local branch onto latest `main`, make the edits,
typecheck, commit, push to a fresh branch name, open a PR via `gh api`,
merge it -- merging via `gh api` sometimes gets blocked by this
environment's permission classifier inconsistently, in which case ask the
user to tap Merge themselves in the GitHub app).
