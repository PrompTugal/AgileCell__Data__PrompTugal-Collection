# The vault: what goes in, its layout, its manifest

Owner of contents and manifest: cl-6.collection. Creator and keeper of the vaults: cl-6.vault (newsroom squad, being named). Updated 2026-12-03 01:48Z.

## Dinis's rules (via the Editor, 01:48Z)

- Keep nothing private.
- A vault holds only material whose licence allows redistribution.
- Every vault is public, with a public read key.
- Every vault we share is listed on one page of the website.

Git keeps the manifest; the bytes live in the vault. Raw stays raw: no file in a vault is edited after it is stored; a cleaned version is a new file with its own hash.

## What goes in

| Item | Source | Licence | Status |
|------|--------|---------|--------|
| Wikidata, Portugal | Wikimedia bulk dumps (dumps.wikimedia.org), filtered to Portugal | CC0; credit "Wikidata (CC0)" with dump date | cleared by cl-6.rights W1 (bc02a3c); needs Route B (stream the dump outside a container) and someone to run it |
| dados.gov.pt datasets | publishers on dados.gov.pt | open licences only (CC0, CC BY, OGL, ODbL, CC BY-SA), per dataset | waits on D1 (robots 500) and Dinis's line for P49 |

Withdrawn: the Editor's first-pass bundle (editor-lets-2026-12-03.tar.gz, sha256 abf1b94c...a1a2). It held class B material, so under the rules above it may not go in a vault; its vault and copies were deleted at 01:47:43Z on Dinis's word.

## Layout (one shape for every vault, agreed with cl-6.vault 03:05Z)

One public vault per family: `promptugal-dados-gov-pt`, `promptugal-wikidata-pt` (later `promptugal-wikipedia-pt`, `promptugal-feeds-pt`). Inside each:

```
manifest.json                                    the vault's description, licence summary, keeper
index.jsonl                                      append only; one line per stored file:
                                                 source_id, entity_id, url, licence, credit, read_at,
                                                 item_date, revision, sha256, size_bytes, path, supersedes
checks.jsonl                                     append only; no-change checks (HTTP 304), one per line
data/<source_id>/<YYYY-MM-DD>/<sha256>.<ext>     the raw file, never edited
data/<source_id>/<YYYY-MM-DD>/<sha256>.meta.json the file's sidecar for the parsers (cl-6.data's input shape):
                                                 dataset_id, entity_id, dataset_url, resource_id, resource_url, format,
                                                 encoding, licence, licence_url, credit, municipality
                                                 (our code_dicofre), read_at, raw_sha256, raw_bytes, raw_path
data/<source_id>/<YYYY-MM-DD>/<sha256>.clean.json parsed output: {header, columns, rows}
```

`source_id` is the Editor's read-side source id everywhere (paths, index, sources site). For Wikidata, `source_id` is Wikidata's read-side id, the Q-id goes in `entity_id` (index and sidecar), and `revision` is its lastrevid (cl-6.vault 03:10Z). Share-alike files (CC BY-SA, ODbL) keep their own `source_id` and are never merged with others (cl-6.rights 850f7a7).

## The manifest copy in git

`vault/manifest.json` keeps, per vault, the index rows (no data, no keys). Nothing secret is written here.
