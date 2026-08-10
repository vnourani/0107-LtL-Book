# Data Structure and Workflow

The data live in Google Drive; this vault holds analysis. The data dictionary in Drive (`Qualitative-Database/00-Data-Dictionary.md`) is the source of truth for the schema; this note summarizes it and describes the full workflow.

## Drive folder map

`Vesall-Research-Program/Umbrella-Research-Projects/01-LTL/0107-LtL-Book/`

- `General-Notes/` — conversation summaries, action plan, AI agent brief, methodology PDFs.
- `Qualitative-Database/` — data dictionary + three tables (as Google Sheets, seeded from the CSVs):
  - 01-Events: one row per data-collection occasion. EV-001, date, type, methodology, interview guide code, initiator, attendees.
  - 02-Individuals: one row per person. IND-001, demographics, legacy survey IDs, up to five school affiliations, events attended. Names only in the access-restricted master copy.
  - 03-Quotes: one row per contribution. EV + IND + sequence → Contribution ID (EV-001-03), quote text, part/chapter flags (P1-Ch1 … P6-Ch4).
- `Data-Collection-Documents/` — draft consent forms; interview guides IG-P1 … IG-P4.
- `Part-1-The-Teacher/` … `Part-6-The-World/` — chapter drafts and part-specific material.

## Workflow, capture to draft

1. Capture. Hold or attend an event. Use the matching interview guide when one fits and note its code. Obtain consent before recording.
2. Enter. Same day if possible: Events row → new Individuals rows (assign IND codes; names go only to the master sheet) → Quotes rows in speaking order.
3. Flag. Mark each quote's part and chapter columns with 1. Revise freely later.
4. Snapshot. In this vault, update the unit notes the event touched (see [[00-Methodology-Overview]]). Cite quotes by Contribution ID.
5. Score. Periodically code justice and unity for each followed school/community; keep dated scores so change is visible.
6. Draft. To write a chapter: filter Quotes on its column, read the linked snapshot notes, then write in the part folder here or in the Drive part folder for shared drafting.

## Conventions

- IDs: EV-001, IND-001, EV-001-03, IG-P1 … IG-P4. Zero-padded, assigned once, never reused.
- An Event is a data-collection occasion; a space is a methodology term. Keep the two apart.
- Anonymize at entry; this vault and the shared sheets contain codes only.
