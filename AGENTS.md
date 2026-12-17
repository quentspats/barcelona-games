# Agent instructions: Barcelona Games (old site, redirect)

These rules apply to every AI agent working in this repo, whichever tool it runs in (Claude Code, Codex, Antigravity, Cursor or another).

## Start of session

1. Read `STATUS.md`. It says what state the project is in and what to do next.
2. Read `ROADMAP.md` if the task is about new work.
3. Read `ARCHITECTURE.md` before changing structure, data models or deployment.

## Project rules

- **Run:** open `index.html` in a browser.
- **Test:** none.
- **Build / deploy:** no build. GitHub Pages serves the files on `main`.
- **Do not build the website here.** New work on the Barcelona Games site belongs in the repo behind https://barcelonagames.github.io/. This repo exists so that old links keep working.
- `index.html` and `404.html` are identical on purpose: `404.html` catches every old sub-path and forwards it. Change both together.
- Keep `.nojekyll`.
- **This repo is public.** Do not add business details, contact details or internal plans.
- Do not rewrite or squash the git history without asking the owner. Earlier commits hold the old site build, including event videos and photos that may not be stored anywhere else.

## Where things live

- Code and docs: this repo.
- Footage, design files, exports and business documents: the Google Drive folder linked in `README.md`. Do not commit large media.
- Secrets: never in the repo. The redirect needs none.

## Session handoff (required)

Before ending any session in which something changed:

1. Update `STATUS.md`: the date, what now works, what is in progress, the next three steps in order, and any blocker.
2. Update `ROADMAP.md`: remove what shipped, add work you discovered.
3. Update `ARCHITECTURE.md` if the structure, data model or deployment changed.
4. Commit and push. Work that is not pushed does not exist for the next agent.

`STATUS.md` is a snapshot, not a diary: rewrite it rather than appending, and keep it under about 60 lines.
