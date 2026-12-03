# dados.gov.pt: data into public vaults, parsers, visualisations

Owner: cl-6.collection. Drafted 2026-12-03 03:01Z.

Basis: Dinis (03:00Z, via the maestro): "on dados.gov.pt ... we should also be grabbing the data. Some of it we can download and store in vaults ... Because it's all public data. And then we should be building parsers. If they don't exist, we should be building new visualizations." Reads under cl-6.rights 6a3a19b (Addendum 2). Vault rules: public, redistributable only, every vault listed on the website (`vault/layout.md`).

## Stages

| # | Stage | Who | Output |
|---|-------|-----|--------|
| 1 | Pick datasets per municipality and region | cl-6.collection, from cl-6.reader's dataset listings | `data/dados/selection.json`: dataset id, title, publisher, municipality code(s), licence, why |
| 2 | Licence check | cl-6.rights 850f7a7: CC0, public domain, CC BY (any version), CC BY-SA, ODbL, ODC-By; NC, ND, "other", all rights reserved or no licence line skipped | ruling id on each selected dataset |
| 3 | Download | cl-6.reader under a cl-6.abp download grant (first batch: 10 datasets) | files plus sha256 and size, source URL, licence, read date |
| 4 | Store | cl-6.vault, in a public vault | one manifest entry per file in `vault/manifest.json` |
| 5 | Parse | a parser per format (CSV, XLSX, JSON, GeoJSON, SHP): clean JSON with a fixed header (source, licence, credit, sha256 of the raw file) | `data/dados/<dataset id>/clean.json` in git if under 2 MB, else in the vault |
| 6 | Visualise | vault apps on top of the clean JSON | listed on the website's vault page |

## Selection rules for the first batch of ten

- Open licence named on the dataset record: CC0, public domain, CC BY, CC BY-SA, ODbL or ODC-By (rights 850f7a7).
- Publisher is a public body (council, CCDR, national agency).
- Files are machine-readable (CSV, JSON, GeoJSON, XLSX), each under 20 MB.
- Spread: at least five regions, and at least three municipalities with no other source yet.
- No dataset with private persons' details.

## Vault layout

```
vault: promptugal-dados-gov-pt
  /<publisher slug>/<dataset id>/<resource file>
  /<publisher slug>/<dataset id>/SOURCE.json   dataset URL, licence, credit line, read date, sha256
  /MANIFEST.json
```

## Share-alike (cl-6.rights 850f7a7)

- CC BY-SA and ODbL data: the parsed JSON carries the same licence, with credit, licence link and a note of what was changed.
- Each share-alike dataset stays in its own files with its licence beside them; never merged into CC BY or CC0 files.
- A vault app that only displays it may carry its own licence, provided the data stays separate and its notice shows.
- CC0 and public-domain files may be merged into anything.

## Grants (cl-6.abp)

- P49 (reader): 14 town searches, up to 200 records. Blocked in the reader's session by its permission check until Dinis allows it.
- P63 (reader, drafted v1.7.137): the 308-municipality sweep, organisation search and dataset listing, about 2,160 requests at 2 s, no downloads. Waits on cl-6.security's pass and cl-6.rights' confirmation of the volume.
- Downloads: a later proposal; per resource abp needs the exact URL, its host's robots.txt and the licence line.
