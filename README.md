# plugverdict-data

Open data on mains electricity supply, socket standards and plug
compatibility by country — the dataset behind [plugverdict.com](https://plugverdict.com).

Licensed **CC BY 4.0**. Use it, republish it, build on it; please attribute.

> **Status: in progress. No fact tables are published yet.**
>
> This repository will not publish a copy of the Wikipedia mains-electricity
> table. That table is public, well maintained, and nobody needs it
> republished. What is intended here is the material that does not exist as
> structured open data: plug-into-socket compatibility **including whether
> earth survives**, and device-class voltage tolerance and load type. Country
> supply data will accompany those as context, graded and sourced, not as the
> product.

## What this is

Most published plug-and-voltage data is a flat country lookup, copied from
site to site, with no indication of where any given value came from or how
confident anyone is in it. This dataset differs in three ways:

1. **Every fact carries its sources**, including the extracted quote or
   table cell the claim rests on, where in the document it was found, and
   the date it was retrieved.
2. **Confidence is derived, never hand-typed** — it follows mechanically
   from what kind of source was found and whether sources agree. See below.
3. **Variation is modelled, not flattened.** Countries differ in *how*
   they vary — clean regional boundaries, mixed standards with no
   geographic pattern, or an active transition correlating with building
   age. These need different advice, so they are stored as different things.

## Planned contents

| File | Contents |
|---|---|
| `countries.csv` | Supply voltage(s), frequency, current and legacy socket types, variation type, sources, confidence |
| `regions.csv` | Child rows where variation is geographic, with search aliases |
| `plug_types.csv` | The IEC letter types, earthed or not |
| `compatibility.csv` | Which plug physically inserts into which socket — **and whether earth is preserved** |
| `device_classes.csv` | Device categories with voltage tolerance, load type and typical wattage band |
| `schema.json` | Field definitions, types and permitted values |
| `CHANGELOG.md` | Every released change |

Each table ships as both CSV and JSON.

The compatibility table is the one worth highlighting. A Type C plug fits a
Type F socket but drops the earth connection — a distinct verdict, not a
footnote, and almost nobody publishes it.

## How confidence is graded

Grades are derived from the evidence, not asserted:

| Grade | Meaning |
|---|---|
| `high` | One first-party source (national standards body, regulator or utility), Wikipedia does not disagree, the country has no internal variation, and a person has not flagged it |
| `medium` | Wikipedia-only; or only a secondary source such as a government travel advisory; or minor disagreement between sources. **Most rows are here, and each carries a review flag until a person checks it** |
| `low` | Unresolved conflict between sources |
| `unverified` | No source attached yet |

Two notes on method, since they affect how much weight the grades deserve:

**Wikipedia can support `medium`, and can veto `high`.** This changed on
2026-08-29 and the reason is worth stating plainly, because the earlier rule
was stricter.

Originally Wikipedia was veto-only: able to block a `high` grade, never to
support one. That is the right rule if national authorities publish the
facts. A verification pilot found they largely do not — a systematic sample
of 20 countries yielded a usable first-party quote for **two**. Standards
bodies sell the documents containing the number; utilities keep it off the
web. Veto-only would therefore have left roughly nine countries in ten
permanently `unverified`, and an empty dataset is not a rigorous one.

So Wikipedia now sets a floor of `medium` where nothing better exists. What
did **not** change:

- It still cannot support `high`. That still needs a first-party source.
- It still vetoes: disagreement drops a row to `low`, whatever else agrees.
- A Wikipedia-only row stays in the review queue until a person signs it off.
- Agreement is never counted as corroboration. `medium` claims one source,
  named — which is exactly what it is.

The citogenesis argument is untouched by this. It was an argument against
Wikipedia appearing to be a *second* source; a `medium` grade never claims a
second source.

**Travel blogs, adapter retailers and aggregator sites are excluded
entirely.** They copy each other. Three of them agreeing is one source
repeated three times.

Where sources genuinely conflict, both values are published with their
sources. Conflicts are surfaced, not silently reconciled.

## Reporting a correction

**If you live somewhere and the data is wrong about it, please open an
issue.** This is the most valuable input the project receives.

Standards documents are good on head facts and weak exactly where this data
needs to be strong: whether legacy sockets are still common, how mixed the
mixed countries really are, whether a transition has actually finished.
Those are lived-reality questions, and residents are the only real source
for them.

Two things make a report immediately usable:

- **Say what you are basing it on** — your own home or workplace, trade
  experience, a local regulation, a photo. All are welcome, and they are
  weighted differently, so it helps to know which.
- **Say roughly when.** A description of the wiring in 2015 may describe a
  transition since completed.

Reports from residents inform exception notes and variation judgements.
They do not silently overwrite a sourced standards fact — where they
conflict, both get recorded and a human looks at it.

## Citing

> plugverdict-data, retrieved YYYY-MM-DD, https://github.com/esekercioglu/plugverdict-data — CC BY 4.0
