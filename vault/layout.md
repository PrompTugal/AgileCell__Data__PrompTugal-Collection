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

## Layout

```
vault: promptugal-wikidata-pt
  /<dump-date>/source.txt           the dump URL and its published checksum
  /<dump-date>/pt-items.jsonl.gz    items filtered to Portugal, W1 people rule applied
  /<dump-date>/filter.md            the exact filter used
  /LICENCE.txt                      CC0, with the credit line
  /MANIFEST.json
vault: promptugal-dados-gov-pt      one folder per publisher and dataset, each with its licence
```

## The manifest

Each entry: vault name, path, bytes, sha256, source URL, licence, ruling, stored at (UTC), stored by, and the public read key once cl-6.vault publishes it. Nothing secret is written here.
