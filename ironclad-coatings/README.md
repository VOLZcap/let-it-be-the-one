# Ironclad Coatings — one-page site

A single self-contained `index.html`. No build step, no dependencies. Drop it on
Netlify, Vercel, GitHub Pages, or any host and it works.

---

## Before you launch

Search `index.html` for `[[` — every placeholder is bracketed.

| Placeholder | What it is |
|---|---|
| `[[PHONE]]` | Appears 5×: nav, hero, sidebar, footer, sticky mobile bar. Also update the `tel:` hrefs. |
| `[[CITY]]` / `[[SERVICE_AREA]]` | Hero eyebrow + footer. Local terms carry real SEO weight here. |
| `[[PRICES]]` | The three tiers and the anchor row. **Set your own real numbers.** |
| `[[REVIEWS]]` | Three testimonial slots. They are marked "Sample copy — replace" on the page. |
| `[[LICENSE #]]` | Commercial section, sidebar, footer. |
| `[[SLOTS]]` | The "install days left this month" box. Keep it accurate or delete it. |
| `[[DATE]]` | Next to the slots counter. |

Two things are not wired up:

1. **The quote form** is front-end only — it validates and shows a confirmation, but
   transmits nothing. Point it at Formspree, Netlify Forms, or your CRM. The `TODO`
   in the submit handler marks the spot.
2. **Photos.** The hero renders a generated flake floor on a canvas, which is real
   enough to launch with. Replace the "Neighbors" section with your own before/after
   shots as soon as you have ten jobs done. Nothing outsells a real driveway.

---

## Where the drive is built in

Every section is doing a specific job. If you rewrite something, keep the job.

**Hero — fear relief before feature.** The headline names the outcome the buyer is
actually afraid of ("will never flake again"), not the service. The guarantee is in
the third sentence, before any ask.

**Live flake picker — endowment effect.** People value things more once they feel
ownership. Choosing a blend is a 2-second act of ownership that happens before any
commitment, and it makes the sample-case visit feel like a continuation rather than
a sales call.

**"Four ways a garage floor dies" — the enemy is a method, not a competitor.**
Attacking rivals reads as insecure; attacking *acid etching* and *3-mil roll-on kits*
positions you as the expert and quietly disqualifies the cheap bid.

**Comparison table — the last row is the argument.** Everything above it sets up
10-year cost. This reframes you from "the expensive one" to "the one you only pay for
once," which is the only frame where a premium price wins.

**Anchor row before pricing.** $9,000 slab replacement → $7,400 tile → $4,800 polish →
*then* your $2,450. The first number a buyer sees sets the scale for every number after
it. Never show your price first.

**Three tiers, middle one flagged.** Extremes get avoided and the middle gets chosen.
The $4,600 Metallic tier's main job is to make $3,200 feel moderate — it will sell
occasionally, and that is a bonus, not the point.

**The guarantee section — risk reversal.** The single highest-leverage block on the
page. Four specific, falsifiable promises beat one vague "satisfaction guaranteed."
Transferability is deliberate: it converts the floor from an expense into resale value.

**FAQ — objection handling in the buyer's own words.** The first question is the price
objection, answered head-on rather than dodged. Answering the hardest question first
buys credibility for the seven after it.

**Quote form — commitment ladder.** Three visual taps before you ask for a phone
number. People finish what they have started, and asking for contact details on the
first field is where most contractor forms lose the lead.

**Specificity throughout.** "9 mil," "CSP-2," "24 hours," "$250 a day." Precise numbers
read as true; round claims read as marketing. This is the cheapest credibility you can buy.

---

## Two honest cautions

**Only make claims you will honor.** The 15-year warranty, the $250/day late credit and
the "we redo it free" promise are the engine of the page — and they are contractual
promises. Price them into the job before you publish them, and have a lawyer look at the
warranty language for your state.

**Keep the scarcity real.** "4 install days left this month" converts because it is
plausible for a small crew. Update it or delete it. Fake urgency that a customer catches
costs more trust than it ever earned.

---

## Design notes

- **Type** — Saira Condensed 800 (signage), IBM Plex Sans (body), IBM Plex Mono (specs
  and labels). The mono is doing real work: spec-sheet typography signals a trade that
  measures things.
- **Color** — cool concrete neutrals biased blue, one accent in resin teal. Amber is
  reserved *only* for the guarantee seal and the scarcity box, so those two read as
  different in kind rather than just louder.
- **Themes** — full light and dark palettes, including the un-stamped "system" state.
- Responsive down to 320px, keyboard-focusable throughout, honors
  `prefers-reduced-motion`.
