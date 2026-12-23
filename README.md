# Qualifying Total Finder (prototype)

Portfolio case study: a four-step cascading selector (gender, equipment, division, weight class) that returns a powerlifting qualifying total in kg and lbs.

## Files
- `index.html` - the whole app (HTML, CSS, JS). No build step.
- `qualifying_totals.json` - the data. Loaded at runtime; a copy is embedded in `index.html` as a fallback so the page also works when opened straight from disk.

## IMPORTANT: replace the sample data
The numbers in this prototype are **placeholders**, not official USAPL totals. Before sharing publicly:
1. Replace the totals in `qualifying_totals.json` (values are in kg; `null` means no total required).
2. Set `meta.sample_data` to `false` and update `meta.version` and `meta.last_verified`.
3. Set `meta.source_url` to the real chart link and `meta.support_email` to a real address.
4. Update the embedded fallback copy in `index.html` (the `<script id="fallback-data">` block) to match, or delete that block if you only want the live JSON.
