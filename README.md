# NYC Athletic Fields — Lighting, Cleanliness & Nearby Shootings

Two cross-linked maps of NYC Parks athletic facilities, flagged by whether they are lit
and joined to NYPD shooting locations, 2021–2025.

- **Soccer-permitted fields:** https://tedalcorn.org/nyc-field-lighting/fields/
  409 fields where soccer is permitted; 47 lit (12%).
- **Basketball courts:** https://tedalcorn.org/nyc-field-lighting/courts/
  1,435 active courts at 654 park sites; 81 courts lit (6%). Shown as sites, not
  individual courts, since a playground commonly holds several adjacent courts.

The two maps sit at parallel paths so neither is the privileged one. The site root
redirects to `/fields/`, and `/courts.html` (where the courts map was first published)
redirects to `/courts/`, so previously-shared links keep working. `tedalcorn.github.io/
nyc-field-lighting` also redirects here — `tedalcorn.org` is canonical.

Shared legend:
- Red ring = 5+ shootings within 1,000 ft (2021–2025). 45 field facilities; 147 court sites.
- Violet ring = summer-2026 extended-hours program. Gold star (fields tab) = NYC Open Play
  overnight fields — a soccer-only program, so there is no equivalent on the courts tab.
- Brown polygon/diamond = parks rated Unacceptable for cleanliness at 2+ Parks Inspection
  Program inspections in the trailing year (inspections Dec 2025–Apr 2026).

**Lighting note:** `field_lighted` is a binary has-fixtures flag, not a schedule. Both maps
report it as Parks records it. Court sites carry a third state, *partly lit*, where some
but not all courts at a site have fixtures.

**Shooting data note:** NYPD places ~40% of 2021–25 shooting records at a precinct-level
fallback coordinate rather than the true address. Those are excluded; only the ~60%
(n=3,260) with a verified location are mapped, making nearby counts conservative floors.

Sources: NYC Parks Athletic Facilities (`qnem-b8re`); NYPD Shootings 2006–Present (`5ucz-vwe8`);
NYC Parks Inspection Program — Inspections (`yg3y-7juh`) and All Sites (`buk3-3qpr`).
