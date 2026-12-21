# Session format

This course follows the shared course standard,
[course-kit/STANDARD.md](https://github.com/saacifuentesmu/course-kit/blob/main/STANDARD.md):
a 40-minute talk (a Marp deck whose speaker notes are the script) and a 2-hour lab
each week, plus an SOP only for heavy bring-ups. [`coursekit.toml`](coursekit.toml)
maps this repository's files to the standard's document types;
`python3 ../course-kit/tools/coursekit.py lint .` checks them.

What this course fixes on top of the standard:

| | This course |
|---|---|
| Course box in every lab | **What about FreeRTOS?** — 3–5 lines: the equivalent API, and when that option wins |
| Living record | **RET — Timing Evidence Report** ([templates/ret.md](templates/ret.md)): updated weekly, handed in at the workshop (week 7) and at the close |
| House rule | *"Show me the trace"*: every timing claim cites a measurement and its instrument |
| Deck accent | `#0d9488` |

## Three-block pilot (weeks 3–5)

Students asked for the talk and the work to run in parallel. In weeks 3, 4 and 5
the session is three blocks, each a 10-minute talk and 40 minutes of work on the
lab. The deck is the same, cut in three parts; each part ends on the task it
opens. The class votes after week 5: keep the blocks for the rest of the semester,
or go back to one 40-minute talk.

## Language

Material is in plain English: short sentences, no idioms. Terms are in the
[glossary](GLOSSARY.md), English and Spanish, and each lab has a Spanish summary
in [labs/resumen_es.md](labs/resumen_es.md). The RET may be written in Spanish or
English.

Templates: [lab](templates/lab.md) · [talk](templates/talk.md) ·
[SOP](templates/sop.md) · [RET](templates/ret.md)
