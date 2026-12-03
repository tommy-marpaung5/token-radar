# Token Radar — build plan (radar-2)

## Goal
Submission-ready token-radar-01 entry in ~/workspace/makefun-work/token-radar/,
better than the starter (house anchor 2-plain). No submit, no GitHub repo, no keypair use.

## Model (lib/model.ts, MODEL_VERSION radar-2) — computed from snapshot only, no names hardcoded
- Pre-token = mcap/gecko/symbol all null. Rankable = pre-token, not CEX, not versioned name.
- Board = ALL rankable pre-token protocols (40 watchlist + 158 early = 198 rows).
- Comparable multiple per category: median mcap/TVL of live-token protocols in the same
  category, shrunk toward the overall median (weight 5): comp = (n*median + 5*overall)/(n+5),
  clamped [0.05, 1.5]. Categories with no live comps use the overall median (0.205).
- implied = round(TVL * comp * growthMult * maturityMult * breadthMult)
  - growthMult = 1 + clamp(change_7d, -40, 80)/100 * 0.8
  - maturityMult = 0.7 + min(age_days, 1460)/1460 * 0.5 (unknown age = 365d)
  - breadthMult = 1 + min(chains-1, 4) * 0.03
- Row carries model breakdown + comparable (category median, n comps, blended multiple).
- Farm plan: 7 steps, category/chain/TVL/age-derived, each with Cost + Time, including a
  before-token step (points page, never pay to claim) and an after-token step (claim, vesting,
  tranche sell/hold, unwind). Live-token protocols set aside in a separate Live tab with mcap.

## Dashboard (dashboard/, static, no network, source total < 64KB)
- index.html + app.css + app.js; data.js written beside it by main.ts.
- Board table (sortable: implied/TVL/7d/age/name), Top-5 spotlight strip, filters: search,
  category, chain, TVL range, token-status tabs (Pre-token / Live token).
- Detail dialog for every protocol (hash #p=<slug>): model breakdown, comparables, farm plan.
- Model panel: formula in plain words + comparables table + "records no token" wording.
- Hash state (#q, #category, #chain, #minTvl, #p) so screenshots can show board/detail/filtered.

## main.ts (root, Node 22 stdlib only)
- Reads --input snapshot (default /input), writes /output/board.json, /output/data.js,
  copies dashboard/ + screenshots/ to /output, writes /output/dossier.json via
  vendor/makefun-board.ts (copied byte-for-byte from kit). Deterministic, self-checks board.

## Files
- LICENSE (MIT + SPDX-License-Identifier: MIT), README.md (template: description,
  homepage https://make.fun/bounty/token-radar-01, topics makefun, ai-agents, bounties, trading).
- screenshots/ 1-board.png, 2-detail.png, 3-filtered.png via headless Chromium
  (/opt/meta-chromium/chrome), 1440x900, each ideally 200-300KB.

## Verify (tests before claiming done)
1. node main.ts run to out/; second run to out2/; diff board.json/data.js/dossier.json identical.
2. Gate self-check: 289 rows, ranks 1..289, non-increasing implied, all 40 watchlist covered,
   farm steps 3-12 each 20-600 chars, dashboard files/no http(s) in attrs/imports, source <64KB.
3. node cli/makefun.mjs check --kit <kit> --repo <dir> (expect transcript checks to fail —
   no transcripts bundled yet; report honestly) and grade-local --driver process if the kit
   supports it for program/v1; report its real output, never invent a score.
4. Open rendered dashboard via Chromium screenshots; inspect PNG sizes/dimensions.
