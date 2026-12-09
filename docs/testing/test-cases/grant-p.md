# Test Cases: Grant Phillips

**Area:** Quiz generation and sign library (`quiz.js`, `question.js`, `aslingo.js`)
**ID prefix:** GP

**How to run:** from the repo root, `node docs/testing/scripts/grant-p.test.mjs` (Node 18+). Tested 2026-11-15 on commit `e538f92`.

| Test ID | Type | Traces to | Status |
|---|---|---|---|
| GP-01 | Unit | REQ-GP-01 | Pass |
| GP-02 | Unit | REQ-GP-02 | Fail |
| GP-03 | Boundary Value | REQ-GP-03, NFR-GP-01 | Fail |
| GP-04 | Acceptance | G-GP-01 | Fail |
| GP-05 | Manual acceptance | PR5 AC2 | Fail before, pass after |
| GP-06 | Manual acceptance | PR5 AC3 | Fail before, pass after |

---

> **Test ID:** GP-01
> **Written by:** Grant Phillips
> **From Part 6:** New (no Part 6 tests exist in `SYSTEM_MAP.md`). Upgraded from CR-1's acceptance criterion.
> **Title:** A new quiz has 5 questions with 5 different sign IDs
> **Traces to:** REQ-GP-01
> **Test type:** Unit
> **Preconditions:** Node 18+ installed, terminal at the repo root
> **Test data:** `new Quiz(1, 5)`, created 1,000 times
>
> **Steps:**
> 1. Run `node docs/testing/scripts/grant-p.test.mjs`
> 2. Read the GP-01 line
>
> **Expected result:** All 1,000 quizzes have 5 questions with 5 different IDs, each between 1 and 9.
> **Actual result:** `1000/1000 quizzes had 5 distinct IDs between 1 and 9`
> **Status:** Pass
> **Severity:** N/A
> **V or V:** N/A

---

> **Test ID:** GP-02
> **Written by:** Grant Phillips
> **From Part 6:** New
> **Title:** Every sign in the library has a unique word
> **Traces to:** REQ-GP-02
> **Test type:** Unit
> **Preconditions:** Node 18+ installed, terminal at the repo root
> **Test data:** All 9 entries in `ASLSignsLibrary`
>
> **Steps:**
> 1. Run `node docs/testing/scripts/grant-p.test.mjs`
> 2. Read the GP-02 line
>
> **Expected result:** 9 entries, 9 different words.
> **Actual result:** `9 entries, 8 unique words; duplicated: Hello`. IDs 1 and 3 are both "Hello". The comment above ID 1 in `aslingo.js` (line 15) says its video is actually "Thank you".
> **Status:** Fail
> **Severity:** Major
> **V or V:** Verification

---

> **Test ID:** GP-03
> **Written by:** Grant Phillips
> **From Part 6:** New
> **Title:** Quiz size just below, at, and just above the library size
> **Traces to:** REQ-GP-03, NFR-GP-01
> **Test type:** Boundary Value
> **Preconditions:** Node 18+ installed, terminal at the repo root. The library has 9 signs.
> **Test data:** `new Quiz(1, 8)`, `new Quiz(1, 9)`, `new Quiz(1, 10)`
>
> **Steps:**
> 1. Run `node docs/testing/scripts/grant-p.test.mjs`
> 2. Read the GP-03 line
>
> **Expected result:** Sizes 8 and 9 return that many questions in under 1 second. Size 10 throws a `RangeError` in under 1 second.
> **Actual result:** `n=8: returned 8 questions in 38 ms; n=9: returned 9 questions in 35 ms; n=10: never returned (killed after 5 s)`. `makeQuestions()` keeps looking for a 10th unused ID that doesn't exist, so it loops forever. In a browser this freezes the tab.
> **Status:** Fail
> **Severity:** Major
> **V or V:** Verification

---

> **Test ID:** GP-04
> **Written by:** Grant Phillips
> **From Part 6:** New
> **Title:** A quiz never asks the same sign word twice
> **Traces to:** G-GP-01
> **Test type:** Acceptance
> **Preconditions:** Node 18+ installed, terminal at the repo root
> **Test data:** `new Quiz(1, 5)`, created 10,000 times
>
> **Steps:**
> 1. Run `node docs/testing/scripts/grant-p.test.mjs`
> 2. Read the GP-04 line
>
> **Expected result:** 0 of 10,000 quizzes ask the same word twice.
> **Actual result:** `2781/10000 quizzes (27.8%) repeated a word` (the word is "Hello", from IDs 1 and 3). REQ-GP-01 (5 different IDs) passes every time, but different IDs aren't always different signs, so the requirement doesn't serve the goal.
> **Status:** Fail
> **Severity:** Major
> **V or V:** Validation

## GP-05 — Show my answers (AC2)

1. Finish a quiz with at least one wrong answer.
2. Open that quiz in Quiz History.

**Expected**  
I can see my selected answer and the correct answer for each question.

**Before**  
Quiz 1 showed a score of 80%. No answer details were available.

**After**  
Quiz 1 showed a score of 80% and displayed these answers:

| Question | Your answer | Correct answer |
| --- | --- | --- |
| 1 | Nice to meet you | Nice to meet you |
| 2 | Happy | Happy |
| 3 | Yes | Yes |
| 4 | Help you | Help you |
| 5 | Help you | I love you! |

## GP-06 — Keep quizzes separate (AC3)

1. Finish two quizzes and choose different answers.
2. Open both quizzes in Quiz History.

**Expected**  
Each quiz shows only the answers I chose in that attempt.

**Before**  
Quiz 1 and Quiz 2 each showed a score of 80%. Neither attempt showed answer details.

**After**  
Both quizzes showed a score of 80%, and each displayed its own answers.

**Quiz 1**

| Question | Your answer | Correct answer |
| --- | --- | --- |
| 1 | Nice to meet you | Nice to meet you |
| 2 | Happy | Happy |
| 3 | Yes | Yes |
| 4 | Help you | Help you |
| 5 | Help you | I love you! |

**Quiz 2**

| Question | Your answer | Correct answer |
| --- | --- | --- |
| 1 | I love you! | I love you! |
| 2 | Good Morning | Good Morning |
| 3 | Nice to meet you | Nice to meet you |
| 4 | See you later | See you later |
| 5 | Nice to meet you | Thank You |