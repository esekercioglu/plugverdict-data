# plugverdict-data

Open data on mains electricity supply, socket standards and plug
compatibility by country — the dataset behind [plugverdict.com](https://plugverdict.com).

Licensed **CC BY 4.0**. Use it, republish it, build on it; please attribute.

> **Status: in progress.** The source registry is being built now. No fact
> tables are published yet. This README describes what is coming and how
> the data is graded, so that anyone considering using it can judge it
> before it lands. Watch or star the repo if you want the first release.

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
| `high` | One first-party source (national standards body, regulator or utility), Wikipedia does not disagree, and the country has no internal variation |
| `medium` | Only a secondary source (a government travel advisory); or Wikipedia-only where no first-party source is accessible; or minor disagreement between sources |
| `low` | Unresolved conflict between sources |
| `unverified` | No source attached yet |

Two notes on method, since they affect how much weight the grades deserve:

**Wikipedia is used as a veto, never as support.** It is probably the best
single source in this domain, and it is also upstream of nearly every other
site in it. If it counted toward corroboration, a page that copied
Wikipedia plus Wikipedia itself would look like two independent sources.
So agreement never raises a grade, and disagreement always blocks one.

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
