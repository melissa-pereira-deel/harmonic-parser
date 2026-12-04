# Sitting 2: the next-chord contract decisions

Written 2026-11-11 against `main` at `541f313`. Rechecked 2026-12-04 against
`main` at `5e71e0c`: of the files cited, only `README.md` changed, and its
line below is updated. Every `file:line` is against `5e71e0c`, or against
tiny-model-lab `main` where it says TML; the TML references were not
rechecked. "Verified" means read in the source.

## Why this sitting

#28 is the contract, `experiments/next-chord.yaml`. It has to fix every
choice that could be tuned after seeing results, before any corpus data is
opened. #27 (the Harte parser) and the rest of #17 wait on it.

Part A needs your answer. Part B is already answered by evidence and needs a
yes. Part C is context: it says what the #14 verdict changes, and gives no
recommendation.

Three recommendations here differ from what #28 says today:

- **Secondary metric:** hit@3, not hit@4 (D2).
- **Split:** by work, not by song (D3).
- **A win needs a stated test.** The harness promotes on any margin (D4).

Each decision ends with an **Owner's answer** line. Fill it in here, or say
"start the sitting" and I'll walk through them in chat.

| | Decision | Recommendation | Changes #28? |
|---|---|---|---|
| D1 | Key per sequence (E5) | music21 `key.krumhansl`, equal duration per chord | No |
| D2 | Metric (E6) | Top-1 root accuracy; hit@3 secondary; collapse repeats | Yes: hit@4 → hit@3 |
| D3 | Split (E8) | `split_by: work`, de-duplicated across partitions | Yes: song → work |
| D4 | What counts as a win | Bootstrap 95% interval of the difference above 0 | New |
| D5 | #29 modal spike | Approve, with two clarifications | No |
| D6 | Size budget, first-run cost | From the size spike: fetched, `max_size_kb: 17` | Confirms |
| D7 | `target` | `json-inline`, with a note that it is fetched | Clarifies |
| D8 | Baseline | Runtime-measured from the committed fixture | Confirms |
| D9 | Kill criteria | Two; drop the template's latency and quantization lines | Confirms |

---

## Part A: needs your answer

### D1. Key per sequence (E5)

**Question.** The baseline and the model both work in scale degrees, so each
corpus song needs a key. Where does it come from?

**Options.**

1. **music21 `key.krumhansl`, equal duration per chord.** This is the exact
   call that builds the parity fixture: `PROCESSOR = "key.krumhansl"`
   (`tools/generate-fixtures.py:51`), with every chord at `quarterLength =
   4.0` (`:179`). The page's ranker agrees with that call on all 200 fixture
   progressions (`README.md:38`). So a song gets the key the page itself
   would give the same chords.
2. **ChoCo's tonality annotation.** This can't be the key for most of the
   corpus (`docs/choco-licence-audit.md`, vocabulary column):
   - Billboard and Rock Corpus record the tonic only, with no mode.
   - Uspop 2002 and RWC-Pop have no key at all.
   - Most other partitions don't document their vocabulary.
3. **Local or windowed keys.** These handle modulation. But the page only
   ever has one key for what was typed, so the model would learn from an
   input the page can't give it.

**Recommendation: option 1.** Keep ChoCo's tonic as a secondary column where
it exists, and report how often the two agree. Equal duration matches
`src/readings.ts`, which counts each chord once. Duration weighting is a
separate unmeasured constant (gap analysis section 6), and this is not the
place to change it.

**Caveat to record in the contract.** A song that modulates gets one key, so
some of its degrees are wrong. They are wrong for the model and the baseline
alike.

**Unblocks:** the runner's preprocessing, and the `architecture.representation`
field.

**Owner's answer:**

### D2. Metric (E6)

**Question.** What number decides the comparison, and what happens to the
data before it is scored?

**Recommendation.**

- **Primary: top-1 root pitch-class accuracy, `higher_is_better: true`.**
  Root only, because the baseline gives every chord outside the key a bare
  major triad (`src/suggest.ts:164`, `triadQuality`). Scoring the quality
  would penalise it for a simplification it states openly, not for a wrong
  harmonic guess.
- **Secondary: hit@3 at matched k.** This changes #28, which proposes hit@4.
  The rule table never offers more than 3 candidates (`test/suggest.test.ts:92`).
  `suggest()` defaults to `limit = 4` (`src/suggest.ts:223`), but the rules
  never fill the fourth slot. Under hit@4 the model gets 4 guesses against
  the baseline's 3 at most. The model is capped at 3 too.
- **Collapse consecutive repeated chords before scoring.** The baseline
  can't predict a repeat by design (`test/suggest.test.ts:113`). A corpus
  that writes a held chord as `C C C` would score it at zero on those rows,
  for a reason that has nothing to do with harmony.
- **Drop transitions across Harte `N` and `X`.** "No chord" is not a
  continuation. #27 handles the markers, and this decides what they mean for
  scoring.
- **Baseline ties stay as the fixture orders them.** 48 of 288 top picks
  are ties broken by table order. That order is what `suggest()` shows, so
  it is what gets scored.

**Not chosen:** perplexity. The baseline doesn't produce probabilities, so
there is nothing to compare it with.

**Owner's answer:**

### D3. Split (E8)

**Question.** Which unit must generalisation cross between train and test?

**What the audit found.** A split by song ID leaks:

- CASD annotates 50 Billboard songs (audit, "Overlap").
- The Jazz Corpus derives from the Real Book (same section).
- iReal Pro, the Real Book, Weimar and the Jazz Corpus are all built on jazz
  standards, so the same tune very likely appears in more than one. This is
  not measured.

The same composition, under two partition IDs, can land on both sides of a
song split.

**Options.**

1. **`split_by: song`**, as #28 says. It leaks, as above.
2. **`split_by: work`.** The composition, de-duplicated across partitions by
   normalised title and composer before splitting.
3. **`split_by: artist`.** Stricter still. But metadata quality varies: ChoCo
   says Real Book metadata was parsed from file names (audit, Real Book row).

**Recommendation: option 2.** Hold out a seeded 20% of works. 20% is a
convention, not a measurement, and the contract says so. Report per included
partition as well as overall. The harness accepts any value that isn't a
random split (TML `harness/validate.py:21-62`), so `work` validates.

**Owner's answer:**

### D4. What counts as a win (new)

**Question.** How much better must the model be before anyone says it beat
the baseline?

**What the harness does.** The baseline gate is a strict comparison with no
margin: `candidate_value > b.value` (TML `harness/gates.py:104`). A
0.01-point edge on one held-out split passes it.

**Recommendation.** The hypothesis claims a win only if **the 95% bootstrap
interval of (model − baseline) top-1 accuracy, resampled over held-out works,
lies entirely above 0.** This needs no invented margin: the data sets the
width. The harness can't enforce it. The runner computes it and the run's
report states it. The gate stays as it is, and the contract says a gate pass
without this interval is not a win.

**Alternative:** a fixed margin, such as 3 points. That would be one more
unmeasured constant next to `AMBIGUITY_MARGIN`.

**Owner's answer:**

### D5. The #29 modal spike

**Question.** Approve, change or decline the draft in #29: "at least 32 of
40 cited modal examples get the right home chord", in 240 minutes.

**Recommendation: approve, with two clarifications written in.**

- **"Right home chord"** means the top reading's tonic pitch class equals
  the cited tonic, whatever the confidence state. A clear wrong answer and
  an ambiguous one both count as misses, and an ambiguous right one counts
  as a hit.
- **Only published analyses** count as sources. No examples made up for the
  purpose: that is the lesson of `experiments/confidence-thresholds.spike.md`.

**Also worth knowing.** Weimar is the only ChoCo partition that labels modes
(`dor`, `mix`, `phr` and others; audit, Weimar row). If #14 includes it, its
labels are a cited source.

**Sequencing.** It blocks nothing in #28, so it runs after the contract.

**Owner's answer:**

---

## Part B: answered by evidence, needs a yes

### D6. Size budget and first-run cost

From `experiments/next-chord-size.spike.md` (`status: answered`):

- **The table is not bundled.** Bundled, it takes the page from 8.2 KB to
  24.4 KB gzipped. No encoding fits: the information alone is 8.7 KB against
  5.8 KB of headroom.
- **It loads after first paint, as its own request.** The page uses
  `suggest()` until it arrives, and the switch is something the UI says.
  Designing that moment is its own work.
- **Two budgets, not one.** The 14 KB line stays the page's first-paint
  budget, and the table isn't counted in it.
- **`budgets.max_size_kb: 17`** is the table's own gzipped download. The
  spike measured about 16.2 KB at worst-case counts as JSON pairs, so 17 is
  a measured ceiling with a little room. The template default of 50 would be
  slack, not a budget.
- **First-run cost is a kill criterion** by name (D9).

**Owner's answer:**

### D7. `target`

`json-inline` exists now (TML#39; TML `harness/experiment.py:72`). TML defines
it as an artifact "bundled as data … and nothing is exported" (TML
`harness/validate.py`). D6 says this table is fetched, not bundled.

**Recommendation:** use `json-inline`, with a contract note that the table is
fetched after first paint. The part of the definition that matters to the
gates, data rather than exported weights, is true. The size gate measures the
artifact either way, and TML#41 gives `json-inline` the table remediation
ladder.

**Alternative:** file a TML issue for a `json-fetched` value first, and wait
for it.

**Owner's answer:**

### D8. Baseline

As #28 recommends:

- `measured_at_runtime: true`.
- The runner reads `fixtures/suggest-baseline.json` at a named commit and
  scores it on the held-out set.
- The runner **never re-implements the rules.** The fixture is what
  `suggest()` does, and CI regenerates and diffs it on every push.
- `baseline.name` names the fixture and its commit.

**Owner's answer:**

### D9. Kill criteria

**Keep two:**

1. The baseline still wins at the size budget, judged by D4's test.
2. The page has to wait on the table before first paint, or the table's
   download exceeds `budgets.max_size_kb`.

**Replace the template's three.** Its "cannot fit the size budget without
dropping below baseline accuracy" and "baseline still wins after two
structural changes to the representation" are both covered by 1, which
also says how a win is judged. Its "p95 latency stays above the band ceiling
after quantization" doesn't apply: a count table isn't quantized (TML#41),
and lookup latency isn't where its risk is.

**Owner's answer:**

---

## Part C: context only

### What the #14 verdict changes

No recommendation here. The audit's own rule is that the verdict is yours,
after reading the table.

What the audit counts as commercial-OK (`docs/choco-licence-audit.md`,
"Summary counts"):

| | Upstream column | ChoCo column |
|---|---|---|
| Commercial-OK | 4 partitions, 1,796 annotations | 15 partitions, 19,964+ |
| Non-commercial only | 3 partitions, 367 | 3 partitions, 367 |
| Unclear | 11 partitions, 18,168+ | 0 |

What depends on the verdict:

- **Corpus size and genre mix.** Measured only once the included set is
  known.
- **What "per partition" covers** in D3's reporting.
- **Whether Weimar's mode labels can feed D5.**
- **Which partitions the Harte parser (#27) reads**, and the share of chords
  outside the 17 qualities.

**Every recommendation in D1–D9 holds under any verdict.** None of them
depends on which partitions are in.

### After the sitting

1. Your answers go into this file.
2. I write `experiments/next-chord.yaml`, run `python -m harness validate` on
   it, and bring `experiments/experiment.yaml.template` in line with TML's
   (which lists `json-inline`).
3. One PR carries the contract and this brief. It says "Refs #28" until the
   #14 verdict lands, because "per partition" isn't fixed before that.
4. Updating #28's body or posting on the issue waits for your go-ahead.
