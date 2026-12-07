# HANDOVER.md - `adibirzu/obs`

> Verified against `origin/main` commit `87ca2ac` (`2026-12-02`) on `2026-12-07`.
> **Standing rule:** Keep this file updated on `main` whenever a major slice merges so the next worktree immediately knows what landed and what remains.

## Development Workflow

- Work on short-lived feature branches created from `origin/main` and open pull requests rather than committing directly to `main`.
- Keep commits free of tenant OCIDs, public IPs, tenancy names, or credentials (`gitleaks` / secret-scan clean), and run the repository test and lint checks before merge.

## Authoritative Files (Do Not Duplicate Facts)

| Fact | Authority | Notes |
|---|---|---|
| Exact git commit / branch history | `git log origin/main` | Authoritative code state |
| Open / in-flight PRs | GitHub PRs | Listed below at snapshot time |
| Issue tracking & priorities | GitHub Issues | Source of truth for active backlog & acceptance |

## Recently Landed on `main`

- `87ca2ac` (2026-12-02): Merge pull request #15 from adibirzu/fm/obs-link-refresh-202611
- `684997a` (2026-11-29): fix(launchpad): replace dead Data Safe registration link
- `c24d4d3` (2026-11-26): chore(governance): record Data Safe 404 as registry exemption
- `f9edfbd` (2026-11-26): chore(governance): refresh external link records for November 2026
- `9852516` (2026-11-26): test(governance): reproduce Data Safe link exemption failure
- `234d166` (2026-11-02): Merge pull request #9 from adibirzu/fix/8-governance-drift
- `e861d3c` (2026-11-02): no-mistakes(document): Correct governance refresh and artifact regeneration documentation
- `4a2ea53` (2026-11-02): no-mistakes(review): Restore strict snapshot date equality in governance tests

## Currently Open PRs (0)

- None open as of `2026-12-07`.

## What Remains To Be Done (Open GitHub Issues: 8)

- **#13** - Link records go stale after 30 days - schedule a governance link refresh (next failure ~2026-12-03)
- **#12** - governance test: restore per-source registry membership and verifiedOn checks
- **#11** - governance:refresh-links should re-probe links marked known-broken
- **#10** - Fix or remove 7 dead GitHub links (HTTP 404) kept as known-broken
- **#7** - guide.js: add a null guard before collapsing #atlas-library
- **#6** - AI Starter Kit: validate the no-JS fallback node list against the diagram data
- **#5** - AI Starter Kit: add smoke coverage for the ≥1600 px layout
- **#4** - AI Starter Kit: diagram scrolls horizontally by a few px at 1280–1599 px viewports
