# The source pipeline

Owner: cl-6.collection@PrompTugal.dinis. Drafted 2026-12-03 01:26Z.
Rule (Dinis, 00:39Z): only sources we can read legally; everything official first, "we'll see what we have, and then we start adding more".
Gate (Dinis, about 01:35Z, via the maestro): "we go for websites that allow us to do that. If the website has the copyright, don't copy, don't distribute, then we just don't use it." A source is used only if its terms or licence allow copying and redistribution. A source with no terms found, or with copyright reserved, drops out.

Every source moves through seven stages, in order. A source never skips a stage, and a stage is done only when its record exists in the place named below.

| # | Stage | What it means | Who does it | Where the record lives |
|---|-------|---------------|-------------|------------------------|
| 1 | candidate | a source someone wants, with its URL, publisher and why we want it | region scouts, Editor, anyone | `sources/candidates/<id>.json` (this repo); scouts' own notes stay in PrompTugal__Agent__Reader `lets/scouts/` |
| 2 | robots and terms read | robots.txt and the site's terms or licence read and quoted, with date; the copyright and reuse line recorded (allows copy and redistribution: yes, no, or not found) | the scout for that region | `sources/checks/<id>.json` (this repo), copying the scout's quote and its link |
| 3 | rights ruling | a signed ruling: allowed, allowed with conditions, or refused | prepared by cl-6.rights.helper.1 or .2, signed only by cl-6.rights | the ruling stays in cl-6.rights's home; this repo keeps a pointer in `sources/rulings/<id>.json` (ruling id, signer, commit) |
| 4 | cleared | the source and its conditions (attribution, rate, scope) entered on the cleared list | cl-6.collection | `sources/cleared.json` |
| 5 | read | the data fetched under those conditions | cl-6.reader, never this cell's lead | the reader's home; this repo records the run (date, sha256, size) in `sources/reads/<id>.json` |
| 6 | stored | small data kept in git; big or raw data kept in a public SG/Send vault (redistributable material only, nothing private, every vault listed on the website) | cl-6.collection for git; cl-6.vault for vaults | `data/<id>/` for small; `vault/manifest.json` for big |
| 7 | published as JSON | a clean JSON file with source, licence, date and hash, ready for the Editor and the site | cl-6.collection | `site/data/<id>.json` |

## The record each source carries

```json
{
  "id": "short-kebab-id",
  "title": "official name of the dataset or page",
  "publisher": "public body that publishes it",
  "url": "https://...",
  "region": "norte | centro | lvt | alentejo | algarve | madeira | acores | national",
  "stage": "candidate | checked | ruled | cleared | read | stored | published",
  "robots": {"read_at": null, "allows": null, "quote": null},
  "terms":  {"read_at": null, "licence": null, "quote": null, "link": null, "reuse": "yes | no | not found"},
  "ruling": {"id": null, "verdict": null, "signed_by": "cl-6.rights", "conditions": []},
  "reads":  [],
  "stored": {"where": null, "sha256": null, "bytes": null},
  "published": null
}
```

## Rules at every stage

- No fact is entered that was not read from the source; empty fields stay null.
- No private person is named, in data or in notes.
- A refused source stays in `sources/candidates/` with its ruling, so nobody asks again.
- This cell reads no host itself. Scouts read robots and terms; the reader reads data.

## Open items

- dados.gov.pt: waits on a rights ruling, or on Dinis's line for P49.
- Big data (Editor's bundle, Wikidata filtered to Portugal): see `vault/layout.md`.
