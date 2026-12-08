# Setup of the Field App

For Vesall. One-time steps to connect the phone app, the vault, and the transcriber, then the steps for each new field researcher.

## The three repositories

| Repository | Visibility | Holds | Local folder |
|---|---|---|---|
| `0107-Ltl-Book` | private | this vault: entries, transcripts, analysis | `Documents/GitHub/0107-Ltl-Book` |
| `0107-Ltl-Audio` | private | recordings and the transcription workflow | `Documents/GitHub/0107-Ltl-Audio` |
| `ltl-field` | public | the app's code only, no data or names | `Documents/GitHub/ltl-field` |

The app is public because GitHub Pages on the Free plan serves only public repositories. It holds no data: the lists and roster are read from the vault with each phone's token.

## One-time setup

1. Vault: create the private repository `0107-Ltl-Book` on github.com (no README) and push this folder, as in [[00-GitHub-Sync]].
2. Audio: create the private repository `0107-Ltl-Audio` (no README). From its local folder:
   ```
   git add -A
   git commit -m "Transcription workflow"
   git remote add origin https://github.com/vnourani/0107-Ltl-Audio.git
   git push -u origin main
   ```
3. App: create the public repository `ltl-field`, push its local folder the same way, then Settings → Pages → Deploy from a branch → `main`, `/ (root)`. The app's address becomes `https://vnourani.github.io/ltl-field/`.
4. Transcriber token: github.com → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate. Name `ltl-transcriber`. Repository access: only `0107-Ltl-Book`. Permissions: Contents, Read and write.
5. In `0107-Ltl-Audio` → Settings → Secrets and variables → Actions: add the secret `VAULT_TOKEN` (the token from step 4) and the variable `VAULT_REPO` = `vnourani/0107-Ltl-Book`.
6. Test: open `https://vnourani.github.io/ltl-field/?demo` and send a practice entry. Then make a setup link for yourself (below), send a short real interview with a recording, and check that the note appears in `Data/Entries/` and its transcript arrives (Actions tab of `0107-Ltl-Audio`).

## Adding a field researcher

1. Add a line to the Observers list in [[Pick-Lists]] with a new code (two to four capital letters) and the full name. Commit and push.
2. Create a fine-grained token: name `ltl-field-<CODE>`, an expiry date (up to a year), repository access only `0107-Ltl-Book` and `0107-Ltl-Audio`, permission Contents, Read and write.
3. Open the app, go to Settings → "Make a setup link", paste the token, and copy the link.
4. Send the link to that person alone, by a private message. Point them to [[Field-Guide]].

One token per person lets you switch off one phone without touching the others: delete that token on github.com. Expired tokens stop working; the app then asks for a new setup link.

## What the tokens allow

A field researcher's token can read and write files in both repositories through the GitHub API, which includes reading other entries. It cannot change settings or collaborators. Every change is a commit, so anything altered or deleted can be restored from history. Keep the number of tokens small and delete them when a person leaves the team.

All GitHub Pages sites under one account share the browser origin `vnourani.github.io`, so another Pages site published under the same account could read tokens stored by the app. Publish no other Pages site you do not control under this account, or give the app its own domain.

## Obsidian

Entries and transcripts arrive all day. Install the community plugin "Git" on each laptop and set it to pull on startup and every 10 minutes (see [[00-GitHub-Sync]]).

## Costs and limits

- Transcription runs on GitHub Actions minutes, shared by all private repositories on the account: 2,000 a month on the Free plan, 3,000 on Pro. With the `small` model an hour of audio takes very roughly 30 to 60 minutes. Check Settings → Billing after the first weeks.
- Files over 100 MB are refused by GitHub; the app blocks recordings over 95 MB.
- Machine transcription works for English. Whisper has no Luganda or Lusoga model; those recordings are marked `needs-human`. Sunbird AI publishes speech models for Ugandan languages that could be tested later.

## Ethics

Before collecting new data, the Harvard exemption request and the UNCST amendment should describe this storage: private GitHub repositories for notes and recordings, transcription on GitHub Actions runners, names kept only in the Drive master sheet, and how long recordings are kept.
