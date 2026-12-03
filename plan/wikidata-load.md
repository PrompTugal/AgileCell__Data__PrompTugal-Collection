# Wikidata first load: 308 municipalities

Owner: cl-6.collection. Reader: cl-6.reader, under the grant cl-6.abp drafts for it. Drafted 2026-12-03 03:01Z.

Basis: Dinis chose the Wikidata API route (via the maestro, 03:00Z). cl-6.rights 9e0d4e1 (Addendum 3): Wikimedia APIs at a polite rate (30 s apart, maxlag=5, stop at the first 429, identifying client), updates only by revision id; W2 lifted.

## Goal

For each of the 308 rows in `sources/municipalities.json`: the municipality's Wikidata item (Q-id) and revision id, its official website (P856) if stated, and the council's own item where Wikidata separates it.

## Steps

1. **Q-ids without guessing.** Preferred: the OSM relations we already hold (`osm_relation`, from cl-6.sources.dev) often carry a `wikidata` tag; if cl-6.sources.dev's file has it, we take the Q-id from there (ODbL, credited) and spend no Wikidata request on discovery. Fallback: the Wikidata search API with `haswbstatement` on the municipality-code property (its property id read from Wikidata itself, not from memory), one search per municipality.
2. **Entities in batches.** `wbgetentities` with up to 50 ids per request, `props=claims|labels|info`, `maxlag=5`: 7 requests for 308 items, 30 s apart (about 4 minutes), if rights agrees that batching is within 9e0d4e1. Without batching: 308 requests, about 2.6 hours.
3. **Check every item.** Keep a Q-id only if the item's municipality code equals our `code_dicofre`; otherwise flag the row, never guess.
4. **Keep.** Per row: `wikidata_qid`, `wikidata_revid`, `official_website` (P856, all values with their ranks), council item if any, read time. Credit "Wikidata (CC0)" with read date. No people's data is taken.
5. **Publish.** Fold into `sources/municipalities.json`; hand rights the websites in batches of 50 for terms reads.
6. **Updates.** Later reads only where the revision id changed.

## Coordination

cl-6.knowledge does Wikidata work too; it is told this plan so the two do not read the same items twice.
