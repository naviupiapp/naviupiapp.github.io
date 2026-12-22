# Navi Referral Mobile UI — Screenshot Audit

## Scope

This document records the visual and interaction decisions extracted from the three supplied mobile screenshots. The page is implemented as a responsive, buildless static page in `dist/index.html`.

The reference looks like a portrait mobile app screen around 393 px wide. The website recreates the visual language and interaction flow, while clearly marking dashboard numbers and campaigns as preview/demo content. It does not collect passwords, OTPs, UPI PINs or card details.

## Visual system

| Element | Observed / implemented treatment |
| --- | --- |
| Primary background | Deep plum/purple gradient; approximate range `#20002A` to `#6D147D` |
| Dark surface | `#25002D` / `#290034` |
| Accent green | Mint reward green, approximately `#1AF0A8` |
| Secondary green | `#80FFD3` for dates and lighter labels |
| Coin accent | Gold/yellow gradient, approximately `#FFC20D` with a darker amber border |
| Text on dark surfaces | White and soft lavender-white |
| Light surface | Very pale lavender, approximately `#F6F0F8` |
| Success state | Green `#19AA55` with pale green status pill |
| Shape language | Large rounded cards, soft pills, circular progress rings, thin separators |
| Typography | Rounded geometric sans feel; implemented with `Arial Rounded MT Bold`, `Trebuchet MS`, system fallback |
| Heading weight | Heavy / 800–900, especially reward amounts and campaign titles |
| Body weight | Regular to semibold; labels are compact and high-contrast |

## Screen A — Cashback balance

1. A dark device-style top bar with time, two small app indicators, centered black pill, signal and battery indicators.
2. Back affordance sits at top-left; `HELP` sits at top-right.
3. Centered cashback amount uses oversized mint text: `₹540`.
4. Supporting label reads `Cashback earned on Navi` in pale white.
5. The hero bottom uses a curved cut into the pale lavender balance surface.
6. Conversion strip shows a coin badge, `100 = ₹1`, a cash icon and `Get real cash`.
7. A thin progress line runs horizontally with round endpoints.
8. Balance line shows coin count, equals sign and rupee conversion.
9. The cash action is a two-column row: small gift tile on the left, wide rounded `Get ₹7 cash` action on the right.
10. A centered threshold message explains how many additional coins are needed.

## Screen B — Mega cashback campaign

1. Full-bleed dark purple campaign surface.
2. Decorative star/snowflake-like motifs are placed behind content.
3. Campaign badge uses a rounded green/gold outline, red-to-purple inner surface and two-line title.
4. White `LIVE NOW` pill with a mint status dot.
5. Uppercase date row with wider letter spacing.
6. Very large mint `Win 2X cashback` headline.
7. Subheadline states an unlock ceiling.
8. Four daily reward circles use nested rings, gold day text and dark center.
9. Coins are shown in black rounded pills under each day.
10. A white `TODAY’S OFFER` transition section follows the campaign block.

## Screen C — Referral earnings

1. Purple header has a faint square grid pattern.
2. Large centered coin balance with `Referral Earnings` subtitle.
3. Three-column translucent stats card: `Total Invited`, `In Progress`, `Completed`.
4. Stats use colored dots: grey, gold and mint.
5. Referee list uses generous horizontal rows with thin separators.
6. Each row has a circular progress ring (`1/3`, `1/1`, `0/1`).
7. Green earned-coins line is visually stronger than the name.
8. Status pills differentiate `Expired`, `Reminded` and `Completed`.

## Screen D — Share to Win / invite flow

1. Near-black purple background with small festive marks.
2. White `MORE REWARDS` pill and campaign badge at the top.
3. Large lavender `Share to` plus mint `Win` headline, with a green paper-plane motif.
4. `Win up to` label, struck-through old amount and large mint new amount.
5. Per-friend coins line includes a round gold coin badge.
6. Four vertical level cards increase in height from Level 1 to 4+ friends.
7. Cards use thin lavender borders and transparent purple fills.
8. The last card has a coin-pot accent and brighter purple fill.
9. `Know more` is an outlined button.
10. A black social-proof strip sits above the white invite section.
11. Invite section has a large dark `Share and Earn` button and a separate copy-link button.
12. Terms link and editable referral URL sit below the action buttons.
13. Sticky bottom CTA keeps `Navi app खोलें / Download` available while scrolling.

## Icons and assets

- The supplied Navi logo remains in `dist/assets/navi-logo.png` for branding consistency.
- Coin badges, progress rings, gift tile, signal bar, campaign motifs and coin pot are CSS-built so the page has no external icon dependency.
- The current implementation uses simple Unicode/CSS substitutes for the screenshot’s exact icon artwork: chevron, share mark, paper plane, sparkles, snowflakes and cash symbol.
- For true pixel-level parity, the original campaign art and icon SVGs would need to be supplied as licensed assets; the screenshot alone does not provide editable source vectors.

## Interaction map

- `HELP` scrolls to the secure-login explanation.
- Back affordances return to the top of the page.
- `Get ₹7 cash` shows a safe eligibility message; it does not claim or process a payment.
- `Know more` scrolls to terms.
- `Share and Earn` uses the native Web Share API where available and falls back to WhatsApp.
- Copy button writes the current referral URL to the clipboard.
- Save icon validates an `http`/`https` URL and stores it in browser `localStorage`.
- Download/login links open Navi’s official Google Play listing. There is intentionally no imitation login form.

## Data and trust boundaries

- Dashboard values such as `₹540`, `29,678`, `₹360`, daily coins and referee rows are presentation preview values based on the supplied screenshots.
- They are not connected to a Navi account or a reward API.
- Actual balances, offer dates, eligibility and payout must be verified inside the official Navi app.
- No password, OTP, UPI PIN, card number or personal financial data is collected by this page.

## Responsive behavior

- Main content is capped at 480 px so it reads like a phone surface on desktop.
- At desktop widths, the app surface is centered on a soft lavender background.
- At mobile widths, the app surface fills the viewport.
- The bottom CTA is sticky and includes safe-area padding for modern phones.
- Grid layouts collapse naturally through the capped width and fluid typography.

## Future pixel-perfect work

1. Replace the CSS/Unicode icon substitutes with original SVG assets.
2. Replace preview numbers with verified offer content or a backend/API response.
3. Add real analytics only after defining consent and privacy requirements.
4. If real account login is required, use Navi-authorized OAuth or an official deep link; never proxy credentials through this page.
