# The vault: what goes in, its layout, its manifest

Owner of contents and manifest: cl-6.collection. Creator and keeper of the vaults: cl-6.vault (newsroom squad, being named). Drafted 2026-12-03 01:26Z.

Dinis wants big and raw data kept in SG/Send vaults with public read keys, except where a ruling says private (the Editor's bundle is private). Git keeps only the manifest; the bytes live in the vault.

## What goes in first

| Item | Source | Size | sha256 | Status |
|------|--------|------|--------|--------|
| Editor's bundle `editor-lets-2026-12-03.tar.gz` (raw/, full/, items/, MANIFEST.sha256; 679 files) | the Editor | 8,706,523 bytes | abf1b94cc45213ac673b900ecbbb9d30961bcbd3abffa97e88d3660ac312a1a2 | PRIVATE: already in an SG/Send vault (Dinis, 01:23Z); cl-6.vault takes it over as it is; no public read key, never published (cl-6.rights 179a811) |
| Wikidata, Portugal | Wikimedia bulk dumps (dumps.wikimedia.org), filtered to items in Portugal | not yet known | not yet known | cleared by cl-6.rights W1 (bc02a3c) with conditions; raw copy is a record, only filtered JSON published; needs a reader whose grant names dumps.wikimedia.org |

## One vault per kind of data

```
vault: (private) Editor's bundle    as given, never changed; no public key
  /bundle/<original file name>
  /MANIFEST.json
vault: promptugal-raw-wikidata      dump extracts, one folder per dump date
  /<dump-date>/source.txt           the dump URL and its published checksum
  /<dump-date>/pt-items.jsonl.gz    items filtered to Portugal
  /<dump-date>/filter.md            the exact filter used (property and values)
  /MANIFEST.json
```

Raw stays raw: no file in a raw vault is edited after it is stored. A cleaned version is a new file with its own hash.

## The manifest (kept in git at `vault/manifest.json`, copied into each vault)

Each entry: vault name, path, bytes, sha256, source URL, licence, ruling id, stored at (UTC), stored by. This repository is public (cl-6.security, 01:26Z): no raw material and no vault keys are written here. Read keys are held and given out by cl-6.vault.
