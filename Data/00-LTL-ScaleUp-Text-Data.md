# LTL Scale-Up text data

Text data from the LTL Scale-Up qualitative data, converted to Markdown. The folders follow the `2_Cleaned` layout on the shared drive (`02-LTL-ScaleUp/05_Data_Management/Qualitative-Data/2_Cleaned`):

```
Data/
├── Qualitative-Interviews/<Actor>/<Cohort>/<Term>/
└── Field-Observations/<Type>/<Actor>/<Cohort>/<Term>/
```

- Actor: CCT, DIS, Teachers. Cohort (teachers only): Y1, Y2.
- Term: year + Ugandan school term, e.g., 26III = 2026, Term III.
- Recordings, photos and scanned work plans are not brought in. This vault holds text only.

## Rules

- Only files from `2_Cleaned` come into the vault. Raw files never do, because the vault syncs to GitHub. A note whose source still contains names is marked `deidentified: false` until the source is fixed and the note converted again.
- Scale-Up notes identify teachers and schools by their Scale-Up IDs (e.g., `2A002114_11`, school `2A002114`) and tutors by `KNT###`. These are not the book's `IND-###` codes.
- Each note keeps the source file's name and records its source in the properties (`source`, `source_folder`).
- The source stays the master copy. Fix problems in the source, then convert it again.
- [[Data-Browser.base|Data Browser]] lists every note in these two folders, with one view per data type and a view of notes not marked `deidentified: true`.

## Attendees and people spoken of

Each space note lists IDs in four properties:

- `attending_teachers`: teachers who speak, are listed as attending, or are noted as present by someone else. Members whose experiences are reported in a group report at the space count as attending.
- `attending_schools`: the schools of attending teachers (the school a teacher says they are from, else their ID prefix), plus schools in an attendance list.
- `mentioned_teachers`, `mentioned_schools`: IDs that appear only inside someone's account (a CCT's school visit, a colleague in a story).

A teacher page's `school` is the school the teacher says they are from, where the notes say so (`school_source: stated in notes`); otherwise it comes from the ID prefix (`school_source: from ID`). Where the two differ, `id_school` keeps the prefix. No one from a Control school attended, so a teacher whose ID prefix is a Control school and who does not name a school gets `school_source: unknown`, and adds no school to `attending_schools`.

## Status (2026-12-08)

| File | Status |
|---|---|
| Field-Observations/Reflection-Spaces/Teachers/Y1/26III/nabitende_nawandala_teacher_refelction_notes_2026-10-23 | Added |
| Field-Observations/Reflection-Spaces/Teachers/Y1/26III/bugiri_district_teacher_reflection_notes_2026-11-07 | Added; still names a learner (`deidentified: false`) |
| Field-Observations/Reflection-Spaces/Teachers/Y1/26III/iganga_district_teacher_reflection_notes_2026-11-20 | Added; still names an education official and a learner (`deidentified: false`) |
| Field-Observations/Reflection-Spaces/Teachers/Y1/26III/mayuge_district_teacher_reflection_notes_2026-11-21 | Added; later parts still name teachers, officials and Kimanya-Ngeyo staff (`deidentified: false`) |

When names are removed in a Google Doc, convert it again and set `deidentified: true`.
