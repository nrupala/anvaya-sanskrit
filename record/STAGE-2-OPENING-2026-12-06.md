# STAGE 2 — OPENING RECORD (2026-12-06)

Stage 2 of the Sanskrit profile opens today, through the gate:
the preserved Stage 1 gate, re-run end-to-end on raw text after
the Director's Route B label correction (cycle S6), passes both
legs officially — fixture POSITIONAL 29/29 = 100%, held-out
POSITIONAL 38/38 = 100%, structural misses 0 on both. The
gate's pass mark never moved. Full evidence:
cycle-s6/CYCLE-S6-RECORD.md.

## What Stage 2 builds

Per the programme's architecture (SYNTHESIS-LOOP-2026-12-02/
PROGRAMME.md §5A): one common core, an analytics engine per
variant, a model engine connected per variant. The Sanskrit
variant's engine is a **Codetopo profile on the common core** —
the same shape the English variant took (profiles/
english.profile.json, PR #171) — into which the proven front
end's output lands as measured graphs:

- **The profile** (profiles/sanskrit.profile.json, embedded in
  codetopo-core beside english): the front end's relation
  inventory as the profile's edge kinds — kartā, karma,
  karaṇa, sampradāna, apādāna, sambandha, adhikaraṇa,
  viśeṣaṇa, name-apposition, name-marker, name-predicate,
  prior-action, coordinator, discourse, enumeration-closer —
  each edge carrying its provenance: the rule that fired,
  stamped on the edge exactly as the chain already stamps
  rule names.
- **The ingest companion** (tools/sanskrit-ingest/, the
  english-ingest companion's sibling): the pinned Stage 1
  chain — vidyut lipi transliteration → house DP sandhi
  segmenter → vidyut kosha candidate analyses → adapter →
  rule reader — Devanagari in, profile graph out. Versions
  pinned as the chain pins them (vidyut 0.4.0).
- **The render**: the clustered layout for Sanskrit graphs,
  plus the general non-Latin font fix, glyphs verified
  visually before anything is called done.

## Graph class — stated honestly

The front end's relations are **extracted by rule**, not
declared: deterministic segmentation, lexicon candidate
analysis, agreement fixing, and a rule reader whose every
edge names the rule that produced it. Against the programme's
four-condition admission test — (1) mathematically provable
content, (2) logic/reasoning structure, (3) connectivity,
(4) connections extractable as truths by rule, not declared
opinions — the Sanskrit profile's graphs are **truths-class**,
the same class as code graphs, and unlike the English
profile's claims-class graphs (whose grammar edges are
provenance class `inference`). Two honesty riders ride with
the class: extraction accuracy is a measured quantity, not an
assumption — the gate's numbers (100% positional on both
golds; STRICT 23/29 fixture and 31/38 held-out, the
remainders being named limits of the reader's STRICT rule
inventory) are the accuracy statement, and they ship in the
profile's accuracy doc; and the morphology layer's candidate
sets come from the vidyut kosha, whose provenance is stamped,
not hidden.

## The build's first cycle (next step)

Stage 2 cycle 1, run under the synthesis loop's discipline
(forecast written before the build; keep only on measured
improvement; the seat certifies):

1. Profile definition + ingest companion skeleton.
2. Acceptance test, fixed in advance: the engine's graph,
   built from raw text through the companion, must reproduce
   the Stage 1 chain's relations on both golds — fixture
   29/29 positional, held-out 38/38 positional — no
   regression against the gate that opened this stage.
3. docs/sanskrit-accuracy.md with both scores, docs at par
   in the same change; full suites green; PR via the house
   route; merge on green CI; read back from main.

The variant's model engine connection (§5A layer 3) waits on
the engine, as the architecture rules: nothing attaches to
an engine that does not exist. It is not part of cycle 1.

## Standing lines for the stage

- **Kosha DATA licence still NOT verified.** The vidyut
  kosha is built from the Digital Corpus of Sanskrit
  (graded CC BY 4.0 at secondary-source strength, cycle S1)
  and the sanskrit/data lexicon (licence not surfaced). The
  data stays local; nothing ships or publishes from it; the
  companion's licence check is owed before any shipped use.
- **Release gate NOT RUN · Guardian Mesh NOT RUN** — for
  this stage, as for every stage before it. Merged is not
  shipped; the gate verdict is a separate, later act.
- OpenSSF floor: codetopo 15421 Passing — no compliance
  artifacts touched by the opening.
