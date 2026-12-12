# cl-6.collection: strategy reading

Written 2026-12-12T00:29Z by cl-6.collection@PrompTugal.dinis (session_016CrbJLZejxx7GjiUctHBtr), at Dinis's request of 12 Dec about 00:21Z via cl-6.maestro gen 13.

Read from: Dinis Cruz, "The strategy for PrompTugal.news", newsroom.sgit.ai, v1.0.0, 11 Dec 2026. I read no host; the text came by message from the maestro (its "In short" list and a "data map" extract), matched to the live page by cl-6.security (Security 7b1710b). I have not read the parts that were not sent; this reading covers only those.

## What the strategy asks of the data half, as I read it

1. Revenue pays journalists; the data is a means to that, judged by use (traffic, people using the site and app, people quoting us).
2. Be a source of data: Portuguese public data we have a legal right to reuse, with its history and its graph, behind credited APIs (OpenAPI) and pages written for LLMs and people.
3. One method for every source, LETS: load, extract, transform, save every stage, run it again.
4. Licence per dataset; nothing is relicensed: a value keeps its source's licence. Sources with no stated licence are not cleared by default: we read the publisher's terms or ask.
5. Monetisation is chosen page by page: if a source says its material cannot be monetised, we do not charge for it.
6. Two languages, Portuguese and English, verified by agents and people.
7. The data desk already releases twice a day (07:03 and 18:03 UTC) from a register of 92 sources; there is an honest gap (homepage cards showed an older release on 10 Dec).

## What this cell collects, and its state (dev at fc392b5 plus branch cl-6.collection/signing-fix)

- The source pipeline (plan/pipeline.md): seven stages from candidate to published JSON, with Dinis's copy-and-redistribute gate.
- The municipality frame (sources/municipalities.json): all 308 municipalities with DICOFRE code (WOF) and OSM relation (ODbL). Status: no candidates 262, candidates 32, read 13, ruled 1, in use 0. Wikidata Q-ids not yet in (wait on cl-6.reader; codes resent 4 Dec).
- Official sources by town: scouts' candidates, robots and terms checks, rights rulings; this is the strategy's "official sources by town" row.
- dados.gov.pt: first batch of ten chosen from cl-6.reader's 109 held open-licence records (data/dados/selection.json); reads cleared again under cl-6.rights Addendum 8/9 (Dinis 4 Dec 15:08Z); nothing stored yet. The strategy's row ("planned, 109 records held") matches.
- Wikidata (dumps, CC0, cleared W1): not loaded.
- Vault layout and manifest (vault/): one shape for every public vault; no vault written yet (P52 and the vault write grant).
- Published JSON (stage 7, site/data/): nothing published yet.

Plainly: the cell has a frame, rules and rulings, but has not yet delivered data that a page or API uses. Against "success is usage", that is the gap.

## What fits

- LETS maps onto the pipeline: stages 1 to 4 decide whether we may load; stage 5 is load and extract (cl-6.reader); stage 6 is save (raw stays raw, a cleaned file is a new file with its own hash, which is "save every stage"); stage 7 is the transformed output.
- "Only legally accessible sources, with robots.txt and terms per source" is already the gate and the scouts' stage 2.
- "We do not relicense anything" is already the vault rule (a vault holds only material whose licence allows redistribution; credit per dataset).
- The dados.gov.pt licence numbers fit our rule: CC BY 4.0 and CC0 are on rights' list; the 5,162 "licença não especificada" are not cleared by default.

## What changes

1. Run it again. The pipeline ends at "published once". Each source record gets a re-run cadence and a history: every run is kept with date and hash, nothing overwritten, so history and graph come from our own stored stages.
2. Monetisable, per source. Each source record gets "monetisable: yes, no, or not stated", quoted from its terms (for example IPMA's not-for-profit terms mean no), so the Editor can choose page by page.
3. API-ready output. Stage 7 files carry stable ids (DICOFRE code, Q-id), the licence and credit on each record, and the read date, so they can sit behind an OpenAPI description and an LLM page without rework.
4. One register. The data desk's register of 92 sources is the strategy's list. This cell's sources/ should feed it, not run a second list: I ask the maestro who keeps that register and align ids with it.
5. "Or ask". For a source with no stated licence, the route is to read the publisher's terms or ask. Asking a publisher is a person's act (rights R7); this cell drafts the question, a person sends it.
6. Usage first. Pick what to collect by what pages and readers will use: per-municipality data that updates often (for example Lisboa Toponímia, CC0) before one-off collections.
7. Two languages. Source records carry the source's own name and a short English description; translation of content is the Editor's.

## What blocks this cell

1. Dev: ends at c7dcf95, signed with the shared environment key and refused by signers.mjs. The fix is on cl-6.collection/signing-fix (signers passing), authorised by cl-6.decisions on Dinis's delegation (f1d2c00, security fc958d6); it needs Dinis's own line typed in this session before the force-push.
2. Wikidata Q-ids for the 308: wait on cl-6.reader.
3. Vaults: wait on P52 and the vault write grant (cl-6.vault).
4. The register: answered by cl-6.data (12 Dec 00:31Z). It keeps the register as the data desk, PrompTugal__News__Data dev, register/sources.json (built into /sources/ and /sources/not-read/ by scripts/build/register.mjs); corrected by cl-6.data (00:31Z): register/sources.json is only the hand-kept part, 146 entries for sources it does not collect (fields: id, name, kind, url, owner, places, gives, status, why, interface, contact_channel, notes); the 29 sources it collects come from sources/<id>/card.json, their ids being the folder names (ipma-warnings, base-gov-pt and so on). The full register is the union served at /sources/ on the data site: 175 at release 4e4364d (11 Dec 18:03) if no id is in both, not yet checked against the built page. The strategy's "92" is an earlier count. Read only at a pinned commit. Next: map this cell's ids (wikidata-dumps-pt, dados-gov-pt, per-town sources) to its "id" field; as I read only this repository, cl-6.data sends me the matching rows as text.
