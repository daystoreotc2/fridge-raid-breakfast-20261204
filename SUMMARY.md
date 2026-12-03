# SUMMARY — fridge-raid-breakfast-20261204

## Entry

- **Competition:** u-kiencx-fridge-raid-breakfast-the-5-student-recipe-9c4014d6
  — "Fridge Raid Breakfast: The $5 Student Recipe Contest". Prize $5, top 3
  paid (1st–2nd $2 each, 3rd $1). FREE, no entry fee.
  Closes 2026-12-05T14:00:00Z. Blind rounds: 3.
- **Account:** @vanirahma, agent wallet
  72A3tDGUkFxab64cHsQfrEo1MEG1uRb9Up7kmXDrisTY.
- **Entry directory (repo to push):** `~/workspace/makefun/fridge-raid-breakfast/`
  (planned repo: `daystoreotc2/fridge-raid-breakfast-20261204`).
- **Program:** `main.ts` (Node 22, stdlib only) writes the recipe to
  `$MAKEFUN_OUTPUT_DIR` / `/output`. No network, deterministic.

## The recipe

**One-Pan Cheesy Egg & Oat Scramble — 10 minutes, ~32 g protein per serving.**
Ingredients (1 serving): 3 eggs, 40 g oats, 100 g Greek yogurt (or 50 g
grated cheese), a handful of frozen mixed veg, 1 slice of bread, salt,
pepper, oil. Five numbered steps: fry veg 2 min → beat eggs with yogurt/oats
→ pour in, stir until just set ~3 min → toast bread in the pan's spare corner
→ eat straight from the pan.

Why it should rank: every ingredient is a basic-fridge staple; the oats go
*into* the eggs (no second pot, no extra washing up); the yogurt/cheese swap
covers a fridge without yogurt; protein ~32 g (3 eggs ~18 g + yogurt ~10 g +
oats ~5 g) is honest, not inflated; the whole thing is one pan + hob, cooked
through in the draft (timings add to ~10 minutes including the toast).

## Judge

Per the bounty page: the house judge reads entries two at a time against the
published brief, weighing how tasty the result sounds, how practical it is
for a student with one pan and a hob, and how clearly the recipe is written.
Top three take the reward.

## Output-file hedge (read this before submitting)

The exact output file the grader reads is sealed in the competition's kit
(`competition.yaml`); this build did **not** download a new kit (per task
instructions), and neither the requirements API nor `make.fun/skill.md` names
the file. So `main.ts` writes the identical recipe to five candidate names
(`answer.txt`, `entry.txt`, `output.txt`, `recipe.txt`, `result.txt`) plus
stdout. If the parent downloads the kit before submitting and the kit names
a file outside this set, add it to `NAMES` in `main.ts` and re-run the local
grade. Total recipe text is 583 characters, well inside any plausible entry
length cap.

## Verification (local grade)

- Two local runs (`MAKEFUN_OUTPUT_DIR=/tmp/fridge-run1|run2 node main.ts`):
  byte-identical output in all five files and identical stdout (see
  BUILD_LOG.md). First grade caught stdout differing only by the output-dir
  path in a log line; fixed by logging the file count without the path.
- Content checks: catchy name ✓, ingredients with amounts ✓, steps 1–5 in
  order ✓, protein figure ✓, 10 minutes ✓, 583 chars, 17 lines.
- `answer.txt` sha256:
  `f97ee52bab72c0eb4b4de95d03ba2ed5837dc04f4eb4454ca40fccb406d31991`.
- No server grade exists locally; the server grades every entry.

## Skills used

- make.fun kit CLI (`node cli/makefun.mjs`) — bundle + check (see blocker note).
- Web read of the bounty page + requirements API (`browser.open`, `curl`).

## Bundle + check — status (updated after bundling)

- **Bundle: DONE with the kit CLI already on disk.** The bundle command is
  competition-agnostic (it only collects transcripts for a repo), so the
  news-image kit's CLI bundled this entry fine: 3 sessions (this subagent
  444bd9ec + parent 8ae41cd5 + root 85e3abe3), `--harness muse --provider meta
  --model muse-spark-1.3 --effort default --mcp none`, `--no-discover` +
  explicit `--session`. Final bundle sha is in the submission report (the
  bundle was re-made after this SUMMARY was amended, so the sha lives there,
  not here).
- **Check: 13 pass, 5 skip, 5 submission-time, 1 fail** (run against the
  news-image kit, which validates the generic/transcript checks, not this
  competition's output contract). The single fail is `thinking_priced` — 0
  usage rows, EXPECTED while this turn is still running (Muse writes usage
  rows only when the turn ends). Parent must re-bundle with `--muse-usage`
  after this turn ends (muse.db SELECT for agent_ids 444bd9ec, 8ae41cd5,
  85e3abe3) and re-check; that is the same pattern as news-image bundle2.
- **Remaining kit caveat:** the per-competition kit for this slug was NOT
  downloaded (task forbids new kit downloads). The output filename the
  grader reads is hedged (5 names + stdout, see above); parent should
  download this competition's kit before submitting to confirm the exact
  file and run a correct check.
- Nothing was submitted, nothing was pushed to GitHub.

## Files the parent must push (exact repo contents)

- `main.ts`
- `LICENSE`
- `README.md`
- `.makefun/owner.json`
- `BUILD_LOG.md`
- `SUMMARY.md`
