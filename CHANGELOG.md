# Changelog

All notable changes to Local SEO Skills are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions use [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Individual skill versions are tracked in [VERSIONS.md](VERSIONS.md).

## [Unreleased]

### Added — honesty layer + GBP-ranking research skills
- `evidence-standards` (meta): a five-tier confidence ladder (Google-confirmed → controlled test → correlation → expert opinion → vendor/anecdote) that forces every ranking claim to carry an evidence tier, with a current "claim → tier" reference table.
- `local-seo-experiments`: controlled causal-testing methodology — one-variable isolation, pre-registered falsification conditions, baselines, control sets, lag-aware measurement, and confounder control.
- `gbp-spam-enforcement`: offense (proof-first competitor-spam audit and reporting via Suggest an Edit / Redressal / Product Experts) and defense (review-bombing, malicious edits, engagement attacks), grounded in 2026 enforcement reality.
- `gbp-justifications`: influence local-pack justification snippets for CTR, with the honest framing (they reflect ranking, not cause it) and the April-2026 review-wording-ban collision.
- `behavioral-engagement`: legitimate engagement/CTR optimization plus manipulation-attack detection and defense — explicitly refuses click/CTR manipulation and flags that behavioral signals are consensus, not Google-confirmed.
- `entity-authority`: entity/brand-authority building (canonical identity, `sameAs`/Organization schema, knowledge panel, branded demand) with the earned-not-bought citation constraint.
- `proximity-location-strategy`: the legitimate proximity playbook (pin/address accuracy, hours, site selection, extending ranking radius) with a hard line on fake-address tactics that trigger suspension.

### Changed
- Folded the 2026 review-policy crackdown (gating ban, staff-quota/employee-name ban, response keyword-stuffing flag, Fake Engagement auto-actions, attack response) into `review-management` rather than adding a redundant skill.
- Wired all seven new skills into the `dispatch` router and added cross-references from `gbp-optimization`, `geogrid-analysis`, `local-competitor-analysis`, `gbp-suspension-recovery`, and `ai-local-search`.
- Counts updated to 46 skills (34 strategy + 12 tool) + 1 meta skill.

### Added
- `local-news-posts` skill: build GBP posts from local news and topical/seasonal trends, with a trend-not-tragedy rule, a compliance gate for regulated verticals (legal/medical/financial), sourcing guidance, a four-beat post pattern, and an anti-fabrication constraint.
- `e5-local-news-posts` task (Tier 2, twice monthly): scheduled local-news post drafting paired with the new skill.

### Changed — June 2026 algorithm/policy refresh
- Reframed GBP posts in `gbp-posts` (now 2.0.0) and `e1-gbp-post-drafts`: posts are not a direct ranking factor (controlled studies show no keyword-driven movement); value is engagement, freshness, and AI-readable content. Removed the keyword-stuffing playbook and the "first 100 characters" keyword tactic.
- Corrected the "social signals are a confirmed ranking factor" claim in `gbp-posts`, `gbp-optimization`, and `docs/how-local-search-works`: linked + active social content is indexed and can surface offers/events, but social signals (likes/shares) are not a confirmed direct ranking factor.
- Added the prominence → popularity (engagement) shift to `gbp-optimization`.
- Removed dead geotagging-photos guidance (`gbp-optimization`, `local-seo-audit`, `gbp-posts`) — Google strips EXIF on upload; no ranking effect.
- Updated GBP feature surface across `gbp-optimization`, `local-seo-audit`, `multi-location-seo`, `ai-local-search`, and `docs/how-local-search-works`: Maps Q&A being replaced by AI-generated Q&A; Business chat/messaging retiring July 2026 (WhatsApp replacement); native multi-location post scheduling; GBP-in-Gemini unavailable to multi-profile managers.
- Noted FAQ rich results were dropped in 2026 (`local-schema`, `local-content-briefs`, `ai-local-search`) — FAQPage schema now aids AI parsing, not rich-result display.
- Added Google's 2026 AI-search spam guidance (earned, not bought/manipulated citations) to `ai-local-search`, `local-link-building`, and `local-citations`; refreshed stale AI adoption data points in `ai-local-search`.
- Tied location-page/content uniqueness to the May 2026 core update's preference for first-hand, point-of-view content (`local-landing-pages`, `local-content-strategy`, `local-content-briefs`).
- Tightened review-solicitation guidance for 2026 policy (`review-management`).
- Added 2026 zero-click / AI Overviews framing to `local-reporting`.
- Fixed broken skill cross-references (`local-competitor-analysis`, `local-link-building`, `local-schema`) and a stale Core Web Vitals metric (FID → INP) in `client-deliverables` and `google-search-console-tool`.
- Populated `meta/lessons.md` with dated June 2026 entries (10 lessons across ALGO / GBP_POLICY / AI_SEARCH / PATTERN).
- Registered the new skill/task in the README, `dispatch` router, AGENTS, VERSIONS, and task index; counts updated to 39 skills and 16 tasks.

### Fixed
- `claude mcp add` syntax: `-s http` was parsed as `--scope http`, not `--transport http`. Fixed to `--transport http --scope user`.
- PowerShell `ConvertFrom-Json -AsHashtable` replaced with PS 5.1-compatible PSObject-to-hashtable conversion. The previous code would fail on stock Windows 10/11 PowerShell (5.1) and could silently overwrite existing MCP server configs.
- Non-atomic JSON write in both installers: now uses temp-file-then-rename to prevent corruption on kill mid-write.
- Silent backup-then-overwrite on JSON parse failure now prints a message telling the user their config was backed up.
- Linux Claude Desktop path (`~/.config/Claude/`) now handled in install.sh alongside macOS path.
- Re-install idempotency: both installers now skip `claude mcp add` and note existing Desktop config entries instead of erroring or duplicating.
- API key input masked during entry (`read -s` on bash, `-AsSecureString` on PowerShell) to reduce exposure on shared terminals.

### Security
- v1.0.1 shipped `curl | bash` and `irm | iex` one-liners in the README, reversing a prior explicit stance against piped-execution installers. This was a deliberate UX decision for install friction parity across platforms, but was not documented as a policy change. Now acknowledged here and in SECURITY.md.

## [1.0.1] — 2026-05-04

### Added
- Post-install MCP auto-setup: prompts to connect LocalSEOData, configures Claude Code CLI or Claude Desktop config automatically. Falls back to manual instructions when neither is available.

### Fixed
- Windows CI happy-path uses USERPROFILE instead of RUNNER_TEMP
- PowerShell uninstall happy-path uses -Force flag instead of piping yes
- CI false failures on first run

## [1.0.0] — 2026-04-17

Initial public release.

### Added
- Claude Code plugin marketplace manifest (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`). Enables one-command install via `/plugin install local-seo-skills@garrettjsmith-localseo` in Claude Code 1.0.33+ and the Claude Desktop plugin browser.
- Install and uninstall scripts for macOS, Linux, and Windows (`install.sh`, `install.ps1`, `uninstall.sh`, `uninstall.ps1`). Idempotent updates, atomic clone-to-temp-then-move, concurrency lockfile, pre-flight writability check, briefs auto-backup to `$HOME/.claude/lss-briefs-backup-<timestamp>`, and multi-layer dangerous-path guards on uninstall (trusted-home derivation, 8.3 short-name rejection, UNC/device-namespace rejection, reparse-point rejection on the target and descendants, and origin-URL / dirty-worktree / detached-HEAD checks before `git reset --hard`).
- Brand assets (`assets/`): wordmark, cover image, social preview image, logo mark, and favicons. SVG masters with PNG renders matching localseoskills.com brand tokens.
- Task index at `tasks/README.md`.

### Changed
- Full README rebuild: install moved to the top, 5-badge row, table of contents, 6 platform-specific install paths, outcome-driven Quick Start examples, "What Makes This Different" section surfacing the briefs, scheduled tasks, and LocalSEOData moats, 15-row scheduled task template table.
- `VERSIONS.md` regenerated from frontmatter: 26 strategy + 12 tool + 1 meta (`brief`) skill, every entry backed by the corresponding `SKILL.md`'s `metadata.version`.

### Security
- Pre-v1 versions of `uninstall.sh` contained a path-traversal guard that missed `$HOME/../../Library`, `/System/Library`, case variants on case-insensitive filesystems, and several Linux/macOS top-level roots. The v1 guard resolves `INSTALL_DIR` against a trusted home derived from `id -un` (bash) or Win32 `[Environment]::GetFolderPath` (PowerShell), rejects paths containing `..` segments outright, refuses top-level or descendant reparse points, and compares against an expanded blocklist using case-insensitive equality + prefix matching.
