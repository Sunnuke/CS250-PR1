# PR4 Team Report — Team 05

Team members: Grant Phillips, Asher Plotsky, Debora Velazquez, and Moises Cortes.

## 1. Bug Triage Table

| Test name | Bucket | Issue link | Severity | Priority | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| GP-03 — Request more questions than the library contains | Code bug | [#90](https://github.com/Sunnuke/CS250-PR1/issues/90) | [Team rating] | [Team rating] | Grant Phillips | Fix tested on branch. Update after merge. |
| MC-03 — Confirm before finishing the quiz | Code bug | [#99](https://github.com/Sunnuke/CS250-PR1/issues/99) | [Team rating] | [Team rating] | Grant Phillips | Fix tested on branch. Update after merge. |
| [Add each other failing test] | [Code bug, Test bug, or Missing feature] | [Issue link or N/A] | [Low, Medium, or High] | [Low, Medium, or High] | [One owner] | [Actual status] |
| DV-01 — Quiz history displays saved score | Code bug | [#100](https://github.com/Sunnuke/CS250-PR1/issues/100) | High | High | Debora Velazquez | Fixed in PR #120; waiting for approval/merge |
| DV-05 — Empty quiz history displays a message | Code bug | [#104](https://github.com/Sunnuke/CS250-PR1/issues/104) | Low | Medium | Debora Velazquez | Fixed in PR #120; waiting for approval/merge |

## 2. Regression Log

-List Regression if there was regressions if not, write "No regressions found"
No regressions found. The full test suite was run after the merged fixes on 11/22-12/03. All existing tests passed, and the quiz history flow was checked with an empty history, one saved attempt, and multiple saved attempts.

## 3. Final Test Run

- Branch and commit: 
- Date:
- Full suite results: 
- Remaining failures: 


## 4. Feature Decision

- Feature: Review previous quiz answers from Quiz History (System Map Part 5, CR-2)
- User story: As an ASL learner, I want to review my answers after a quiz so that I can identify which signs I need to practice.
- Why we chose it: A score tells learners how they did. Reviewing individual answers helps them see which signs they missed.
- Ownership: [Name] saves the answers for each quiz attempt. [Name] builds the history view. [Name] verifies the feature.
- Feature issue: [Link to the GitHub issue labeled `feature`]

Test cases:

1. Finish a quiz with one correct and one incorrect answer. Open the attempt in Quiz History and verify that both selected answers and their correct answers are shown.
2. Finish two quizzes with different answers. Open each attempt and verify that each shows only the answers from that attempt.

## 5. Board Snapshot



## 6. Sprint Summary

During PR4, we fixed [fill in]. The final test run showed
[fill in]. [State what is still broken and why, or say that no tests remain
failing if the full run confirms it.] Next sprint, we will start by [first concrete
step for the feature the team chose].
