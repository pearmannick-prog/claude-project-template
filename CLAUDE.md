# Claude rules for this project

Rules for any Claude session working in this repository. Keep this file under about 100 lines: it loads into
every session, so each line costs context every time. Put detail in `docs/` and link to it.

## Project
- What it is: <one or two lines>
- Run / test: <commands>
- Code map: <where the main parts live>

## Pull requests and git
- Push to `main` of THIS repository only. Never push to a fork, and never open a pull request from or against a fork.
- When a pull request is needed, open it against `main` of this repository and link it to its issue ("Closes #N").
- If you cannot open the pull request yourself, give the compare link and a ready-to-paste description (markdown).

## Releases and versions
- <Describe how a release is made and where the version lives, or delete this section.>
- Changes that must not trigger a release (docs, tests only) must not touch the version file, and the commit
  message should say "no version bump".
- Versions are `MAJOR.MINOR.PATCH` (semver): MAJOR breaking, MINOR new features, PATCH fixes only.

## GitHub free tier: space and minutes
- Do not use GitHub Actions artifacts (`actions/upload-artifact`) or Actions caches (`actions/cache`, or `cache:`
  on setup actions). Build output goes only into releases, through `gh release upload`.
- Never commit build output (`dist/`, `build/`, zips, exes), backups or other large binaries. Watch repo size.
- Keep workflow runs lean: no extra jobs, matrices or triggers that build more often than needed.

## Where state lives
- Chat history is not memory. Everything a future session needs goes in the repo or on GitHub.
- Start: read this file, the assigned issue, and `docs/decisions.md`.
- Work only the assigned issue. Anything extra you find becomes a new issue, not a bigger change.
- Respect the issue's "Do not touch" list.
- Finish: update `CHANGELOG.md` and `docs/decisions.md` if behavior or a decision changed; comment on the issue
  with done / not done / next; open new issues for follow-up work.
