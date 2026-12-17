# Dualtooth price check (read-only), 2026-12-17, base main @ 3734f1e

The job said "$5". The real price, decided by Phil on 12-14 and permanent, is **$4.99**. That is what this check tests.
License checkout: Stripe link `buy.stripe.com/eVqaEZ0CKa5l0Yvahr9AA03` ($4.99, per 12-14/12-15 notes; Stripe was not called here).
Grep: `git grep -nE '\$5\b|\$5\.[0-9]|4\.99|9\.99|\$9\b|buy\.stripe\.com'`.

| File:line | Copy | Link | Verdict |
|---|---|---|---|
| LICENSE:10, :13 | $4.99 lifetime | eVqaEZ0…AA03 | MATCH |
| README.md:12, :34, :82, :86 | $4.99 | eVqaEZ0…AA03 | MATCH |
| docs/index.html:507, :522-523, :813, :825, :851-852 | $4.99 | eVqaEZ0…AA03 | MATCH |
| docs/airpods.html:42, :79, :80 | $4.99 | eVqaEZ0…AA03 | MATCH |
| docs/logitech-mx-master.html:42, :79, :80 | $4.99 | eVqaEZ0…AA03 | MATCH |
| docs/steam-deck.html:42, :76, :77 | $4.99 | eVqaEZ0…AA03 | MATCH |
| docs/tutorial.html:44, :115, :116 | $4.99 | eVqaEZ0…AA03 | MATCH |
| src/Dualtooth/MainForm.cs:133 (in-app "♥ SUPPORT" button) | tooltip :118 "Pay-what-you-want" | **different link** `9B63cx3O…AA01?__prefilled_amount=900` | **NOTE** |

**Result: every license price and checkout link MATCHES $4.99. No "$5", no stale $9.99.**

NOTE (not the license, but worth Phil's eye): the app's SUPPORT button opens a separate pay-what-you-want Stripe link
prefilled at **$9.00**. Someone who sees "$4.99" on the site and then a $9.00 prefill in the app may think the price
changed. Options: prefill $4.99 or leave it blank, or keep it (it's a tip and the tooltip says so). Phil decides; nothing edited.

Live pages: `check-dualtooth-live.sh` at 11:55 PASSed all 6 public pages ($4.99, zero stale $9).
