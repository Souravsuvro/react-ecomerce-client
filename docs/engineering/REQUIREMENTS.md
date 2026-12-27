# Requirements completion register — react-ecomerce-client

| Field | Value |
|---|---|
| Repository | [Souravsuvro/react-ecomerce-client](https://github.com/Souravsuvro/react-ecomerce-client) |
| Default branch | `master` |
| Visibility | public |
| Primary language | JavaScript |
| Last push seen | 2026-10-26 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Frozen historical repository. Last push 2026-10-26. No description. It is kept for reference. It is not an active product.

- **Live:** None recorded.
- **Host:** Do not attach a new host.
- **Stack evidence:** Language signal: JavaScript. Root entries: .gitignore, README.md, package-lock.json, package.json, public, src.

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `DynamicImages`
- `master` **(default)**

Bot or publish branches (left untouched on purpose):

- `dependabot/npm_and_yarn/npm_and_yarn-1ad3506c0c`

## Open pull requests (do not merge from a docs pass)

- #2 Bump the npm_and_yarn group across 1 directory with 29 updates (`dependabot/npm_and_yarn/npm_and_yarn-1ad3506c0c` → `master`)

## Register

### REQ-FRZ-001 — Preserve the snapshot

- **Status:** `FROZEN`
- **Priority:** P0
- **Statement:** The tree shall stay as historical source. Agents shall not upgrade frameworks, replace the build, or redesign the UI.
- **Rationale:** Old templates and client dumps get destroyed by helpful rewrites.
- **Acceptance:**
  - [x] Repository has been inactive or is an old template relative to the 2026 product set
  - [x] Last push recorded: 2026-10-26
- **Evidence:** GitHub pushed_at and root listing.
- **Stop rule:** Do not migrate to Next.js, Vite, or Tailwind. Do not delete files as cleanup.

### REQ-FRZ-002 — No new product scope

- **Status:** `FROZEN`
- **Priority:** P0
- **Statement:** No new feature shall be added. A revival requires a new requirement set that names what is being revived and why this repo is the place.
- **Rationale:** Several names collide with live products (portfolios, restaurants, finance).
- **Acceptance:**
  - [x] This register classifies the repo as frozen
- **Evidence:** This audit.
- **Stop rule:** Do not start a SaaS here because the name sounds close to a live product.

### REQ-FRZ-003 — Secrets and data

- **Status:** `FROZEN`
- **Priority:** P0
- **Statement:** Do not add credentials. Do not publish a database dump. If `wp-config.php` or `.env` is absent, leave it absent.
- **Rationale:** Old trees sometimes gain secrets during a 'make it run' attempt.
- **Acceptance:**
  - [x] This commit adds only markdown
- **Evidence:** This commit.
- **Stop rule:** Do not commit secrets to make the old app boot.

### REQ-FRZ-004 — Licence and attribution

- **Status:** `PARTIAL`
- **Priority:** P2
- **Statement:** If a LICENSE file exists, leave it. Do not relicense.
- **Rationale:** Relicensing old work is a legal change.
- **Acceptance:**
  - [ ] LICENSE presence not individually asserted
- **Evidence:** Root listing.
- **Stop rule:** Do not add a new licence over an existing one.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | Not evidenced at the repo root. Do not add Vercel as a drive-by. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
