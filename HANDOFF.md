# HANDOFF: obs

Updated: 2026-12-14 from `main` at `fd36e9c6c87241854a9c6c73a33c845d999c6834`. Facts below were read from the repo and GitHub on that date; anything not found is marked unknown.

## Purpose
- OCI Observability Atlas — a guided L0→L4 path to OCI Observability & Management, with Landing Zone add-ons and AI agent observability. Live: obs.octodemo.cloud
- Repo: adibirzu/obs (public); default branch `main`.

## Done
- Latest commit on `main`: 2026-12-07 Merge pull request #16 from adibirzu/docs/handover-2026-12-07
- Recent history:
  - fd36e9c 2026-12-07 Merge pull request #16 from adibirzu/docs/handover-2026-12-07
  - f411642 2026-12-07 docs: add root HANDOVER.md (2026-12-07)
  - 87ca2ac 2026-12-02 Merge pull request #15 from adibirzu/fm/obs-link-refresh-202611
  - 684997a 2026-11-29 fix(launchpad): replace dead Data Safe registration link
  - c24d4d3 2026-11-26 chore(governance): record Data Safe 404 as registry exemption

## Next
1. unknown: no NEXT.md, STATUS.md or open PR found; the owner must state the next step here.

## Branch and PR
- Base: `main` at `fd36e9c6c87241854a9c6c73a33c845d999c6834`.
- Open PRs:
  - none
- Open issues (up to 10):
  - #13 Link records go stale after 30 days — schedule a governance link refresh (first links go stale ~2026-12-27 without a refresh)
  - #12 governance test: restore per-source registry membership and verifiedOn checks
  - #11 governance:refresh-links should re-probe links marked known-broken
  - #10 Fix or remove 7 dead GitHub links (HTTP 404) kept as known-broken
  - #7 guide.js: add a null guard before collapsing #atlas-library
  - #6 AI Starter Kit: validate the no-JS fallback node list against the diagram data
  - #5 AI Starter Kit: add smoke coverage for the ≥1600 px layout
  - #4 AI Starter Kit: diagram scrolls horizontally by a few px at 1280–1599 px viewports

## Resume
Prerequisites: Git, Node.js, the GitHub CLI (`gh`, installed and logged in) and Google Chrome. The browser suite needs Chrome; if it is installed in a non-default place, set `CHROME_PATH` to its executable before `npm run build`. `npm install` does not install a browser.
```sh
gh repo clone adibirzu/obs && cd obs
npm install
npm run lint
npm run test
npm run build
```
- CI workflows: quality.yml.

## Do not repeat
- unknown: no record of failed attempts or already-green checks was found in the repo.

## Model or lane
- Follow fleet policy: the author and the reviewer come from different model families; Adi decides merges and deploys.
- Repo-specific model rules: unknown (no AGENTS.md or CLAUDE.md).

## Pointers
- Status owner: unknown.
- Other state files present: `HANDOVER.md` (root handoff record; it must be updated after major merges, so read and update it too).
- Re-check with `python3 -I tools/hl-handoff-audit.py --check --repo <path-to-this-checkout>` run from a harness-library checkout.
