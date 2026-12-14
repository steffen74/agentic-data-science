---
name: implement-experiment
description: Build one experiment card check-first, evaluate it on validation data, log the result and hand it to review.
disable-model-invocation: true
---

# Implement an experiment

Build the card the user names. Read the card, the analysis plan, `CANVAS.md`, `DECISIONS.md` and the last entries of `experiments/LOG.md`. Load the `data-checks` and `leakage` skills; for neural networks also `training-protocol` and `debug-training`.

## 1. Checks first

Write the card’s new checks before the code they protect, and run them: they must go **red** for the right reason. Existing checks must stay green throughout. A check is only changed with the user’s agreement, never loosened to make it pass.

## 2. Implement

Make the one change the card describes, nothing else. Follow the data decisions in `DECISIONS.md`; if the card seems to require a new data decision, stop and ask.

The card's code lives in a folder of its own (notebook, helper code, outputs), unless `AGENTS.md` sets another layout. It never imports code from another card's folder: a card that builds on an earlier one starts as a copy of that folder, so a finished card keeps its result whatever later cards change. Only shared steps (data preparation, checks) live outside the card folders.

Run the check command regularly while you work and the full pipeline once at the end.

For a neural network, run the `debug-training` sequence step by step before the first full training and before any tuning, and show the user the evidence for each step. On a card that only changes a setting of a network that already passed the sequence, rerun the steps the change can affect (at least the starting loss).

## 3. Evaluate

- On **validation data only**. The test data stays untouched unless the card is the final evaluation.
- Report the metric overall and for the segments named in the plan, next to the baseline and the previous best.
- Apply the card’s decision rule as written. If the result is surprisingly good, surprisingly bad or inconsistent, load `diagnose-surprise` before going on.

## 4. Log

Add an entry to `experiments/LOG.md` using its template, including the verdict and the commit. Update block 9 of `CANVAS.md`.

## 5. Review and commit

Run `/review-results` on the experiment. Commit with a message naming the card. Close or move the card according to the verdict.

Done when all checks are green, the log entry exists, the review has run, and the work is committed.
