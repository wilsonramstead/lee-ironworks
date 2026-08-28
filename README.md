# Lee Ironworks — demo site

Unsolicited demo built by Wilson Innovations. **Not the business's official site.**
Live at https://wilsoninnovations.net/lee-ironworks/

- **Wave:** 80 (south file), lead index 8
- **Built:** 2026-08-27
- **Tier:** 2 — dark glow showpiece (aurora + film grain + glass panels + gradient text)
- **Fonts:** Asset (display, hero only) + Inter (body)
- **Palette:** anvil-grey canvas `#1a1e23` / anvil light `#aab5c1` / forge-ember copper `#d1552a`
  with `#f4a768` highlight and `#8c2f10` deep, plus an arc-blue `#4f6a86` aurora blob.
  Deliberately kept off the near-black + bright-orange + silver lane already used by
  big-daddy-restoration and jdb-auto-body.

## Business facts used (all sourced, nothing invented)

| Field | Value | Source |
|---|---|---|
| Name | Lee Ironworks | Google Business Profile |
| Owner | Jeff Lee | named in reviews ("Jeff Lee is the best…") |
| Phone | (941) 625-9555 | GBP — **landline** |
| Address | 4149 Electric Way, Port Charlotte, FL 33980 | GBP |
| Rating | 5.0 across 15 Google reviews | GBP |
| Hours | **none published** | GBP has no hours — the site says so and says to call |

Five Google reviews are quoted verbatim, attributed first name + last initial, no dates.
Reviewer typos are preserved rather than silently corrected; only stray double spaces were
normalized out. No certifications, license numbers, founding years, service radius, pricing
or email address are claimed anywhere — none of those were evidenced.

The hero angle is the strongest asset on the listing: reviewer **Ben F.** identifies himself as
a retired quality manager who ran a weld inspection department for 30 years, and vouches for
the welds. That is presented as *his* review, not as a certification claim by the shop.

No contact form (phone/directions CTAs only). No SMS CTA anywhere, because the listed number is
a landline — worth confirming on the call whether Jeff takes texts on a mobile.

## Images

No first-party photos exist on the GBP (0 own photos), so all four are licensed Unsplash stock
standing in as placeholders. Alt text describes what is actually in each frame and never claims
it is Jeff's shop or Jeff's work.

| File | Unsplash ID | Used for |
|---|---|---|
| `img/hero-arc.jpg` | `photo-1569950044272-e04b4b26300a` | hero background |
| `img/og-lee-ironworks.jpg` | `photo-1569950044272-e04b4b26300a` | og/twitter card (1200×629 crop of the hero) |
| `img/grinder-sparks.jpg` | `photo-1734888369502-3e01d4c0a46e` | "Thirty years of judging welds" band |
| `img/bench-weld.jpg` | `photo-1665492302891-502760d2d888` | "Bring the part anyway" split |
| `img/steel-stock.jpg` | `photo-1761479867761-7a8b11f54449` | "You don't have to bring the metal" split |

All IDs checked against `websites/*/index.html`, `websites/*/README.md` and `templates/*/index.html`
immediately before download and again immediately before commit — zero portfolio overlap. Every
image was viewed before use. All re-encoded ≤350 KB.

## Call items for Wilson

1. **Opener — no hours on Google.** The listing publishes no hours at all, so anyone who finds
   him has no idea when he is open. That is the free, obvious, non-salesy way into the call, and
   the demo already handles it honestly ("Lee Ironworks does not post hours on its Google
   listing, so a phone call is the way to…").
2. **The inspector review is the hook.** Lead with it: a retired 30-year weld-inspection manager
   publicly vouching for his welds is better proof than any certificate, and right now it is
   buried on page two of his Google reviews. The demo puts it in the second section and again as
   the featured review.
3. **Photos.** Zero own photos on the profile. Ask for shots of the shop, the steel rack, and
   finished pieces — especially the steel turtle and the Victorian lamp holder. Every stock image
   here gets swapped the moment he sends real ones.
4. **Landline / texting.** (941) 625-9555 is a landline, so nothing on the site offers to text.
   Ask whether he wants a mobile number added for photo-by-text quoting — that is a natural
   upsell and a real convenience for "here's the broken part" inquiries.
5. **Painted phone check.** Confirm the number on the shop sign / truck matches (941) 625-9555
   before anything goes live.
6. **Website status.** Verified as having no website at enrichment. Re-check at the call — leads
   age.
7. **Confirm the service list.** The site only claims what the reviews evidence: repair work,
   support brackets and structural welds, antique/one-off pieces, and steel stock on hand. Ask
   whether he also does mobile/onsite work, aluminum or stainless, or trailer/marine work — all
   of those are common in Port Charlotte and none of them are claimed here because none were
   evidenced.

## Notes

- `<meta name="robots" content="noindex, nofollow">` is set — **remove it when the site goes live.**
- Self-contained single file: inline CSS and JS, no build step, no external JS.
- Scroll reveals are JS-gated (`.js .rv`), so with JavaScript disabled every section renders fully
  visible. All motion is disabled under `prefers-reduced-motion`.
- Reviews render in a 2-column grid on desktop, 1 column on mobile. No fixed bottom call bar.
- Exactly one "Website by Wilson Innovations" credit, in the footer.
