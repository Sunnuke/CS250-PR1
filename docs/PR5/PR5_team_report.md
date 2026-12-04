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

The top risks are ranked by exposure from the team risk register.

1. **R3 — Quiz storage could store in wrong order due to randomization order current code (2.00 day exposure).**
   This ranks highly because it may break the usage of one of our features.

2. **R4 — Answer history isn't saved or stored outside of user range of access (1.60 day exposure).**
   This ranks high because it will make one of our features useless if it does not work as intended.

3. **R6 — People may not find this effective (1.20 day exposure).** 
   This ranks high because it may affect the lifespan and userbase of the app itself.

4. **R7 - Shared history format may not be coordinated between teammates (1.20 day exposure).**
   This could cause integration problems between the answer saving logic, review page, and tests.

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
| Build the review screen and link it from Quiz History | Debora Velazquez |
| Complete two quizzes with different answers and verify that each Quiz History entry shows only its own answers | Grant Phillips |
| Check older history entries and verify that attempts without saved answers display a clear message | Debora Velazquez |
