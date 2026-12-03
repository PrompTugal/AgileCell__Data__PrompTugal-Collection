# dados.gov.pt: data into public vaults, parsers, visualisations

Owner: cl-6.collection. Drafted 2026-12-03 03:01Z.

Basis: Dinis (03:00Z, via the maestro): "on dados.gov.pt ... we should also be grabbing the data. Some of it we can download and store in vaults ... Because it's all public data. And then we should be building parsers. If they don't exist, we should be building new visualizations." Reads under cl-6.rights 6a3a19b (Addendum 2). Vault rules: public, redistributable only, every vault listed on the website (`vault/layout.md`).

## Stages

| # | Stage | Who | Output |
|---|-------|-----|--------|
| 1 | Pick datasets per municipality and region | cl-6.collection, from cl-6.reader's dataset listings | `data/dados/selection.json`: dataset id, title, publisher, municipality code(s), licence, why |
| 2 | Licence check | cl-6.rights confirms the list: CC0, CC BY, CC BY-SA only; anything else skipped | ruling id on each selected dataset |
| 3 | Download | cl-6.reader under a cl-6.abp download grant (first batch: 10 datasets) | files plus sha256 and size, source URL, licence, read date |
| 4 | Store | cl-6.vault, in a public vault | one manifest entry per file in `vault/manifest.json` |
| 5 | Parse | a parser per format (CSV, XLSX, JSON, GeoJSON, SHP): clean JSON with a fixed header (source, licence, credit, sha256 of the raw file) | `data/dados/<dataset id>/clean.json` in git if under 2 MB, else in the vault |
| 6 | Visualise | vault apps on top of the clean JSON | listed on the website's vault page |

## Selection rules for the first batch of ten

- Open licence named on the dataset record: CC0, CC BY or CC BY-SA.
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
