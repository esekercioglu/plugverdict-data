# plugverdict-data

Open data on mains electricity supply, socket standards and plug
compatibility by country — the dataset behind [plugverdict.com](https://plugverdict.com).

Licensed **CC BY 4.0**. Use it, republish it, build on it; please attribute.

> **Status: in progress. No fact tables are published yet.**
>
> **This repository publishes only rows a person has verified against a
> source.** The website is less strict — it also publishes rows where two
> general references agree, labelled as such. That distinction is deliberate:
> a travel site saying "two references agree" is useful and honest; an open
> dataset asserting the same thing as fact is not.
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
| `verified` | A person checked this row against a source and signed it off |
| `concordant` | Two general references agree. Not independently confirmed |
| `single_source` | Only one reference carries it |
| `conflict` | The references disagree — unsettled |
| `unknown` | Neither reference has it |

Two notes on method, since they affect how much weight the grades deserve:

**Two general references, compared.** Every country row records what
Wikipedia and worldstandards.eu each say. Where they agree the row is
`concordant`; where they disagree it is `conflict` and goes to a person.

They are not fully independent — Wikipedia's article cites worldstandards
thirteen times — so agreement here is described as **concordance, never
corroboration**. Two sources that sometimes copy each other agreeing is a
weaker claim than two that never do, and the vocabulary says so.

Voltages are compared within IEC's ±10% band, because 220 V and 230 V are one
nominal supply described two ways rather than a disagreement. Socket lists
where one contains the other are treated as differing scope, not conflict:
Wikipedia lists the official standard and worldstandards what a traveller may
actually meet.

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
