# NYC Soccer-Permitted Athletic Fields — Lighting, Cleanliness & Nearby Shootings

Interactive map of the 409 NYC athletic fields where soccer is permitted (NYC Parks
Athletic Facilities dataset), flagged by whether they are lit, and joined to NYPD
shooting locations, 2021–2025.

- **Live map:** https://tedalcorn.github.io/nyc-field-lighting/
- Red ring = 5+ shootings within 1,000 ft (2021–2025).
- Gold star = NYC Open Play (overnight) fields; violet ring = summer-2026 extended-hours program.
- Brown polygon/diamond = parks rated Unacceptable for cleanliness at 2+ Parks Inspection
  Program inspections in the trailing year (inspections Dec 2025–Apr 2026).

**Shooting data note:** NYPD places ~40% of 2021–25 shooting records at a precinct-level
fallback coordinate rather than the true address. Those are excluded; only the ~60%
(n=3,260) with a verified location are mapped, making nearby counts conservative floors.

Sources: NYC Parks Athletic Facilities (`qnem-b8re`); NYPD Shootings 2006–Present (`5ucz-vwe8`);
NYC Parks Inspection Program — Inspections (`yg3y-7juh`) and All Sites (`buk3-3qpr`).
