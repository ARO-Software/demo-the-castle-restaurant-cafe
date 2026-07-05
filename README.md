# The Castle Restaurant & Cafe — Demo Site

- **Business:** The Castle Restaurant & Cafe (مطعم وكافيه القلعة)
- **Category:** restaurant & café
- **pitch_type:** site
- **Build date:** 2026-07-05
- **Demo URL:** https://aro-software.github.io/demo-the-castle-restaurant-cafe/

## Art direction
Arabic-first (RTL), destination-dining tone drawn directly from the venue's real
photography. The signature is the **backlit vaulted arch** — the actual architectural
motif in the space (photos 1 and 3) — used as the "castle" idea in a refined, regal-but-warm
way rather than literal turrets. Palette: deep forest-charcoal night (`#131714`),
eucalyptus/sage velvet (`#A9C1AC`, from the real chairs), warm brass (`#C8A560`, from the
fry baskets and rope chandelier), and warm ivory type (`#F3ECDC`). Typography pairs
**Aref Ruqaa** (regal Arabic display / logotype), **Cairo** (clean Arabic body), and
**Cormorant Garamond** (Latin accents and prices). The logotype is a generated CSS arch
mark — no stretched image. Sections: hero · about · menu by category (mezze, grill, mains,
café, desserts — sample JOD prices marked عيّنة) · gallery · hours + Google Maps embed ·
contact. Motion is transform/opacity only (hero entrance, parallax, IntersectionObserver
reveals, sticky condensing header, gallery zoom) and respects `prefers-reduced-motion`.

## Contact CTA note
**No phone / WhatsApp number was available** for this business, so the primary contact CTA
is **"احصل على الاتجاهات / Get Directions"** linking to the Google Maps listing, with the
address and hours presented as the contact info. There is no WhatsApp/wa.me link anywhere
on the site. A future update can add a booking CTA once a number is captured.

## Files
- `index.html` — the complete single-page static site (inline CSS + JS, no backend, no trackers)
- `assets/photo-1.jpg … photo-5.jpg` — the venue's own photography (used locally, never hotlinked)
