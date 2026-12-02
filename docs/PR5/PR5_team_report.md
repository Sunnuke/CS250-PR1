# PR5 Team Report

- Team number: 5
- Members: Grant Phillips, Asher Plotsky, Debora Velazquez, Moises Cortes

## 1. Feature Scope

ASLingo will let users open a completed quiz attempt from Quiz History
and review their answers.

**User story**  
As an ASLingo learner, I want to review my answers from a past quiz
attempt so that I can see what I missed and practice those signs.

**Acceptance criteria**

1. A user can open a completed quiz attempt from Quiz History.
2. The review shows the answer the user selected and the correct answer
   for each question in that attempt.
3. After completing two attempts with different answers, opening each
   attempt shows only the answers saved for that attempt.

**In Scope**

- Save the answers for each new completed quiz attempt.
- Add a way to open the attempt's answer review from Quiz History.
- Verify that different attempts show their own answers.

**Out of Scope**

- Reconstruct answers for older attempts that saved only a score.
- Change quiz scoring or add new quiz questions.

**PR4 feature issue**  
[#115 — Review previous quiz answers from Quiz History](https://github.com/Sunnuke/CS250-PR1/issues/115)
## 2. Top Risks

Draft ranking based on the two risks entered so far.

1. **R1 — Answers appear under the wrong attempt (1.00 day exposure).**
   This ranks high because learners could see answers from a different
   quiz and practice the wrong signs.

2. **R2 — Answer storage and review use different formats (0.60 day exposure).**
   This ranks high because teammates could have to redo work before the
   review screen can display saved answers.

3. **Pending team review.** Add the third risk after the team sorts the full register by exposure.

## 3. Change Control

We write each proposed change in a GitHub issue and describe what it
would add or change. We estimate the work in days and identify any new
risks or effects on the Dec. 10 build. The team decides whether to
approve, defer, or reject the request. We record the decision in the
issue and update the risk register.

## 4. Board Snapshot

![PR5 GitHub project board](screenshots/board.png)
## 5. Build Plan

| Work to finish by Dec. 10 | Owner |
| --- | --- |
| Save selected answers with each completed attempt | TBD |
| Build the review screen and link it from Quiz History | TBD |
| Complete two quizzes with different answers and verify that each Quiz History entry shows only its own answers | Grant Phillips |