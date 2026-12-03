# Wikidata first load: 308 municipalities

Owner: cl-6.collection. Reader: cl-6.reader, under the grant cl-6.abp drafts for it. Drafted 2026-12-03 03:01Z.

Basis: Dinis chose the Wikidata API route (via the maestro, 03:00Z). cl-6.rights 9e0d4e1 (Addendum 3): Wikimedia APIs at a polite rate (30 s apart, maxlag=5, stop at the first 429, identifying client), updates only by revision id; W2 lifted.

## Goal

For each of the 308 rows in `sources/municipalities.json`: the municipality's Wikidata item (Q-id) and revision id, its official website (P856) if stated, and the council's own item where Wikidata separates it.

## Steps

1. **Q-ids without guessing.** The OSM file we hold carries no `wikidata` tag (cl-6.sources.dev checked all 308, 03:02Z), so discovery uses the Wikidata APIs under 9e0d4e1:
   - one `wbsearchentities` request (type=property) to find the property that holds the Portuguese municipality/parish code, read from Wikidata itself, not from memory;
   - then `action=query&list=search&srsearch=haswbstatement:<that property>=<code1>|<code2>|...` with up to 50 of our 4-digit `code_dicofre` values per request: 7 requests for 308.
   About 8 discovery requests, 30 s apart.
2. **Entities in batches.** `wbgetentities` with up to 50 ids per request, `props=claims|labels|info`, `maxlag=5`: 7 requests for 308 items, 30 s apart (about 4 minutes), allowed by cl-6.rights 850f7a7 (Addendum 4). Without batching: 308 requests, about 2.6 hours.
3. **Check every item.** Keep a Q-id only if the item's municipality code equals our `code_dicofre`; otherwise flag the row, never guess.
4. **Keep.** Per row: `wikidata_qid`, `wikidata_revid`, `official_website` (P856, all values with their ranks), council item if any, read time. Credit "Wikidata (CC0)" with read date. No people's data is taken.
5. **Publish.** Fold into `sources/municipalities.json`; hand rights the websites in batches of 50 for terms reads.
6. **Updates.** Later reads only where the revision id changed.

## Coordination

cl-6.knowledge does Wikidata work too; it is told this plan so the two do not read the same items twice.

## The cache (one fetcher, one cache: ours; cl-6.knowledge reads it)

Agreed with cl-6.knowledge (03:02Z). Raw, whole entities are kept, not only the fields folded into `sources/municipalities.json`.

- Request: `wbgetentities` with no `props` filter (whole entity: labels, descriptions, aliases, claims with statement ids and qualifiers, sitelinks, `lastrevid`), `languages` not restricted.
- Where: public vault `promptugal-wikidata-pt` kept by cl-6.vault (session_016CrbJLZW42vJPuxt5vpSS6), once it can create vaults (P52). Until then the reader keeps the files and nothing is published.
- Layout:
  ```
  /data/<wikidata source_id>/<YYYY-MM-DD>/<sha256>.json  the entity object exactly as returned, one file per item; Q-id in index field entity_id (vault/layout.md)
  /responses/<UTC time>.json   each raw API response as received (for audit)
  /MANIFEST.json               one row per Q-id: qid, lastrevid, fetched_utc, sha256, bytes, request (batch file)
  /LICENCE.txt                 CC0; credit "Wikidata (CC0)" with fetch date
  ```
- Git keeps only a copy of the manifest at `vault/wikidata-manifest.json`.
- Updates: re-fetch an item only when its `lastrevid` has changed.

## Next slices (asked by cl-6.knowledge, in this order)

1. Civil parishes. 2. Districts and autonomous regions. 3. NUTS regions. 4. Municipal chambers and parish councils. 5. CCDRs. 6. Intermunicipal communities and metropolitan areas. 7. Polytechnic institutes and universities.
Each slice needs its Q-id list from a source we may use (OSM tags, or the Wikidata search API under 9e0d4e1), and its own count before the grant.

## Rights and grant status

cl-6.rights (about 03:10Z): the discovery shapes (1 wbsearchentities, about 7 list=search with haswbstatement, 7 wbgetentities, 30 s apart) are inside 9e0d4e1; first 429 stops for the day; any 403, block or challenge stops and is reported. cl-6.abp P62 (v1.7.139): waits for cl-6.security's pass and for the website's About page to name who operates the client.
