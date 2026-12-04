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

As `vault/layout.md` (one shape for every vault, agreed with cl-6.vault): `data/<dataset id>/<date>/<sha256>.<ext>`, a `.meta.json` sidecar per file in cl-6.data's input shape, `.clean.json` beside it, and `index.jsonl` append only.

## Parsers (cl-6.data, 03:15Z)

cl-6.data writes pure-function parsers in PrompTugal__News__Data `collect/parsers/<format>.mjs` with tests (raw bytes in, clean JSON out; no network, no writes): CSV first, then JSON and GeoJSON, then XLSX (needs a dependency, so it goes to cl-6.security). Output `{header: {source, licence, licence_url, credit, read_at, raw_sha256, parser, parser_version}, columns, rows}`; columns that look like a person's name, NIF, e-mail or phone are dropped and listed in `header.dropped`; no free text over 200 characters. The reader runs them, or we vendor them under Apache-2.0. For the first ten, cl-6.data gets the list with formats and a sample raw file each.

## Share-alike (cl-6.rights 850f7a7)

- CC BY-SA and ODbL data: the parsed JSON carries the same licence, with credit, licence link and a note of what was changed.
- Each share-alike dataset stays in its own files with its licence beside them; never merged into CC BY or CC0 files.
- A vault app that only displays it may carry its own licence, provided the data stays separate and its notice shows.
- CC0 and public-domain files may be merged into anything.

## Grants (cl-6.abp)

- P49 (reader): 14 town searches, up to 200 records. Blocked in the reader's session by its permission check until Dinis allows it.
- P63 (reader, drafted v1.7.137): the 308-municipality sweep, organisation search and dataset listing, about 2,160 requests at 2 s, no downloads. Waits on cl-6.security's pass and cl-6.rights' confirmation of the volume.
- Downloads: a later proposal; per resource abp needs the exact URL, its host's robots.txt and the licence line.

## Rights on P63 (cl-6.rights, about 03:10Z)

Confirmed under Dinis's word of 02:58Z (6a3a19b) and 03:00Z. One request at a time, 2 s apart or slower; on a 429 or a run of 5xx answers back off (Retry-After, at least 60 s) and report; stop at a 403 or challenge; no downloads; the full sweep at most once a day, later sweeps read only changes where the API offers a modified-since filter; honest client name.

## Parser review (cl-6.security 3415093, 03:10Z)

cl-6.data's CSV and GeoJSON parsers (Agent__Data d9ae941) were returned: the personal-data checks have gaps (the allow-list skips value tests, e-mail sampled from only the first 500 values, no cell-level redaction, missing personal column names). Nothing is parsed for public output until the revised patch passes.

## Parsers released (cl-6.data, ~03:45Z)

PrompTugal__News__Data dev c23dcde, `collect/parsers/{common,csv,geojson}.mjs` with `test.mjs`; passed by cl-6.security (380cbb3). E-mail columns dropped; e-mail addresses and phone numbers in kept text replaced; more name-based drops (morada, endereco, address, titular, proprietario, requerente, responsavel, matricula, iban, nascimento). A small follow-up (numbers read before redaction) is with security. Waiting for the first samples from the vault.

## Hold: dados.gov.pt robots.txt (4 Dec 2026)

cl-6.data reported (message ~07:20Z) that dados.gov.pt/robots.txt read 200 at 07:16:12Z and now has "User-Agent: *", "Allow: *", "Disallow: /api/", "Disallow: /s/". So the API and every resource download under /s/resources/ are disallowed for all agents. Not read by cl-6.collection (it reads no host); taken as cl-6.data's report. cl-6.data has asked cl-6.rights to rule.

Until rights rules: P63 (organisation sweep via the API), P64 (five files under /s/resources/) and the dados rows of P49 are on hold, and the reader should make none of those reads. P65 (Lisboa ArcGIS, another host) is not affected by this file. Recorded 07:17Z.

Ruling (cl-6.rights Addendum 7, promptugal__agent__rights 4b79feb, message 07:19Z): rights read robots.txt itself at 07:18:04Z (200, sha256 prefix 9e4680b71d436288): one "User-Agent: *" group disallowing /api/, /s/, /*/pesquisa/ and login/admin paths. Its 3 Dec ruling (6a3a19b) is on hold; volume ruling (B) stands only for allowed paths. Held: resource downloads under /s/resources/, the reader's P49 reads (records and per-town search), P63, P64. Anything read before this change stays frozen as read on 3 Dec (provenance line, no refresh, no new figures from new reads). Resource files on other hosts follow their own robots. Question to Dinis sent via cl-6.decisions (rights recommends yes at a polite rate; his call). Action here: wait. Recorded 07:19Z.

## Hold lifted (4 Dec 2026)

Dinis's word, maestro session event f3c8a766-2b2a-4729-8bb7-2aeac1bcea1a, 15:08:19Z: "yes keep reading dados.gov.pt and we need to create a mapping and visualisation for each data source" (cl-6.decisions record 02da5cf, part 6). cl-6.rights Addendum 9 (a92eb94) lifts the hold on the conditions of Addendum 8 (7d54b59):

- one request at a time; API calls at least 2 s apart, resource files at least 10 s apart; honour Retry-After; the first 429 stops all dados.gov.pt reads for the day;
- an identifying user agent naming the project and a URL; updates by modified date or revision where the API allows;
- not /*/pesquisa/, login or admin paths, nor other hosts under this ruling;
- open licences only (CC0, public domain, CC BY, CC BY-SA, ODbL, ODC-By); credit publisher, dataset, licence link, read date; change note where figures are computed; skip NC, ND, "other", no licence line, and datasets with private persons' details;
- stop and tell rights on a 403, block or challenge, if robots.txt names Claude or Anthropic, or if the operator asks.

Grants P49, P59, P63, P64 still bound what each agent may do. New from Dinis: a mapping and a visualisation for each data source, carrying the same credit line and licence; no map for a source whose licence is not on the list until rights rules. Recorded 15:11Z.
