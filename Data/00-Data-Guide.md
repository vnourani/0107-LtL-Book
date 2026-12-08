# Data Guide

This vault stores all qualitative data for the book. This note defines the folders, IDs, properties, tags, and privacy rules, and it is the source of truth for the schema. It replaces the Events and Quotes sheets in Drive. The Individuals master sheet in Drive stays, as the only place names are kept.

## Folders

- `Data/Entries/YYYY-MM/`: one note per field notes entry, training observation, interview, or focus group. The file name is the entry ID.
- `Data/Daily-Logs/YYYY-MM/`: one note per researcher per day.
- `Data/Lists/`: [[Pick-Lists]] (researchers, schools and communities, locations, languages, interview guides) and [[Participants]] (IND codes with role and school). The field app reads both notes, so edit them here and the phones pick up the change.
- [[Data-Browser.base|Data Browser]]: tables of all entries, one view per entry type, and a view of transcripts waiting for review.
- `Templates/`: the same note formats, for entering data in Obsidian directly.
- Recordings are kept in a separate private repository, `0107-Ltl-Audio`. The vault holds text only.

## How entries arrive

1. A field researcher opens the phone app, taps the entry type, fills a few fields, and writes notes or records. See [[Field-Guide]].
2. The app commits the note to this repository. A recording goes to the audio repository, where a GitHub Action transcribes it and writes the transcript into the same note, usually within a few hours.
3. Pull before you work. The Obsidian Git plugin can pull on startup and on a timer; see [[00-GitHub-Sync]].

Setup, tokens, and costs: [[Setup-Field-App]].

## IDs

- Entry: `EV-YYYYMMDD-XX-HHMM`, from the date of the event, the researcher's code, and the time the entry was sent. Example: `EV-20261021-FB-1432`. A second entry in the same minute gets `-2`.
- Daily log: `DL-YYYYMMDD-XX-HHMM`.
- Person: `IND-001`, `IND-002`, … Assigned by Vesall or Faith in [[Participants]], never reused.
- Quote: a block ID at the end of the paragraph, `^q01`, `^q02`, … within each note. Cite it as `[[EV-20261021-FB-1432#^q01]]`. This replaces the Contribution IDs (`EV-001-03`) of the old Quotes sheet.
- Interview guides: `IG-P1` … `IG-P4` (Drive, `Data-Collection-Documents`).

The app makes entry IDs on the phone, so two researchers never need to coordinate a running number.

## Properties

Every entry note starts with these properties. The app fills them; a researcher types or taps only the starred ones, and several of those are pre-filled.

| Property | Values | Notes |
|---|---|---|
| `id` | entry ID | Same as the file name. |
| `data_type` | `field-notes`, `training-observation`, `interview`, `focus-group`, `daily-log` | Set by the button the researcher taps. |
| `date`* | YYYY-MM-DD | Date of the event. Defaults to today. |
| `observers`* | list of names | Observer, interviewer, or facilitator. Defaults to the researcher. |
| `participants`* | list of IND codes | Picked from [[Participants]]. |
| `other_participants`* | text | People not on the list, by role and without names: "2 parents (F), head teacher". |
| `location`* | text | Where it took place: "School: staffroom", "Training venue". |
| `school_community`* | list | The school or community the participants belong to, picked from [[Pick-Lists]]. |
| `parish`, `subcounty`, `district` | lists | Filled from [[Pick-Lists]] when the school is picked; typed when it is not listed. |
| `training_focus`* | `reflection`, `interaction`, `both` | Training observations only. Required. |
| `guide`* | `IG-P1` … or blank | Interviews and focus groups only. |
| `language`* | from [[Pick-Lists]] | Language spoken. Decides whether a recording can be transcribed by machine. |
| `record` | `notes`, `transcript`, `notes-and-transcript` | Set from what was sent: typed notes, a recording, or both. The researcher picks `transcript` when they typed a conversation word for word. |
| `consent`* | `true`, `false` | Interviews and focus groups always; other types when recorded. The app will not record until it is ticked. |
| `audio` | path or blank | The recording's path in the audio repository. |
| `transcript_status` | `none`, `pending`, `machine-draft`, `needs-human`, `transcription-failed`, `reviewed` | `pending` until the machine transcript arrives. A reviewer sets `reviewed`. |
| `submitted` | date and time | When the app sent the entry. |

A daily log has `author` and `team` (names) in place of `observers` and participants, plus the schools or communities visited.

Conventions: property names are lowercase with underscores, because Bases formulas read a hyphen as a minus sign. Values from fixed lists are lowercase with hyphens. To change a fixed list, change this table, [[Pick-Lists]] if the list lives there, and tell Vesall if the app hard-codes it (entry types, `training_focus`, `record`).

## Properties and tags

Properties describe an entry: what kind, who, where, when. Each property has a name and one kind of value, so Bases can filter and sort on it, and a missing value is visible as a blank. A tag cannot say which field it fills; `#interview` could be the entry type or a topic. Metadata therefore goes in properties, never in tags.

Tags mark passages during coding. Coders add them inline, at the end of the paragraph they apply to. Field researchers do not tag. Two nested families:

- `#book/p1-ch2`: the book part and chapter a passage speaks to. Use `#book/p1` when only the part is clear. This replaces the Part and chapter columns of the old Quotes sheet.
- `#theme/<name>`: a theme found in coding, such as `#theme/consultation`. Add each new theme tag to the codebook below with a one-line definition.

Obsidian search for `tag:#book/p1-ch2` lists every tagged passage with its note. The tag pane shows counts.

A coded passage looks like this:

```
**IND-004:** At first I thought the study circle was a waste of time. Then my head teacher joined us. #book/p1-ch3 #theme/accompaniment ^q07
```

## Codebook

Theme tags in use, one line each.

- (none yet)

## Privacy

- Participants appear in properties only as IND codes. Typed notes name people by role or IND code.
- Machine transcripts contain names as spoken. The reviewer replaces them with IND codes or roles before setting `transcript_status` to `reviewed`.
- Names, the IND key, and demographics stay in the access-restricted Individuals master sheet in Drive.
- Recordings stay in the audio repository.
- Both repositories are private, with Vesall and Faith as the only collaborators. Field researchers have app tokens and no repository accounts.
- The Harvard exemption request and the UNCST amendment need to describe this storage: private GitHub repositories, with machine transcription on GitHub Actions runners.

## Review and coding

1. Each day, open [[Data-Browser.base|Data Browser]] and read the new entries.
2. Review each machine transcript against the recording: correct errors, replace names, start each speaker's turn with the code in bold (`**IND-003:**`), and add block IDs after passages you may quote. Then set `transcript_status` to `reviewed`. A `needs-human` recording (Luganda, Lusoga) needs a person to transcribe and translate it; mark translated passages "[translated from Luganda]".
3. Register new people: add an IND code with role and school to [[Participants]], add the name to the master sheet, and put the code in the entry's `participants`.
4. Code passages with `#book/...` and `#theme/...` tags.
5. Update snapshot notes in `Narrative-Methodology/`, citing quotes by block link (see [[00-Methodology-Overview]]).
6. Score justice and unity where useful; keep dated scores.
7. To draft a chapter, search its `#book/` tag and read the linked snapshot notes.

## Entering data in Obsidian

The app is the normal route. To enter data on a laptop instead: create a note in the right month folder, name it with the ID, run "Templates: Insert template", and pick the entry type. Replace `XX` in the ID with your code and fill the properties.

## Terms

An Event is a data-collection occasion; in this vault each Event is one entry note. "Space" is a methodology term (see [[00-Methodology-Overview]]). Keep the two apart.
