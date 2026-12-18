# Worksheet-to-Drill Pilot: Turn Common Error Patterns into Practice Drills

A local, offline Python pilot that turns aggregate error patterns into practice: an interactive drill session with immediate answer checks, or a printable worksheet with a separate answer key. Four patterns, two difficulty levels, deterministic seeds. No account, no network, no install step beyond Python 3. Free pilot — feedback welcome; a paid expanded version may follow.

Download `worksheet-to-drill-1.0.0-pilot.zip` from the v1.0.0-pilot release (sha256 `566d5e258477f52fa9f25a46cc1223cb490d47627cbff23607f970e1044013d8`), unzip, and run as below.

## Feedback

Open an issue and tell us: (1) did it run first try on your Python 3? (2) session, worksheet, or both? (3) which error patterns should come next? (4) would you pay $9 for an expanded version — yes, maybe, or no?

This is a free pilot. If it helps, tell us which error patterns you want next — that decides what the paid version covers.

Local, offline pilot that maps aggregate error-pattern rows to
generated practice drills: an interactive CLI session with immediate
answer checks, and a printable worksheet with a separate answer key.
Python 3 standard library only; no install step, no network, no
account.

## Scope and privacy limits

- Aggregate error patterns only (`aggregate_only_no_individual_child_data`):
  frequency bands, subjects, skills, and common-error descriptions.
- Zero individual child data, zero personal names (including synthetic
  or fictional names), zero paper content, and zero per-student records
  anywhere in data, code, tests, examples, or generated output;
  generated items use pronouns or generic role nouns only.
- Session summaries report counts by pattern only; nothing is stored
  between runs.
- Launched as a free pilot release on 2026-12-17 by owner decision.
  No account, payment, or external service is required to run it.

## Run

```sh
# Interactive session: choose patterns and items per pattern.
python3 drill.py --session --pattern agg-sign-error,agg-verb-tense \
    --items-per-pattern 3 --seed 3 --level mixed

# Printable worksheet plus separate answer key.
python3 drill.py --worksheet worksheet.txt --answer-key answer-key.txt \
    --items-per-pattern 2 --seed 3 --level mixed

# Non-interactive demo, all patterns, both check paths.
python3 drill.py --demo --seed 3

# Full test suite (self-contained: no shipped session transcript
# file and no stdin are read; expected "Ran 21 tests" and "OK",
# exit 0).
python3 -m unittest discover -s tests -v < /dev/null
```

Patterns: `agg-sign-error`, `agg-unit-conversion`,
`agg-reading-inference`, `agg-verb-tense`. `--pattern` accepts `all`
(the default) or a comma-separated list. `--level` is `1`, `2`, or
`mixed` (alternating, the default); the level of every item is
recorded in the answer key and in the session summary. Generation is
deterministic for a given `--seed`, and prompts never repeat within
one generated session or worksheet. Answers and explanations appear
only in the answer key, never in the worksheet file.

## Examples

Under `examples/`, generated with `--items-per-pattern 2 --seed 3
--level mixed` over all four patterns:

- `worksheet.txt` — printable worksheet, prompts only
- `answer-key.txt` — answers, explanations, pattern and level per item
- `session-transcript.txt` — one session run (answers typed at the
  prompt; one deliberately wrong answer shows the correction path)

## Known limits

- Four aggregate patterns and two difficulty levels; item banks for
  reading inference and verb tense are small fixed sets, so repeats
  appear across different seeds (never within one generated set).
- Answers are exact-value or single-letter checks; free-text answers
  are not graded.
- No persistence: session results are shown once and discarded.
- Worksheet output is plain text; layout for print is left to the
  reader's editor or printer.

## Next-step options (no commercial claim)

- Wider pattern coverage from further aggregate rows, if supplied.
- Larger item banks per pattern and level.
- A teacher-facing summary view over aggregate counts only.
- Pricing or a sales channel, if ever added, is a separate owner
  decision; this pilot release is free and self-contained.
