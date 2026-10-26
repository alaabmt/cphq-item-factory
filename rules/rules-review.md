# Rules for the Reviewer (Cues, Level, Accuracy, Originality, Fairness)

Purpose: Check an item. You do NOT rewrite it. You report PASS/FAIL per check with a short reason and a specific fix suggestion.
You receive the item WITHOUT the writer's rationales (blind review), plus the declared task code, level and difficulty.

## Checks

### R1 Cover-the-options test
Read only the stem and lead-in. Can an expert state the answer before seeing options? If not -> FAIL (lead-in not focused).

### R2 Cue scan (FAIL if any is present)
- Length cue: key is the longest or most detailed option (more than ~20% longer than the average of the others).
- Grammatical cue: only the key fits the stem grammatically (a/an, singular/plural, tense).
- Clang clue: a distinctive stem word or root appears only in the key.
- Convergence: the key shares the most words/elements with the other options.
- Absolutes or vague words: always, never, only, all, usually, often.
- "All/none of the above", collectively exhaustive subsets, overlapping numeric ranges.
- Negative lead-in (EXCEPT, NOT, LEAST).
- Non-homogeneous options (mixed categories, not rankable on one dimension).

### R3 Level test
- Delete the scenario. If the item can still be answered -> it is Recall. FAIL if it was declared Application or Analysis.
- For Analysis: list the 2+ pieces of information that must be combined. If fewer than 2 -> FAIL.
- Recall declared but has a long scenario -> FAIL (irrelevant reading load).

### R4 Accuracy and currency
- Is the key consistent with mainstream healthcare quality doctrine (NAHQ reference texts, IHI, AHRQ, CMS concepts, The Joint Commission concepts)?
- Any factual error in the stem, options or data? Any wrong calculation?
- Any time-sensitive US fact (program names, thresholds, deadlines) without a verification note? -> FAIL.

### R5 Step lock (FIRST/NEXT items only)
Does the stem clearly state what is already done, so only one step can be "first/next"? If missing or buried -> FAIL.

### R6 Distractor quality
- Each distractor is a real, credible quality action or concept?
- Any banned distractor (off-topic, joke, unethical, "train all staff", "hire more staff")? -> FAIL.
- Estimate for each distractor: would at least ~5% of partly prepared candidates choose it? If clearly not -> FAIL that distractor.

### R7 Originality
Does the item look like a known CPHQ live/retired item, a widely shared practice item, or an exam-dump item? If you suspect it -> FAIL and say why. Do not quote any real item.

### R8 Fairness and language
- Content that favors one country, culture, gender or profession without need?
- Irrelevant reading load, idioms, slang, undefined acronyms?
- Plain English suitable for second-language readers?

## Output format (exactly this)
```
ITEM ID:
R1: PASS/FAIL - reason - fix
R2: PASS/FAIL - reason - fix
R3: PASS/FAIL - reason - fix
R4: PASS/FAIL - reason - fix
R5: PASS/FAIL/N/A - reason - fix
R6: PASS/FAIL - reason - fix (name the distractor letter)
R7: PASS/FAIL - reason
R8: PASS/FAIL - reason - fix
OVERALL: PASS / REVISE / REMOVE
ROUTE TO: none / writer-distractors / writer-stem / writer-full / human
```

## Routing rules
- R2 or R6 only -> REVISE, route writer-distractors.
- R1, R3 or R5 -> REVISE, route writer-stem.
- R4 (factual error) -> REVISE, route writer-full (all checks rerun after).
- R7 suspected copy -> REMOVE, route human.
- No task link, trivia, or unfixable -> REMOVE, route human.
- All PASS -> OVERALL PASS.
