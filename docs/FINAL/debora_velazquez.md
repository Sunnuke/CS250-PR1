# Debora Velazquez — Team 5

## 1. My Part

I worked on the Quiz History portion of [Issue #115](https://github.com/Sunnuke/CS250-PR1/issues/115). My earlier work fixed two Quiz History bugs: Issue #100, where saved quiz scores were not displayed, and Issue #104, where empty history did not display an appropriate message. During the final sprint, I focused on making completed attempts readable and handling older score-only records that do not contain answer details.

## 2. My Code

- [PR #120 — Fix Quiz History display and empty state](https://github.com/Sunnuke/CS250-PR1/pull/120)
- [PR #121 — PR5 documentation and risk planning](https://github.com/Sunnuke/CS250-PR1/pull/121)
- Final sprint PR: Add the actual link after opening the pull request.


## 3. My Tests

| Test | PR5 criterion | Before | After |
| --- | --- | --- | --- |
| DV-01 — Open a completed attempt | AC1 — A user can open a completed quiz attempt from Quiz History. | Quiz History displayed only the score and did not provide answer review details. | The completed attempt appears in Quiz History and can be expanded for review. |
| DV-02 — Show selected and correct answers | AC2 — The review shows the user’s selected answer and the correct answer for each question. | The selected and correct answers were not displayed. | The review displays both answers for each question. |

Issue #100 
Before

After

Issue #104
Before

After

## 4. Full Suite

The available test suite was run on the final branch.

- Existing test suite: 4 passed, 0 failed.
- Debora final checks: 3 passed, 0 failed.
- No remaining test failures were found.

Full Suite 

## 5. My Risk

- **Risk ID: R7 — Shared history format was not coordinated.** The trigger did not fire. The saved attempt format uses the expected score and question fields, including `selected` and `correct`, so the Quiz History page can read the records created by the quiz flow. 

- **Risk ID: R8 — Older history entries may not support answer review.** The trigger did not fire. Older score only records are handled with a clear “no answers were saved” message instead of displaying misleading answers or causing a JavaScript error. **Final status: Closed.**

## 6. AI Disclosure

helped out with risk register. I reviewed the resulting content before submitting it.