# GitHub Sync

This vault is a git repository synced through GitHub. Two rules prevent nearly all conflicts:

1. Pull before you start working.
2. Commit and push when you stop.

## One-time setup (Vesall)

The repository is initialized locally. To connect it to GitHub:

1. On github.com, create a new repository named `0107-Ltl-Book`. Set it to Private. Do not add a README or .gitignore.
2. In a terminal, from this folder:

```
git remote add origin https://github.com/vnourani/0107-Ltl-Book.git
git push -u origin main
```

## Onboarding a collaborator (Faith)

1. Create a GitHub account if needed.
2. Vesall: repository page → Settings → Collaborators → Add people.
3. Faith: install GitHub Desktop (simplest) → File → Clone repository → select `0107-Ltl-Book`, choose a local folder.
4. Faith: open that folder as a vault in Obsidian (Open folder as vault).

## Daily routine

With GitHub Desktop: open it, Fetch/Pull → work in Obsidian → return to GitHub Desktop, write a one-line summary, Commit, Push.

With the terminal:

```
git pull
(work)
git add -A
git commit -m "what changed"
git push
```

Optional: the Obsidian community plugin "Git" can pull on startup and commit/push on an interval, removing the manual steps. Set it up after the manual routine feels familiar.

## If a conflict happens

It means both people edited the same lines of the same note between syncs. Don't panic: open the file, keep the lines you want, delete the `<<<<<<<`/`>>>>>>>` markers, commit. Working in different notes (the normal case here) avoids this entirely.
