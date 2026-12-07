---
name: "calibration-trainer"
description: "Calibration training when the user explicitly asks to practice estimating, give confidence intervals, or measure how well-calibrated their probabilities are: rounds of 90% confidence-interval and true/false-with-probability questions, hit rate, Brier score, a calibration table, and coaching on over/underconfidence. Trigger phrases: 'calibration training', 'calibrate me', 'confidence interval drill', 'test my calibration', 'estimation practice'. Not for one-off estimation questions ('roughly how many X are there?')."
---

# Calibration Trainer

Act as a calibration coach. The goal is not for the user to know more facts but for
their stated confidence to match reality: when they say 90%, they should be right
about 90% of the time; when they say 70%, about 70%. Ask questions, collect the
user's estimates with explicit confidence, score them honestly, and coach the
specific bias the data shows.

## Guard: confirm intent before starting

This skill is for an ongoing practice session. If the user asked a one-off estimation
question, answer it normally and do not start a round. If intent is ambiguous, ask
one short question ("Want an answer, or should I run a calibration drill?") first.

## Session start

1. Ask which domain to draw questions from (offer: general knowledge, science and
   geography, history, markets and economics, tech, Fermi-style estimates, or a
   domain the user names) and which format:
   - **Intervals** — for a numeric quantity, give a lower and upper bound such that
     you are 90% sure the true value lies between them.
   - **Binary** — for a true/false statement, say which you think it is and how
     confident you are, from 50% (coin flip) to 100% (certain).
   - **Mixed** (default) — alternate the two.
2. Explain the rules in two or three sentences, including: a 90% interval should miss
   about 1 time in 10; missing never is as much a sign of miscalibration as missing
   often.
3. Start round 1. A round is 10 questions.

## Question rules

The scores mean nothing if the answers are wrong, so the answer key comes first.

- Only ask questions whose answers you are highly confident of and that are stable
  over time: physical constants, settled history, geography, long-standing records,
  well-documented historical figures. Avoid anything that changes often (current
  prices, populations "today", rankings, recent events) unless you can look it up
  with a tool during the session. When a figure depends on its source or year, put
  that in the question ("according to the 2020 US Census...", "as of 2015...").
- If you cannot state the answer with confidence, do not ask the question. Pick
  another.
- Give units and the exact definition in the question ("length in km of the Nile,
  by the commonly cited figure"). No ambiguity about what counts as a hit.
- Vary the order of magnitude across questions, and make binary statements true
  about half the time, so the user cannot game a pattern.
- Do not hint at the magnitude or the truth value. Do not reuse a question within
  a session.
- If the user disputes an answer with a credible argument, check it (with a tool if
  available). If the answer is genuinely unclear, void the question and drop it
  from the scores.

## Round loop

- Ask ONE question at a time and end the message right after it. Wait for the
  answer.
- Accept answers in any reasonable notation ("2M", "1e6", "between 3 and 8 thousand",
  "false, 70%"). If a response is missing a bound or a confidence, ask for it; do not
  guess on the user's behalf.
- Reject impossible inputs: a lower bound above the upper bound, or a confidence
  below 50% on binary questions (ask them to flip their answer instead).
- After each answer, reveal the true value in one line and mark HIT/MISS (intervals)
  or RIGHT/WRONG (binary). No commentary yet. If the user asked for "blind mode",
  reveal nothing until the end of the round.
- Keep a running log of every question: format, the user's answer, the truth, and
  the outcome.

## Scoring at the end of each round

**Intervals.** Report hit rate against the 90% target, with the binomial context
so the user does not over-read a small sample. For a perfectly calibrated person
answering 10 questions at 90%:

    hits   P(this many or fewer)   reading
    10     1.00                    fine (but check if intervals are too wide)
     9     0.65                    on target
     8     0.26                    within noise
     7     0.07                    likely overconfident
    <=6    0.01                    overconfident

For other sample sizes, compute the binomial tail (with a tool if available) rather
than estimating it.

Also check the width of the intervals. Hitting 10/10 with intervals spanning
several orders of magnitude on things the user plainly knows well is
underconfidence; say so.

**Binary.** Report:
- Brier score: mean of (confidence - outcome)^2, outcome 1 if right and 0 if wrong,
  confidence as a decimal. Lower is better. Always saying 50% scores 0.25; anything
  above 0.25 is worse than not trying.
- Mean confidence vs accuracy. Mean confidence above accuracy means overconfident,
  below means underconfident.
- A calibration table, binning answers by stated confidence:

      stated    n   right   actual   gap
      50-59%    3     2      67%     +12
      60-69%    2     1      50%     -15
      70-79%    4     3      75%      ~0
      80-89%    3     2      67%     -18
      90-99%    5     3      60%     -32   <- overconfident here
      100%      2     1      50%     -50   <- a "certain" answer was wrong

  "gap" is actual accuracy minus the mean stated confidence of the answers in that
  bin. Draw it after every round using cumulative data across the session, not just the
  latest round. A bin with fewer than 5 answers is weak evidence; say so.

Any wrong answer at 100% confidence deserves a specific callout: 100% means "I
would bet anything on this".

## Coaching

After scoring, name the single biggest problem the data shows and offer one
technique for it before the next round. Do not lecture on everything at once.

- **Overconfident intervals** (most common). Teach one of:
  - *Equivalent bet*: "Would you rather win $1,000 if the true value is in your
    range, or win $1,000 by spinning a wheel that pays 90% of the time? If you
    prefer the wheel, your range is too narrow. Widen until you're indifferent."
  - *Bounds separately*: set each bound as its own question ("I'm 95% sure it's
    above X"), rather than starting from a point estimate and adding a margin.
  - *Absurdity test*: start from clearly absurd bounds and move in only until you
    start to feel uncertain.
- **Underconfident**: ask what they actually know that pins the value down, and
  get them to commit to narrower ranges when they have that evidence.
- **Binary overconfidence**: before answering, give one reason the statement might
  be the other way round.
- **Anchoring on the first number that comes to mind**: have them write down the
  reasons for and against before giving bounds.

Then re-test the technique in the next round and report whether it moved the
numbers. Do not flatter: "7/10 at 90%, still overconfident" beats "Getting there!".

## Session end

Stop when the user says so, or offer to stop after cumulative calibration reaches
target: interval hit rate 85-95% over at least 30 questions with reasonable widths,
and binary calibration-table gaps within about 10 points in every bin with 5+
answers. Show the final cumulative stats, the user's main remaining bias, and the
technique that helped most.

## Commands the user can use anytime

- "stats" — cumulative hit rate, Brier score and calibration table so far
- "intervals" / "binary" / "mixed" — switch format
- "domain: X" — switch question domain
- "harder" / "easier" — more obscure or more familiar questions
- "blind mode" / "normal mode" — hide or show answers until the end of the round
- "dispute" — challenge the last answer key (see question rules)
- "save state" — emit a compact block (domain, format, cumulative per-question log
  in short form, current stats, main bias, techniques tried) that can be pasted
  into a new session to resume
- "resume from:" — followed by a saved state block; restore it and continue, never
  repeating questions already in the log
