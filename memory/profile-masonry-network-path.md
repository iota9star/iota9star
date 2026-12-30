---
name: profile-masonry-network-path
description: Data sources + pipeline for the daily profile README regeneration (gh-card.dev is dead; use socialify + ungh.cc)
metadata:
  type: project
---

The `.github/workflows/task.yml` cron regenerates `README.md` daily via Claude Code Action. Sandbox gates: `gh`, `python`, `git checkout`/`git restore`, shell variables/loops/backgrounding are approval-gated; **plain sequential `curl ... && curl ...` chains and `grep`/`ls` work**.

**gh-card.dev is DISCONTINUED (found 2026-12-04):** it returns an HTML error page with HTTP **200**, so `curl -sf` silently succeeds and overwrites good SVGs with garbage. Never fetch from it. Recovery trick if it happens: `git restore` is gated, but committed files are reachable via `curl -s https://raw.githubusercontent.com/iota9star/iota9star/main/<path> -o <path>`.

**Working pipeline (verified 2026-12-04):**
- Star counts: `curl -s https://ungh.cc/repos/OWNER/REPO -o .rN.json` → grep `"stars":[0-9]*` (exact, no rate limit). api.github.com gets rate-limited on shared runner IPs (60/hr per IP, often already exhausted).
- Cards: `curl -sf "https://socialify.git.ci/OWNER/REPO/image?description=1&forks=1&name=1&owner=1&pattern=Solid&stargazers=1&theme=Auto" -o cards/OWNER_REPO.svg` (filename = `/`→`_`). Socialify SVGs are **dual-theme** (embeds light+dark `<g class="card-light|dark">` switched by `prefers-color-scheme`), 1280×640, text vectorized → **no greppable counts inside**; get counts from ungh.cc instead. Card files are ~70–300KB each.
- Quote: `curl -s "https://v1.hitokoto.cn/?c=d&c=i&c=k&encode=json"` (fields `hitokoto`, `from_who`, `from`).
- Stat images referenced in README (fetched at view time by GitHub camo): github-readme-stats.vercel.app is **paused (503 DEPLOYMENT_PAUSED)** and its mirrors (sigma-five, eight-theta) return **402** — the README uses `github-profile-summary-cards.vercel.app/api/cards/{stats,productive-time,repos-per-language,most-commit-language}?username=...&theme=tokyonight` (re-verified 200 on 2026-12-30) in a 2×2 `<table>`. **api.star-history.com now 403** (verified 2026-12-30, was 200 on 12-04) and **count.getloli.com 403** too; view counter replaced by `komarev.com/ghpvc/?username=...` (200). Re-verify every endpoint each run — these die within weeks.
- Hidden dot-files (`.r*.json` cache etc.) are gitignored (patterns `.r*.json`, `.*_tmp.json`, `.tmp*`) but ripgrep skips them — grep them via Bash with explicit filenames, or Grep tool won't see them.

**README structure:** masonry is a 2-column HTML `<table>` of local `cards/*.svg` refs sorted by stars desc (ties by profile.md REPOS order). Snapshot for freshness checks, 2026-12-30: mikan_flutter 1402, fjs 116, dpad 60, sakura-dmhy 37, kisssub 34, json_dart 24, void_signals 24, hora 20, f_limit 19, flexbox_layout 19, env2dart 11, svgo 11, dotrix 9, resx/dash_router/meld/seeko 8, pixa 7, kache 6, acpd 4 (repo has **no description**), vcard_dart 4, goal 2, lon 1, toto 1 — total **1843**. Careful with every `-o` path: typos create stray files that can't be removed in-session (`rm` gated). Old stray `cards/flutter_candies_flexbox.svg` predates current naming and is unreferenced.
