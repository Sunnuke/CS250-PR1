# Grant Phillips — Team 5

## 1. My Part

I added answer review to ASLingo’s Quiz History for
[issue #116](https://github.com/Sunnuke/CS250-PR1/issues/116).
Each new attempt saves the learner’s selected answer and the correct
answer for each question. Learners can expand a saved attempt to review
its answers, and older score-only attempts still display their scores.

## 2. My Code

- [Add the pull request link once it’s open.]


## 3. My Tests

| Test | PR5 criterion | Before | After |
| --- | --- | --- | --- |
| [GP-05 — Show my answers](../testing/test-cases/grant-p.md#gp-05--show-my-answers-ac2) | AC2 — The review shows the selected and correct answers for each question. | Quiz 1 showed only its 80% score. | Quiz 1 showed both answers for all five questions, including the one I got wrong. |
| [GP-06 — Keep quizzes separate](../testing/test-cases/grant-p.md#gp-06--keep-quizzes-separate-ac3) | AC3 — Each attempt shows only its own saved answers. | Both attempts showed 80%, with no answer details. | Both attempts still showed 80%, and each displayed its own set of answers. |

![Before the Quiz History changes](screenshots/grant_phillips_test_before.png)

![After the Quiz History changes](screenshots/grant_phillips_test_after.png)

## 4. Full Suite

- GP-01–GP-04: 4 passed, 0 failed.
- ASLingo quiz tests: 9 passed, 0 failed.
- Manual checks on `main`: [Add your results after running them.]

![Full suite results on main](screenshots/grant_phillips_full_suite.png)

- GP-05 passed. Quiz History showed my selected answer and the correct answer for all five questions.
- GP-06 passed. Two attempts with the same score displayed their own answers.


## 5. My Risk

- **Risk ID:** R1 — Quiz History could show answers from the wrong attempt.
- **Did the trigger fire?** No. In GP-06, both quizzes scored 80%, and each
  displayed its own answers.
- **What I did:** I saved the answers with each attempt and tested two
  quizzes with different answers to verify that they stayed separate.
- **Final status:** Closed.

## 6. AI Disclosure

I used ChatGPT to help correct my mark downfiles and help spot if I was off track in my code.